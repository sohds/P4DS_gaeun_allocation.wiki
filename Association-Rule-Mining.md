# FP-Growth Algorithm

아무래도, 카페 매출 데이터를 활용하다보니 손님이 얼마나 오는지 주문횟수에 대한 칼럼을 활용하는 방법도 좋지만,
<br>
판매 이력에서 구매 연관성을 확인해보면 아르바이트 생의 인력 배치를 효율적으로 할 수 있을 것이라는 결론 도출이 되어
<br>
FP-Growth 생성 알고리즘을 활용하여 연관성 분석을 진행했다.

### Apriori vs. FP-Growth
Association Rule Mining에서 많이 활용되는 알고리즘으로 apriori algorithm이 있다.
<br> 하지만 우리 팀의 경우, apriori가 아닌 FP-Growth를 사용하게 됐다.
apriori와 FP-Growth의 차이에 대해 표로 정리했다.

<!-- apriori vs. FP-Growth -->
기준 | Apriori 알고리즘 | FP-Growth 알고리즘
-- | -- | --
원리 | candidate itemset을 반복적으로 생성 및 검증 | Frequent Pattern Tree(FP-Tree) 구축 후 패턴 추출
메모리 사용 | 높음 (데이터베이스를 여러 번 스캔) | 낮음 (트리 구조로 데이터 압축)
성능 | 대규모 데이터셋에서 비효율적 | 대규모 데이터셋에서 효율적
속도 | 상대적으로 느림 | 빠름
데이터베이스 스캔 횟수 | 여러 번 | 한 번
확장성 | 제한적 | 높음
구현의 복잡성 | 단순 | 상대적으로 복잡

<br>

현재 가은 프로젝트는, 데이터를 사용하는 날은 200여일정도 사용하나 구매한 item의 개별 수만 보면 그 갯수가 9만건을 넘어가기 때문에, 좀 더 빠른 알고리즘을 찾고 있었다. 그 중, apriori가 candidate를 너무 많이 생성해 문제가 되는 것을 해결한 FP-Growth에 대해 팀원들과 함께 스터디를 진행하고, FP-Growth 생성 알고리즘을 통해 support 기준으로 계산하여 이후 association rule mining 메서드로 연관 규칙을 confidence, lift 값까지 구해주었다.


***


참고 (@sohds의 벨로그)
https://velog.io/@sohtks/Recommendation-System-Association-Rule-Mining-연관-규칙
<br>

https://velog.io/@sohtks/Recommendation-System-Apriori-FP-Growth-Algorithm