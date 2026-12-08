# Lecture 20: Heap Files vs Sorted Files

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

*Database Systems & its Applications — File Organizations (R & G - Chapter 9)*

아래 `p.N`은 PDF 페이지 순서 기준(슬라이드에 쪽번호가 인쇄돼 있지 않음).
구성: **① DBMS 아키텍처에서의 위치 → ② Heap File 복습과 파일 조직 대안들 → ③ 큰 질문과 목표 → ④ 비용 모델과 가정 → ⑤ 예제 파일 → ⑥ 연산별 비용: Scan / Equality Search / Range Search / Insert / Delete → ⑦ 최종 비용표와 Index로의 연결**

## 1. DBMS 아키텍처에서의 위치 *(p.2)*

### Architecture of a DBMS *(p.2)*
- 계층: SQL Client → Query Parsing & Optimization → Relational Operators → **Files and Index Management** → Buffer Management → Disk Space Management → Database
- 완료(Completed): SQL Client, Buffer Management, Disk Space Management
- **이번에 방문(And We'll Visit)**: Files and Index Management

## 2. Heap File 복습과 파일 조직 대안 *(p.3~4)*

### Recall: Heap Files *(p.3)*
- **Heap File**: 레코드들의 **순서 없는(unordered) 모음**
- DBMS 상위 계층에 제공하는 API를 다시 떠올리기. 오늘의 질문: **"어떻게? 비용은 얼마?"**
  - 레코드 Insert / Delete / Modify
  - record id로 특정 레코드 Fetch
    - **Record id**: (pageID, 페이지 내 위치) 쌍을 인코딩한 포인터
  - 모든 레코드 Scan
    - 가져올 레코드에 조건이 붙을 수도 있음

### Recall: Multiple File Organizations *(p.4)*
- 대안이 여러 개 있고, 각각 어떤 상황에서는 좋고 다른 상황에서는 덜 좋음 → **DB 시스템 연구 전반의 테마**
- **Heap Files**: 전형적인 접근이 **전체 레코드 full scan**일 때 적합
- **Sorted Files**: **순서대로 조회**하거나 **범위(range)** 레코드가 필요할 때 최적
- **Clustered Files & Indexes**: 데이터를 블록 단위로 묶어 **빠른 lookup과 효율적인 수정**을 가능하게 함 (곧 다룸)

## 3. 큰 질문과 목표 *(p.5~6)*

### Bigger Questions *(p.5)*
- "최고의" 파일 조직은 무엇인가?
  - **접근 패턴(access pattern)에 따라 다름**
  - 어떻게? 흔한 접근 패턴은 무엇인가?
- 트레이드오프를 **정량적으로** 말할 수 있는가?
  - 하나가 더 낫다면 … 얼마나 더 나은가?

### Goals *(p.6)*
- 데이터 접근의 큰 그림 오버헤드 파악
  - 완벽한 성능 예측이 아니라 **통찰(insight)**을 얻기 위해 성능 모델을 (과도하게) 단순화
  - 그래도 최소한의 규율:
    - 가정을 **먼저 명확히** 밝힌다
    - 그다음 원칙에 따라 비용을 추정한다
- **Query optimization의 기초**
  - 속도 추정 없이는 가장 빠른 방식을 고를 수 없음

## 4. 비용 모델과 가정 *(p.7~10)*

### Cost Model for Analysis *(p.8)*
- 파일 = Block 1, Block 2, …, Block B / 각 블록 안에 Record 1 … Record R
- **B**: 파일의 데이터 블록 수
- **R**: 블록당 레코드 수
- **D**: 디스크 블록 하나를 읽기/쓰기 하는 (평균) 시간
- 초점: **균일 랜덤 워크로드(uniform random workload)에 대한 평균 케이스 분석**
- 지금은 무시하는 것:
  - Sequential vs Random I/O 차이
  - Pre-fetching
  - 모든 in-memory 비용
- 전체적인 경향을 보여주기엔 충분함

### More Assumptions *(p.9)*
- **단일 레코드** insert / delete
- Equality selection은 **정확히 하나만 매칭**
- Heap File:
  - Insert는 **항상 파일 끝에 append**
- Sorted File:
  - **Packed**: 삭제 후 파일을 압축(빈칸 없이 당김)
  - search key 기준으로 정렬되어 있음

### Extra Challenge *(p.10)*
- 슬라이드를 이해하고 나면 … 이 가정들을 전부 의심해 보고 다시 분석해 볼 것
- 시험 공부와 아이디어 생성에 좋은 연습

## 5. 예제: Heap File & Sorted File *(p.11)*

설명을 위해 레코드는 그냥 정수로 둔다.

| 파일 | Block 1 | Block 2 | Block 3 | Block 4 | Block 5 |
|---|---|---|---|---|---|
| Heap File | 2, 5 | 1, 6 | 4, 7 | 3, 10 | 8, 9 |
| Sorted File | 1, 2 | 3, 4 | 5, 6 | 7, 8 | 9, 10 |

- B = 5 (데이터 블록 수)
- R = 2 (블록당 레코드 수)
- D = 5ms (블록 하나 읽기/쓰기 평균 시간)

## 6. 연산별 비용 *(p.12~33)*

채워 나갈 표 *(p.12)*: Scan all records / Equality Search / Range Search / Insert / Delete × Heap File / Sorted File

### 6-1. Scan All Records *(p.12~14)*
- *(p.13)* 질문: 건드리는 페이지 수는? 레코드를 읽는 시간은?
- 두 파일 모두 **모든 블록을 다 읽어야** 함 → B개 페이지
- *(p.14)* 결과: Heap **B·D**, Sorted **B·D**

### 6-2. Equality Search *(p.15~20)*

#### Find Key 8: Heap File *(p.16)*
- 순서가 없으므로 앞에서부터 차례로 찾다가 발견하면 멈춤
- **P(i)**: 키가 i번째 페이지에 있을 확률 = 1/B
- **T(i)**: 키가 i번째 페이지에 있을 때 건드리는 페이지 수 = i
- 기대 페이지 수 = $\sum_{i=1}^{B} T(i)\,P(i) = \sum_{i=1}^{B} \frac{i}{B} = \frac{B+1}{2} \approx \frac{B}{2}$
- 평균적으로 **약 B/2** 페이지

#### Find Key 8: Sorted File *(p.17)*
- 정렬되어 있으므로 **binary search** 사용
- Worst-case: binary search에서 건드리는 페이지 수 = **log₂B**
- Average-case: 이것도 log₂B일까? → 다음 슬라이드에서 계산

#### Average Case Binary Search *(p.18~19)*
- 기대 읽기 횟수(Expected Number of Reads, B=15 트리 예시): $1\cdot\frac{1}{B} + 2\cdot\frac{2}{B} + 3\cdot\frac{4}{B} + 4\cdot\frac{8}{B}$
- 그림 *(p.19)*: 이진 탐색 트리의 레벨별로
  - 1 IO로 끝나는 페이지: 1개 (루트)
  - 2 IOs: 2개
  - 3 IOs: 4개
  - 4 IOs: 8개 → 페이지의 절반 가까이가 가장 깊은 레벨에 있음
- 일반화: $\sum_{i=1}^{\log_2 B} i\,\frac{2^{i-1}}{B} = \frac{1}{B}\sum_{i=1}^{\log_2 B} i\,2^{i-1} = \log_2 B - \frac{B-1}{B}$
- 즉 평균도 **log₂B에서 1 정도 작을 뿐** → 비용표에는 그냥 log₂B로 씀

#### 결과 *(p.20)*
- Heap **0.5·B·D**, Sorted **(log₂B)·D**

### 6-3. Range Search *(p.21~24)*

#### Find Keys Between 7 and 9: Heap File *(p.22)*
- **항상 모든 블록을 건드림. 왜?** → 순서가 없어서 범위에 속하는 레코드가 어느 블록에든 있을 수 있음 (equality와 달리 하나 찾았다고 멈출 수 없음)

#### Comparison *(p.23)*
- Heap File: 범위 시작을 찾는 것 자체가 의미 없음 → 전체 scan
- Sorted File:
  1. 범위 시작(7)을 **binary search**로 찾음
  2. 거기서부터 **오른쪽으로 scan** (범위 끝을 넘으면 멈춤)

#### 결과 *(p.24)*
- Heap **B·D**, Sorted **((log₂B) + pages)·D**
  - pages = 범위에 해당하는 레코드가 들어 있는 페이지 수

### 6-4. Insert *(p.25~29)*

#### Insert 4.5: Heap File *(p.26)*
- 파일 끝에 붙임: `2,5 | 1,6 | 4,7 | 3,10 | 8,9 | 4.5,_`
- Cost = **2·D**
- **왜 2?** → 마지막 페이지를 **읽고(1)**, append한 뒤 **쓰기(1)**

#### Insert 4.5: Heap vs Sorted *(p.27~28)*
- Heap File: 마지막 페이지 읽기, append, 쓰기 → Cost = 2·D
- Sorted File:
  1. 레코드가 들어갈 위치를 찾음 → Cost = log₂B·D
  2. *(p.28)* 삽입하고 **파일의 나머지를 뒤로 한 칸씩 shift**
     - 전: `1,2 | 3,4 | 5,6 | 7,8 | 9,10`
     - 후: `1,2 | 3,4 | 4.5,5 | 6,7 | 8,9 | 10,_`
  - shift 비용: 평균적으로 파일의 절반(B/2 페이지)을 **읽고 + 쓰기** → 2·(B/2) = B

#### 결과 *(p.29)*
- Heap **2·D**, Sorted **((log₂B) + B)·D**

### 6-5. Delete *(p.30~33)*

#### Delete 4.5: Heap File *(p.31)*
- 레코드를 찾는 평균 비용: **B/2 읽기** (equality search와 동일)
- 페이지에서 레코드 삭제
- Cost = **(B/2 + 1)·D**
- **왜 +1?** → 삭제한 페이지를 디스크에 **다시 쓰기(write)** 1번

#### Delete 4.5: Heap vs Sorted *(p.32~33)*
- Heap File: 평균 (B/2 + 1)·D (그림: 마지막 블록 `4.5,_`가 사라짐)
- Sorted File:
  1. 레코드 위치 찾기: log₂B
  2. 페이지에서 레코드 삭제 → **빈칸(Gap)** 생김: `1,2 | 3,4 | _,5 | 6,7 | 8,9 | 10,_`
  3. *(p.33)* packed 가정이므로 **나머지를 한 레코드씩 앞으로 shift**: 2·(B/2)
     - 결과: `1,2 | 3,4 | 5,6 | 7,8 | 9,10`

## 7. 최종 비용표 *(p.34~35)*

| 연산 | Heap File | Sorted File |
|---|---|---|
| Scan all records | B·D | B·D |
| Equality Search | 0.5·B·D | (log₂B)·D |
| Range Search | B·D | ((log₂B) + pages)·D |
| Insert | 2·D | ((log₂B) + B)·D |
| Delete | (0.5·B + 1)·D | ((log₂B) + B)·D |

- B: 데이터 블록 수 / R: 블록당 레코드 수 / D: 디스크 블록 읽기/쓰기 평균 시간
- 정리: Heap은 **insert가 싸고 검색이 비쌈**, Sorted는 **검색(equality/range)이 싸고 insert/delete가 비쌈**
- *(p.35)* **더 잘할 수 있을까? → Indexes!**

---

## 수업에서 다룬 섹션

1. DBMS 아키텍처에서의 위치
2. Heap File 복습과 파일 조직 대안
3. 큰 질문과 목표
4. 비용 모델과 가정
5. 예제: Heap File & Sorted File
6. 연산별 비용 (Scan, Equality Search, Range Search, Insert, Delete)
7. 최종 비용표와 Index로의 연결
