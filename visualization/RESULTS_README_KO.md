# 온라인 쇼핑 탐색 행동과 구매 전환: 자동 계산 요약

- 원본 12,330개 세션 중 신규·재방문 12,245개를 분석했습니다. 기타 85개 제외.
- 학습·검증의 관측 전환율 차이(신규−재방문): 10.99pp, 95% 부트스트랩 구간 [8.56, 13.48]pp.
- 학습 교차검증 AP로 선택한 모델: RandomForest. 검증 F1 기준 공통 임곗값: 0.20.
- logBreadth의 신규·재방문 스플라인 상호작용: Wald χ²=3.057, df=3, p=0.383, BH q=0.383. 이 분석에서는 집단별 곡선 차이에 대한 충분한 통계적 근거를 얻지 못했습니다.
- logIntensity의 신규·재방문 스플라인 상호작용: Wald χ²=8.394, df=3, p=0.03853, BH q=0.07706. 이 분석에서는 집단별 곡선 차이에 대한 충분한 통계적 근거를 얻지 못했습니다.
- 시험 All: n=2449, AP=0.347, ROC-AUC=0.765, Brier=0.116, 정밀도=0.308, 재현율=0.579.
- 시험 New_Visitor: n=338, AP=0.377, ROC-AUC=0.692, Brier=0.174, 정밀도=0.351, 재현율=0.702.
- 시험 Returning_Visitor: n=2111, AP=0.335, ROC-AUC=0.770, Brier=0.107, 정밀도=0.295, 재현율=0.544.

## 해석 범위
- 전환율은 세션 단위입니다. 재방문은 재구매·충성고객과 동일하지 않습니다.
- 관계와 예측을 분석했습니다. 인과효과·실시간 구매 전 개입 효과를 추정하지 않았습니다.
- PageValues는 거래 관련 정의와 산정 시점 불확실성 때문에 주 분석에서 제외했습니다.
- 표본 구성, 단일 출처, 오래된 데이터, 관측되지 않은 변수와 페이지당 시간 비율의 수학적 의존성이 한계입니다.
- 무작위 분할 성능은 미래 기간·다른 쇼핑몰에서의 성능 보장이 아닙니다.
- 곡선 구간은 점별 구간, 성능 구간은 고정 모델·층화 재표본의 조건부 구간입니다.
- 정식 논문 전 선행연구 검토, 외부 검증, 공동 연구자의 방법 검토를 추가해야 합니다.

## 출처 및 방법 참고
- Sakar & Kastro (2018). UCI Online Shoppers Purchasing Intention. https://doi.org/10.24432/C5F88Q (CC BY 4.0).
- scikit-learn Pipeline: https://scikit-learn.org/stable/modules/compose.html
- 순열 중요도: https://scikit-learn.org/stable/modules/permutation_importance.html
- AP 정의: https://scikit-learn.org/stable/modules/generated/sklearn.metrics.average_precision_score.html
- Statsmodels GLM: https://www.statsmodels.org/stable/glm.html