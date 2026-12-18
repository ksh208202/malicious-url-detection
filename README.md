# 악성 URL 탐지 — Random Forest
### URL 문자열 특징을 이용한 악성 URL 분류 (DSISS 2025 팀 프로젝트)

> 이 저장소는 2025 Data Science and AI International Summer School(DSISS, 루마니아 프레데알, 2025.07.19~07.27)에서 한국 학생 12명이 함께한 **Team Korea 팀 프로젝트 중 제가 맡은 Random Forest 파트**를 정리한 것입니다.
> 서울대학교 빅데이터혁신융합대학 2025 하계 해외 교육·연수 프로그램에 선발되어 참가했습니다.

## 내 역할 (김소현)

- **Random Forest 모델 담당:** 팀이 정한 URL 특징을 바탕으로 Random Forest 모델을 구현하고 학습·성능 분석을 맡았습니다.
- **클래스 불균형 대응:** 악성 URL이 약 27%인 불균형 데이터에서 `class_weight='balanced'`를 적용해 악성 URL 재현율(Recall) 0.76을 얻었습니다.
- **특징 중요도 분석:** 어떤 URL 특징이 분류에 크게 기여하는지 분석했습니다.

## 1. 프로젝트 개요

- **팀 프로젝트 주제:** 악성 URL 탐지 모델 개발
- **팀 목표:** 여러 머신러닝·딥러닝 모델(Decision Tree, Random Forest, XGBoost, Gradient Boosting, Ridge·Lasso, Naive Bayes, KNN, RoBERTa-large 등)을 만들고 성능 비교
- **이 저장소의 범위:** 위 모델 중 Random Forest 파트

## 2. 데이터

| 항목 | 내용 |
|---|---|
| 구성 | URL 문자열과 라벨(`Benign` / `Malicious`) 2개 열 |
| 규모 | 약 57.5만 건 (테스트셋 115,098건) |
| 클래스 비율 (테스트셋) | Benign 83,926건, Malicious 31,172건 (약 27%) |

데이터 파일은 용량과 재배포 문제로 저장소에 포함하지 않았습니다. 준비 방법은 [`data/README.md`](data/README.md)를 참고해 주세요.

## 3. URL 특징

악성 URL 탐지 논문을 참고해 팀에서 정한 URL 문자열 기반 특징입니다.

| 변수 | 설명 |
|---|---|
| `url_length` | URL 전체 길이 |
| `special_char_count` | 특수문자 개수 |
| `contains_specific_word` | `login`, `admin`, `verify`, `.exe` 등 의심 단어 포함 여부 |
| `digit_ratio` | URL에서 숫자가 차지하는 비율 |
| `contains_at_symbol_domain` | `@` 뒤에 도메인이 붙는 형태인지 여부 |
| `path_length` | 경로 요소 개수 |
| `query_length` | 쿼리 문자열 존재 여부 |
| `ngram_count` | 2글자 단위(bigram) 조각 개수 |
| `has_www` | 도메인에 `www` 포함 여부 |
| `SSL` | URL 스킴 (`http`=1, `https`=0, 없음=-1) |

## 4. 모델

```python
RandomForestClassifier(
    n_estimators=100, max_depth=20,
    min_samples_split=5, min_samples_leaf=2,
    class_weight='balanced', random_state=42
)
```

- 학습·평가 데이터 8:2 분할 (`random_state=42`)
- 악성 URL 탐지에서는 악성을 놓치지 않는 것이 중요해, 정확도와 함께 악성 클래스의 재현율을 중점적으로 확인했습니다.

## 5. 결과

**정확도 0.847**

| 클래스 | Precision | Recall | F1-score | Support |
|---|---:|---:|---:|---:|
| Benign | 0.91 | 0.88 | 0.89 | 83,926 |
| Malicious | 0.70 | 0.76 | 0.73 | 31,172 |
| Macro avg | 0.80 | 0.82 | 0.81 | 115,098 |

### 특징 중요도

![Random Forest Feature Importance](figures/feature_importance.png)

| 순위 | 변수 | 중요도 |
|---:|---|---:|
| 1 | `digit_ratio` | 0.254 |
| 2 | `contains_specific_word` | 0.211 |
| 3 | `special_char_count` | 0.135 |
| 4 | `path_length` | 0.127 |
| 5 | `url_length` | 0.097 |

URL에서 숫자가 차지하는 비율과 의심 단어 포함 여부가 분류에 가장 크게 기여했습니다. 반면 `www` 포함 여부와 `@` 뒤 도메인 여부는 기여도가 거의 없었습니다.

## 6. 한계

- **URL 문자열만 사용:** 웹페이지 내용이나 도메인 등록 정보 같은 외부 정보는 쓰지 않았습니다.
- **단순한 변수 구현:** `query_length`는 쿼리 문자열의 길이가 아니라 존재 여부(0/1)에 가깝고, `SSL`은 스킴만 보고 판단해 실제 인증서 유효성은 반영하지 못합니다. 또 `http://` 없이 시작하는 URL은 `urlparse`가 도메인을 인식하지 못해 `has_www`가 0이 되므로, 이 변수의 낮은 중요도는 구현 방식의 영향일 수 있습니다.
- **정상 URL 오탐:** 악성 클래스의 Precision이 0.70으로, 정상 URL을 악성으로 잘못 판단하는 경우가 남아 있습니다.
- **평가 방식:** 한 번의 학습·평가 분할로 평가했고, 교차검증이나 하이퍼파라미터 탐색은 하지 않았습니다.

## 7. 실행 방법

```bash
pip install -r requirements.txt
# data/README.md를 참고해 데이터 파일을 data/ 폴더에 넣은 뒤
jupyter notebook malicious_url_random_forest.ipynb
```

노트북의 실행 결과는 2025년 7월 Colab에서 실행한 원래 출력입니다.

## 8. 저장소 구성

```text
.
├── malicious_url_random_forest.ipynb   # Random Forest 학습·평가 노트북
├── figures/
│   └── feature_importance.png         # 특징 중요도 그래프
├── data/
│   └── README.md                      # 데이터 준비 안내 (데이터 파일은 미포함)
├── requirements.txt
└── README.md
```

## 사용 기술

Python, pandas, NumPy, scikit-learn, matplotlib, Google Colab

---

**English summary:** This repository contains my part (Random Forest) of a 12-member Team Korea project at the 2025 Data Science and AI International Summer School (DSISS, Predeal, Romania). Using URL lexical features, a class-weighted Random Forest reached 0.847 accuracy and 0.76 recall on malicious URLs. Digit ratio and suspicious-word presence were the most important features.
