# aanalyticsact

> Adobe Analytics API v2.0 데이터 추출 자동화 Python 라이브러리  
> *Python library for automating Adobe Analytics API v2.0 data extraction*

[![Python](https://img.shields.io/badge/Python-3.8+-3572A5?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![Adobe Analytics](https://img.shields.io/badge/Adobe%20Analytics-API%20v2.0-FF0000?style=flat-square)](https://developer.adobe.com/analytics-apis/docs/2.0/)
[![Version](https://img.shields.io/badge/version-0.0.2.5-blue?style=flat-square)](CHANGELOG.md)

---

## 배경 / Background

Adobe Analytics API v2.0는 인증 처리, 페이지네이션, 에러 핸들링 등 반복적인 보일러플레이트 코드가 많아 분석 업무에 집중하기 어렵습니다.  
이 라이브러리는 **글로벌 60개국+ 규모의 웹/앱 데이터 분석 실무**에서 직접 겪은 문제를 해결하기 위해 설계·개발되었습니다.

*Adobe Analytics API v2.0 requires repetitive boilerplate for auth, pagination, and error handling. This library was built to solve real-world pain points from operating global-scale (60+ countries) web & app analytics.*

---

## 핵심 성과 / Key Results

| 항목 | 기존 방식 | aanalyticsact |
|------|-----------|---------------|
| 데이터 수집 코드 복잡도 | 기준 (100%) | **85%+ 감소** |
| 대용량 리포트 수집 속도 | 기준 (1x) | **5배 이상 향상** (멀티스레딩) |
| 최대 추출 행 | 1,000행 | **전체 (제한 없음)** |
| 에러 시 처리 | 수동 재시도 | **자동 재시도 (max_retries)** |

---

## 주요 기능 / Features

- **인증 추상화** — Adobe JWT 인증 흐름을 단일 클라이언트 객체로 캡슐화
- **멀티스레딩 병렬 추출** — `ThreadPoolExecutor` 기반 RS(Report Suite) 병렬 처리
- **자동 DataFrame 변환** — API 응답(JSON)을 Pandas DataFrame으로 즉시 변환
- **유연한 필터링** — Segment, Calculated Metrics, Site Code 필터 메서드 체이닝 지원
- **안정성** — Singleton 패턴 + 커넥션 풀 + 자동 재시도(max_retries=5)
- **Breakdown 지원** — 1차/2차 Dimension Breakdown 및 Total 동시 추출

---

## 설치 / Installation

```bash
pip install aanalyticsact
```

또는 소스에서 직접 설치:

```bash
git clone https://github.com/your-username/aanalyticsact.git
cd aanalyticsact
pip install -e .
```

환경 변수 설정 (`.env` 파일 또는 직접 설정):

```bash
cp .env.example .env
# .env 파일에 Adobe Analytics API 자격증명 입력
```

---

## 빠른 시작 / Quick Start

```python
from aanalyticsact import AnalyticsClient

# 클라이언트 초기화
client = AnalyticsClient()

# 단일 Report Suite에서 데이터 추출
df = client.retrieve_by_RS(
    rs="your_report_suite",
    date_range=("2024-01-01", "2024-01-31"),
    metrics=["visits", "pageviews", "revenue"],
    dimension="page"
)

print(df.head())
```

### 멀티스레딩 병렬 추출 (여러 RS 동시 처리)

```python
# 복수 Report Suite를 병렬로 추출 — 기존 대비 5배 빠름
df = client.retrieve_by_RS_parallel(
    rs_list=["rs_kr", "rs_us", "rs_de"],
    date_range=("2024-01-01", "2024-01-31"),
    metrics=["visits", "revenue"]
)
```

### Breakdown (2차 Dimension) 추출

```python
# Page > Device 2단계 breakdown
df = client.retrieve_by_RS_breakdown(
    rs="your_report_suite",
    date_range=("2024-01-01", "2024-01-31"),
    metrics=["visits"],
    dimension="page",
    breakdown="device",
    limit1=50,   # 1차 Dimension 상위 50개
    limit2=10    # 각 Breakdown 상위 10개
)
```

---

## 프로젝트 구조 / Project Structure

```
aanalyticsact/
├── aanalyticsact/
│   ├── __init__.py
│   ├── client.py          # 핵심 API 클라이언트 (인증 추상화)
│   ├── retriever.py       # 데이터 추출 로직 (페이지네이션, 재시도)
│   ├── parallel.py        # ThreadPoolExecutor 기반 병렬 처리
│   ├── parser.py          # JSON → Pandas DataFrame 변환
│   └── filters.py         # Segment / Site Code 필터 처리
├── examples/
│   ├── basic_usage.ipynb          # 기본 사용 예제
│   ├── parallel_extraction.ipynb  # 병렬 추출 예제
│   └── breakdown_query.ipynb      # Breakdown 쿼리 예제
├── tests/
├── .env.example           # 환경 변수 템플릿 (API 키 미포함)
├── CHANGELOG.md           # 버전별 변경 이력
└── setup.py
```

---

## CHANGELOG

버전별 상세 변경 이력은 [CHANGELOG.md](CHANGELOG.md)를 참고하세요.

| 버전 | 날짜 | 주요 변경 |
|------|------|-----------|
| 0.0.2.5 | 2026.04 | 신규 RS 추가, Site Code 필터 확장, DB 커넥션 풀 적용 |
| 0.0.2.0 | 2025.12 | `retrieve_by_RS_parallel` 추가 (멀티스레딩) |
| 0.0.1.59 | 2025.02 | Breakdown Total 동시 추출, 무한루프 버그 수정 |
| 0.0.1.58 | 2025.01 | `max_retries` 자동 재시도 기능 추가 |
| 0.0.1.52 | 2024.05 | `limit` 기능 추가, Encoding 버그 수정 |
| 0.0.1.48 | 2024.03 | 병렬 추출 초기 버전 추가 |

---

## 기술 스택 / Tech Stack

`Python` `Pandas` `Adobe Analytics API v2.0` `Requests` `PyJWT` `SQLAlchemy` `ThreadPoolExecutor`

---

## 라이선스 / License

Internal use. Contact the author for licensing inquiries.

---

## 작성자 / Author

**조영광 (YoungGwang Jo)**  
Analytics Engineer · [LinkedIn](#) · [GitHub](#)

> *이 라이브러리는 실제 글로벌 기업의 디지털 분석 실무에서 탄생했습니다.*  
> *Built from real-world experience operating digital analytics at global scale.*
