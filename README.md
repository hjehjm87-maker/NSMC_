# NSMC_
# NSMC 영화 리뷰 감성 분석

## 1. 과제 주제
- 네이버 영화 리뷰(NSMC) 데이터를 활용한 이진 감성 분석(긍정/부정) 구현 및 모델 비교 실험

## 2. 데이터 출처 및 다운로드 방법
- 출처: NSMC (`ratings_train.txt`, `ratings_test.txt`, `https://github.com/e9t/nsmc`)
- 데이터는 코드 실행 시 스크립트를 통해 자동 다운로드하며, 원본 데이터 파일은 저장소에 포함하지 않습니다.
- 전처리 후 분할 크기: Train 130,847 / Validation 14,539 / Test 49,157 (`SEED=42`)

## 3. 설치 및 실행 방법
```bash
pip install -r requirements.txt
---

### 3. `changes.md` 초안

```markdown
# 변경 및 구현 내역

## 1. 직접 구현·수정한 부분
- NSMC 데이터 정제(결측·공백·중복 제거, test 중복 문장 제거) 및 train/valid/test 분할 구현
- Train 기준 어휘 구축(`MIN_FREQ=2`, `<PAD>`, `<UNK>`) 및 `vocab.json` 저장
- 기준선 모델 및 PyTorch LSTM 모델(`pack_padded_sequence` 적용 포함) 학습·평가·저장/불러오기·새 입력 예측 구현
- 추가 기능: 문장 길이 구간별 성능 분석 및 오답/`<UNK>` 비율 분석 추가(짧은 리뷰·패딩 영향과 미등록어에 따른 오분류 원인을 파악하기 위함)

## 2. 참고한 외부 코드 및 AI 사용 내역
- NSMC 데이터셋(`e9t/nsmc`) 및 PyTorch / scikit-learn 공식 문서 참고
- 코드 구조 점검, 오류 사례 원인 정리, 문서 초안 작성에 AI 도구를 활용했으며, 최종 실행 결과와 해석은 직접 검증함

## 3. 역할 분담
- 단독 진행(또는 팀원별 담당 파트 기재)
