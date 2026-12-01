# Lecture 24: Implementation of Relational Operators (Part A)

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

*Database Systems & its Applications — Implementation of Relational Operations (R&G - Chapters 12 and 14)*

아래 `p.N`은 PDF 페이지 순서 기준(슬라이드에 쪽번호가 인쇄돼 있지 않음).
구성: **① Query Processing 도입 → ② 예제 스키마 → ③ Selection(단순·일반 조건) → ④ Projection(정렬 기반) → ⑤ Join(Nested Loops 계열, Index NL, Sort-Merge) → ⑥ Hashing(외부 해싱, 정렬과 비교, Hash Join, Hybrid Hashing) → ⑦ 요약**

## 1. Query Processing 도입 *(p.2~7)*

### Introduction *(p.2)*
- 다음 주제: **QUERY PROCESSING**
- 어떤 DB 연산은 **비용이 큼(EXPENSIVE)**
- "똑똑하게" 하면 성능 이득이 엄청남
  - 나이브한 방식보다 **1,000,000배**까지
- 주요 무기
  - 연산자의 **영리한 구현 기법**
  - 관계대수 **"동치(equivalences)"** 활용
  - **통계와 비용 모델**로 선택

### Simple SQL Refresher *(p.3)*
- `SELECT <list-of-fields> FROM <list-of-tables> WHERE <condition>`

```sql
SELECT S.name, E.cid
  FROM Students S, Enrolled E
 WHERE S.sid=E.sid AND E.grade='A'
```

### A Really Bad Query Optimizer *(p.4)*
- 각 Select-From-Where 쿼리 블록마다 다음 플랜 생성
  - FROM 절의 **cross product** 생성
  - WHERE 절 적용
  - 플랜 트리: `σ_predicates( × (tables…) )`
- (그 다음 필요하면
  - GROUP BY 적용
  - HAVING 적용
  - projection과 output expression 적용
  - 중복 제거 및/또는 ORDER BY 적용)

### Cost-based Query Sub-System *(p.5)*
- Queries(`Select * From Blah B Where B.blah = blah`) → **Query Parser** → **Query Optimizer** → **Query Plan Evaluator**
- Query Optimizer 내부: **Plan Generator** ↔ **Plan Cost Estimator** ↔ **Catalog Manager**(Schema, Statistics)

### The Query Optimization Game *(p.6)*
- 목표: **"좋은" 플랜 선택**
  - 좋다 = 비용 모델 하에서 **기대 비용이 낮음**
  - 자유도(degrees of freedom)
    - **access methods**
    - **physical operators**
    - **operator 순서**
- 이 주제의 로드맵
  - 먼저: **개별 연산자 구현**
  - 다음: **여러 연산자 최적화**

### Relational Operations *(p.7)*
- 구현을 다룰 연산
  - **Selection(σ)**: 행의 부분집합 선택
  - **Projection(π)**: 필요 없는 열 제거
  - **Join(⋈)**: 두 relation 결합
  - **Set-difference(−)**: relation 1엔 있고 relation 2엔 없는 튜플
  - **Union(∪)**: relation 1과 relation 2의 튜플
- Q: **Intersection**은?

## 2. 예제 스키마 *(p.8, p.27)*

```
Sailors  (sid: integer, sname: string, rating: integer, age: real)
Reserves (sid: integer, bid: integer, day: dates, rname: string)
```

- **Sailors**: 튜플당 50바이트, 페이지당 80튜플, 500페이지 → **[S]=500, pS=80**
- **Reserves**: 튜플당 40바이트, 페이지당 100튜플, 1000페이지 → **[R]=1000, pR=100**
- 표기: `[R]` = R의 페이지 수, `pR` = R의 페이지당 튜플 수
- p.27은 같은 스키마 리마인더

## 3. Selection *(p.9~16)*

### Simple Selections *(p.9)*

```sql
SELECT *
  FROM Reserves R
 WHERE R.rname < 'C%'
```

- 형태: **σ R.attr op value (R)**
- 최선의 방법은 다음에 달려 있음
  - 어떤 **인덱스**가 있는지
  - **결과 크기** 예상
- 결과 크기 근사: **(size of R) × selectivity**
  - selectivity는 통계로 추정 (곧 다룸)

### Our options: 인덱스 없음 *(p.10)*
- 적절한 인덱스가 없으면 **relation 전체를 스캔**
- cost = **[R]** → Reserves는 **1000 I/O**

### Our options: 선택 속성에 인덱스 있음 *(p.11)*
1. 인덱스로 조건을 만족하는 **data entry**를 찾음
2. 대응하는 **data record**를 가져옴
- **총비용 = 1단계 비용 + 2단계 비용**
- Reserves에서 selectivity = 10% (100 페이지, 10000 튜플)일 때
  - **Clustered index**: 100 I/O 조금 넘음
  - **Unclustered index**: 최대 **10000 I/O**까지! … 단 …(다음 슬라이드)
- 그림: CLUSTERED는 data entry 순서와 data record 순서가 일치, UNCLUSTERED는 data entry(Index File)가 data record(Data file)를 흩어져서 가리킴

### Refinement for unclustered indexes *(p.12)*
1. 조건을 만족하는 data entry를 찾음
2. 가져올 data record들의 **rid를 정렬**
3. **rid 순서대로** fetch
- 각 data page를 **딱 한 번씩만** 봄 (그래도 이런 페이지 수는 clustering일 때보다 많을 가능성 높음)

### General Selection Conditions *(p.13)*
- 예: `(day<8/9/94 AND rname='Paul') OR bid=5 OR sid=3`
- 먼저 **CNF(conjunctive normal form)**로 변환
  - `(day<8/9/94 OR bid=5 OR sid=3) AND (rname='Paul' OR bid=5 OR sid=3)`
- 여기선 **OR가 없는 경우**만 다룸
- 용어
  - **B-tree 인덱스가 term과 match된다** = term이 **search key의 prefix**에 있는 속성만 포함할 때
  - 예: `<a, b, c>` 인덱스는 `a=5 AND b=3`과 match, 하지만 `b=3`과는 match 안 됨

### Approach I: 가장 싼 access path *(p.14)*
1. **가장 싼 access path**를 찾음
2. 그걸로 튜플을 가져옴
3. 인덱스와 match 안 되는 **나머지 term을 적용**
- **Cheapest access path**: 가장 적은 페이지 I/O가 들 것으로 추정되는 인덱스 또는 파일 스캔

### Cheapest Access Path - Example *(p.15)*
- 쿼리: `day < 8/9/94 AND bid=5 AND sid=3`
- 선택지 예
  - **day에 B+tree 인덱스**; bid=5와 sid=3은 나중에 검사
  - **<bid, sid>에 hash 인덱스**; day<8/9/94는 나중에 검사
- 생각해볼 것
  - `<rname, day>`에 B+tree는? (prefix가 rname인데 쿼리에 rname 조건이 없으므로 match 안 됨)
  - `<day, rname>`에 B+tree는? (prefix인 day로 match 가능)
  - `<day, rname>`에 Hash 인덱스는? (hash는 key 전체에 대한 equality만 가능 → match 안 됨)

### Approach II: 2개 이상의 matching index 사용 *(p.16)*
1. 각 인덱스에서 **rid 집합**을 얻음
2. rid 집합들의 **교집합** 계산
3. 교집합의 rid로 레코드를 가져옴
4. 나머지 term 적용
- 예: `day<8/9/94 AND bid=5 AND sid=3`, day 인덱스와 sid 인덱스가 있다고 가정
  - day<8/9/94를 만족하는 rid를 얻음
  - sid=3을 만족하는 rid도 얻음
  - 교집합을 구하고, 레코드를 가져오고, bid=5 검사

## 4. Projection *(p.17~19)*

### Projection (정렬 기반) *(p.17)*

```sql
SELECT DISTINCT R.sid, R.bid
  FROM Reserves R
```

- 핵심 문제는 **중복 제거**
- **정렬을 쓴다!**
  1. R을 스캔하며 필요한 속성만 추출
  2. 결과 집합을 정렬
  3. 인접한 중복 제거
- 비용
  - Ramakrishnan/Gehrke 방식은 **매 단계마다 임시 테이블에 씀!**
  - 크기 비율 0.25인 Reserves = **250 페이지**
  - 버퍼 20페이지면 2 pass로 정렬 가능
  - **1000 + 250 + 2 × 2 × 250 + 250 = 2500 I/O**
    - 1000: R 스캔, 250: 추출 결과 쓰기, 2×2×250: 2 pass 정렬(pass마다 읽기+쓰기), 250: 중복 제거 위해 읽기

### Projection -- improved *(p.18)*
- 임시 파일을 피하고 **on the fly**로 처리
  - 정렬의 **Pass 0을 수정**해서 필요 없는 필드 제거
  - **Pass 1+를 수정**해서 중복 제거
- 비용 (250 페이지, 버퍼 20, 2 pass)
  1. 1000 페이지 읽기
  2. 250 페이지 쓰기 (40 페이지짜리 run으로) = **7개 run**
  3. run을 읽고 merge (버퍼 20개라 **merge pass 1번!**)
- **총비용 = 1000 + 250 + 250 = 1500**

### Other Projection Tricks *(p.19)*
- 인덱스 search key가 원하는 속성을 **모두 포함**하면
  - **index-only scan**
    - data entry에 projection 기법 적용 (훨씬 작음!)
- B+Tree 인덱스 search key의 **prefix**가 원하는 속성을 모두 포함하면
  - **in-order index-only scan**
    - 인접 튜플을 on the fly로 비교 (**정렬 불필요!**)

## 5. Join *(p.20~31)*

### Joins *(p.20)*

```sql
SELECT *
  FROM Reserves R1, Sailors S1
 WHERE R1.sid=S1.sid
```

- 조인은 **아주 흔함**
- R × S는 큼 → **R × S 후 selection은 비효율적**
- 조인 비용을 줄이는 많은 방법
- 오늘 다룰 조인 기법
  1. **Nested-loops join**
  2. **Index-nested loops join**
  3. **Sort-merge join**

### Simple Nested Loops Join *(p.21)*

```
R ⋈ S:  foreach tuple r in R do
            foreach tuple s in S do
                if ri == sj then add <r, s> to result
```

- **Cost = (pR × [R]) × [S] + [R] = 100 × 1000 × 500 + 1000 I/O**
  - I/O당 10ms면 총 시간은? (50,001,000 I/O ≈ 500,010초 ≈ 약 5.8일)
- 생각해볼 것
  - 더 작은 relation(S)이 **outer**면?
  - 여기서 어떤 가정을 하고 있나?
  - 한 relation이 **메모리에 통째로** 들어가면 비용은?

### Page-Oriented Nested Loops Join *(p.22)*

```
R ⋈ S:  foreach page bR in R do
            foreach page bS in S do
                foreach tuple r in bR do
                    foreach tuple s in bS do
                        if ri == sj then add <r, s> to result
```

- **Cost = [R] × [S] + [R] = 1000 × 500 + 1000**
- 더 작은 relation(S)을 outer로 하면 **500 × 1000 + 500**
- 나이브한 튜플 단위 방식보다 **훨씬 나음!**

### Block Nested Loops Join *(p.23)*
- Page-oriented NL은 **여분 버퍼를 활용하지 못함**
- 메모리를 효율적으로 쓰는 아이디어
  - 그림: outer(R)의 튜플 블록을 **B-2 페이지**에 올림, S용 **입력 버퍼 1개**, **출력 버퍼 1개**
- **Cost: outer 스캔 + (#outer blocks × inner 스캔)**
  - **#outer blocks = ⌈ outer의 페이지 수 / block 크기 ⌉**

### Examples of Block Nested Loops Join *(p.24)*
- 메모리 버퍼 **B = 100 + 2**
- Join cost = [outer] + (#outer blocks × [inner]), #outer blocks = [outer] / 100
- **R이 outer** ([R] = 1000)
  - R 스캔 1000 I/O (블록 10개)
  - R 블록마다 S 스캔: 10 × 500 I/O
  - **Total = 1000 + 10 × 500** (= 6000)
- **S가 outer** ([S] = 500)
  - S 스캔 500 I/O (블록 5개)
  - S 블록마다 R 스캔: 5 × 1000 I/O
  - **Total = 500 + 5 × 1000** (= 5500)

### Index Nested Loops Join *(p.25~26)*

```
R ⋈ S:  foreach tuple r in R do
            foreach tuple s in S where ri == sj do
                add <r, s> to result
```

- *(p.25)* 그림: R의 각 튜플의 ri로 **S의 인덱스에 lookup(ri)** → data entry → S의 data record
- *(p.26)* **Cost = [R] + ([R] × pR) × (매칭되는 S 튜플 찾는 비용)**
  - 인덱스가 **Alt. 1**이면: 루트에서 리프까지 트리를 타는 비용
  - **Alt. 2 또는 3**이면
    1. **RID lookup 비용**: B+Tree는 보통 **2~4 I/O**
    2. **RID로 레코드 가져오는 비용**: clustering에 따라 다름
       - **Clustered index**: 매칭 S 튜플 **페이지당 1 I/O**
       - **Unclustered**: 매칭 S **튜플당 최대 1 I/O**

### Sort-Merge Join *(p.28)*
1. R을 조인 속성으로 **정렬**
2. S를 조인 속성으로 **정렬**
3. 정렬된 R과 정렬된 S를 **나란히(in tandem) 스캔**하며 매치를 찾음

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

### Cost of Sort-Merge Join *(p.29)*
- **Cost: Sort R + Sort S + ([R] + [S])**
  - 최악의 경우 마지막 항이 **[R] × [S]**가 될 수 있음 (가능성 매우 낮음!)
  - Q: 최악의 경우는? (양쪽 조인 속성 값이 전부 같은 경우)
- **B = 35** 버퍼 페이지
  - R, S 모두 2 pass로 정렬 가능
  - **총 조인 비용 = 4 × 1000 + 4 × 500 + (1000 + 500) = 7500**
- **B = 300** 버퍼 페이지
  - 역시 R, S 모두 2 pass 정렬
  - **총 조인 비용 = 7500**
- 비교: **Block-Nested-Loop 비용 = 2500 … 15,000**

### Other Considerations *(p.30)*
1. 중요한 개선: **정렬의 마지막 merge pass에서 조인을 수행!**
   - 메모리가 충분하면
     1. R을 읽고 정렬된 run을 씀
     2. S를 읽고 정렬된 run을 씀
     3. R-run과 S-run을 merge하면서 R ⋈ S 매치를 찾음
   - **Cost = 3 × [R] + 3 × [S]**
   - Q: 얼마가 "충분한" 메모리인가? (다음 시간)
2. Sort-merge join이 특히 좋은 경우
   - 한쪽 또는 양쪽 입력이 **이미 조인 속성으로 정렬**돼 있을 때
   - 출력이 **조인 속성으로 정렬**돼야 할 때
   - Q: 이런 절약을 어떻게 반영하나? (계속…)

### Summary *(p.31)*
- 관계형 DBMS의 장점: 쿼리가 **몇 개의 기본 연산자**로 구성됨
  - 이 연산자들의 구현을 세심하게 튜닝 가능
- 각 연산자마다 **여러 대안 구현 기법**
  - 대부분의 연산자에 대해 **보편적으로 우월한 기법은 없음**
- 가능한 대안을 고려해야 함
  - 이게 **"Query optimization"** — 곧 다룸!

## 6. Hashing *(p.32~49)*

### An Alternative to Sorting: Hashing! *(p.32)*
- 아이디어
  - 많은 "정렬" 작업은 **정렬된 순서 자체를 활용하지 않음**
    - 예: DISTINCT의 **중복 제거**
    - 예: JOIN의 **매치 찾기**
- 보통은 **같은 값을 가진 튜플끼리 모으기만** 하면 충분
- **Hashing이 이걸 해줌!**
  - 그리고 정렬보다 **쌀 수도** 있음
  - 하지만 **메모리보다 큰 데이터셋**은 어떻게?

### General Idea *(p.33)*
- 두 단계 (divide & conquer)
  - **Partition**: 해시 함수 **h**로 튜플을 **디스크 파티션**들로 나눔
    - 핵심 성질: **매치되는 것들은 모두 같은 파티션에 있음**
  - **ReHash**: 각 디스크 파티션마다 해시 함수 **h2**로 **메모리 해시 테이블**을 만듦

### Two Phases *(p.34)*
- **Partition**: 원본 relation을 INPUT 버퍼 1개로 읽음 → 해시 함수 h → **B-1개 OUTPUT 버퍼** → 디스크의 파티션 1 ~ B-1 (B개 메모리 버퍼 사용)
- **Rehash**: 각 디스크 파티션 Ri를 읽어 h2로 **Ri용 해시 테이블(≤ B 페이지)** 생성 → 결과

### Duplicate Elimination using Hashing *(p.35)*
- 위의 두 단계 그대로
- Rehash 단계에서 **한 번에 bucket 하나씩** 읽음
- **동일 튜플 그룹마다 하나만 출력**

### Cost of External Hashing *(p.36)*
- 그림: 디스크 → (partition: 1개 → 여러 개로 분기) → 디스크 파티션들 → (rehash: 파티션별 해시 테이블) → 디스크
- **cost = 4 × [R] I/O** (partition에서 읽기+쓰기 2[R], rehash에서 읽기+쓰기 2[R])

### Memory Requirement *(p.37)*
- 2 pass로 얼마나 큰 테이블을 해싱할 수 있나?
  - Phase 0에서 **B-1개 "파티션"**이 나옴
  - 각 파티션은 **B 페이지 이하**여야 함
  - 답: **B(B-1)**
    - 달리 말해: **N 페이지 테이블을 약 √N 공간으로 해싱 가능**
  - 주의: **해시 함수가 레코드를 고르게 분배**한다고 가정!
- 더 큰 테이블? **Recursive partitioning!**

### How does this compare with external sorting? *(p.38~41)*
- *(p.39)* External Hashing과 External Sorting 그림 비교 (해싱: 하나를 여러 개로 나눔 → 각각 처리 / 정렬: 각각 정렬된 run 생성 → 여러 개를 하나로 merge, 서로 대칭 구조)
- *(p.40)* **Cost of External Sorting: cost = 4 × [R] I/O**
- *(p.41)* Memory Requirement for External Sorting
  - 2 pass로 얼마나 큰 테이블을 정렬할 수 있나?
    - Phase 0 후 각 **sorted run 크기는 B**
    - Phase 1에서 **최대 B-1개 sorted run을 merge**
    - 답: **B(B-1)**
      - 달리 말해: **N 페이지 테이블을 약 √N 공간으로 정렬 가능**
  - 더 큰 테이블? **merge pass 추가!**

### So which is better?? *(p.42)*
- 단순 분석으로는
  - 2 pass에 **필요한 메모리 같음**
  - **I/O 비용 같음**
- 더 파고들면
- **Sorting 장점**
  - 입력이 **이미 정렬**(또는 거의 정렬)돼 있으면 좋음
  - 출력이 **어차피 정렬**돼야 하면 좋음
  - **"data skew"나 "나쁜" 해시 함수에 민감하지 않음**
- **Hashing 장점**
  - 중복 제거/그룹핑에서 **값의 개수(# of values)**에 비례 — **튜플 개수가 아님!**
  - **여분 메모리로 I/O 수를 줄일 수 있음** (계속…)

### Hash Join *(p.43~44)*
- *(p.43)* 해싱을 더 최적화하기 전에… Q: **JOIN에도 해싱을 쓸 수 있나?**
- *(p.44)*
  - **Partition**: R에 대해 수행, 그 다음 S에 대해 수행 → 디스크에 R & S의 파티션들 (같은 h 사용)
  - **Matching**:
    - 파티션 Ri로 **R 해시 테이블 생성**(h2, **B-2 페이지**)
    - 대응하는 Si를 **스트리밍하며 probe** (Si용 입력 버퍼 1개, 출력 버퍼 1개) → Join Result

### Cost of Hash Join *(p.45)*
- **Partitioning 단계**: 두 relation 읽기+쓰기 → **2([R] + [S]) I/O**
- **Matching 단계**: 두 relation 읽기, 출력 쓰기 → **[R] + [S] + [output] I/O**
- **2-pass hash join 총비용 = 3([R] + [S]) + [output]**
- 생각해볼 것
  - Q: 2-pass sort-merge join 비용은?
  - Q: 2-pass sort-merge join에 필요한 메모리는?
  - Q: 2-pass hash join에 필요한 메모리는?

### An important optimization to hashing *(p.46)*
- 메모리 버퍼 B개, 해싱할 relation 크기 N
- 그래프 (x축 N, 눈금 B와 B²)
  - N ≤ B: **1 pass, cost N**
  - B < N ≤ B²: **2 pass, cost 3N** (계단처럼 바로 점프)
- **B < N < B²이면 쓰지 않는 메모리가 생김…**

### Hybrid Hashing *(p.47)*
- 아이디어: **해시 bucket 하나를 메모리에 계속 둔다!**
- 그림: INPUT → h → **k-buffer 해시 테이블**(bucket 1, h3로 메모리에 유지) + 나머지 bucket 2 ~ B-k는 OUTPUT 버퍼를 거쳐 디스크 파티션으로
- Q: **k 값은 어떻게 정하나?**

### Cost reduction due to hybrid hashing *(p.48)*
- 이제 그래프에서 N이 B → B²으로 갈 때 **pass 수(비용)가 1 → 2로 선형적으로 증가** (계단식 점프 대신)
  - 메모리에 남긴 bucket만큼은 디스크에 쓰고 다시 읽을 필요가 없으므로

### Summary: Hashing vs. Sorting *(p.49)*
- **Sorting 장점**
  - 입력이 이미 정렬돼 있거나, 출력이 정렬돼야 할 때 좋음
  - **data skew나 나쁜 해시 함수에 민감하지 않음**
- **Hashing 장점**
  - **hybrid hashing 덕분에 보통 더 쌈**
  - 조인에서: **pass 수가 더 작은 relation의 크기**에 의존
  - 중복 제거/그룹핑에서: **튜플 수가 아니라 값의 수**에 의존
