# Lecture 13a: OLAP and Data Mining

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

*Database Systems & its Applications — OLAP and Data Mining*

아래 `p.N`은 슬라이드 우측 하단에 인쇄된 쪽번호(= PDF 페이지 순서) 기준.
구성: **① OLTP vs OLAP → ② Data Mining·Data Warehouse 개요 → ③ Fact/Dimension Table, Star Schema → ④ OLAP 연산(Drill-down, Roll-up, Pivot, Slice-and-Dice) → ⑤ CUBE / ROLLUP → ⑥ ROLAP vs MOLAP, 구현 이슈 → ⑦ Data Mining(Association, A Priori) → ⑧ Data Warehouse 구축 이슈**

## 1. OLTP vs OLAP *(p.2~5)*

### OLTP Compared With OLAP *(p.2)*
- **On Line Transaction Processing (OLTP)**: 실제 기업을 정확히 모델링한 DB를 유지하며 **일상 업무(day-to-day operations)**를 지원
  - 짧고 단순한 트랜잭션
  - 업데이트가 비교적 자주 일어남
  - 트랜잭션이 DB의 **작은 일부분만** 접근
- **On Line Analytic Processing (OLAP)**: DB의 정보를 **전략적 의사결정**을 이끄는 데 사용
  - 복잡한 쿼리
  - 업데이트가 드묾
  - 트랜잭션이 DB의 **큰 부분**을 접근
  - 데이터가 최신(up-to-date)일 필요가 없음

### 예: The Internet Grocer *(p.3)*
- **OLTP 스타일 트랜잭션**: Schenectady, N.Y.의 John Smith가 토마토 한 상자를 샀다 → 그의 계정에 청구, Schenectady 창고에서 배송, 그 창고의 토마토 재고 감소
- **OLAP 스타일 트랜잭션**: 2000년과 2001년에 northeast의 모든 창고에서 토마토가 몇 상자 팔렸는가?

### OLAP: Traditional vs Newer Applications *(p.4~5)*
- **Traditional OLAP 쿼리**
  - 기업이 평소 활동(아마도 OLTP 시스템)에서 모은 데이터를 사용
  - 쿼리가 **ad hoc**이고, 비전문가(매니저)가 설계·수행하기도 함
- **Newer Applications** (예: 인터넷 기업)
  - 기업이 원하는 데이터를 **능동적으로 수집**(구매하기도 함)
  - 쿼리가 정교하고, 전문가가 설계하며, 더 정교한 방식으로 사용됨
- Internet Grocer 예시 *(p.5)*
  - Traditional: 2000·2001년 northeast 모든 창고의 토마토 판매 상자 수는?
  - Newer: John Smith의 2000·2001년 식료품 구매 **프로파일**을 만들어라 (마케팅을 그에게 맞춤화해서 더 많은 거래를 얻기 위해)

## 2. Data Mining · Data Warehouse 개요 *(p.6~8)*

### Data Mining *(p.6)*
- **Data Mining**: DB에서 지식을 추출하려는 **knowledge discovery** 시도
- OLAP과 비교
  - OLAP: 연봉 $50,000 이상인 사람 중 2000년에 주택담보대출(mortgage)을 연체한 비율은?
  - Data Mining: 연봉, 순자산, 기타 과거 데이터를 어떻게 이용하면 **누가 연체할지 예측**할 수 있는가?

### Data Warehouses *(p.7)*
- OLAP·data mining DB는 흔히 **data warehouse**라는 특수 서버에 저장된다
  - OLTP 시스템이 만들어내는 **방대한 데이터**를 수용 가능
  - OLAP 쿼리와 data mining을 **오프라인**으로 돌려서 OLTP 성능에 영향을 주지 않게 함

### OLAP, Data Mining, and Analysis *(p.8)*
- OLAP의 "A"는 **Analytical**
- 많은 OLAP·Data Mining 응용은 수학, 통계 분석, 인공지능 분야의 정교한 분석 기법을 사용
- 이 강의의 관심사는 분석 기법 자체가 아니라 **데이터베이스 측면**

## 3. Fact Table, Data Cube, Dimension Table, Star Schema *(p.9~12)*

### Fact Tables *(p.9)*
- 많은 OLAP 응용은 **fact table**을 기반으로 한다
- 예: 슈퍼마켓 응용
  ```
  Sales (Market_Id, Product_Id, Time_Id, Sales_Amt)
  ```
- 이 테이블은 **다차원**으로 볼 수 있다
  - `Market_Id`, `Product_Id`, `Time_Id`는 **dimension** — 각각 특정 슈퍼마켓, 상품, 시간 구간을 나타냄
  - `Sales_Amt`는 나머지 세 값의 **함수**

### A Data Cube *(p.10)*
- Fact table은 **N차원 data cube**로 볼 수 있다 (예제에선 3차원)
  - cube의 각 칸(entry)이 `Sales_Amt` 값
- 그림: 세 축이 `Market_Id`, `Product_Id`, `Time_Id`인 3차원 정육면체

### Dimension Tables *(p.11)*
- Fact table의 dimension들은 **dimension table**로 더 자세히 기술된다
- Fact table:
  ```
  Sales (Market_Id, Product_Id, Time_Id, Sales_Amt)
  ```
- Dimension tables:
  ```
  Market  (Market_Id, City, State, Region)
  Product (Product_Id, Name, Category, Price)
  Time    (Time_Id, Week, Month, Quarter)
  ```

### Star Schema *(p.12)*
- fact relation과 dimension relation을 E-R 다이어그램으로 그리면 **별 모양**이 되어 **star schema**라고 부른다
- 그림: 가운데 `Sales`(relationship, 마름모)에 `Market`, `Product`, `Time` 세 entity가 연결

## 4. Aggregation과 OLAP 연산 *(p.13~21)*

### Aggregation *(p.13)*
- 많은 OLAP 쿼리는 fact table 데이터의 **집계(aggregation)**를 포함
- 예: 각 market에서 각 product의 (시간 전체에 걸친) 총 판매량
  ```sql
  SELECT   S.Market_Id, S.Product_Id, SUM (S.Sales_Amt)
  FROM     Sales S
  GROUP BY S.Market_Id, S.Product_Id
  ```
- **time dimension 전체**에 대해 집계하므로 데이터의 **2차원 view**가 만들어진다

### Aggregation over Time *(p.14)*
- 위 쿼리의 출력 (행: Product_Id, 열: Market_Id, 값: SUM(Sales_Amt))

| | M1 | M2 | M3 | M4 |
|---|---|---|---|---|
| P1 | 3003 | 1503 | … | |
| P2 | 6003 | 2402 | … | |
| P3 | 4503 | 3 | … | |
| P4 | 7503 | 7000 | … | |
| P5 | … | … | … | |

### Drilling Down and Rolling Up *(p.15)*
- 일부 dimension table은 **aggregation hierarchy**를 형성한다
  ```
  Market_Id → City → State → Region
  ```
- **Drilling down**: hierarchy를 **아래로** 내려가는 일련의 쿼리 실행 (예: region별 집계 → state별 집계)
  - fact table이나 요청한 집계보다 **더 세밀한 정보**(예: cities)가 필요
- **Rolling up**: hierarchy를 **위로** 올라가는 일련의 쿼리 실행 (예: state → region)
  - rollup에서는 더 거친(coarser) 집계를 **이전에 구한 더 세밀한 집계 결과로 계산**할 수 있다

### Drilling Down 예시 *(p.16)*
- market에 대해 Region → State로 drill down
  ```
  Sales  (Market_Id, Product_Id, Time_Id, Sales_Amt)
  Market (Market_Id, City, State, Region)
  ```
  ```sql
  -- 1. Region 단위
  SELECT   S.Product_Id, M.Region, SUM (S.Sales_Amt)
  FROM     Sales S, Market M
  WHERE    M.Market_Id = S.Market_Id
  GROUP BY S.Product_Id, M.Region

  -- 2. State 단위
  SELECT   S.Product_Id, M.State, SUM (S.Sales_Amt)
  FROM     Sales S, Market M
  WHERE    M.Market_Id = S.Market_Id
  GROUP BY S.Product_Id, M.State
  ```

### Rolling Up 예시 *(p.17)*
- market에 대해 State → Region으로 roll up
- 이미 다음 쿼리로 `State_Sales` 테이블을 만들어 뒀다면
  ```sql
  -- 1.
  SELECT   S.Product_Id, M.State, SUM (S.Sales_Amt)
  FROM     Sales S, Market M
  WHERE    M.Market_Id = S.Market_Id
  GROUP BY S.Product_Id, M.State
  ```
- 거기서부터 roll up 가능 (fact table을 다시 안 읽음)
  ```sql
  -- 2.
  SELECT   T.Product_Id, M.Region, SUM (T.Sales_Amt)
  FROM     State_Sales T, Market M
  WHERE    M.State = T.State
  GROUP BY T.Product_Id, M.Region
  ```

### Pivoting *(p.18)*
- 데이터를 다차원 cube로 보고 축의 **부분집합으로 group** 하는 것을 그 축들에 대해 **pivot**한다고 한다
  - data cube `D1,…,Dk,Dk+1,…,Dn`에서 `D1,…,Dk`로 pivot = `GROUP BY A1,…,Ak` 하고 `Ak+1,…,An`에 대해 집계 (`Ai`는 dimension `Di`의 attribute)
  - 예: Product와 Time으로 pivot = `Product_id`와 `Quarter`로 group 하고 `Market_id`에 대해 `Sales_Amt` 집계
  ```sql
  SELECT   S.Product_Id, T.Quarter, SUM (S.Sales_Amt)
  FROM     Sales S, Time T
  WHERE    T.Time_Id = S.Time_Id
  GROUP BY S.Product_Id, T.Quarter     -- Pivot
  ```

### Time Hierarchy as a Lattice *(p.19)*
- 모든 aggregation hierarchy가 선형인 건 아니다
  - time hierarchy는 **lattice**
    - Week는 Month에 포함되지 않는다
    - Day는 Week나 Month로 roll up 가능하지만, **Week는 Quarter로만** roll up 가능
- 그림 (아래에서 위로 roll up):
  ```
        Year
          |
       Quarter
       /     \
    Week    Month
       \     /
         Day
  ```

### Slicing-and-Dicing *(p.20~21)*
- `WHERE`로 한 축(또는 여러 축)에 특정 값을 지정하는 것 = **slice**
  - Time dimension으로 slice(week 12의 판매만 선택)한 뒤 `Product_id`로 pivot(`Market_id`에 대해 집계)
  ```sql
  SELECT   S.Product_Id, SUM (Sales_Amt)
  FROM     Sales S, Time T
  WHERE    T.Time_Id = S.Time_Id AND T.Week = 'Wk-12'   -- Slice
  GROUP BY S.Product_Id                                 -- Pivot
  ```
- 보통 slicing and dicing은 **"올바른 slice"를 찾기 위해 여러 쿼리**를 거친다 *(p.21)*
  - 예: slice와 축을 바꿈 — Time과 Market dimension으로 slice한 뒤 `Product_id`와 `Week`로 pivot
  ```sql
  SELECT   S.Product_Id, T.Quarter, SUM (Sales_Amt)
  FROM     Sales S, Time T
  WHERE    T.Time_Id = S.Time_Id
           AND T.Quarter = 4
           AND S.Market_id = 12345                      -- Slice
  GROUP BY S.Product_Id, T.Week                         -- Pivot
  ```

## 5. CUBE와 ROLLUP 연산자 *(p.22~29)*

### The CUBE Operator — 동기 *(p.22)*
- 아래처럼 **합계(Total) 행/열이 붙은 표**를 만들려면 쿼리 3개가 필요하다

| | M1 | M2 | M3 | Total |
|---|---|---|---|---|
| P1 | 3003 | 1503 | … | … |
| P2 | 6003 | 2402 | … | … |
| P3 | 4503 | 3 | … | … |
| P4 | 7503 | 7000 | … | … |
| Total | … | … | … | … |

### The Three Queries *(p.23)*
```sql
-- 표 본문 (시간에 대해 집계)
SELECT   S.Market_Id, S.Product_Id, SUM (S.Sales_Amt)
FROM     Sales S
GROUP BY S.Market_Id, S.Product_Id

-- 행 합계 (시간과 슈퍼마켓에 대해 집계)
SELECT   S.Product_Id, SUM (S.Sales_Amt)
FROM     Sales S
GROUP BY S.Product_Id

-- 열 합계 (시간과 상품에 대해 집계)
SELECT   S.Market_Id, SUM (S.Sales)
FROM     Sales S
GROUP BY S.Market_Id
```

### Definition of the CUBE Operator *(p.24)*
- 세 쿼리를 따로 돌리는 건 **낭비**
  - 첫 번째 쿼리가 나머지 둘의 일을 상당 부분 해 둔다: 그 결과를 저장해 두고 `Market_Id`, `Product_Id`에 대해 집계하면 다른 쿼리들을 더 효율적으로 계산할 수 있다
- **CUBE** 절은 **SQL:1999**의 일부
  - `GROUP BY CUBE (v1, v2, …, vn)`
  - `v1, v2, …, vn`의 **2^n개 부분집합 각각**에 대한 GROUP BY를 모은 것과 동치

### Example of CUBE Operator *(p.25)*
- 앞의 products/markets 표를 만드는 데 필요한 정보를 모두 반환
  ```sql
  SELECT   S.Market_Id, S.Product_Id, SUM (S.Sales_Amt)
  FROM     Sales S
  GROUP BY CUBE (S.Market_Id, S.Product_Id)
  ```

### ROLLUP *(p.26)*
- ROLLUP은 CUBE와 비슷하지만, 인자의 모든 부분집합이 아니라 **오른쪽에서 왼쪽으로 하나씩 빼면서** 부분집합을 만든다
- `GROUP BY ROLLUP (A1, A2, …, An)` = 다음 집계들의 연속
  - `GROUP BY A1, …, An-1, An`
  - `GROUP BY A1, …, An-1`
  - ………
  - `GROUP BY A1, A2`
  - `GROUP BY A1`
  - No GROUP BY
- ROLLUP도 **SQL:1999**에 있다

### Example of ROLLUP Operator *(p.27)*
```sql
SELECT   S.Market_Id, S.Product_Id, SUM (S.Sales_Amt)
FROM     Sales S
GROUP BY ROLLUP (S.Market_Id, S.Product_Id)
```
- 가장 세밀한 단위로 먼저 집계: `GROUP BY S.Market_Id, S.Product_Id`
- 다음 단위: `GROUP BY S.Market_Id`
- 마지막으로 GROUP BY 없이 **grand total** 계산

### ROLLUP vs. CUBE *(p.28)*
- 같은 쿼리를 CUBE로 하면:
  - 가장 세밀한 단위: `GROUP BY S.Market_Id, S.Product_Id`
  - 다음 단위: `GROUP BY S.Market_Id` **그리고** `GROUP BY S.Product_Id`
  - 마지막으로 GROUP BY 없는 grand total
- 즉 ROLLUP은 `(Market, Product)`, `(Market)`, `()` 3개, CUBE는 여기에 `(Product)`까지 4개(= 2^2)

### Materialized Views *(p.29)*
- CUBE 연산자는 흔히 fact table의 **모든 dimension 조합에 대한 집계를 미리 계산**해서 **materialized view**로 저장해 두는 데 쓰인다 → 이후 쿼리 속도 향상

## 6. ROLAP vs MOLAP, 구현 이슈 *(p.30~32)*

### ROLAP and MOLAP *(p.30)*
- **Relational OLAP (ROLAP)**
  - OLAP 데이터를 앞서 설명한 대로 **관계형 DB**에 저장. data cube는 **개념적 view** — fact table을 바라보는 사고방식일 뿐
- **Multidimensional OLAP (MOLAP)**
  - 벤더가 OLAP 서버를 제공하는데, fact table을 **특수한 다차원(비관계형) 자료구조**를 이용해 data cube로 구현

### MOLAP *(p.31)*
- MOLAP DB에는 **표준 쿼리 언어가 없다**
- 많은 MOLAP 벤더(그리고 많은 ROLAP 벤더)는 일반 사용자도 pivot, drill down, roll up을 포함한 쿼리를 할 수 있게 **독자적인 visual language**를 제공

### Implementation Issues *(p.32)*
- OLAP 응용은 **매우 큰 양의, 비교적 정적인(static) 데이터**와 **드문 업데이트**가 특징
  - 그래서 다양한 집계를 **미리 계산(precompute)**해 DB에 저장해 둘 수 있다
  - **Star join, join index, bitmap index**로 효율을 높일 수 있다 (Chapter 14의 star join 계산 방법 참고)
  - 업데이트가 드물어서 업데이트에 따른 비효율이 최소화된다

## 7. Data Mining *(p.33~39)*

### Data Mining *(p.33)*
- knowledge discovery 시도
- **데이터의 바다에서 패턴과 구조를 찾는 것**
- 통계 분석, 머신러닝 등 여러 분야의 기법을 사용
  - 이 기법들 자체는 주된 관심사가 아님

### Associations *(p.34)*
- **Association**: DB 안 특정 값들 사이의 **상관관계**(같은 column이든 다른 column이든)
  - 예: 이른 저녁 편의점에서 **기저귀를 산 고객의 상당 비율이 맥주도 샀다**
- 표기:
  ```
  Purchase_diapers => Purchase_beer
  ```

### Confidence and Support *(p.35)*
- association이 존재하는지 판단하려고 시스템이 **confidence**와 **support**를 계산
- **Confidence in A => B**: A를 포함하는 트랜잭션 중 **B도 포함하는 트랜잭션의 비율**
  - Diapers => Beer: 기저귀를 산 고객 중 맥주를 산 고객의 비율
- **Support**: 전체 트랜잭션 중 **두 항목을 모두 포함하는** 트랜잭션의 비율
  - `100 * (Diapers와 Beer를 모두 산 고객) / (전체 고객)`

### Ascertain an Association *(p.36)*
- association이 존재한다고 확정하려면 **confidence와 support 둘 다 threshold 이상**이어야 한다
  - **Confidence**: 데이터상 기저귀를 산 사람이 맥주도 샀을 **확률이 높다**는 것
  - **Support**: 데이터에서 기저귀와 맥주를 **모두 산 사람의 비율이 크다**는 것 (그래서 confidence가 **우연이 아님**을 보장)

### A Priori Algorithm for Computing Associations *(p.37)*
- 관찰: **A => B의 support가 T보다 크면, A와 B 각각의 support도 T보다 커야 한다**
- 절차
  1. support > T인 **모든 단일 item**을 찾는다 — n개 item 검사
  2. support > T인 item이 m개면, 그런 item들의 **모든 쌍** 중 support > T인 것을 찾는다 — m(m-1)개 쌍 검사
  3. support > T인 쌍이 p개면, 각 쌍의 **confidence**를 계산 — p개 쌍 검사

### Other Types of Information *(p.38)*
- association rule 외에도 data mining으로 다른 정보를 찾는다
  - **Sequential Patterns**: 시간에 걸친 association — 쓰레기통을 산 고객이 나중에 그 쓰레기통용 리필(fillers)을 살 가능성이 높은가?
  - **Classification Rules**: 값의 범위에 기반한 association — 소득 범위로 개인을 그룹으로 분류해서 mortgage 연체 가능성을 예측할 수 있는가?
  - **Time Series**: 시퀀스 사이의 유사성 — 태평양 수온 변동 패턴이 미국 서해안 기후 변화 패턴과 비슷한가?

### Another Data Mining Approach *(p.39)*
- **Machine Learning**
  - mortgage 중개인이 여러 요인이 고객의 연체 여부에 영향을 줄 거라 믿지만, 그 요인들에 **가중치를 어떻게 줄지 모른다**
  - 과거 고객 데이터로 가중치 집합을 **"학습"**해서 미래 고객 판단에 사용
    - 인공지능 분야에서 연구된 **Neural networks**가 이 문제를 분석하는 모델을 제공

## 8. Data Warehouse 구축 *(p.40~44)*

### Data Warehouse *(p.40)*
- OLAP과 data mining용 데이터(흔히 OLTP에서 파생)는 보통 **data warehouse**라는 특수 DB에 저장
- data warehouse는 일반적으로 크고, **서로 다른 시점**에, **서로 다른 벤더의 DBMS**에서, **서로 다른 스키마**로 모은 데이터를 담는다
- 이런 data warehouse를 채우는(populating) 건 쉽지 않다

### Issues Involved in Populating a Data Warehouse *(p.41)*
- **Transformations**
  - **Syntactic**: 같은 데이터라도 DBMS마다 문법이 다를 수 있음
    - Attribute 이름: `SSN` vs `Ssnum`
    - Attribute 도메인: Integer vs String
  - **Semantic**: 의미가 다를 수 있음
    - 판매를 일 단위로 요약 vs 월 단위로 요약
- **Data Cleaning**
  - 데이터의 오류와 불일치를 제거

### Metadata *(p.42)*
- 다른 DB처럼 warehouse도 **metadata repository**를 포함해야 한다
  - 데이터의 물리적·논리적 구성 정보
  - 각 데이터 항목의 **출처**와, 로드·갱신된 **날짜** 정보

### Incremental Updates *(p.43)*
- data warehouse는 데이터 양이 커서 로딩·업데이트가 큰 작업
- 효율을 위해 업데이트는 보통 **incremental** — 부분마다 다른 시점에 업데이트
- incremental update 때문에 DB가 **inconsistent 상태**가 될 수 있다
  - 보통 중요하지 않음: 쿼리가 데이터의 **통계적 요약**만 다루므로 이런 불일치에 크게 영향받지 않는다

### Loading Data into A Data Warehouse *(p.44)*
- 그림: 여러 **External Data Sources** → **Extract → Transform → Clean** → **Data Warehouse** + **Metadata Repository**
