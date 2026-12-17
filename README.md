# 🏡 Seoul Airbnb Price Prediction

## 📌 프로젝트 개요

서울 지역 Airbnb 숙소 데이터를 활용하여 숙박 가격의
분포와 지역별 특성을 분석하고, 머신러닝을 활용한
숙박 가격 예측 모델을 구현한 데이터 사이언스 프로젝트입니다.

탐색적 데이터 분석(EDA), 공간 데이터 분석,
통계 분석 및 머신러닝을 수행하였습니다.

## 🛠 Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- GeoPandas
- Folium
- Scikit-learn
- Google Colab

## 📂 Dataset

- Data Source: AirROI
- Location: Seoul, South Korea
- Sample Size: 100 listings
- Districts Represented: 17
- Currency: KRW
- Target: Trailing 12-month average nightly rate

주요 변수:
- 숙소 유형
- 최대 수용 인원
- 침실, 침대 및 욕실 개수
- 위도 및 경도
- 리뷰 수 및 평점
- 평균 숙박 요금

## 📊 Analysis Dashboard

![Seoul Airbnb Dashboard](seoul_airbnb_dashboard.png)

## 🔍 Exploratory Data Analysis

- 숙박 가격 분포 및 이상치 분석
- IQR을 활용한 이상치 탐색
- 숙소 유형별 가격 비교
- 자치구별 평균 및 중앙값 비교
- 가격과 주요 변수의 상관관계 분석
- 공간 조인(Spatial Join)을 활용한 행정구역 분석

## 🗺 Geospatial Analysis

GeoPandas와 Folium을 활용하여 서울 지역의
숙박 가격을 공간적으로 분석하였습니다.

- Interactive Location Map
- District Price Choropleth Map

[District Price Map](seoul_district_price_map.html)

## 🤖 Machine Learning

### Data Preprocessing

- Missing Value Imputation
- One-Hot Encoding
- Feature Selection
- Train/Test Split (80:20)
- Scikit-learn Pipeline

### Models

1. Baseline (Median Prediction)
2. Linear Regression
3. Random Forest Regressor

### Evaluation Metrics

- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)
- R² Score

### Model Performance

| Model | Approximate MAE |
|---|---:|
| Baseline | 80,000 KRW |
| Linear Regression | 93,000 KRW |
| Random Forest | 83,000 KRW |

Random Forest는 Linear Regression보다 낮은 MAE를
기록하였으나 Baseline의 성능을 넘어서지는 못했습니다.

## 💡 Key Insights

- 숙박 가격의 평균은 약 121,907원이며,
  중앙값은 약 98,880원입니다.
- 집 전체 숙소의 가격이 개인실과 공유실보다
  전반적으로 높게 나타났습니다.
- 표본이 5개 이상인 자치구 중 종로구의
  숙박 가격 중앙값이 가장 높았습니다.
- 최대 수용 인원과 침실 개수는 가격과
  비교적 높은 양의 상관관계를 보였습니다.
- Random Forest의 특성 중요도 분석에서는
  침실 개수가 가장 높은 중요도를 나타냈습니다.

## 💰 Price Prediction Example

| Feature | Value |
|---|---|
| Location | Hongdae, Seoul |
| Guests | 4 |
| Bedrooms | 2 |
| Bathrooms | 1 |
| Room Type | Entire Home |
| Predicted Price | 136,714 KRW |

가상의 숙소 정보를 입력하여 평균 숙박 요금을
예측하였습니다. 실제 예약 가격을 의미하지는 않습니다.

## ⚠️ Limitations

- 전체 데이터가 100개로 제한되어 있습니다.
- 테스트 데이터가 20개로 평가 결과의 변동성이 큽니다.
- 일부 변수에 결측치가 존재합니다.
- 계절성, 요일, 교통 접근성 등의 추가적인
  가격 관련 요인이 반영되지 않았습니다.
- 상관관계와 특성 중요도가 인과관계를 의미하지 않습니다.
- 분석 결과를 서울 전체 숙소에 일반화하기 어렵습니다.

## 🚀 Future Improvements

- 더 많은 서울 Airbnb 데이터 수집
- 추가 특성을 활용한 Feature Engineering
- Cross Validation을 활용한 모델 평가
- XGBoost 및 LightGBM 모델 비교
- Hyperparameter Tuning
- Streamlit 기반 인터랙티브 웹 대시보드 개발

## ▶️ How to Run

1. Open the notebook in Google Colab.
2. Obtain the original dataset from AirROI.
3. Rename the dataset to `seoul_airbnb.csv`.
4. Upload the dataset and adjust the CSV file path.
5. Run all cells.

원본 데이터는 제공처의 이용 조건에 따라
별도로 다운로드하여 사용해야 합니다.

## 📚 What I Learned

- Exploratory Data Analysis
- Statistical Analysis
- Geospatial Data Processing
- Feature Engineering
- Supervised Machine Learning
- Regression Model Evaluation
- Data Visualization

## 👩‍💻 Author

AI Engineering Student

Winter Vacation Data Science Project #2
