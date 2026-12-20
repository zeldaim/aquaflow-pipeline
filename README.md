# AquaFlow Pipeline

## 프로젝트 소개

K-water 수질 · 수위 데이터 기반 ORC 데이터 파이프라인.
정수장 1시간 수질(잔류염소 · pH · 탁도)과 **정수지 · 배수지 수위(m)** 를 모아 **저장 전에 품질을 검증**하고, ORC 로 저장해 DuckDB 로 조회한다.

```
data.go.kr CSV · Open API ─▶ 수집 ─▶ 품질 검증 ─┬▶ ORC (날짜별) ─▶ S3 호환 저장소 (LocalStack · 저장 시 암호화)
                                                 │        └──────▶ DuckDB 조회
                                                 └▶ 격리 (불가능 값 · 중복 · 미래 시각 · 빈 값) + 품질 보고서
```

**왜 저장 전 검증인가:** 이 데이터는 이상 탐지 모델의 "정상" 학습 데이터로 쓸 예정이다. 조작되거나 깨진 값이 섞이면 모델이 그걸 정상으로 배운다(학습 데이터 오염). 그래서 불가능한 값은 **격리**하고, 가능하지만 기준을 넘는 값은 실제 사건일 수 있으니 **저장하고 표시만** 한다.

## 기술 스택

Python, PyArrow, DuckDB, LocalStack (S3), boto3 — MinIO 는 2025년부터 커뮤니티 도커 이미지를 배포하지 않아 기본 저장소를 LocalStack 으로 바꿨다. 코드는 S3 호환이면 그대로 (MinIO · 실제 AWS 는 `S3_ENDPOINT` 만 바꿈).

## 데이터

| 경로 | data.go.kr | 키 |
|---|---|---|
| CSV 파일 | 「한국수자원공사_실시간 수도정보 수질(시간)」 파일데이터 (15055259) — 사이트에서 받아 `data/raw/` 에 | **필요 없음** |
| Open API | 「한국수자원공사_실시간 수도정보 수질(시간) 조회 서비스」 (15057290, `B500001/rwis/waterQuality/list`) | 활용 신청 → `.env` 의 `KWATER_API_KEY` |
| Open API | 「한국수자원공사_실시간 수도정보 **수위**(시간) 조회 서비스」 (15057371, `B500001/rwis/waterLevel/list`) — 정수지 · 배수지 탱크별 수위(m) | 같은 키, 이 서비스도 활용 신청 |
| Open API | 「기상청_지상(종관, ASOS) **시간자료** 조회서비스」 (15057210, `1360000/AsosHourlyInfoService`) — 지점별 시간 강수량 | 같은 키, 이 서비스도 활용 신청 |

- CSV 머리글이 예상과 다르면 어느 열이 없는지 알려 준다 → `src/aquaflow/ingest.py` 의 `CSV_ALIASES` 에 이름을 더한다. 인코딩은 UTF-8 · CP949 둘 다 받는다.
- 두 API 모두 작업 경로는 `/list`, 날짜는 `YYYY-MM-DD` (수위 명세에는 `YYYYMMDD` 로 적혀 있지만 그렇게 보내면 60초 뒤 504) — 2026-11-22 실제 키로 확인. 바꿀 때는 `KWATER_QUALITY_URL` · `KWATER_LEVEL_URL`.
- **강수량은 맥락용이다:** 수질 · 수위 표시가 났을 때 같은 시각 그 지역에 비가 왔는지 → 자연 원인(강우)인지 설비 · 조작 의심인지 가른다 (경보 보강). 기상청 ASOS 는 **전날(D-1)까지만** 줘서 **일일 보고서**용 — 하루에 한 번 어제 것을 받는다. 시설 ↔ 관측 지점은 행정구역 기준으로 손으로 정했고(`weather.STATIONS`, 거리 계산 아님), 지점 번호는 **API 응답의 지점명으로 확인**해 안 맞으면 쓰지 않는다. DuckDB 에서 `wq` · `lv` · `wx` 를 JOIN 한다.
- 수위는 한 시설에 탱크가 여럿(배수지#1 · #2 …)이라 **탱크(`dataItemTagsn`)마다** 시계열 · `data/lake/curated_level/`. 수위 수집이 실패해도 수질 결과는 남는다 (`AQUAFLOW_LEVEL=0` 이면 끔).
- 원본 데이터는 git 에 올리지 않는다 (`data/` 는 `.gitignore`).

## 실행 방법

Docker 로 돌린다 (pyarrow 의 ORC 가 Windows 에서 안 되는 경우가 있어 리눅스 컨테이너).

```bash
cp .env.example .env                       # API 를 쓰면 KWATER_API_KEY 채우기
docker compose up -d s3                    # LocalStack S3 (127.0.0.1:4566)

docker compose run --rm aquaflow ingest --csv data/raw/<받은 파일>.csv --upload
docker compose run --rm aquaflow ingest --api --from 2026-11-01 --to 2026-11-07 --upload
docker compose run --rm aquaflow query     # 정수장별 요약
docker compose run --rm aquaflow query --sql "SELECT * FROM wq WHERE flags <> '' LIMIT 20"

docker compose run --rm --entrypoint pytest aquaflow -q    # 시험
docker compose down -v
```

### 자동 수집 (Open API · 매시간)

```bash
docker compose run --rm aquaflow collect --once            # 한 번 (최근 6시간)
docker compose --profile auto up -d collector              # 매시간 계속 (restart: unless-stopped)
```

- 매 주기 **최근 6시간을 겹쳐** 받는다 — 늦게 올라오거나 고쳐진 값까지. 날짜별 ORC 에 **합치고** 같은 시설 · 시각은 새 값이 이겨서 중복이 없다 (쓰는 중에 죽어도 기존 파일이 깨지지 않게 임시 파일 → 교체).
- 새로 표시된 행만 알림 (`state/alerts_sent.json` 으로 7일간 기억) · `ALERT_WEBHOOK_URL` 이 있으면 Slack 호환 웹훅.
- 실패해도 멈추지 않고 다음 주기에 다시 · **3회 연속 실패면 알림** · 매 실행은 `state/collect_runs.jsonl` 에 한 줄.
- 오류 메시지에 API 키가 섞이지 않게 가린다 (시험으로 확인).
- 시각은 **한국 시간** 기준 — 컨테이너 시계는 UTC 라 그대로 쓰면 실제 데이터가 9시간 "미래"로 보여 격리된다 (고쳐 둠).
- 크롤링이 아니라 data.go.kr 이 자동 수집용으로 내는 **Open API** 를 쓴다 (사이트 자동 긁기는 이용 약관 · 변경에 약함).

결과: `data/lake/curated/date=YYYY-MM-DD/part-0.orc` · `data/lake/quarantine/rejected.jsonl` · `data/lake/quality_report.json`. 같은 날짜를 다시 넣으면 그 날짜 파일을 덮어써서 중복이 생기지 않는다.

## 품질 검증 규칙 (`src/aquaflow/quality.py`)

| 구분 | 규칙 | 처리 |
|---|---|---|
| 격리 | 시각을 읽을 수 없음 · 2시간 넘는 미래 · 시설명 없음 · 값 셋 다 비어 있음 · 물리적으로 불가능 (pH 0~14 밖, 탁도 0~1000 NTU 밖, 잔류염소 0~20 mg/L 밖) · 같은 시설 · 용수 구분 · 시각 중복 | 저장 안 함 |
| 표시 | 기준 벗어남 — **생활용수만** (pH 5.8~8.5 밖 · 탁도 0.5 NTU 초과 · 잔류염소 0.1~4.0 mg/L 밖) · 한 시간 사이 급변 (생활 · 공업 모두, 시설 × 용수 구분 시계열마다) (pH 1.0 · 탁도 0.3 · 잔류염소 0.5 넘게) | 저장하고 `flags` 에 표시 (`*_over_standard` · `*_under_standard` · `*_jump`) |

- 기준치는 K-water 내려받은 파일의 기준치 줄과 같다. 급변 기준은 출발점일 뿐이다 (아래 "알게 된 것").
- `24시` 표기(`YYYYMMDD24`)는 다음 날 0시로 읽는다.

## 확인한 것 (2026-11-22)

- 시험 21개 통과 — 합성 데이터(**실제 시설 아님**) `tests/fixtures/` 2개 · 가짜 API 서버 `tests/fake_api.py`
  - 수집 · 검증 · ORC · DuckDB, 실제 파일 꼴(CP949 · 기준치 줄), 자동 수집(겹쳐 받아도 중복 없음 · 같은 알림 한 번 · 페이지 넘김 · 잘못된 키 3회 연속 실패 알림 · 키가 출력에 안 나옴)
- 합성 데이터로 LocalStack 까지: 10행 → 격리 4 · 저장 6 → ORC 업로드 (S3 저장 시 암호화 `AES256` 확인) → DuckDB 요약
- **실제 K-water 데이터 (CSV, 반월정수장 2026-11-22 01~16시 16행):** 격리 0 · 표시 0. pH 7.61~7.64 · 탁도 0.0559~0.0573 NTU · 잔류염소 0.77~0.93 mg/L
  - 실제 파일은 예상과 머리글이 달랐고(`pH(-)` · `탁도(NTU)` · `잔류염소(mg/L)`), **둘째 줄이 기준치 줄**(`5.8~8.5 · 0.5이하 · 0.1~4.0`)이었다 → 머리글 이름 추가, 기준치 줄은 건너뛰고 보고서에 적음, 잔류염소 **하한 0.1** 추가 (낮으면 소독 부족)
  - **알게 된 것:** 실제 값은 한 시간에 pH ±0.02 · 탁도 ±0.001 정도로 아주 안정적이다. 지금 급변 기준(pH 1.0 · 탁도 0.3)은 이보다 수십 배 느슨해서 작은 조작은 못 잡는다 → 데이터가 쌓이면 시설별 실제 변동 폭에서 기준을 정해야 한다 (16행으로는 부족)
- **실제 Open API (2026-11-22 14~17시, 한 번):** 170행 · 41개 시설 · 약 6초. 생활정수 37곳 154행 표시 0 (잔류염소 최저 0.14 밀양 · 탁도 최고 0.129) · 공업용수 8곳 29행
  - 작업 경로는 `/list` 가 맞았다 (기본 주소 · 다른 이름은 `NO_OPENAPI_SERVICE_ERROR`). 응답은 JSON, 시설관리번호 · 시각 · 값이 **숫자**로 온다 → 문자열로 바꾸게 고침
  - 느리다: 2행 요청에 12초가 걸린 적이 있고, 1000행 요청은 30초 안에 안 왔다 → 대기 120초 · 일시 오류 3번 재시도
  - **응답이 크면 오류 없이 빈 본문이 온다** (HTTP 200 · 0바이트, 6시간 × 300행 ≈ 80KB 에서 재현, 100행은 정상) → 한 쪽 100행, 그래도 비면 쪽 크기를 반으로 줄여 다시 (시험으로 고정)
  - 자동 수집기를 켜 둠 (2026-11-22, 로컬 저장만): 첫 실행 315행 · 격리 0 · 알림 0
  - 504 `SERVICETIMEOUT`(게이트웨이 일시 오류)도 실제로 났다 → 502 · 503 · 504 는 다시 시도
- **실제 수위 (2026-11-22 16~18시, 한 번):** 244행 · 탱크 122개 (정수지 192행 · 배수지 30행). 예: 충주 만정배수지 #1 3.70 → 3.69 m, 온산 기존배수지 #1 3.84 → 4.17 m
  - 매우 느리다 (5행에 37초, 이 한 번에 약 1분 반)
  - **중복 22행의 정체:** 값까지 똑같은 행이 다시 왔다. 목록이 최신 순이라, 느린 쪽 넘김 사이에 새 행이 앞에 붙으면 앞 쪽 끝이 다음 쪽에 또 나온다 → 값까지 같은 중복은 조용히 하나만 (`dedup_identical` 로 셈), **같은 키에 값이 다르면** 격리 (`duplicate_conflict`). 수질에도 같게 적용
  - **실제 데이터가 잡아낸 내 버그 두 개:**
    1. **오탐 12건** — 처음 실행에서 온산 · 파주 · 군산의 "잔류염소 기준 미달" 알림이 났는데 셋 다 **공업용수**였다. 공업용수는 먹는물이 아니라 먹는물 기준을 대면 안 된다 → 먹는물 기준은 생활용수에만
    2. **데이터 13행 유실** — 한 정수장이 같은 시설관리번호로 생활정수 · 공업용수를 따로 낸다 (시흥 · 청주 · 천안 · 아산). 시설 · 시각만으로 중복을 거르다 한쪽을 버렸다 → 시계열 = 시설 × 용수 구분으로 고침
    - 고친 뒤 같은 구간을 다시: 170행 모두 저장 · 격리 0 · 알림 0. 둘 다 시험으로 고정해 둠 (합성 값)

- **실제 강수량 (기상청 ASOS, 2026-11-15 · 21 이틀):** 30개 지점 1440행 · **지점 번호 30개 모두 API 지점명과 일치** (예: 216 → 태백). 비 온 시간만 숫자(11-15 울산 4시간 9.4mm …), 나머지는 전부 **빈 값** · `0` 은 한 번도 없음 → 빈 값 = 무강수로 0.0 저장 (원래 값은 `rain_raw`)

## 수집 현황 (자동 수집은 별도 레포)

이 레포는 **코드만** 둔다. 실제 데이터는 비공개 레포 `aquaflow-data` 에 GitHub Actions 가 쌓는다 (`collect.yml`, 매시 23분 `collect --once`, 최근 12시간을 겹쳐 받아 빈틈을 메우고 `data/` 를 커밋).

- 수질: 2026-11-22 01시 ~ 2026-12-12 09시, 45개 시계열(시설 × 용수 구분), 21,556행 (시계열당 약 479시간). 표시된 행은 7건뿐(기준 초과 4 · 잔류염소 미달 3).
- 수위 · 강수량도 같은 레포의 `data/lake/curated_level/` · `curated_weather/` 에 쌓인다.
- 받아 쓰려면 `aquaflow-data` 접근 권한이 필요하다: `git clone --depth 1 https://github.com/zeldaim/aquaflow-data`.

### Windows 에서 ORC 읽기

Docker 없이 Windows 에서 `pyarrow.orc` 로 읽으면 `Time zone file /usr/share/zoneinfo/GMT does not exist` 로 실패한다 (pyarrow 가 IANA 시간대 DB 를 못 찾음). tzdata 를 받아 `TZDIR` 로 알려 주면 읽힌다 (pyarrow 18.1 · Python 3.12 · Windows 11 에서 확인, 21,556행 변환).

```bash
python -m pip install --target ./tz tzdata
TZDIR=./tz/tzdata/zoneinfo python <이 레포를 쓰는 쪽>/export_kwater_csv.py data/lake/curated out.csv
```

## 다음

- 쌓인 21일치로 시설별 정상 변동 폭을 정해 급변 기준을 바꾼다 (지금 기준 pH 1.0 · 탁도 0.3 은 실제 변동보다 수십 배 느슨하다). 시설별 기준선으로 위조를 잡는 시험은 reservoir-rtu-lab 3.44 에서 했고, 오탐 때문에 기준을 더 다듬어야 한다.
- 이상 탐지 모델의 정상 학습 데이터로 쓰기 (격리 · 표시 규칙으로 걸러진 데이터라 오염 위험이 낮다).
- 로드맵(`ORC_Pipeline_Project_Roadmap.md`) 2단계 나머지: 시설별 파티션 · 대량 처리
