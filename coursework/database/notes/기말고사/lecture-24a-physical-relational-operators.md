# Lecture 24a: Physical Relational Operators

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

*Database Systems & its Applications — Implementation of Relational Operators (Physical Algorithms; Pipelining)*

아래 `p.N`은 PDF 페이지 순서 기준(슬라이드 하단 쪽번호가 원본 덱 번호라 PDF 순서와 맞지 않음).
lec24(Implementation of Relational Operators Part A)와 겹치는 슬라이드(Selection·Projection·Sort-Merge·Hashing 일부)가 이 PDF에도 그대로 들어 있어서 여기서도 다 정리함.
구성: **① 물리 연산자·물리 플랜 → ② 메인 메모리 조인(Nested, Hash, Merge) → ③ 외부 메모리 알고리즘: 비용 모델과 Selection/Projection → ④ 외부 메모리 조인: Naïve NLJ → Block-at-a-time NLJ → Block NLJ → Index-based → Sort-Merge → External Memory Hash → GRACE / Hybrid → ⑤ Pipelined Execution → ⑥ Closing Thoughts(전체 플랜 비용 추정)**

## 0. Outline *(p.2)*
- Physical Operators, Physical Plans
- Main Memory Join Algorithms: Nested, Hash, Merge
- External Memory Algorithms
  - Introduction and Costing
  - Physical Selection Operators
- External Memory Join Algorithms
  - Naïve Nested Loop Join
  - Block-at-a-Time Nested Loop Join
  - Block Nested Loop Join
  - Index-based Joins
  - Sort-Merge Join
  - External Memory Hash Join
  - GRACE Join (Partitioned Hash Join)
- Pipelined Execution
- Closing Thoughts
- (p.13, 32, 38, 55, 70, 83, 101, 109, 122, 129, 169, 178은 같은 Outline 반복. p.70에선 "Block-at-a-Time**(Page)** Nested Loop Join"으로 표기)

## 1. Physical Operators, Physical Plans *(p.3~12)*

### Where We Are *(p.3)*
- 지금까지
  - SQL에서는 **무엇(what)**을 원하는지 말함
  - RA에서는 **어떻게(how)** 얻을지 표현하기 시작
    - RA 식 = **Query Plan**
  - 그리고 물리적 현실: 디스크, 파일, 접근 최적화를 위한 메모리 내 구조
- 마지막으로
  - 이런 물리적 요소 위에서 **query plan을 어떻게 실행하나**

### Where We're Headed *(p.4~5)*
- *(p.4)* 그림: SQL(`SELECT * FROM T, R, S WHERE …`) → RDBMS 안에서 **Logical Plan** → **동치인 Logical Plan들**(조인 순서를 바꾼 트리들) → 각 조인에 알고리즘(⋈hj, ⋈nlj, ⋈smj)을 붙인 **Physical Plan들** → **Least Cost Plan** 선택 → **Execution**
- *(p.5)*
  - SQL은 **RA로 번역**됨
  - RA(logical plan)만으로는 **실행을 완전히 기술하지 못함**
  - **알고리즘이 붙은 RA = physical plan**이 필요

### Logical vs Physical Operators *(p.6)*
- 지금까지 배운 RA 연산자 = **logical operator**
- 각 logical operator는 **여러 알고리즘**으로 구현 가능
  - 후보 알고리즘 각각 = **physical operator**

### Logical Plan vs Physical Plan *(p.7~8)*
- *(p.7)* Logical plan:
  - `δ_P.UserID( π_P.UserID,P.Name( (Payroll P ⋈_P.UserID=R1.UserID σ_R1.Year<2010(Registry R1)) ⋈_P.UserID=R2.UserID σ_R2.Year>2010(Registry R2) ) )`
- *(p.8)* 같은 트리에 물리 연산자를 붙인 Physical plan:
  - δ → **hash-based dedup**
  - π → **on-the-fly projection**
  - 두 ⋈ → **main-memory hash-join**
  - σ_R1.Year<2010 → **index-based selection**
  - σ_R2.Year>2010 → **on-the-fly selection**
  - Payroll P, Registry R2 → **sequential scan**

### Cost-based Query Sub-System *(p.9)*
- Queries → **Query Parser** → **Query Optimizer**(Plan Generator ↔ Plan Cost Estimator ↔ Catalog Manager[Schema, Statistics]) → **Query Plan Evaluator**

### The Query Optimization Game *(p.10)*
- 목표: **"좋은" 플랜 선택**
  - 좋다 = 비용 모델 하에서 **기대 비용이 낮음**
  - 자유도: **access methods**, **physical operators**, **operator 순서**
- 로드맵: 먼저 **개별 연산자 구현**, 다음 **여러 연산자 최적화**

### Relational Operations *(p.11)*
- Selection(σ): 행 부분집합 선택 / Projection(π): 필요 없는 열 제거 / Join(⋈): 두 relation 결합 / Set-difference(−): reln 1에만 있는 튜플 / Union(∪): reln 1과 reln 2의 튜플
- Q: Intersection은?

### Physical Operator Classification *(p.12)*
- 물리 연산자는 두 종류
  - **Main memory operators**
    - 데이터가 **메인 메모리에 들어간다고 가정**
    - **성능상 최고**
      - 처리할 수 있는 데이터 양에 제한이 있을 수 있음
  - **External memory algorithms**
    - 데이터가 **디스크에 있다고 가정**
    - **느리지만 데이터 크기 제한이 없음**
- 논의는 전부 **조인의 물리 연산자**로 한정 — 보통 쿼리에서 **가장 비싼 부분**이기 때문

## 2. Main Memory Join Algorithms *(p.14~31)*

### Joins *(p.14)*
- logical operation: **Payroll ⋈_UserID=UserID Registry**
- 일단 **테이블 전체가 메모리에 들어간다고 가정**
- 물리 구현 후보 3가지: **Nested loops**, **Hash**, **Merge**

| Payroll.UserID | Name | Job | Salary |
|---|---|---|---|
| 123 | Leslie | TA | 50k |
| 345 | Frances | TA | 60k |
| 567 | Magda | Prof | 120k |
| 789 | Quinn | Prof | 100k |

| Registry.UserID | Car | Year |
|---|---|---|
| 123 | Charger | 2009 |
| 567 | Civic | 2016 |
| 567 | Ferrari | 2000 |

### Nested Loop Join *(p.15~16)*

```
for x in Payroll:
  for y in Registry:
    if x.UserID = y.UserID:
      output(x, y)
```

- *(p.16)* |Payroll| = m, |Registry| = n이면 **Runtime은 O(mn)**

### Hash Join *(p.17~21)*

```
ht = new HashTable()
for x in Payroll:
  ht.insert(x.UserID, x)        # Build Phase
for y in Registry:
  z = ht.find(y.UserID)         # Probe Phase
  output(z, y)
```

- *(p.18)* 해시 테이블은 **부모 테이블의 조인 키**로 만듦 (이 예에선 조인 키가 마침 PK)
- *(p.20)* |Payroll| = m, |Registry| = n이면
  - **기대 runtime O(m + n)**
  - **최악 runtime O(mn)**
    - 더 정확히는 **Θ(m + mn)**
- *(p.21)* runtime은 **적어도 한 테이블이 메모리에 들어가는지**에도 달려 있음

### Optimizing the Hash Join? *(p.22~26)*
- **조인 순서를 바꿔보자!**

```
ht = new HashTable()
for x in Registry:
  ht.insert(x.UserID, x)
for y in Payroll:
  for z in ht.find(y.UserID)
    output(z, y)
```

- 해시 테이블을 **자식 테이블의 조인 키**로 만듦 (build 단계에서 조인 키가 더 이상 PK가 아님 → **중복 키가 삽입될 수 있음**)
- UserID는 자식 테이블에서 PK가 아님 — 한 사용자가 **차를 여러 대** 가질 수 있음 → find가 여러 개를 돌려주므로 `for z in ht.find(...)`
- *(p.24)* Poll: 조인 순서를 바꾸면 기대/최악 runtime은? (|Payroll| = m, |Registry| = n)
- *(p.25)* 답
  - **기대 runtime은 같음: O(m + n)**
  - 왜 순서를 바꾸나?
    - **|Registry| << |Payroll|이면 최악 runtime이 더 좋음**
    - **Θ(n + mn)**은 n << m이므로 **O(m)**으로 단순화
- *(p.26)* "In-memory hash join"에는 **여러 변형**이 있음! DBMS는 어떻게 고르나?

### Merge Join *(p.27~29)*

```
sort(Payroll);
sort(Registry);
x = Payroll.first();
y = Registry.first();
while y != NULL:
  case:
    x.UserID < y.UserID : x = x.next()
    x.UserID = y.UserID : output(x, y); y = y.next();
    x.UserID > y.UserID : y = y.next();
```

- *(p.27)* x는 Payroll 첫 행(123), y는 Registry 첫 행(123)에서 시작
- *(p.29)* |Payroll| = m, |Registry| = n이면 **Runtime은 O(n log n + m log m)** (정렬 호출이 하한)

### Discussion *(p.30~31)*
- 조인 알고리즘 세 종류, **모두 메인 메모리에서 실행 가능**
  - 세 알고리즘(과 변형) 중 어떻게 고를지는 일단 보류
- *(p.31)* 하지만 RDBMS는 **많은 쿼리 사이에서 메모리를 공유**해야 함
  - 쿼리 하나에 쓸 수 있는 메모리는 서버 전체보다 훨씬 작을 수 있음
  - 테이블이 **메모리에 안 들어갈 수 있음**
- RDBMS는 **external memory algorithm**도 필요
  - **임시 결과를 디스크에 저장**
  - 잠재적으로 훨씬 느림

## 3. External Memory Algorithms *(p.33~54)*

### Recap: Representing a Relation *(p.33)*
- relation 전체를 **파일 하나**에 저장
  - 예: `FLIGHT(fid, date, carrier, origin, dest, price)` → flight1, flight2, flight3, …, flight37, …
  - 레코드 예: `3224 | 2010/01/03 | DL | SEA | NYC | $1544` (fid, date, airline, origin, dest, price)

### Recap: Storing Relations in Files *(p.34~35)*
- 기계식 디스크
  - **엄청나게 느림**
  - **순차 스캔이 랜덤 접근보다 빠름**
- 디스크의 데이터는 **블록 단위**로 조직
  - 1 block = 보통 **512B ~ 4KiB**
  - Read/Write는 항상 **블록 전체** 단위
- **파일 = 블록들의 모음**
- **relation = 파일**
  - 각 블록에 레코드 여러 개
- *(p.35)* File: block1 … block_i … / Block: … flight_j … / Record: `3224 | 2010/01/03 | DL | SEA | NYC | $1544`

### Costing an Algorithm *(p.36)*
- **메인 메모리 알고리즘**
  - 비용: **CPU 명령어 수**
  - 점근 비용: 입력 크기 n의 함수
  - (Big-O 분석은 모든 기본 연산의 비용이 "대략" 같다고 가정)
- **외부 메모리 알고리즘**
  - **디스크 I/O가 지배적** → **읽고/쓰는 블록 수**로 측정
    - 보통 데이터 크기의 (작은) 배수
  - 메인 메모리 비용도 있지만 **무시**

### Metrics *(p.37)*
- RDBMS는 테이블 통계를 유지
  - **B(R)** = relation R의 블록 수
  - **T(R)** = relation R의 튜플 수
  - **V(R, attr)** = R에서 attr의 **서로 다른 값의 수**
- 보통 **B(R) ≤ T(R)** — 왜? (블록 하나에 튜플이 여러 개 들어가므로)
  - 예: T(R) = 10⁹, B(R) = 10⁷

### Selection On-the-Fly *(p.39)*
- **σ Name='Amal' (R)**
- **Physical Plan 1: Sequential scan**
  - R 전체 테이블 스캔
  - **Cost = B(R)**
  - **항상 동작!** 좀 느림…

### Index-Based Selection *(p.40~41)*
- *(p.40)* **Physical Plan 2: 인덱스 사용**
  - 인덱스로 Name='Amal'인 튜플만 메모리에 로드
  - 인덱스가 테이블의 **여러 매칭 튜플**을 낼 수 있음
    - 균일 분포 가정 시 **T(R)/V(R, Name)** 튜플 매칭
  - **Unclustered index 비용: T(R)/V(R, Name)**
  - **Clustered index 비용: B(R)/V(R, Name)**
  - 왜 다를까? (unclustered는 매칭 튜플마다 다른 블록일 수 있고, clustered는 매칭 튜플이 연속 블록에 모여 있음)
- *(p.41)* **σ Name='Amal' ∧ City='Seattle' ∧ Job='TA' (R)**
  - Plan 1: sequential scan
  - Plan 2: Name='Amal' 인덱스 lookup
  - Plan 3: City='Seattle' 인덱스 lookup
  - Plan 4: Job='TA' 인덱스 lookup
  - **옵티마이저에겐 어려운 선택!**

### B-Trees Reminder *(p.42)*
- 알고 있어야 하는 것
  - B+ tree는 **n-ary 탐색 트리**
  - n 값은? **디스크 파라미터**에 따라 설정
  - **인덱스된 속성은 모두 탐색 트리 안에** 있음 (따라서 메모리에!)
  - 나머지 속성은 모두 디스크에

### Schema for Examples *(p.43)*

```
Sailors  (sid: integer, sname: string, rating: integer, age: real)
Reserves (sid: integer, bid: integer, day: dates, rname: string)
```

- **Sailors**: 튜플 50바이트, 페이지당 80튜플, 500페이지 → **[S]=500, pS=80**
- **Reserves**: 튜플 40바이트, 페이지당 100튜플, 1000페이지 → **[R]=1000, pR=100**

### Simple Selections *(p.44)*

```sql
SELECT *
  FROM Reserves R
 WHERE R.rname < 'C%'
```

- **σ R.attr op value (R)**
- 최선의 방법은 **사용 가능한 인덱스**와 **예상 결과 크기**에 달림
- 결과 크기 ≈ **(size of R) × selectivity** (selectivity는 통계로 추정)

### Our options *(p.45~46)*
- *(p.45)* 적절한 인덱스 없음 → **전체 스캔, cost = [R]** (Reserves: 1000 I/O)
- *(p.46)* 선택 속성에 인덱스 있음
  1. 인덱스로 조건 만족 **data entry** 찾기
  2. 대응 **data record** 가져오기
  - 총비용 = 1단계 + 2단계
  - Reserves, selectivity 10% (100 페이지, 10000 튜플)
    - **Clustered**: 100 I/O 조금 넘음
    - **Unclustered**: 최대 **10000 I/O**! … 단 …
  - 그림: CLUSTERED(data entry와 data record 순서 일치) vs UNCLUSTERED(data entry가 data record를 흩어져서 가리킴)

### Refinement for unclustered indexes *(p.47)*
1. 조건 만족 data entry 찾기
2. 가져올 record의 **rid 정렬**
3. **rid 순서대로** fetch
- 각 data page를 **딱 한 번만** 봄 (그런 페이지 수는 clustering일 때보다 많을 가능성 높음)

### General Selection Conditions *(p.48)*
- `(day<8/9/94 AND rname='Paul') OR bid=5 OR sid=3`
- **CNF**로 변환: `(day<8/9/94 OR bid=5 OR sid=3) AND (rname='Paul' OR bid=5 OR sid=3)`
- **OR 없는 경우**만 다룸
- 용어: **B-tree 인덱스는 search key의 prefix 속성만 포함하는 term과 match**
  - `<a, b, c>` 인덱스는 `a=5 AND b=3`과 match, `b=3`과는 안 됨

### 2 Approaches to General Selections *(p.49~51)*
- *(p.49)* **Approach I**
  1. **가장 싼 access path** 찾기
  2. 그걸로 튜플 가져오기
  3. 인덱스와 match 안 되는 나머지 term 적용
  - **Cheapest access path**: 페이지 I/O가 가장 적을 것으로 추정되는 인덱스 또는 파일 스캔
- *(p.50)* 예: `day < 8/9/94 AND bid=5 AND sid=3`
  - day에 B+tree → bid=5, sid=3은 나중에 검사
  - `<bid, sid>`에 hash 인덱스 → day<8/9/94는 나중에 검사
  - `<rname, day>` B+tree는? / `<day, rname>` B+tree는? / `<day, rname>` Hash 인덱스는?
- *(p.51)* **Approach II: matching index 2개 이상 사용**
  1. 각 인덱스에서 **rid 집합** 얻기
  2. rid 집합 **교집합**
  3. 교집합 rid로 레코드 가져오기
  4. 나머지 term 적용
  - 예: day 인덱스와 sid 인덱스가 있을 때
    - day<8/9/94 만족 rid, sid=3 만족 rid를 얻고
    - 교집합 → 레코드 가져오기 → bid=5 검사

### Projection *(p.52~54)*
- *(p.52)* `SELECT DISTINCT R.sid, R.bid FROM Reserves R`
  - 핵심은 **중복 제거** → **정렬 사용!**
    1. R 스캔, 필요한 속성만 추출
    2. 결과 정렬
    3. 인접 중복 제거
  - 비용: R&G 방식은 **매 단계 임시 테이블에 씀**
    - 크기 비율 0.25 → 250 페이지, 버퍼 20페이지면 2 pass 정렬
    - **1000 + 250 + 2 × 2 × 250 + 250 = 2500 I/O**
- *(p.53)* **Projection -- improved**: 임시 파일 없이 on the fly
  - 정렬 **Pass 0에서 불필요한 필드 제거**
  - **Pass 1+에서 중복 제거**
  - 1000 읽기 → 250 쓰기(40 페이지 run) = **7 run** → run 읽고 merge(버퍼 20, merge pass 1번)
  - **총비용 = 1000 + 250 + 250 = 1500**
- *(p.54)* **Other Projection Tricks**
  - 인덱스 search key가 원하는 속성을 **모두 포함** → **index-only scan** (data entry에 projection 적용, 훨씬 작음)
  - B+Tree search key **prefix**가 원하는 속성을 모두 포함 → **in-order index-only scan** (인접 튜플을 on the fly로 비교, **정렬 불필요**)

## 4. External Memory Join Algorithms *(p.56~168)*

### 4-1. Naïve Nested Loop Join *(p.56~69)*

```
foreach tuple tR in R:
  foreach tuple tS in S:
    if canJoin(tR, tS):
      output(tR, tS)
```

- *(p.56)* R ⋈ S: **메모리 내 nested loop join 그대로**, I/O 비용을 위한 수정 없음
- *(p.57~66)* 예제 (블록 크기 2 튜플, x는 조인 속성 값)
  - 디스크: **R = [1 7][3 5]**, **S = [3 8][1]**
  - 1번째 outer iteration(tR=1): R 블록 [1 7] 로드 → S 블록 [3 8], [1 -]을 차례로 로드 → (1,1) 출력
  - 2번째 outer iteration(tR=7): S 블록 [3 8], [1 -]을 **다시** 로드
  - 3번째 outer iteration(tR=3): R 블록 [3 5] 로드 → S를 다시 전부 로드 → (3,3) 출력
  - 4번째 outer iteration(tR=5): S를 또 다시 전부 로드
  - 메모리 내 조인 비용은 0으로 침
  - → **튜플마다 S 전체를 디스크에서 다시 읽음**
- *(p.67)* Naïve/Simple Nested Loops Join

```
foreach record r in R do
    foreach record s in S do
        if θ(ri, sj) then add <ri, sj> to result buffer
```

  - (간단히 하려고 조인 알고리즘의 iterator 구현은 생략)
  - [R]=1000, pR=100, |R| = 100,000 / [S]=500, pS=80, |S| = 40,000
  - **Cost: [R] + |R|[S] = 50,001,000**
- *(p.68)* **조인 순서 바꾸기** (S가 outer)
  - **Cost: [S] + |S|[R] = 50,000,500** vs. 50,001,000
- *(p.69)* Poll
  - outer loop는 몇 번 도나? **T(R)**
  - outer loop 본문 1회에 디스크 블록 몇 개 로드? **B(S)**
  - 이 외부 메모리 알고리즘의 총비용은? **B(R) + T(R)·B(S)**

### 4-2. Block-at-a-time (Page) Nested Loop Join *(p.71~82)*

```
foreach block bR in R:          # R 블록 하나 읽기
  foreach block bS in S:        # S 블록 하나 읽기
    foreach tuple tR in bR:
      foreach tuple tS in bS:
        if canJoin(tR, tS):
          output(tR, tS)
```

- *(p.71~72)* naïve nested loop join의 **"블록 인식(block aware)"** 버전
- *(p.73~79)* 예제 (블록 크기 2 튜플, **메모리 예산 2 블록**)
  - R = [1 7][3 5], S = [3 8][1]
  - 1번째 outer iteration: R 블록 [1 7] 로드 → S [3 8], [1 -] 로드 → (1,1) 출력
  - 2번째 outer iteration: R 블록 [3 5] 로드 → S [3 8] 로드 → (3,3) 출력 → S [1 -] 로드
  - → **R 블록마다 S 전체를 한 번** 읽음
- *(p.80)* Poll: 두 nested-loop join 비교
  - 블록 비인식(왼쪽) 알고리즘은 S 전체를 몇 번 메모리에 로드? **T(R)**
  - 블록 인식(오른쪽) 알고리즘은? **B(R)**
- *(p.81)* Analysis (메모리 내 조인 비용은 무시)
  - R 읽는 비용: **B(R)**
  - outer loop 반복 수: **B(R)**
  - 반복당 S 읽는 비용: **B(S)**
  - **Total: B(R) + B(R)·B(S)**
- *(p.82)*

```
for each rpage in R:
    for each spage in S:
        for each rtuple in rpage:
            for each stuple in spage:
                if join_condition(rtuple, stuple):
                    add <rtuple, stuple> to result buffer
```

  - **Cost = [R] + ([R] × [S]) = 501,000**
  - 더 작은 relation(S)이 outer면 **500 × 1000 + 500**
  - 나이브한 튜플 단위 방식보다 **훨씬 나음!**

### 4-3. Block Nested Loop Join *(p.84~100)*

```
foreach group of N blocks nbR in R:
  foreach block bS in S:
    foreach tuple tR in nbR:
      foreach tuple tS in bS:
        if canJoin(tR, tS):
          output(tR, tS)
```

- *(p.84)* Block-at-a-time NLJ는 블록을 "알았지만" **메모리를 효율적으로 쓰지 못함**
  - **N+1 블록을 메모리에 담을 수 있으면 그렇게 하자!**
- *(p.85)* 비교: Block-nested-loop은 R을 **N 블록 묶음**으로, Block-at-a-time nested-loop은 **블록 1개씩**
- *(p.86)* N+1+1 블록(출력 버퍼 포함)
  - 더 나은 방법: 내부를 **in-memory hash join**으로 (여기선 이 최적화 무시)
- *(p.87)* Count With Me! — 다음 예제에서 디스크 접근이 몇 번인지 세어보기 (R 접근인지 S 접근인지 같이 기록)
- *(p.88~94)* 예제 (블록 크기 2 튜플, **N=2 블록**, 메모리 예산 **N+1+1 = 2+1+1 블록**)
  - R = [1 7][3 5][2], S = [3 3][1]
  - 1번째 outer iteration: R 블록 2개 [1 7][3 5]를 함께 로드 → S [3 3] 로드 → (3,3)(3,3) 출력 → S [1 -] 로드 → (1,1) 출력
  - 2번째 outer iteration: R의 남은 블록 [2 -] 로드 → S [3 3], [1 -]을 다시 로드
- *(p.95)* S 전체를 몇 번 읽나? (N=2, 메모리 예산 N+1 = 2+1) → R 블록 3개를 2개씩 묶으니 **⌈3/2⌉ = 2번**
- *(p.96)* Analysis (N = 예산 블록 수)
  - R 읽는 비용: **B(R)**
  - outer loop 반복 수: **⌈B(R)/N⌉**
  - 반복당 S 읽는 비용: **B(S)**
  - **Total: B(R) + ⌈B(R)/N⌉·B(S)**
  - **N보다 훨씬 큰 relation을 포함해 어떤 크기에도 잘 동작!**
  - **최고의 nested-loop join!**
- *(p.97)* "Chunk" 버전

```
for each r, chunk of B-2 pages of R:
    for each s, page of S:
        for all matching tuples in s page and rchunk:
            add <rtuple, stuple> to result buffer
```

  - **Cost = [R] + ⌈[R]/(B-2)⌉ × [S] = 1000 + ⌈1000/(B-2)⌉ × 500**
  - **B=102면 6,000** (Page NL보다 **약 100배** 나음!)
- *(p.98)* Block Nested Loops Join 그림
  - Page-oriented NL은 **여분 버퍼를 못 씀**
  - outer R 튜플 블록(**B-2 페이지**) + S 입력 버퍼 1 + 출력 버퍼 1
  - **Cost: outer 스캔 + (#outer blocks × inner 스캔)**, **#outer blocks = ⌈outer 페이지 수 / blocksize⌉**
- *(p.99)* 예: **B = 100+2**
  - Join cost = [outer] + (#outer blocks × [inner]), #outer blocks = [outer]/100
  - **R outer**: R 스캔 1000 I/O(블록 10개), R 블록마다 S 스캔 10 × 500 → **1000 + 10 × 500**
  - **S outer**: S 스캔 500 I/O(블록 5개), S 블록마다 R 스캔 5 × 1000 → **500 + 5 × 1000**
- *(p.100)* Discussion: outer에 큰 relation? 작은 relation?
  - **outer는 더 작은 relation**이어야 함
    - B(R) = c·N (c는 작은 수, 예: c = 3)이라 하면
    - 총비용 = **B(R) + c·B(S)**

### 4-4. Index-based Join *(p.102~108)*
- *(p.102)* **R ⋈_R.A=S.B S**, **S.B에 인덱스**가 있다고 가정
  - R의 각 레코드 x마다
    - 인덱스 S.B로 x를 찾음
    - 포인터를 따라 S.B=x인 레코드를 전부 읽음
  - **개념적으로 hash join과 비슷!**
  - 값이 x인 튜플은 **T(S)/V(S, B)**개
    - … 그리고 T(R)개 레코드를 돎
    - 비교 횟수 = **T(R) × T(S)/V(S, B)**
    - 그런데 **디스크 접근은 몇 번?**
- *(p.103)* Index Nested Loops Join

```
foreach tuple r in R do
    foreach tuple s in S where ri == sj do
        add <ri, sj> to result buffer
```

  - 그림: R의 ri로 **S의 인덱스에 lookup(ri)** → data entry → S data record
- *(p.104)* **Cost = [R] + ([R] × pR) × (매칭 S 튜플 찾는 비용)**
  - 인덱스가 **Alt. 1**: 루트 → 리프 트리 탐색 비용
  - **Alt. 2 / 3**
    1. RID lookup 비용: B+Tree는 보통 **2~4 I/O**
    2. RID로 레코드 가져오는 비용: clustering에 따라
       - **Clustered**: 매칭 S 튜플 **페이지당 1 I/O**
       - **Unclustered**: 매칭 S **튜플당 최대 1 I/O**
- *(p.105)*
  - **Unclustered Cost(R,S) = [R] + |R| × (Search + # matching tuples)**
  - **Clustered Cost(R,S) = [R] + |R| × (Search + # of matching pages)**
  - 여기서 sid는 Sailors의 **PK** → R의 각 튜플마다 매칭 sailor가 **정확히 1개**
  - Unclustered B+-Tree 높이 2 (루트→리프 3 I/O): **1000 + 100,000 × (3 + 1) = 401,000**
  - Clustered B+-tree 높이 2 (루트→리프 3 I/O): **1000 + 100,000 × (3 + 1) = 401,000** (매칭이 1개뿐이라 둘이 같음)
- *(p.106)*
  - S.B 인덱스가 **unclustered**면 비교마다 S의 새 블록을 로드해야 할 수 있음
    - **Cost = B(R) + T(R) × (search + T(S)/V(S, B))**
  - S.B 인덱스가 **clustered**면 S 블록 하나에 매칭 튜플이 여러 개
    - **Cost = B(R) + T(R) × (search + B(S)/V(S, B))**
  - S.B 인덱스 전체가 **메모리에 있으면 search = 0**
- *(p.107)* Quick Check: S에 **Alternative 2 B+ Tree, 높이 4, 메모리에 없음**. Join(R,S)의 I/O 비용은?
  - (a) [R] + ([R] × pR) × (4 + 1)
  - (b) [R] + ([S] × pR) × (4 + 1)
  - (c) (pR × [R]) × [S] + [R]
  - (d) Not enough information to answer
  - [R]=1,000, pR=100, |R| = 100,000 / [S]=500, pS=80, |S| = 40,000
  - (슬라이드에 정답 표시 없음)
- *(p.108)* **범용 조인은 아니지만 "helper"로 유용**
  - 예: R이 앞선 selection의 결과일 때

### 4-5. Sort-Merge Join *(p.110~121)*
- *(p.110)*
  - **equality predicate 필요**: Equi-Join & Natural Join
  - 두 단계
    - **R과 S의 튜플을 조인 키로 정렬**
      - 같은 키를 가진 튜플이 모두 연속
      - 입력이 이미 정렬돼 있을 수도 — 왜? (클러스터드 인덱스, 앞 연산자의 정렬 출력 등)
    - **Join Pass**: 정렬된 파티션들을 **merge-scan**하며 매칭 튜플 출력
- *(p.111)* 1. R을 조인 속성으로 정렬 2. S를 조인 속성으로 정렬 3. 정렬된 R과 S를 **나란히 스캔**하며 매치 찾기

```sql
SELECT *
  FROM Reserves R1, Sailors S1
 WHERE R1.sid=S1.sid
```

| sid | sname | rating | age |
|---|---|---|---|
| 22 | dustin | 7 | 45.0 |
| 28 | yuppy | 9 | 35.0 |
| 31 | lubber | 8 | 55.5 |
| 44 | guppy | 5 | 35.0 |
| 58 | rusty | 10 | 35.0 |

| sid | bid | day | rname |
|---|---|---|---|
| 28 | 103 | 12/4/96 | guppy |
| 28 | 103 | 11/3/96 | yuppy |
| 31 | 101 | 10/10/96 | dustin |
| 31 | 102 | 10/12/96 | lubber |
| 31 | 101 | 10/11/96 | lubber |
| 58 | 103 | 11/12/96 | dustin |

- *(p.112)* Cost of Sort-Merge Join 그림
  - **Sorting Phase**: R/S Read → In Memory Sort(B Buffers) → Write Sorted Runs → Read → Merge Runs(B–1 Input Buffers, Out Buffer) → Write Sorted Files
  - **Merging Phase**: Read → Merge Files(B–1 Input Buffers, Out Buffer) → ?
  - **Cost: Sort R + Sort S + ([R]+[S])**
    - 최악의 경우 마지막 항이 **|R| × [S]** (가능성 매우 낮음!) — Q: 최악의 경우는? (조인 키 값이 전부 같을 때)
  - Q: R과 S를 각각 **2 pass로 정렬**하려면 버퍼가 얼마나 커야 하나?
  - 버퍼가 **B > (max([R], [S]))**라고 가정하면(슬라이드 표기 그대로. 2 pass 정렬 조건은 원래 B(B-1) ≥ N이라 √max 정도면 충분함) 둘 다 2 pass 정렬 가능
    - **4 × 1000 + 4 × 500 + (1000 + 500) = 7500**
- *(p.113)*
  - **B = 35**: R, S 모두 2 pass → **총 7500**
  - **B = 300**: 역시 2 pass → **총 7500**
  - 비교: **Block-Nested-Loop 비용 = 2500 … 15,000**
- *(p.114)* Other Considerations
  1. 중요한 개선: **정렬의 마지막 merge pass에서 조인!**
     - 메모리가 충분하면: R 읽고 정렬 run 쓰기 → S 읽고 정렬 run 쓰기 → R-run과 S-run을 merge하며 R ⋈ S 매치 찾기
     - **Cost = 3 × [R] + 3 × [S]**
     - Q: "충분한" 메모리는? (다음 시간)
  2. Sort-merge join이 특히 좋은 경우
     - 한쪽/양쪽 입력이 **이미 조인 속성으로 정렬**
     - 출력이 **조인 속성으로 정렬**돼야 함
     - Q: 이 절약을 어떻게 반영? (계속…)

### Join First, Sort Later vs Sort First, Join Later *(p.115~117)*

```sql
SELECT sid, bid, sname, rname
  FROM R, S
 WHERE R.sid = S.sid
 ORDER BY sid
```

- Reserves (sid: int, bid: int, day: date, rname: string), Sailors (sid: int, sname: string, rating: int, age: real)
- [R]=1000, pR=100, |R| = 100,000 / [S]=500, pS=80, |S| = 40,000 / **B = 102**
- *(p.115~116)* **Join First, Sort Later** — Block NLJ
  - Join: **[S] + ([S]/(B-2)) × [R] = 5,500**
  - Sort: **2 × [R] × (1 + log_{B-1}⌈[R]/B⌉) = 4000**
  - (합계 9,500)
- *(p.117)* **Sort First, Join Later** — Sort-Merge Join
  - Sort R: 2 × [R] × 2 = **4000**
  - Sort S: 2 × [S] × 2 = **2000**
  - R + S = **1500**
  - **Total = 7500**

### Sort-Merge Refinement *(p.118)*
- **merge-sort의 마지막 pass와 join pass를 합침**
  - 끝에서 두 번째(penultimate) 정렬 pass에서 R과 S의 **모든 run을 담을 만큼 버퍼가 충분**할 때
  - 2-pass SMJ 예 (정렬의 마지막 merge pass에서 조인)
    - R 읽고 정렬 run 쓰기 (pass 0)
    - S 읽고 정렬 run 쓰기 (pass 0)
    - R-run과 S-run을 merge하며 R ⋈ S 매치 찾기
  - **2-pass Cost = 3 × [R] + 3 × [S] = 3000 + 1500 = 4500**

### Quick Check *(p.119~120)*
- Sort-merge join이 특히 좋은 경우는? (해당하는 것 모두)
  - (A) 한쪽/양쪽 입력이 이미 조인 속성으로 정렬됨
  - (B) 임의의 theta-join을 실행 중
  - (C) 출력이 조인 속성으로 정렬돼야 함
  - (D) 해당 없음
- *(p.120)* 정답: **(A), (C)**

### Summary *(p.121)*
- 관계형 DBMS의 장점: 쿼리가 **몇 개의 기본 연산자**로 구성 → 연산자 구현을 세심히 튜닝 가능
- 연산자마다 **여러 대안 구현**, 대부분 **보편적으로 우월한 기법 없음**
- 대안을 고려해야 함 → **"Query optimization"**

### 4-6. External Memory Hash Join *(p.123~128)*
- *(p.123)*
  - **작은 테이블로 해시 테이블**을 만듦
    - 작은 테이블이 **메인 메모리에 들어가야 함**: **B(R) ≤ M 또는 B(S) ≤ M**
  - 큰 테이블의 각 블록을 lookup/hash 테이블로 조인
- *(p.124)*

```
ht = new HashTable()
foreach block bS in S:          # Build Phase (S가 더 작다고 가정)
  foreach tuple tS in bS:
    ht.add(tS);
foreach block bR in R:          # Probe Phase
  foreach tuple tR in bR:
    foreach tS in ht.find(tR):
      output(tR, tS)
```

- *(p.125~127)* 예제 (블록 크기 2 튜플, **M=10 블록(20 튜플)**, S가 작은 테이블, **hash(x) = x**)
  - R = [1 7][3 5], S = [3 8][1]
  - Build Phase: S를 읽어 해시 테이블 `[- 1 8 3 - -]` 생성
  - Probe Phase: R 블록 [1 7] 로드 → (1,1) 출력, R 블록 [3 5] 로드 → (3,3) 출력
- *(p.128)* Analysis
  - **기대 비용: B(R) + B(S)**
    - 단 **한 테이블이 메인 메모리에 통째로** 들어가야 함
  - 범용 조인은 아니지만 더 큰 쿼리 플랜이나 다른 알고리즘의 **"helper"로 매우 유용**

### 4-7. GRACE Hash Join (Partitioned Hash Join) *(p.130~163)*

#### GRACE Hash Join: Intro *(p.130)*
- block-nested-loop join을 할 메모리도 없고, **R과 S 둘 다 메모리에 안 들어가면?**
  - **Partitioned Hash-Join!**
  - **"Grace Hash Join"**이라고도 함 (이를 발명한 GRACE DB에서 유래)
- 두 단계
  - **Build phase**: R과 S를 **조인 키로 "재조직"**
  - **Probe phase**: 파티션 쌍 **PRi와 PSi**를 동시에 메모리에 로드
    - 아마도 in-memory hash join

#### Hashing 복습 *(p.131~141)*
- *(p.131)* **An Alternative to Sorting: Hashing!**
  - 많은 "정렬" 작업은 정렬 순서를 활용하지 않음 (예: DISTINCT 중복 제거, JOIN 매치 찾기)
  - **같은 값 튜플끼리 모으기만** 하면 충분한 경우가 많음 → **Hashing!**
    - 정렬보다 쌀 수 있음, 하지만 메모리보다 큰 데이터는?
- *(p.132)* General Idea — 두 단계(divide & conquer)
  - **Partition**: 해시 함수 **h**로 튜플을 디스크 파티션으로 분할
    - 핵심 성질: **매치되는 것은 모두 같은 파티션에**
  - **ReHash**: 각 디스크 파티션마다 해시 함수 **h2**로 메모리 해시 테이블 생성
- *(p.133)* Two Phases 그림
  - Partition: 원본 relation → INPUT 버퍼 → h → **B-1 OUTPUT 버퍼** → 디스크 파티션 1 ~ B-1
  - Rehash: 파티션 Ri → h2 → **Ri용 해시 테이블(≤ B 페이지)** → Result
- *(p.134)* **Duplicate Elimination using Hashing**
  - **bucket을 한 번에 하나씩** 읽음
  - **동일 튜플 그룹마다 하나만 출력**
- *(p.135)* **Cost of External Hashing = 4 × [R] I/O**
- *(p.136)* Memory Requirement
  - 2 pass로 해싱 가능한 크기: Phase 0에서 **B-1 파티션**, 각각 **B 페이지 이하** → **B(B-1)**
    - N 페이지 테이블을 약 **√N 공간**으로 해싱
    - **해시 함수가 고르게 분배**한다고 가정!
  - 더 크면 **Recursive partitioning!**
- *(p.137~138)* 외부 정렬과 비교: **Cost of External Sorting = 4 × [R] I/O**
- *(p.139)* Memory Requirement for External Sorting
  - Phase 0 후 sorted run 크기 **B**, Phase 1에서 **최대 B-1 run merge** → **B(B-1)**
    - N 페이지 테이블을 약 **√N 공간**으로 정렬
  - 더 크면 **merge pass 추가!**
- *(p.140)* So which is better??
  - 단순 분석: 2 pass **메모리 요구량 같음**, **I/O 비용 같음**
  - **Sorting 장점**: 입력이 이미(거의) 정렬 / 출력이 어차피 정렬돼야 함 / **data skew·나쁜 해시 함수에 둔감**
  - **Hashing 장점**: 중복 제거·그룹핑이 **값의 개수**에 비례(튜플 수 아님) / **여분 메모리로 I/O 감소** 가능
- *(p.141)* 해싱을 더 최적화하기 전에… Q: **JOIN에 해싱을 쓸 수 있나?**
- *(p.142)* Hash join 그림
  - **R에 대해 파티셔닝, 그 다음 S에 대해** → 디스크에 R & S 파티션
  - **R 해시 테이블 생성**(h2, Ri용 **B-2 페이지**) → **S를 스트리밍하며 probe** (Si 입력 버퍼, 출력 버퍼) → Join Result

#### Grace Hash Join 정의 *(p.143)*
- **equality predicate 필요**: Equi-Join & Natural Join에 동작
- 두 단계
  - R과 S 튜플을 **조인 키로 파티셔닝**
    - 같은 키의 튜플은 **모두 같은 파티션**
  - 파티션마다 **별도 해시 테이블을 Build & Probe** (Naïve Hash처럼)
    - 작은 relation의 파티션이 **메모리에 들어간다고 가정**
      - 필요하면 **재귀**

#### GRACE Hash Join 예제 *(p.144~152)*
- *(p.144)* phase 1이 R과 S를 조인 키로 "재조직"
  - R과 S를 **"평행한(parallel)" 파티션**으로 해싱
  - 각 파티션 **PRi와 PSi는 같은 조인 키**를 가짐
  - 디스크: R = [1 7 3 5 2], S = [3 3 1] → **PR = {3}, {1,7}, {5,2}**, **PS = {3,3}, {1}, {}**
- *(p.145)* 설정: 블록 크기 2 튜플, 파티션 크기 3, **h1(x) = x**, h2(x) = …
- *(p.146~148)* **Phase 1: Partition R** (h1)
  - [1 7] 로드 → PR에 1,7
  - [3 5] 로드 → PR에 3 / 5
  - [2 -] 로드 → PR에 5,2
- *(p.149~150)* **Phase 1: Partition S**
  - [3 3] 로드 → PS에 3,3
  - [1 -] 로드 → PS에 1
- *(p.151~152)* **Phase 2: h2로 Hash Join**
  - PR{3}과 PS{3,3}을 로드 → (3,3), (3,3) 출력
  - PR{5,2}와 PS{-}를 로드 → 출력 없음
  - in-memory hash join에는 **h2**를 씀 — **왜 h1을 재사용하지 않나?** (한 파티션 안의 튜플은 이미 h1 값이 같아서 h1으로는 다시 나눌 수 없음)

#### GRACE Join: Algorithm *(p.153)*
- **Phase 1**
  - R을 **k개 bucket으로 hash-partition** 후 디스크에 씀: PR1, PR2, …, PRk
  - S를 **k개 bucket으로 hash-partition** 후 디스크에 씀: PS1, PS2, …, PSk
- **Phase 2**
  - 각 bucket마다
    - **PRi를 메인 메모리에 읽음**
    - **PSi를 블록 하나씩 스캔**하며 PRi와 조인

#### GRACE Join: Analysis *(p.154~155)*
- *(p.154)* **Cost = 3B(R) + 3B(S)**
  - build phase: **2B(R) + 2B(S)** (각 테이블 = 읽기 1번 + 쓰기 1번)
  - probe phase: **B(R) + B(S)**
- 효율적이려면 (M = 메인 메모리에 들어가는 블록 수)
  1. **파티션이 M개를 넘으면 안 됨**
  2. 각 파티션 PRi가 메인 메모리에 들어가야 함: **B(PRi) ≤ M**
- *(p.155)*
  1. **numPartitions < M** 필요 — 아니면 build phase에서 불필요한 디스크 I/O
  2. **B(PRi) ≤ M** 필요 — 아니면 probe phase에서 불필요한 디스크 I/O
  3. h1이 좋은 해시 함수라 가정하면 **같은 크기의 파티션** 생성: **B(PRi) = B(R)/numPartitions**
  - 유도
    - B(R)/numPartitions = B(PRi) ≤ M (Point #3, #2)
    - B(R)/numPartitions ≤ M (단순화)
    - B(R)/M ≤ M (Point #1)
    - **∴ GRACE Join이 효율적이려면 B(R) ≤ M²**

#### Sketch of Grace Hash Join *(p.156~159)*
- *(p.156)* Remember External Hashing?
  - **Divide(hp)**: B-1개 해시 파티션, 각 크기 약 **N/(B-1)**
  - **Conquer(hr)**: 파티션마다 B 버퍼로 다시 해싱 → **완전히 해싱됨(Fully hashed!)**
- *(p.157~159)* Grace Hash Join
  - R을 Divide(hp)로 B-1 파티션 → Conquer(hr)에서 **B-2** 버퍼로 해시 테이블
  - S도 Divide(hp)로 B-1 파티션(크기 ~N/(B-1)) → Conquer 단계에서 대응 R 해시 테이블과 매칭

#### Summary / Cost of Grace Hash Join *(p.160~163)*
- *(p.160)* 그림
  - **Partitioning Phase**: R, S Read(1 Buffer) → Hash → **B-1 Buffers** → Write, **B-1 partitions**
  - **Build & Probe Phase**: Read → **Hash Table (B-2) Buffers**(새 해시 함수) + 입력 1 Buffer + 출력 1 Buffer → ?
  - 각 R 파티션 크기 **B-2**
  - What is the cost?
- *(p.161)*
  - **Partitioning phase**: 두 relation 읽기+쓰기 → **2([R]+[S]) I/O**
  - **Matching phase**: 두 relation 읽기, 출력 전달 → **[R]+[S]**
  - **2-pass hash join 총비용 = 3([R]+[S])**
    - **3 × (1000 + 500) = 4500**
    - I/O당 10ms면 **45초**, 실제론 아마 훨씬 빠름 — 왜?
      - **순차 I/O라 seek 오버헤드가 없음** → 10ms는 너무 큰 값
- *(p.162)* Memory Requirements?
  - R로 해시 테이블 생성, 균일 파티셔닝 가정
  - Partitioning Phase가 R을 **(B-1)개 run, 각 크기 [R]/(B-1)**로 나눔
  - Matching Phase는 각 **[R]/(B-1) < (B-2)**를 요구
  - **R < (B-1)(B-2) ≈ B²**
- *(p.163)*
  - **Grace Hash Join: [R] < B²**
  - **Naïve Hash Join: [R] < B** — R 전체를 해시 테이블에
  - 그래프: [R] ≤ B면 Naïve(1 pass, cost N), B < [R] ≤ B²면 Grace(2 pass, cost 3N)
  - **B < [R] < B²**에서는? **더 잘할 수 있나?**

### 4-8. Hybrid Hashing *(p.164~166)*
- *(p.164)* An important optimization to hashing
  - 메모리 버퍼 B개, 해싱할 relation 크기 N
  - 그래프: N ≤ B면 1 pass(cost N), B < N ≤ B²면 2 pass(cost 3N) — 계단식 점프
  - **B < N < B²이면 쓰지 않는 메모리가 생김…**
- *(p.165)* **Hybrid Hashing**
  - 아이디어: **해시 bucket 하나를 메모리에 유지!**
  - 그림: INPUT → h → bucket 1은 **k-buffer 해시 테이블**(h3)로 메모리에, bucket 2 ~ B-k는 OUTPUT을 거쳐 디스크 파티션으로
  - Q: **k 값은 어떻게 정하나?**
    - 각 "run"(디스크로 가는 파티션)의 양: **([R] − (B − (k + 2)) × f) / k**
    - 이것이 build phase에 쓸 메모리 **B − 2**와 같아야 함
    - ⇒ **k = ([R] − (B − 2) × f) / (B − f − 2)**
    - **R < (B-2) × f면 k = 0** (전부 메모리에 들어가므로)
    - (f: 해시 테이블 오버헤드를 반영하는 fudge factor)
- *(p.166)* Cost reduction due to hybrid hashing
  - 이제 그래프에서 N이 B → B²으로 갈 때 **비용이 N → 3N으로 선형 증가** (계단식 점프 대신)

### Hash Join vs. Sort-Merge Join *(p.167)*
- **Sorting 장점**
  - 입력이 이미 정렬돼 있거나, 출력이 정렬돼야 할 때 좋음
  - **data skew나 나쁜 해시 함수에 둔감**
- **Hashing 장점**
  - **hybrid hashing 덕분에 더 쌀 수 있음**
  - 조인에서: **pass 수가 더 작은 relation의 크기**에 의존
  - 입력이 이미 해싱돼 있거나, 출력이 해싱돼야 할 때 좋음

### Recap *(p.168)*
- **Nested Loops Join**
  - **임의의 조건(θ)**에 동작
  - 메모리를 **블록 단위로 활용**할 것
- **Index Nested Loops**
  - **equi-join**용
  - 한쪽에 **이미 인덱스가 있을 때**
- **Sort/Hash**
  - **equi-join**용
  - **인덱스 불필요**
- **확실한 승자 없음** — 전부 구현하고 싶을 수 있음
- 각각의 **비용 모델을 꼭 알 것** — 쿼리 최적화에 필요!

## 5. Pipelined Execution *(p.170~177)*

### Multiple Pass or Single Pass? *(p.170)*
- 이상적으로 DB는 테이블당 디스크에서 **한 번만** 읽음 → **Single-pass**
- 메모리 제약 때문에 다음 배치를 담으려고 이미 메모리에 있던 데이터를 버려야 하는 경우가 많음
  - 같은 데이터를 디스크에서 **여러 번 읽게 됨** → **Multi-pass**

### Executing Multiple Joins *(p.171)*
- 플랜 예: `σ_R.b=5( (R ⋈_R.a=S.a S) ⋈_S.a=T.a T )`
- **Blocking Execution**
  - 하위 플랜이 **완료되고 결과가 저장된 후**에야 부모 연산 시작
  - **구현이 간단!**
- **Pipelined Execution**
  - 튜플이 다음 연산에 "준비"되는 대로 **쿼리 플랜 전체를 통과하며 처리**
  - **낮은 지연(low-latency) 결과!**

### Pipelined Execution: Iterator *(p.172)*
- RA 연산자의 **iterator interface**
  - 시작 시 모든 연산자에 **open()**
  - 끝에 모든 연산자 **close()**
  - 자식 연산자나 입력 테이블에서 다음 튜플을 얻으려면 **next()**
- 일명 **Volcano Iterator Model**

### Pipelined Execution Example *(p.173~175)*

```sql
SELECT *
  FROM R, S, T
 WHERE R.a = S.a
   AND S.a = T.a
   AND R.b = 5
```

- *(p.173)* 루트 σ_R.b=5부터 ⋈_S.a=T.a, ⋈_R.a=S.a, R, S, T까지 **모두 open()**
- *(p.174)* 루트에서 **next()**를 호출하면 아래로 next()가 전파됨
  - **next() 구현은 사용하는 알고리즘에 따라 다름**
- *(p.175)* R·S의 next() 결과로 ⋈_R.a=S.a가 튜플 t1을 만들고 → ⋈_S.a=T.a가 t2를 만들고 → σ_R.b=5가 output (각 leaf는 next()…를 반복)

### IO Cost for Blocking Execution *(p.176)*
- 결과를 메모리에 유지할 수 있는 경우는 드묾
  - 보통 **이전 단계 결과 전체를 디스크에서 다시 읽어야 함!**
- 가정: **사용할 인덱스 없음**, **block-at-a-time nested loop join** 선호
- Est. Cost = ? (빈칸 — p.182에서 B(R) + B(R)B(S) + B(RS) + B(RS)B(T) + B(RST)로 제시)

### IO Cost for Pipelined Execution *(p.177)*
- pipelined 실행에선 IO 비용이 더 낮을 수 있음
  - 이전 단계 결과 전체를 디스크에서 읽을 필요 없음
  - 생성된 튜플이 메인 메모리에 있으니 이후 접근은 **"공짜"**
- 같은 가정: 인덱스 없음 + block-at-a-time NLJ
- **파일 스캔을 뺀 나머지는 모두 "on the fly"(공짜)**
  - ⋈_R.a=S.a: **B(R) + B(R)B(S)**
  - ⋈_S.a=T.a: **B(RS) + B(RS)B(T)** — RS 읽기는 공짜
  - σ_R.b=5: B(RST)

## 6. Closing Thoughts: 전체 플랜 비용 추정 *(p.179~188)*

### Recap: Plan Enumeration to Execution *(p.179)*
- SQL → Logical Plan → 동치 Logical Plans → Physical Plans(⋈hj, ⋈nlj, ⋈smj) → **Least Cost Plan** → Execution (p.4와 같은 그림)

### Cost Reduction Strategies *(p.180)*
- **플랜을 논리적으로 변경**: RA-to-RA 항등식 사용
- **플랜을 물리적으로 변경**: 다른 연산자 구현 사용
- **실행 모델 선택**

### Full Plan Cost Estimation *(p.181~187)*
- 쿼리: `SELECT * FROM R, S, T WHERE R.a = S.a AND S.a = T.a AND R.b = 5`
- *(p.182)* **Naïve Plan**: `σ_R.b=5 (on the fly)( (R ⋈_R.a=S.a S) ⋈_S.a=T.a T )`, 두 조인 모두 block-at-a-time NLJ
  - **Est. Cost = B(R) + B(R)B(S) + B(RS) + B(RS)B(T) + B(RST)**
  - 이게 우리가 이겨야 할 **나이브 비용**
- *(p.183)* **"Smarter Plan"?** — 논리적 변경: 선택을 아래로 밀고 조인 순서 변경
  - `(σ_R.b=5 R) ⋈_S.a=R.a (T ⋈_T.a=S.a S)`, 두 조인 모두 block-at-a-time NLJ
- *(p.184)* **Est. Cost = B(T) + B(T)B(S) + B(R) + B(ST) + B(ST)B(R)**
- *(p.185)* **blocking → pipelined 실행으로 전환**
  - **Est. Cost = B(T) + B(T)B(S) + B(R) + 0 + B(ST)B(R)** (ST 읽기가 공짜)
- *(p.186)* **R.b에 unclustered index 사용 + 조인 알고리즘 교체**
  - T ⋈ S → **block nested loop join**, 상위 조인 → **hash join**
  - **Est. Cost = B(T) + ⌈B(T)/N⌉B(S) + 1/V(b,R) × T(R) + B(ST)**
- *(p.187)* **Comparison**

| Naïve Plan | Smarter Plan |
|---|---|
| B(R) + B(R)B(S) + B(RS) + B(RS)B(T) + B(RST) | B(T) + ⌈B(T)/N⌉B(S) + 1/V(b,R) × T(R) + B(ST) |
| σ_R.b=5 on the fly, 두 조인 block-at-a-time NLJ | σ_R.b=5 인덱스, T⋈S block NLJ, 상위 hash join |

### Other Optimization Techniques *(p.188)*
- **Materialized Views**
  - 쿼리를 주기적으로 또는 트리거로 **미리 계산**
- **Data Obsolescence**
  - 오래된 / 가치 낮은 데이터 제거
  - 데이터 보존 정책의 부산물
- **Partitioning**
  - **Horizontal**
    - 행을 여러 테이블로 분할
    - 보통 어떤 속성 값 기준
  - **Vertical**
    - 열을 여러 테이블로 분할
    - 스키마 분해의 부산물
