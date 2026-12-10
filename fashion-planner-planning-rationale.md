# Fashion Planner: 기존 재고를 신상품 기획의 입력으로

> **기획 의사결정 사례** · [Fashion Planner](https://github.com/kg-trend)
>
> 트렌드 기반 신상품을 제안하는 데서 멈추지 않고, 기존 재고와 함께 선택될 수 있는 상품 구성까지 설계한 기획의 배경과 근거를 정리했다.

## 한눈에 보기

- **기획 과제:** 트렌드에 맞는 신상품 기획과 기존 재고의 판매 가능성을 별개로 다루지 않는다.
- **핵심 가설:** 기존 재고와 조화를 이루는 신상품을 함께 기획하면, 신상품 자체뿐 아니라 재고 상품을 포함한 코디네이션도 제안할 수 있다.
- **설계 방향:** 재고 속성·트렌드·상품 간 보완 관계를 신상품 기획 흐름에 연결한다.
- **검증 범위:** 관련 연구와 리테일 실험은 이 기획 논리의 근거다. Fashion Planner 자체의 재고 소진율이나 매출 개선을 입증한 결과는 아니다.

## 기획의 출발점

> Fashion Planner는 "트렌드에 맞는 신상품을 제안하면서 기존 재고와 함께 입거나 구매할 수 있는 상품 구성까지 만들 수 있을까?"라는 질문에서 시작했다.

트렌드만 보고 신상품을 기획하면 기존 재고와의 연결이 빠지고, 재고를 처리 대상으로만 보면 어떤 신상품과 함께 제안할 수 있는지 놓친다. 그래서 문제를 **트렌드와 재고 속성을 바탕으로 서로 보완되는 상품 구성을 기획하는 일**로 정의했다.

아이디어를 먼저 세운 뒤 관련 자료로 가설의 타당성과 적용 범위를 검토했다.

## 기획 가설과 근거

| 기획 가설 | 참고한 근거 | 기획에 반영한 점 |
|---|---|---|
| 기존 상품의 속성과 데이터를 신상품 설계에 활용할 수 있다. | 기존 상품 속성과 거래 데이터를 제품 설계 및 상품 구성에 활용하는 데이터 기반 연구 [1] | 재고 상품의 카테고리·색상·핏·소재 등을 신상품 기획의 입력으로 삼는다. 기존 상품을 그대로 복제하는 대신 트렌드와 결합해 새로운 속성 조합을 만든다. |
| 재고 상품과 신상품을 대체재가 아닌 보완 상품으로 연결할 수 있다. | 서로 다른 카테고리의 보완 상품을 함께 구성하는 방식과 소비자의 상품 구성 인식·선택을 다룬 연구 [2] | 선정한 재고와 함께 착용하거나 구매할 수 있는 신상품을 기획하고, 두 상품을 하나의 코디네이션으로 제안한다. |
| 신상품과 기존 상품의 관계는 상품 구성·재고·가격 판단과 함께 고려할 수 있다. | 유행 상품과 기본 상품 사이의 교차판매 효과를 상품 구성·재고·가격 의사결정과 함께 다룬 연구 [3] | 트렌드 상품을 독립된 아이디어로만 보지 않고, 기존 재고와 함께 제안될 때의 역할도 고려한다. |
| 관련 상품을 함께 보여주거나 신상품을 통해 기존 상품을 추천하면 수요 파급이 생길 가능성이 있다. | 패션 리테일러의 공동 노출 실험과 온라인 추천 분석 [4][5] | 신상품의 관심이 기존 재고 탐색으로 이어질 수 있다는 설계 가설을 세운다. 다만 이 효과를 Fashion Planner의 실증 결과로 표현하지 않는다. |
| 판매 시기를 놓친 상품은 우선 관리가 필요할 수 있다. | 패션의 짧은 트렌드 주기·다양한 SKU가 미판매 재고와 조기 식별 문제로 이어질 수 있다는 분석 [6][7] | 재고 후보 중 해결 필요성이 높은 상품을 먼저 살펴보는 기준을 둔다. |

## 근거를 제품 결정으로 바꾸기

자료 검토에서 멈추지 않고, 다음과 같은 설계 결정으로 연결했다.

1. **재고를 신상품 기획의 입력으로 사용**  
   재고 후보의 카테고리·색상·핏·소재 등 속성을 확인하고, 트렌드와 결합할 수 있는 후보를 찾는다.

2. **후보 중 우선 검토할 재고를 좁힘**  
   판매 흐름과 재고 지표 등을 고려해 우선순위가 높은 후보를 먼저 검토한다. 이는 연구에서 제시한 재고 관리 필요성을 시스템의 후보 선택 단계에 반영한 것이다.

3. **재고를 복제하지 않고 보완 상품을 설계**  
   기존 재고가 하의라면 함께 입을 수 있는 상의를 제안하는 식으로, 상품 간 역할과 조화를 고려한다. 구체적인 상품 조합은 트렌드와 선택된 재고 속성에 따라 달라진다.

4. **신상품과 재고를 하나의 제안으로 묶음**  
   결과를 개별 SKU 목록으로 끝내지 않고, 함께 착용하거나 구매할 수 있는 코디네이션과 근거가 포함된 기획안으로 전달한다.

## 시스템 흐름

기획 논리는 멀티 에이전트 워크플로로 구체화했다.

1. 사용자의 상품 기획 요청을 구조화한다.
2. 트렌드와 이를 뒷받침하는 자료를 탐색한다.
3. 트렌드와 연결할 수 있는 기존 재고 후보를 찾고 우선순위를 검토한다.
4. 재고 속성과 트렌드를 반영해 신상품 콘셉트와 이미지를 기획한다.
5. 가격·원단 원가·고객 연령·타깃 등 판매·시장 정보를 검토한다.
6. 단계별 결과를 통합해 근거가 연결된 기획서로 제시한다.

따라서 이 시스템에서 신상품은 독립된 아이디어가 아니다. **트렌드 근거, 재고 속성, 상품 간 보완 관계, 판매·시장 검토가 연결된 상품 구성의 일부**다.

## 근거의 한계와 검증 범위

참고 자료는 기획 방향의 근거일 뿐, Fashion Planner가 매출을 높였다는 증거는 아니다.

- 공동 상품 노출로 의류 판매 14.5%, 액세서리 판매 28.3%가 늘어난 사례 [4]와 신상품 추천으로 기존 상품 판매가 평균 6% 늘어난 분석 [5]은 각각 외부 리테일 환경의 결과다.
- 재고 소진율·전환율·매출·마크다운 감소를 주장하려면 별도의 사용자 실험이나 판매 데이터 분석이 필요하다.
- 여기서 보여주는 것은 연구가 뒷받침하는 설계 논리와 이를 제품 흐름에 반영한 방식이다.

## 참고 자료

1. Yu, Y., Wang, B. & Zheng, S. (2024). [Data-driven product design and assortment optimization](https://www.sciencedirect.com/science/article/pii/S1366554524000036). *Transportation Research Part E*.
2. Diehl, K., van Herpen, E. & Poynor Lamberton, C. (2015). [Organizing Products with Complements versus Substitutes](https://www.sciencedirect.com/science/article/pii/S0022435914000694). *Journal of Retailing*.
3. Katsifou, A., Seifert, R. W. & Tancrez, J.-S. (2014). [Joint product assortment, inventory and price optimization to attract loyal and non-loyal customers](https://www.sciencedirect.com/science/article/pii/S0305048314000164). *Omega*.
4. Kumar, A. & Tan, Y. (2015). [The Demand Effects of Joint Product Advertising in Online Videos](https://pubsonline.informs.org/doi/10.1287/mnsc.2014.2086). *Management Science*.
5. Helmers, C., Krishnan, P. & Patnam, M. (2019). [Attention and saliency on the internet](https://www.sciencedirect.com/science/article/pii/S0167268119301131). *Journal of Economic Behavior & Organization*.
6. European Environment Agency (2024). [The destruction of returned and unsold textiles in Europe’s circular economy](https://www.eea.europa.eu/en/analysis/publications/the-destruction-of-returned-and-unsold-textiles-in-europes-circular-economy).
7. Zhang, Y., Wang, J., Lin, C. & Hult, G. T. M. (2025). [Assessing fast fashion overstock through time-to-peak-sales](https://www.sciencedirect.com/science/article/pii/S0022435925000351). *Journal of Retailing*.
