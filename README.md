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
'''
## 4. 주요 결과
| 모델 | Valid Acc | Valid Macro-F1 | Test Acc | Test Macro-F1 |
| :--- | :---: | :---: | :---: | :---: |
| A. 다수 클래스 기준선 | 0.5017 | 0.3341 | 0.4973 | 0.3321 |
| 참고. Naive Bayes | 0.8283 | 0.8282 | 0.8252 | 0.8251 |
| B. LSTM (고정 패딩 100) | 0.5017 | 0.3341 | 0.4973 | 0.3321 |
| C. LSTM (`pack_padded` 실제 길이) | 0.8203 | 0.8203 | 0.8202 | 0.8202 |

- 고정 패딩(100)을 적용한 모델 B는 짧은 리뷰 위주 특성상 `<PAD>` 비율이 높아 학습이 정체되었으나, 실제 길이를 반영한 `pack_padded_sequence` 모델 C는 Test Macro-F1 `0.8202`를 기록했습니다[cite: 1, 3].
- 오류 분석 10개 및 새 입력 5개 예측 결과는 저장소 내 결과 파일(`results.json`, `new_inputs_predictions.json`) 및 보고서에 수록했습니다[cite: 1, 3, 4].

## 3. 설치 및 실행 명령
```bash
# 1) 패키지 설치
pip install -r requirements.txt

# 2) 노트북 또는 파이썬 스크립트 실행 (전처리 -> 어휘 구축 -> 학습/평가 -> 예측)
jupyter notebook "NSMC_감성분석_프로젝트 (3).ipynb"
```

## 4. 주요 결과
| 모델 | Valid Acc | Valid Macro-F1 | Test Acc | Test Macro-F1 |
| :--- | :---: | :---: | :---: | :---: |
| A. 다수 클래스 기준선 | 0.5017 | 0.3341 | 0.4973 | 0.3321 |
| 참고. Naive Bayes | 0.8283 | 0.8282 | 0.8252 | 0.8251 |
| B. LSTM (고정 패딩 100) | 0.5017 | 0.3341 | 0.4973 | 0.3321 |
| C. LSTM (`pack_padded` 실제 길이) | 0.8203 | 0.8203 | 0.8202 | 0.8202 |

- 고정 패딩(100)을 적용한 모델 B는 짧은 리뷰 위주 특성상 `<PAD>` 비율이 높아 학습이 정체되었으나, 실제 길이를 반영한 `pack_padded_sequence` 모델 C는 Test Macro-F1 `0.8202`를 기록했습니다.
- 오류 분석 10개 및 새 입력 5개 예측 결과는 저장소 내 결과 파일(`results.json`, `new_inputs_predictions.json`) 및 보고서에 수록했습니다.
