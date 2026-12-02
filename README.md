# NSMC 영화 리뷰 감성 분석

## 1. 과제 주제
- 네이버 영화 리뷰(NSMC) 데이터를 활용한 이진 감성 분석(긍정/부정) 구현 및 모델 비교 실험

## 2. 데이터 출처 및 다운로드 방법
- 출처: NSMC (`ratings_train.txt`, `ratings_test.txt`, https://github.com/e9t/nsmc)
- 원본 데이터 전체와 학습된 대용량 모델 가중치는 저장소에 포함하지 않으며, 코드 실행 시 자동으로 다운로드 및 전처리됩니다.
- 전처리 후 분할 크기: Train 130,847 / Validation 14,539 / Test 49,157 (`SEED=42`)

## 3. 설치 및 실행 명령
```bash
# 1) 패키지 설치
pip install -r requirements.txt

# 2) 노트북 또는 파이썬 스크립트 실행 (전처리 -> 어휘 구축 -> 학습/평가 -> 예측)
jupyter notebook "NSMC_감성분석_프로젝트 (3).ipynb"
