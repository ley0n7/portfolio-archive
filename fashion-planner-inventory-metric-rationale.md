# 과잉재고 후보를 고르는 네 가지 지표

> 재고가 많이 남았다는 이유만으로 우선순위를 정하지 않는다. 경제적 규모, 소진 정도, 판매 흐름, 요청 시즌과의 관련성을 함께 보고 이번 트렌드 요청에서 먼저 검토할 후보 한 가지를 고른다.

**프로젝트:** [Fashion Planner Inventory](https://github.com/kg-trend/fashion-planner-inventory)

## 문제 정의

이 기능은 트렌드마다 함께 제안할 과잉재고 후보를 찾고, **이번 요청에서 무엇을 먼저 검토할지** 근거와 함께 우선순위를 정한다. 가장 많이 남은 상품을 찾거나 악성재고로 단정해 분류하는 기능은 아니다.

남은 수량이 많아도 판매가 회복 중일 수 있고, 판매율이 낮아도 재고 금액이 작거나 요청 시즌과 관련이 적을 수 있다. 지표 하나로는 이런 맥락을 놓칠 수 있으므로, 서로 다른 질문에 답하는 네 지표를 조합하도록 기획했다.

## 여러 지표를 함께 사용해 한 지표의 맹점을 보완한다

재고를 분류하고 통제할 때 한 가지 기준만 보지 않고 여러 기준과 KPI를 함께 고려하는 다기준 접근은 Lolli et al. (2017)의 재고 분류 프레임워크를 근거로 했다. 이 방식을 프로젝트에 적용해 네 지표가 각각 다른 판단을 맡도록 했다.

## 네 지표와 선정 근거

| 지표 | 확인하는 질문 | 다른 지표가 보완하는 부분 |
| --- | --- | --- |
| **재고금액** | 남은 재고의 경제적 노출 규모는 어느 정도인가? | 금액만으로는 실제 소진 정도와 판매 흐름을 알기 어렵다. |
| **판매율** | 확보한 물량 중 얼마나 소진되었는가? | 소진 정도만으로는 남은 재고의 가격 규모를 알기 어렵다. |
| **상대적 판매 추세** | 판매 흐름이 최근 개선·악화되었고, 같은 상품 영역과 비교해 어떤가? | 추세만으로는 현재 재고 규모와 시즌 관련성을 알기 어렵다. |
| **시즌 판매 비중** | 요청 시즌과 연결된 후보를 먼저 볼 필요가 있는가? | 시즌 관련성만으로는 재고 위험이나 경제적 규모를 판단할 수 없다. |

### 1. 재고금액: 경제적 노출 규모

같은 수량이 남아도 가격에 따라 재고의 가치 규모는 달라진다. H&M Group의 2024년 연례·지속가능성 보고서는 재고를 원가와 순실현가능가치 중 낮은 금액으로 평가하고, 판매 가능성 저하와 진부화가 가치에 영향을 줄 수 있다고 설명한다. 그래서 수량과 가격을 함께 반영해 남은 재고의 가치가 큰 후보를 비교하는 축으로 삼았다.

### 2. 판매율: 재고 소진 정도

판매량이 같아도 처음 준비한 수량이 다르면 소진 정도가 다르다. Caro와 Gallien의 패스트패션 재고정리 가격 연구는 초기 재고, 판매 수량, 잔여 재고를 함께 고려한다. 

판매율은 확보한 물량 중 얼마나 팔렸는지로 후보를 비교한다.

### 3. 상대적 판매 추세: 시간에 따른 변화

한 시점의 판매량만으로는 상품의 상태가 나아지는지 악화되는지 알기 어렵다. 의류 공급망에서 기간별 판매 정보를 공유하고 계획을 갱신하는 연구, 그리고 패스트패션 상품의 판매 정점 시점과 과잉재고를 분석한 연구를 참고해 최근 흐름을 별도 지표로 다루도록 했다.

초기 비교 구간은 **최근 4주와 이전 4주**다. Oracle Retail의 인시즌 계획 자료는 최근 4주 판매를 이동평균·전망 및 현재 재고와 함께 살펴보는 운영 사례를 제시한다. 브라질 패션 소매 판매 예측 연구에서도 특정 컬렉션에 4주 판매 이력이 유용했다. 다만 4주가 모든 상품군에 최적인 것은 아니므로, 이는 초기 관찰 기준이며 과거 데이터로 다른 기간과 비교해 검증해야 한다.

같은 상품 영역의 흐름도 함께 고려해 시장이나 시즌 전체의 공통 변화와 특정 상품의 상대적 부진을 구분했다.

### 4. 시즌 판매 비중: 요청과의 관련성

패션 수요에는 시즌성이 있다. 수요 계절성 연구와 의류 공급망 자료를 참고해, 특정 시즌 신상품을 제안할 때 그 시즌과 연결된 재고를 먼저 검토하도록 했다. 악성재고 여부를 가리는 값과는 별개로, 현재 요청된 시즌에 맞는 후보를 먼저 살펴보기 위한 신호다.

## 초기 가중치와 검증 계획

초기에는 네 지표에 각각 **25%**를 부여한다. 최적 가중치가 입증된 것은 아니고, 특정 지표를 우대할 근거가 아직 부족해 검증을 시작하는 기준값으로 둔 것이다. 다기준 재고 분류 연구는 동일 가중치 시나리오와 대안 시나리오를 비교하며, 다른 연구는 업무 목적과 비용 함수에 따라 가중치를 학습하거나 우선순위 절차를 실제 데이터로 평가한다.

가중치는 다음과 같이 검증·조정한다.

1. **목표 정의:** 과거 시즌의 잔여재고, 할인, 소진 지연 중 무엇을 우선 포착할지 정한다.
2. **기준선 저장:** 25%씩 준 점수를 기준선으로 두고, 지표 우선순위를 바꾼 대안 시나리오를 만든다.
3. **과거 데이터 검증:** 상위 후보 포착률, 순위 안정성, 재고금액 기준 처리 효과 등 목표에 맞는 복수 지표로 비교한다.
4. **조정 및 재검토:** 검증 결과와 담당자의 판단을 반영한다. 데이터가 쌓이면 전문가 기반 AHP, 엔트로피 기반 방법, 목적함수 최적화 등을 검토한다. 시즌이나 업무 목표가 바뀌면 다시 평가한다.

따라서 **25%는 고정된 최종값이 아니라 검증을 시작하기 위한 기준값**이다.

## 서비스 흐름에 반영

1. 트렌드 요청에 맞춰 짝 카테고리를 정한다.
2. 사용자가 지정한 색을 우선하고, 정해 둔 색 조합으로 후보를 좁힌다.
3. 시즌·고객군 등 조건에 맞는 재고 후보를 조회한다.
4. 재고금액, 판매율, 상대적 판매 추세, 시즌 판매 비중을 조합해 우선순위를 정한다.
5. 필요하면 CLIP 이미지 유사도 필터로 후보를 추가 확인한다.
6. 결과에 상품별 수치와 선정 근거를 담아 선택 이유를 추적할 수 있게 한다.

후보 선정은 규칙과 SQL을 사용하며 언어 모델을 호출하지 않는다. 같은 입력과 데이터에는 같은 결과를 내도록 설계했고, CLIP 인덱스를 사용할 수 없으면 사유를 남기고 해당 필터를 건너뛴다.

## 참고 자료

1. Lolli et al. (2017), [A Multi-Criteria Framework for Inventory Classification and Control with Application to Intermittent Demand](https://pure.port.ac.uk/ws/portalfiles/portal/7623237/A_multi_criteria_framework_for_inventory_classification_and_control_with_application_to_intermittent_demand_R2.pdf).
2. H&M Group, [Annual and Sustainability Report 2024](https://hmgroup.com/wp-content/uploads/2025/03/HM-Group-Annual-and-sustainability-report-2024.pdf).
3. Caro & Gallien (2012), [Clearance Pricing Optimization for a Fast-Fashion Retailer](https://pubsonline.informs.org/doi/10.1287/opre.1120.1102), *Operations Research*, 60(6), 1404–1422.
4. Safra et al. (2021), [The Beneficial Effect of Information Sharing in Textile and Apparel Supply Chains](https://www.numdam.org/item/10.1051/ro/2021038.pdf), *RAIRO Operations Research*, 55, 1171–1195.
5. Zhang et al. (2025), [Assessing Fast Fashion Overstock Through Time-to-Peak-Sales](https://doi.org/10.1016/j.jretai.2025.05.001), *Journal of Retailing*, 101(3), 431–453.
6. Oracle Retail Insights, [Predefined Retail Insights Reports](https://docs.oracle.com/en/industries/retail/retail-insights-cloud/23.1.101.0/rinug/predefined-retail-insights-reports.htm).
7. [Forecasting Fashion Retail Sales in Brazil: A Case Study Before, During and After COVID-19](https://doi.org/10.1108/REGE-01-2025-0007), *Revista de Gestão*.
8. Ehrenthal, Honhon & Van Woensel (2014), [Demand Seasonality in Retail Inventory Management](https://doi.org/10.1016/j.ejor.2014.03.030).
9. Nenni, Giustiniano & Pirolo (2013), [Demand Forecasting in the Fashion Industry](https://journals.sagepub.com/doi/full/10.5772/56840).
10. Paredes Rodríguez et al. (2023), [Fuzzy AHP TOPSIS Methodology for Multicriteria ABC Inventory Classification](https://doi.org/10.1155/2023/7661628).
11. [Learning Criteria Weights with TOPSIS Method and Continuous VNS for Multi-Criteria Inventory Classification](https://doi.org/10.1016/j.endm.2014.11.026).
12. DeHoratius et al. (2023), [Evaluating Count Prioritization Procedures for Improving Inventory Accuracy in Retail Stores](https://doi.org/10.1287/msom.2022.1119).
13. McKinsey, [The State of Fashion 2025: Inventory Excellence](https://www.mckinsey.com/~/media/mckinsey/industries/retail/our%20insights/state%20of%20fashion/2025/the-state-of-fashion-2025-v2.pdf?shouldindex=false).