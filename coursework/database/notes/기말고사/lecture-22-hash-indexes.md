# Lecture 22: Hash-Based Indexes

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

*Database Systems & its Applications — Hash-Based Indexes (R & G - Chapter 11)*

아래 `p.N`은 PDF 페이지 순서 기준(슬라이드에 쪽번호가 인쇄돼 있지 않음).
구성: **① 도입 → ② Static Hashing → ③ Extendible Hashing → ④ Linear Hashing → ⑤ LH와 EH의 관계 → ⑥ 비용 분석(가정·비용표·Big-O) → ⑦ Summary**

## 1. Introduction *(p.2)*

- 모든 인덱스와 마찬가지로, data entry **k\***의 3가지 대안:
  - **Alt (1)**: 키 값 k를 가진 **데이터 레코드 자체**
  - **Alt (2)**: `<k, 검색 키 값이 k인 데이터 레코드의 rid>`
  - **Alt (3)**: `<k, 검색 키가 k인 데이터 레코드들의 rid 리스트>`
  - 이 선택은 인덱싱 기법과 **직교(orthogonal)** — 어떤 인덱스 기법을 쓰든 독립적으로 고를 수 있음
- Hash 기반 인덱스는 **equality selection에 최적**. **Range search는 지원 불가**
- **Static** / **Dynamic** hashing 기법이 있음. 트레이드오프는 **ISAM vs. B+ tree**와 비슷함

## 2. Static Hashing *(p.3~4)*

### 구조 *(p.3)*
- **Primary page 수가 고정**: 순차적으로 할당되고, 절대 해제(de-allocate)되지 않음. 필요하면 **overflow page**를 붙임
- **h(k) mod M** = 키 k인 data entry가 속하는 bucket (M = bucket 수)
- 그림: key → h → `h(key) mod N` → bucket 0 … N-1 (Primary bucket pages), 각 bucket 뒤에 Overflow pages가 체인으로 연결

### 해시 함수와 문제점 *(p.4)*
- Bucket은 **data entry**를 담음
- 해시 함수는 레코드 r의 **search key 필드**에 적용됨. 값을 **0 … M-1 범위에 고르게 분포**시켜야 함
  - **h(key) = (a \* key + b)** 가 보통 잘 동작함
  - a, b는 상수. h를 튜닝하는 방법은 많이 알려져 있음
- **긴 overflow chain**이 생기면 성능이 저하됨
  - 이 문제를 고치는 **동적(dynamic) 기법**: **Extendible Hashing**, **Linear Hashing**

## 3. Extendible Hashing *(p.5~10)*

### 아이디어 *(p.5)*
- 상황: bucket(primary page)이 가득 참. **bucket 수를 2배로 늘려 파일을 재구성**하면?
  - 모든 페이지를 읽고 쓰는 건 **비쌈!**
- **Idea**: **bucket을 가리키는 포인터들의 directory**를 사용하고, **directory를 2배로** 늘려서 bucket 수를 2배로 만들되, **overflow 난 bucket 하나만 split**
  - Directory는 파일보다 훨씬 작으므로 2배로 늘리는 게 훨씬 쌈. data entry 페이지는 **딱 하나만 split**됨. **Overflow page 없음!**
  - 핵심 트릭은 **해시 함수를 어떻게 조정하느냐**에 있음

### Example *(p.6)*
- Directory는 크기 4인 배열 (GLOBAL DEPTH = 2, 각 bucket의 LOCAL DEPTH = 2)
- r의 bucket을 찾으려면 h(r)의 **마지막 `global depth`개 비트**를 봄. r을 h(r)로 표기
  - h(r) = 5 = 이진수 **101** → **01**이 가리키는 bucket에 있음
- 초기 상태:

| Directory | Bucket | Local depth | 내용 |
|---|---|---|---|
| 00 | A | 2 | 4\* 12\* 32\* 16\* |
| 01 | B | 2 | 1\* 5\* 21\* 13\* |
| 10 | C | 2 | 10\* |
| 11 | D | 2 | 15\* 7\* 19\* |

- **Insert**: bucket이 가득 차면 **split** (새 페이지 할당, 재분배)
- 필요하면 **directory를 2배로**. (뒤에서 보듯 bucket split이 항상 doubling을 요구하지는 않음. split되는 bucket의 **global depth와 local depth를 비교**하면 알 수 있음)

### Insert h(r)=20 (00010100) — Doubling 발생 *(p.7)*
- 20의 마지막 2비트 = 00 → Bucket A인데 가득 참 (4 12 32 16) → split
- Split 후 (doubling 전): Bucket A = 32\* 16\*, **Bucket A2** = 4\* 12\* 20\* (A의 **`split image`**), A·A2의 local depth = 3
- A의 local depth(2) = global depth(2)였으므로 → **directory doubling**: GLOBAL DEPTH = 3, directory 000~111
- Doubling 후:

| Directory | Bucket | Local depth | 내용 |
|---|---|---|---|
| 000 | A | 3 | 32\* 16\* |
| 001, 101 | B | 2 | 1\* 5\* 21\* 13\* |
| 010, 110 | C | 2 | 10\* |
| 011, 111 | D | 2 | 15\* 7\* 19\* |
| 100 | A2 | 3 | 4\* 12\* 20\* |

### Points to Note *(p.8)*
- 20 = 이진수 10100. **마지막 2비트(00)**로는 r이 A 또는 A2에 속한다는 것만 알 수 있음. 어느 쪽인지 알려면 **마지막 3비트** 필요
  - **Global depth** (directory): 어떤 entry가 어느 bucket에 속하는지 알기 위해 필요한 **최대 비트 수**
  - **Local depth** (bucket): 어떤 entry가 **이 bucket에 속하는지 판단하는 데 쓰는 비트 수**
- **언제 bucket split이 directory doubling을 일으키나?**
  - Insert 전에 bucket의 **local depth = global depth**인 경우. Insert로 local depth가 global depth보다 커지게 되면 → directory를 **복사해서 2배로** 만들고, split image 페이지를 가리키는 포인터를 **'고침(fix)'**
  - (**최하위 비트(least significant bits)**를 쓰기 때문에 directory를 복사만으로 효율적으로 doubling 가능!)

### Directory Doubling: 왜 least significant bits? *(p.9)*
- 이유: **복사(copying)만으로 doubling 가능**
- 예: 6 = 110
  - **Least Significant** 방식: depth 1 → `0`에 6\*, depth 2 → `10`에 6\*, depth 3 → `110`에 6\*
    - directory 순서: `00, 01, 10, 11` → `000, 001, 010, 011, 100, 101, 110, 111`
    - 새 비트가 **앞(상위)에 붙으므로** 아래 절반이 위 절반의 **그대로 복사본** (000~011 다음에 100~111이 같은 순서로 반복)
  - **Most Significant** 방식: depth 1 → `1`에 6\*, depth 2 → `11`에 6\*, depth 3 → `011`(뒤집힌 순서 기준)에 6\*
    - directory 순서: `00, 10, 01, 11` → `000, 100, 010, 110, 001, 101, 011, 111`
    - 새 비트가 뒤에 붙어 각 원소가 **끼워 넣기(interleave)** 형태로 늘어나야 해서 단순 복사로는 안 됨

### Comments on Extendible Hashing *(p.10)*
- Directory가 **메모리에 들어가면** equality search는 **디스크 접근 1번**, 아니면 **2번**
  - 예: 100MB 파일, 레코드당 100 bytes, 4K 페이지 → 1,000,000개 레코드(data entry로서), directory 원소 25,000개 → directory가 메모리에 들어갈 가능성 높음
  - Directory는 **급격하게(in spurts)** 커지며, 해시 값 분포가 **skewed**면 directory가 커질 수 있음
  - **같은 해시 값을 가진 entry가 여러 개**면 문제가 됨! (아무리 split해도 분리 안 됨)
- **Delete**: data entry를 지워서 bucket이 비면, **`split image`와 merge** 가능. 모든 directory 원소가 자기 split image와 **같은 bucket을 가리키면** directory를 **절반으로** 줄일 수 있음

## 4. Linear Hashing *(p.11~16)*

### 개념 *(p.11)*
- Extendible Hashing의 대안인 또 다른 **dynamic hashing** 기법
- LH는 **directory 없이** 긴 overflow chain 문제를 처리하고, **중복(duplicates)도 처리**함
- **Idea**: 해시 함수 가족 **h₀, h₁, h₂, …** 사용
  - **hᵢ(key) = h(key) mod (2ⁱN)**, N = 초기 bucket 수
  - h는 어떤 해시 함수 (범위가 0 ~ N-1이 아님)
  - 어떤 d₀에 대해 **N = 2^d₀** 이면, hᵢ는 h를 적용한 뒤 **마지막 dᵢ 비트**를 보는 것과 같음. 여기서 **dᵢ = d₀ + i**
  - **hᵢ₊₁은 hᵢ의 범위를 2배**로 늘림 (directory doubling과 유사)

### Linear Hashing (Contd.) — Round와 Search *(p.12)*
- LH는 **overflow page를 쓰고**, split할 bucket을 **round-robin**으로 골라서 directory를 피함
  - Split은 **'round'** 단위로 진행. **Round R의 초기 bucket N_R개가 모두 split되면** round 종료
    - Bucket **0 ~ Next-1**: 이미 split됨 / **Next ~ N_R**: 아직 split 안 됨
  - 현재 round 번호 = **Level**
  - **Search**: data entry r의 bucket을 찾으려면 **h_Level(r)** 계산:
    - h_Level(r)이 **`Next ~ N_R`** 범위면 → r은 **그 bucket**에 속함
    - 아니면 → r은 bucket **h_Level(r)** 또는 **h_Level(r) + N_R** 중 하나 → **h_Level+1(r)**을 적용해서 판단

### Overview of LH File *(p.13)*
- **Round 중간** 상태의 그림:
  - 위쪽: **이번 round에 split된 bucket들** (0 ~ Next-1). h_Level(search key)가 이 범위면 **h_Level+1(search key)**로 `split image` bucket인지 판단해야 함
  - **Next**: 다음에 split될 bucket
  - 가운데까지: **이번 round 시작 시점에 존재하던 bucket들** = **h_Level의 범위**
  - 아래쪽: **`split image` bucket들** — 이번 round에 다른 bucket을 split하면서 생성된 것들

### Insert *(p.14)*
- **Insert**: h_Level / h_Level+1을 적용해 bucket을 찾음:
  - 넣을 bucket이 **가득 차면**:
    - **Overflow page를 추가**하고 data entry 삽입
    - **(경우에 따라) Next bucket을 split**하고 **Next 증가**
- Split을 **'트리거'하는 기준은 아무거나** 고를 수 있음
- Bucket이 round-robin으로 split되므로 **긴 overflow chain이 생기지 않음!**
- Extendible Hashing의 directory doubling과 유사함. 해시 함수 전환은 **보는 비트 수를 늘리는 방식에 암묵적으로** 들어 있음

### Example of Linear Hashing *(p.15)*
- **Split 시 h_Level+1을 써서 entry를 재분배**
- 초기 상태 (Level=0, N=4, Next=0). h₁ 열은 설명용일 뿐(the actual contents는 h₀ 기준 파일):

| h₁ | h₀ | Primary pages |
|---|---|---|
| 000 | 00 | 32\* 44\* 36\* |
| 001 | 01 | 9\* 25\* 5\* (h(r)=5인 data entry r) |
| 010 | 10 | 14\* 18\* 10\* 30\* |
| 011 | 11 | 31\* 35\* 7\* 11\* |

- **43\* 삽입** (43 = 101011, h₀ = 11) → bucket 11이 가득 참 → **overflow page에 43\*** 추가 → split 트리거 → **Next=0인 bucket 00을 split** (bucket 11이 아니라 Next를 split!)
  - h₁로 재분배: 32 (100000 → 000) 는 bucket 000에 남고, 44 (101100 → 100), 36 (100100 → 100)은 새 bucket **100**으로
  - Next = 1
- 결과 (Level=0):

| h₁ | h₀ | Primary pages | Overflow pages |
|---|---|---|---|
| 000 | 00 | 32\* | |
| 001 | 01 | 9\* 25\* 5\* ← Next=1 | |
| 010 | 10 | 14\* 18\* 10\* 30\* | |
| 011 | 11 | 31\* 35\* 7\* 11\* | 43\* |
| 100 | 00 | 44\* 36\* | |

### Example: End of a Round *(p.16)*
- 왼쪽 (Level=0, **Next=3**): bucket 0~2는 이미 split됨

| h₁ | h₀ | Primary pages | Overflow pages |
|---|---|---|---|
| 000 | 00 | 32\* | |
| 001 | 01 | 9\* 25\* | |
| 010 | 10 | 66\* 18\* 10\* 34\* | |
| 011 | 11 | 31\* 35\* 7\* 11\* ← Next=3 | 43\* |
| 100 | 00 | 44\* 36\* | |
| 101 | 01 | 5\* 37\* 29\* | |
| 110 | 10 | 14\* 30\* 22\* | |

- (두 그림을 비교해서 해석한 과정) **50\* 삽입** (50 = 110010, h₀ = 10) → bucket 10이 가득 참 → overflow page에 50\* 추가 → **Next=3인 bucket 11 split** → h₁로 재분배: 43 (101011 → 011), 35 (100011 → 011), 11 (001011 → 011)은 011에, 31 (011111 → 111), 7 (000111 → 111)은 새 bucket **111**로
- 초기 bucket 4개가 모두 split됨 → **round 종료** → **Level=1, Next=0**
- 오른쪽 (Level=1, Next=0):

| h₁ | h₀ | Primary pages | Overflow pages |
|---|---|---|---|
| 000 | 00 | 32\* ← Next=0 | |
| 001 | 01 | 9\* 25\* | |
| 010 | 10 | 66\* 18\* 10\* 34\* | 50\* |
| 011 | 11 | 43\* 35\* 11\* | |
| 100 | 00 | 44\* 36\* | |
| 101 | 01 | 5\* 37\* 29\* | |
| 110 | 10 | 14\* 30\* 22\* | |
| 111 | 11 | 31\* 7\* | |

- (슬라이드 오른쪽 그림에는 101의 h₀가 `11`로 적혀 있는데, 101의 마지막 2비트는 `01`이므로 오타로 보임)

## 5. LH Described as a Variant of EH *(p.17)*

- 두 기법은 사실 **꽤 비슷함**:
  - **Directory 원소가 N개**인 EH 인덱스로 시작
  - **Overflow page를 쓰고**, bucket을 **round-robin**으로 split
  - 첫 split은 **bucket 0**에서 일어남 (이 시점에 directory가 2배가 됐다고 상상)
    - 그런데 원소 **<1, N+1>, <2, N+2>, …**는 같은 bucket을 가리킴. 따라서 지금은 0과 달라지는 **directory 원소 N만** 만들면 됨
    - Bucket 1이 split되면 directory 원소 **N+1**을 만들고, 이런 식으로 계속
- 그래서 directory가 **점진적으로(gradually) 2배**가 될 수 있음. 또 primary bucket page는 **순서대로 생성**됨. 만약 이것들이 **순차적으로 할당**되기도 한다면 (i번째를 찾기 쉬움) **directory가 사실 필요 없음!** → **Voila, LH**

## 6. 비용 분석 *(p.18~20)*

### Assumptions in Our Analysis *(p.18)*
- **Heap Files**:
  - key에 대한 equality selection, **정확히 1개 매치**
- **Sorted Files**:
  - 삭제 후 파일을 **압축(compacted)**
- **Indexes**:
  - **Alt (2)**: index data entry 크기 = **레코드 크기의 10%**
  - **Tree**:
    - **Clustered**인 경우, sorted file **67% occupancy** (전형적)
      - → data file 크기 = **1.5·B**, leaf page 수 = 0.1·1.5·B = **0.15·B**
    - **Unclustered**인 경우, heap file **100% occupancy** (전형적)
      - → data file 크기 = **B**, leaf page 수 = **0.1·B**
  - **Hash**: **overflow bucket 없음**
    - **80% page occupancy** → 페이지 수 = 1.25·0.1·B = **0.125·B**

### Cost of Operations *(p.19)*

| 연산 | Heap File | Sorted File | Clustered Tree Index | Unclustered Tree Index | Hash Index |
|---|---|---|---|---|---|
| Scan all records | B·D | B·D | 1.5·B·D (File Scan) | B·D (File Scan) 또는 B·D·(0.1+R) | B·D (File Scan) 또는 B·D·(0.125+R) |
| Equality Search | 0.5·B·D | (log₂B)·D | (log_F(0.15·B) + 1)·D | (log_F(0.1·B) + 1)·D | 2·D |
| Range Search | B·D | ((log₂B) + pages)·D | ((log_F(0.15·B)) + pages)·D | ((log_F(0.1·B)) + pages·R)·D | B·D (File Scan) |
| Insert | 2·D | ((log₂B) + B)·D | ((log_F(0.15·B)) + 2)·D | ((log_F(0.1·B)) + 2)·D | 3·D |
| Delete | (0.5·B + 1)·D | ((log₂B) + B)·D | ((log_F(0.15·B)) + 2)·D | ((log_F(0.1·B)) + 2)·D | 3·D |

- **B**: 데이터 블록 수 / **R**: 블록당 레코드 수 / **D**: 디스크 블록 하나 읽기/쓰기 평균 시간
- Hash Index 열 읽는 법:
  - Equality 2·D = 인덱스 bucket 페이지 1번 + 데이터 페이지 1번
  - Insert/Delete 3·D = 인덱스 페이지 읽기 + 쓰기, 데이터 페이지 쓰기
  - Range search는 해시로 못 하므로 **File Scan**
  - Scan all records를 인덱스로 하면 0.125·B개 인덱스 페이지 + 레코드마다 데이터 페이지 1번(B·R) → B·D·(0.125 + R)

### Cost of Operations in Big-O Notation *(p.20)*

| 연산 | Heap File | Sorted File | Clustered Tree Index | Unclustered Tree Index | Hash Index |
|---|---|---|---|---|---|
| Scan all records | O(B) | O(B) | O(B) | O(B) | O(B) |
| Equality Search | O(B) | O(log₂B) | O(log_F B) | O(log_F B) | **O(1)** |
| Range Search | O(B) | O(log₂B + pages) | O(log_F B + pages) | O(log_F B + pages·R) | O(B) |
| Insert | O(1) | O(B) | O(log_F B) | O(log_F B) | **O(1)** |
| Delete | O(B) | O(B) | O(log_F B) | O(log_F B) | **O(1)** |

- B: 데이터 블록 수 / R: 블록당 레코드 수 / D: 디스크 블록 읽기/쓰기 평균 시간(고정)

## 7. Summary *(p.21~22)*

### Summary *(p.21)*
- Hash 기반 인덱스: **equality search에 최적**, **range search 지원 불가**
- **Static Hashing**은 긴 overflow chain을 유발할 수 있음
- **Extendible Hashing**은 새 data entry가 들어갈 bucket이 가득 차면 **그 bucket을 split**해서 overflow page를 피함 (**중복은 overflow page가 필요할 수 있음**)
  - Bucket을 추적하는 **directory**가 있고, 주기적으로 2배가 됨
  - **Skewed 데이터**면 커질 수 있음. 메인 메모리에 안 들어가면 **추가 I/O** 발생

### Summary (Contd.) *(p.22)*
- **Linear Hashing**은 bucket을 **round-robin으로 split**하고 **overflow page를 써서** directory를 피함
  - Overflow page는 **길어지지 않을 가능성이 높음**
  - **중복을 쉽게 처리**
  - Split이 **'dense'한 데이터 영역에 집중되지 않으므로**, 공간 활용도가 Extendible Hashing보다 **낮을 수 있음**
    - Split 트리거 기준을 튜닝해서 **chain을 약간 길게 하는 대신 공간 활용도를 높이는** 트레이드오프 가능
- Hash 기반 인덱스에서 **skewed 데이터 분포**란: data entry들의 **해시 값**이 균등하게 분포하지 않는 것! (키 값 자체가 아니라 해시 값 기준)

---

## 수업에서 다룬 섹션

1. Introduction (data entry 3가지 형태, equality 전용, data entry와 bucket)
2. Static Hashing (구조, 해시 함수, overflow chain 문제)
3. Extendible Hashing (아이디어·구조·검색, 삽입과 directory doubling)
4. Global/Local depth, doubling 조건, LSB를 쓰는 이유
5. Extendible Hashing 정리 (디스크 접근 횟수, skew, 중복, delete)
6. Linear Hashing (해시 함수 가족, round, Next, 검색)
7. Linear Hashing 삽입 (43\* 삽입, 50\* 삽입과 round 종료)
8. LH를 EH의 변형으로 보기
9. 비용 분석 (가정, 비용표, Big-O)
10. Summary (LH 공간 활용도, skew의 의미)
