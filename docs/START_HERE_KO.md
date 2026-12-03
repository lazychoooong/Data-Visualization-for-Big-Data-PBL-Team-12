# 통합 패키지 실행 안내

저장소 루트에서 실행합니다. 최신 구성과 경로는 [루트 README](../README.md)를 기준으로 합니다. 저장소 CSV를 우선 사용하고 없으면 내장 원본을 사용합니다.

# 온라인 쇼핑 탐색 행동 × 구매 전환: 실행 안내

## 코랩에서 실행하는 가장 쉬운 방법

1. 받은 ZIP을 압축 해제합니다.
2. https://colab.research.google.com/ 에 접속합니다.
3. **파일 → 노트북 업로드**에서 `code/Shopping_Behavior_All_in_One.ipynb`를 선택합니다.
4. **런타임 → 모두 실행**을 누릅니다. GPU를 선택할 필요는 없습니다.
5. 끝나면 `shopping_results.zip`이 다운로드됩니다. 자동 다운로드가 막히면 왼쪽 파일 목록에서 해당 ZIP을 다운로드하세요.

**CSV 업로드, 경로 수정, 압축파일을 코랩에 재업로드할 필요가 없습니다.** UCI 원본 CSV가 노트북과 실행 스크립트 안에 압축되어 포함되어 있습니다. 필요한 Python 패키지가 없을 때만 인터넷으로 설치합니다. 원본 CSV도 `data/`에 별도로 제공합니다.

노트북은 위에서 아래로 읽으면 됩니다. 텍스트 셀에는 각 분석의 목적, 변수 뜻, 그림 읽는 법, 잘못 해석하기 쉬운 점이 들어 있습니다. 코드 셀 위의 재생 버튼을 하나씩 눌러도 되지만, 처음에는 ‘모두 실행’을 권합니다.

## 들어 있는 파일

| 파일 | 용도 |
|---|---|
| code/Shopping_Behavior_All_in_One.ipynb | 설명과 코드가 모두 있는 코랩용 노트북 |
| code/run_analysis.py | 같은 분석을 일반 Python에서 실행하는 단일 스크립트 |
| data/online_shoppers_intention.csv | UCI 공식 배포본 |
| docs/START_HERE_KO.md | 이 실행 안내 |
| requirements.txt | 필요 패키지 목록 |
| docs/ORIGINAL_VERIFIED_RUN_KO.md | 제작 환경에서 수행한 실행 점검 기록 |
| visualization/ | 제작 시 실제 원본 데이터로 계산한 결과. 재실행 시에는 outputs/에 새로 저장 |

## 분석의 핵심

- 신규와 재방문 세션의 구매 전환율, Wilson 신뢰구간, 부트스트랩 차이.
- 상품 탐색 폭(페이지 수)과 체류 강도(총 체류시간/페이지 수)를 분리한 탐색 지도.
- 다른 관측 조건을 함께 고려한 로지스틱 회귀와 집단 상호작용.
- 스플라인 비선형 회귀, 두 집단에 공통으로 관측된 범위의 보정 곡선과 확률 차이.
- 완전 동일 행 제거 및 상위 1% 제한 민감도 분석.
- 그룹을 보존한 train/validation/test 분할, Pipeline 전처리, 학습 내부 교차검증.
- 로지스틱 회귀·랜덤 포리스트·히스토그램 그래디언트 부스팅 비교.
- AP·ROC-AUC·Brier·정밀도·재현율·F1·균형 정확도, 집단별 오류와 보정도.
- 구매 관련 집계 지표를 배제한 주 분석과 PageValues 포함 진단 비교.
- 집단별 순열 중요도 및 서로 관련된 상품 탐색 변수 묶음의 중요도.

## 결과 폴더

`tables/`: 분석표, 제외 행, 분할 목록, 회귀 계수, 성능, 시험 예측값 등 CSV.

`figures/`: 600 dpi PNG와 확대해도 선명한 PDF·SVG. 영문 라벨로 한글 폰트 오류를 피했습니다.

`models/`: 회귀 요약과 진단 텍스트. 실행 가능한 모델 객체(pickle)는 제공하지 않습니다.

`RESULTS_README_KO.md`: 계산 결과를 한국어 문장으로 정리한 요약.

`run_metadata.json`: 데이터 해시, 패키지 버전, 난수 시드, 선택한 모델 설정.

## 일반 Python에서 실행하기

Python 3.11 이상 환경에서 압축을 푼 폴더로 이동하여 실행합니다.

```bash
python -m pip install -r requirements.txt
python code/run_analysis.py
```

패키지 설치 권한과 인터넷 연결이 필요할 수 있습니다. 코랩 실행을 우선 권장합니다. 기본 계산은 CPU에서 수 분~수십 분 걸릴 수 있습니다. 첫 설정의 `FAST`를 True로 바꾸면 빠른 점검을 할 수 있지만 최종 결과는 False로 생성하세요. 노트북과 스크립트를 동시에 실행하면 같은 결과 폴더를 쓰므로 한 번에 하나만 실행하세요.

## 연구를 작성할 때 반드시 지킬 해석 범위

1. 한 행은 한 번의 방문 세션입니다. 이 자료는 개인별 반복 방문 추적 자료가 아닙니다.
2. 재방문은 재구매와 같지 않습니다. 구매 경험·충성도·매출액을 추정하지 않습니다.
3. 체류시간을 늘리면 구매가 증가한다는 인과 결론을 내릴 수 없습니다.
4. PageValues의 산정 시점은 확인되지 않습니다. 주 분석에서 제외하고 진단용으로만 비교합니다.
5. 세션 전체 집계로 구매를 예측하므로 실제 구매 전의 실시간 예측 성능으로 주장할 수 없습니다.
6. 날짜 순서가 없어 미래 예측 평가를 했다고 주장하지 않습니다.
7. 상호작용은 직접 검정합니다. 한 집단에서 유의하고 다른 집단에서 유의하지 않다는 사실만으로 집단 차이를 주장하지 않습니다.
8. 모든 결과가 유의할 필요는 없습니다. 이 연구의 신규성·특정 학술지 게재 가능성을 보장하지 않습니다. 선행연구 검토와 외부 검증이 필요합니다.

## 데이터 및 방법 출처

- Sakar, C. & Kastro, Y. (2018). Online Shoppers Purchasing Intention [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5F88Q
- 원본 안내: https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset
- 데이터 라이선스: CC BY 4.0, https://creativecommons.org/licenses/by/4.0/
- Pipeline: https://scikit-learn.org/stable/modules/compose.html
- 순열 중요도: https://scikit-learn.org/stable/modules/permutation_importance.html
- Average precision: https://scikit-learn.org/stable/modules/generated/sklearn.metrics.average_precision_score.html
- GLM: https://www.statsmodels.org/stable/glm.html

본 패키지는 원본을 별도 CSV 및 압축 내장 형태로 재배포하며, 파생변수·분할·분석표는 원본에서 새로 계산합니다. 원본 데이터의 값은 수정하지 않았습니다. 분석 코드의 오류 가능성은 학술적 검토와 추가 재현으로 확인해야 합니다.
