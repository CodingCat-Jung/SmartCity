# SmartCity — 서울시 공공데이터 기반 스마트시티 현황 분석

서울시의 **교통사고**, **대중교통 이용·혼잡도**, **5대 범죄 및 CCTV 설치 현황** 공공데이터를 탐색적 데이터 분석(EDA)하고 시각화하여, 데이터 기반의 스마트시티 개선 방향을 도출한 빅데이터 분석 프로젝트입니다.

---

## 주요 분석 주제 및 노트북

| 영역 | 노트북 | Colab 실행 | 주요 분석 내용 |
| :--- | :--- | :---: | :--- |
| **1. 교통사고** | [`SmartCity01.ipynb`](./SmartCity01.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/CodingCat-Jung/SmartCity/blob/main/SmartCity01.ipynb) | 2021–2023 최다 사고 누적지 Top 10, 시간대별·도로형태별·기상상태별 사고 분포 |
| **2. 대중교통 (혼잡도·승하차)** | [`SmartCity02.ipynb`](./SmartCity02.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/CodingCat-Jung/SmartCity/blob/main/SmartCity02.ipynb) | 지하철역 유동인구 Top 10, 러시아워 평균 혼잡도 Top 10, 버스정류장별 평균 승하차 인원 Top 10 |
| **2-1. 대중교통 (구별 OD 이동)** | [`SmartCity2_1.ipynb`](./SmartCity2_1.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/CodingCat-Jung/SmartCity/blob/main/SmartCity2_1.ipynb) | 2024.10.01–10.03 서울시 자치구 간 출발→도착(OD) 승객 이동량 및 유입·유출 차이 분석 |
| **3. 도시 안전 (범죄·CCTV)** | [`SmartCity03.ipynb`](./SmartCity03.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/CodingCat-Jung/SmartCity/blob/main/SmartCity03.ipynb) | 2021–2023 서울시 5대 범죄 발생 건수·검거율, 주요 발생 장소·시간대, 자치구별 범죄 발생 건수·검거율·CCTV 설치 대수 간 피어슨 상관관계 분석 |

---

## 주요 분석 결과 미리보기

| 교통사고 최다 누적지 (2021–2023) | 러시아워 평균 혼잡도 Top 10 | 범죄 발생·검거율·CCTV 설치 대수 상관관계 |
| :---: | :---: | :---: |
| ![교통사고 최다 누적지](./1.%20%EA%B5%90%ED%86%B5%EC%82%AC%EA%B3%A0%20%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%85%8B%20%EB%B6%84%EC%84%9D%20%EA%B2%B0%EA%B3%BC/2021%20~%202023%20%EC%B5%9C%EB%8B%A4%20%EC%82%AC%EA%B3%A0%20%EB%88%84%EC%A0%81%EC%A7%80%20Top%2010.png) | ![러시아워 평균 혼잡도](./2.%20%EB%8C%80%EC%A4%91%EA%B5%90%ED%86%B5%20%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%85%8B%20%EB%B6%84%EC%84%9D%20%EA%B2%B0%EA%B3%BC/%EB%9F%AC%EC%8B%9C%EC%95%84%EC%9B%8C%20%ED%8F%89%EA%B7%A0%20%ED%98%BC%EC%9E%A1%EB%8F%84%20Top%2010.png) | ![CCTV와 범죄발생 검거율 상관관계](./3.%20%EB%B2%94%EC%A3%84%20%EB%8D%B0%EC%9D%B4%ED%84%B0%20%EC%85%8B%20%EB%B6%84%EC%84%9D%20%EA%B2%B0%EA%B3%BC/CCTV%EC%99%80%20%EB%B2%94%EC%A3%84%EB%B0%9C%EC%83%9D%2C%20%EA%B2%80%EA%B1%B0%EC%9C%A8%20%EA%B0%84%20%EC%83%81%EA%B4%80%EA%B4%80%EA%B3%84%20.png) |

---

## 기술 스택

- **Language & Runtime**: Python 3, Google Colab / Jupyter Notebook
- **Data Analysis**: `pandas`, `openpyxl`, `xlrd`
- **Visualization**: `matplotlib`, `seaborn`
- **Font**: `fonts-nanum` (Colab 환경에서만 조건부 설치되도록 분기 처리)

---

## 레포지토리 구조

```text
SmartCity/
├── SmartCity01.ipynb                 # 교통사고 데이터 EDA 및 시각화
├── SmartCity02.ipynb                 # 지하철·버스 혼잡도 및 유동인구 분석
├── SmartCity2_1.ipynb                # 자치구별 대중교통 OD 이동량 분석
├── SmartCity03.ipynb                 # 5대 범죄 및 CCTV 설치 대수 상관관계 분석
├── 1. 교통사고 데이터 셋 분석 결과/     # 교통사고 집계 CSV/XLSX 및 차트 PNG
├── 2. 대중교통 데이터 셋 분석 결과/     # 대중교통 집계 CSV 및 차트 PNG
├── 3. 범죄 데이터 셋 분석 결과/         # 범죄·CCTV 집계 XLSX 및 차트 PNG
├── requirements.txt                  # Python 의존성 목록
└── .gitignore
```

---

## 데이터 출처 및 실행 방법

### 공공데이터 출처
- **공공데이터포털 (`data.go.kr`)**: 5대 범죄 발생 현황·장소·시간대, 기상·도로형태별 교통사고
- **도로교통공단 (TAAS / TMACS)**: 서울시 교통사고 다발지역 및 시간대별 사고 통계
- **서울 열린데이터광장**: 서울시 지하철·버스 승하차 인원, 혼잡도, 자치구별 목적(OD) 통행량, 자치구별 CCTV 설치 대수

> **참고**: 원본 `.csv`/`.xls`/`.xlsx` 데이터셋은 용량 및 재배포 정책상 레포지토리에 포함되어 있지 않습니다. 노트북을 재실행하려면 위 공공데이터 포털에서 해당 기간(2019–2024)의 데이터를 내려받아 노트북과 같은 디렉터리에 배치해야 하며, 집계 결과물(CSV/XLSX/PNG)은 각 결과 폴더에서 바로 확인할 수 있습니다.

### 로컬 실행
```bash
pip install -r requirements.txt
jupyter notebook
```
- 로컬 환경(Windows/macOS/Linux)에서는 시스템에 **나눔바른고딕(`NanumBarunGothic`)** 폰트를 설치해 주세요.
- Google Colab에서는 각 노트북의 **Open in Colab** 배지로 열면 Colab 런타임에서만 안전하게 `fonts-nanum`을 설치합니다.

---

## 보안 및 저장소 관리 사항
- 로컬 환경 보호를 위해 노트북의 시스템 패키지 설치 명령은 `'google.colab' in sys.modules` 분기로 제한했으며, Colab 개인 메타데이터(`mount_file_id`, `authorship_tag`) 및 개인정보 포함 발표 자료를 정리했습니다.
- `.gitignore`를 통해 `.env`, 키 파일, 체크포인트, 임시 원본 데이터가 추적되지 않도록 관리합니다.

## 향후 발전 방향 (Future Work)
- 정적 CSV 분석을 넘어 공공데이터 Open API 연동 기반 자동 수집 파이프라인 구축
- 교통사고 다발 구간 및 대중교통 피크 시간대 혼잡도 예측 모델(ML/시계열) 적용
- 웹 대시보드(Streamlit / FastAPI) 형태의 인터랙티브 모니터링 UI 확장
