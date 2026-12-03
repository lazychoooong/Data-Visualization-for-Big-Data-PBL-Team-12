# 데이터와 출처

- 파일: [online_shoppers_intention.csv](online_shoppers_intention.csv)
- 출처: Sakar, C. & Kastro, Y. (2018). *Online Shoppers Purchasing Intention*. UCI Machine Learning Repository.
- [원본 소개](https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset) · [DOI](https://doi.org/10.24432/C5F88Q) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- 원본 CSV 값을 수정하지 않았습니다. 전처리와 파생변수 생성은 코드에서 수행합니다.
- 분석 단위: 방문 세션. 12,330행, 설명변수 17개와 목표변수 `Revenue`.
- 신규·재방문 12,245건 사용, `Other` 85건 제외. 원본 결측 없음, 완전 중복 125행.
- 중복은 기본 분석에서 유지하고 설명변수 조합으로 그룹화하여 분할 간 누출을 방지합니다. 중복 제거는 별도 민감도 분석입니다.

| 변수 | 의미 |
|---|---|
| Administrative, Informational, ProductRelated | 유형별 페이지 수 |
| 위 변수의 _Duration | 유형별 총 체류시간 |
| BounceRates, ExitRates, PageValues | 이탈·페이지 가치 집계; 주 예측에서는 제외 |
| Month, Weekend, SpecialDay | 방문 시점 맥락 |
| OperatingSystems, Browser, Region, TrafficType | 접속·유입 범주 코드 |
| VisitorType | 신규·재방문·기타 유형 |
| Revenue | 구매 발생 여부, 매출액이 아님 |

## 코드에서 만드는 변수

- `ProductIntensity`: 상품 총 체류시간 / 상품 페이지 수. 미열람 시 0.
- `HasProduct`: 상품 페이지 수가 0보다 큰지 표시.
- `logBreadth`, `logIntensity`: 탐색 폭과 강도의 `log(1+x)` 변환.
- 관련성 분석에서는 상품 열람 세션만 사용합니다.
- 시간 단위는 원본 정의와 함께 확인해야 합니다. 제공 발표자료는 초로 표기하지만, 분석 노트북은 원자료 단위로 설명합니다.

원본 SHA-256: `b3055ee355f59134d851d32641183cb4a8b45def7124d2f50442a042f358e0d9`
