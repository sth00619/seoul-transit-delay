# 서울 대중교통 지연 예측 & 경로 최적화

> 서울시 공공 API 5종을 자동 수집하고 PostGIS 시계열 DB에 적재, LSTM 기반 도착 지연 예측으로 RMSE 3.2분 달성

## 📌 문제 정의
<!-- 배경, 비즈니스 질문, 성공 지표를 여기에 작성하세요 -->

## 🏗️ 아키텍처

```
[데이터 소스] → [ETL 파이프라인] → [DB/저장소] → [ML 모델] → [API] → [프론트엔드]
```

## 🔧 기술 스택

| Layer | Stack |
|-------|-------|
| Data | 서울 열린데이터, 공공데이터포털, 기상청 API, TOPIS |
| Pipeline | Apache Airflow, GeoPandas, EPSG 좌표변환 |
| ML | LightGBM, LSTM (Keras), TimescaleDB |
| Backend | FastAPI, GeoAlchemy2 |
| DB | PostgreSQL 16 + PostGIS 3.4 + TimescaleDB |
| Frontend | Next.js 14, Mapbox GL JS, Deck.gl |
| Infra | Docker Compose, GitHub Actions |

## 📊 핵심 인사이트
<!-- 분석 결과 및 시각화를 여기에 추가하세요 -->

## 🚀 실행 방법

```bash
git clone https://github.com/sth00619/seoul-transit-delay.git
cd seoul-transit-delay
docker-compose up -d
```

## 📂 프로젝트 구조

```
seoul-transit-delay/
├── pipeline/         # Airflow DAG / Prefect Flow
├── backend/          # FastAPI or Spring Boot
├── frontend/         # Next.js
├── ml/               # 모델 학습 및 서빙
├── db/               # 스키마 및 마이그레이션
└── docker-compose.yml
```

## 🔗 배포 URL
<!-- https://your-app.railway.app -->

## ⚠️ 한계와 다음 단계
<!-- 데이터 한계, 개선 방향 등 -->
