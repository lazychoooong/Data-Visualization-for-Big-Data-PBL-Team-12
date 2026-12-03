# 시각화 결과와 발표자료

- [학회 발표용 PDF](시각화_발표자료.pdf): 제공된 12쪽 원본.
- [분석 결과 해석](RESULTS_README_KO.md)
- [실행 환경과 설정](run_metadata.json)
- `tables/`: CSV 결과표 28개.
- `models/`: 선형·스플라인 회귀 요약.
- `figures/`: 그림 11종, PNG·PDF·SVG 각 형식.
- 제공된 기본 설정 결과를 보존하며 재실행 결과는 저장소 루트 `outputs/`에 생성됩니다.

## 그림 목록

- [01_conversion](figures/01_conversion.png)
- [02_exploration_map](figures/02_exploration_map.png)
- [03_interaction_coefficients](figures/03_interaction_coefficients.png)
- [04_adjusted_logBreadth](figures/04_adjusted_logBreadth.png)
- [04_adjusted_logIntensity](figures/04_adjusted_logIntensity.png)
- [05_test_discrimination](figures/05_test_discrimination.png)
- [06_group_calibration](figures/06_group_calibration.png)
- [07_group_confusion](figures/07_group_confusion.png)
- [08_feature_ablation](figures/08_feature_ablation.png)
- [09_importance_New_Visitor](figures/09_importance_New_Visitor.png)
- [09_importance_Returning_Visitor](figures/09_importance_Returning_Visitor.png)

상호작용의 BH 보정 q값은 두 항목 모두 0.05보다 큽니다. AP 개선은 관측된 시험 성능 차이로, 통계적 유의성이나 외부 데이터의 개선을 입증하지 않습니다.
