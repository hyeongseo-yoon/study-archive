# Lecture 21: Tree Indexes

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

*Database Systems & its Applications — Tree Indexes (R & G - Chapter 10)*

아래 `p.N`은 PDF 페이지 순서 기준(슬라이드에 쪽번호가 인쇄돼 있지 않음).
구성: **① Heap File 복습과 인덱스의 필요성 → ② Index 정의 → ③ 고 fan-out 탐색 트리 만들기(ISAM) → ④ B+ Tree 구조·규모·탐색 → ⑤ B+ Tree 삽입(split) → ⑥ B+ Tree 삭제 → ⑦ Bulk Loading → ⑧ 리프 노드 3가지 대안(Alt 1/2/3) → ⑨ Clustered vs. Unclustered → ⑩ Query Support(composite search key) → ⑪ 가변 길이 키 → ⑫ B+ Tree 비용 모델 → ⑬ 요약**

## 1. 동기: Heap File에서 값으로 찾기 *(p.2~4)*

### Reminder on Heap Files *(p.2)*
- Heap File의 두 가지 접근 API
  - **fetch by recordId** (pageId, slotId)
  - **scan** (어떤 페이지부터 시작해서 훑기)
- 그림: Header Page(DIRECTORY)가 Page 1~6 … 을 가리킴

### Wouldn't it be nice… *(p.3)*
- **값으로(by value)** 찾을 수 있다면 좋지 않을까?
- **선언적(Declarative) 접근 API** 쪽으로
- 그런데 … **효율**은?
- 인용: "If you don't find it in the index, look very carefully through the entire catalog." — Sears, Roebuck, and Co., Consumers' Guide, 1897

### We've seen this before *(p.4)*
- **RAM 안의** 자료구조:
  - 탐색 트리(Binary, AVL, Red-Black, …)
  - 해시 테이블
- 필요한 것: **디스크 기반 자료구조**
  - **"paginated"**: 디스크 페이지들로 구성된 자료구조

## 2. Index 정의 *(p.5)*

**Index**: search key로 data entry를 빠르게 찾을 수 있게 해 주는 자료구조
- **Lookup**: 여러 종류의 연산을 지원할 수 있음
  - Equality, 1-d range, 2-d region, …
- **Search Key**: 릴레이션 컬럼의 아무 부분집합
  - **유일할 필요 없음** — 예: (firstname) 또는 (firstname, lastname)
- **Data Entries**: 인덱스에 저장되는 항목
  - 오늘은 **(k, recordId) 쌍**으로 가정 … Heap File 레코드를 가리키는 포인터!
  - 나중에 일반화하기 쉬움
- **종류**: B+-Tree, Hash, R-Tree, GiST, ...
- **Modification**: 빠른 insert / delete도 지원하고 싶음

## 3. 고 fan-out 탐색 트리 만들기 *(p.6~17)*

### Simple Idea? — Heap File 정렬 *(p.6)*
- 입력 Heap File: `[3,4,5] [1,2,7] [8,6,9] [10,_,_]`
- **Heap File을 정렬하고 빈 공간을 좀 남겨 둠**
  - `[1,2,_] [3,4,_] [5,6,_] [7,8,_] [9,10,_]`
  - 페이지가 **논리 순서대로 물리적으로 저장**됨(순차 접근)
  - 페이지를 잇는 "next" 포인터가 필요할까?
    - **No.** 페이지가 물리적으로 논리 순서대로 정렬되어 있으니까

### Step 2: 이 위에 인덱스 구조 만들기 *(p.7)*
- 그냥 Heap File에 binary search 하면 안 되나?
  - **Fan-out이 2 → 트리가 깊음 → I/O가 많음**
  - 탐색 중에 키 하나 읽으려고 **레코드 전체를 읽어야 함**

### Build a high fan-out search tree *(p.8~11)*
- 단순하게 시작: **정렬된 (key, page id) 파일**
  - 레코드 데이터는 없음
  - 키 파일에서 binary search → 더 나음!
  - 잊은 것: **페이지 단위로 나눠야 함!** *(p.8~9)*
    - 키 파일: `1 3 5 | 7 9` (페이지 경계로 쪼개짐) → 각 키가 데이터 페이지 `[1,2,_] [3,4,_] [5,6,_] [7,8,_] [9,10,_]`를 가리킴
  - 복잡도? *(p.10)*
  - 복잡도: **여전히 binary search**, 대상 크기는 `#Pages / (한 페이지에 들어가는 <key, ptr> 쌍 수)` *(p.11)*

### 키 파일을 재귀적으로 인덱싱 *(p.12)*
- **Recursively "index" key file**
- **Key Invariant**:
  - 노드 `[…, (KL, PL), (KR, PR), ...]` → **KL <= K < KR 범위의 모든 튜플은 PL 서브트리에 있음**
- 그림: 루트 `1 7` → `1 3 5` / `7 9` → 데이터 페이지

### Search a high fan-out search tree *(p.13)*
- 5를 찾으려면?
  - 루트부터 **각 노드(페이지)에서 binary search**
  - 포인터를 따라 다음 레벨로
- 복잡도: **O(log_F(#pages))**

### Questions to ponder *(p.14)*
1. 인덱스의 실생활 비유는?
2. 왜 paginated 인덱스가 파일에 대한 binary search보다 효율적인가?
3. 인덱스 노드의 fanout이 F이면, 값 하나를 찾는 탐색 시간은?

### Left Key Optimization? *(p.15)*
- 최적화: **가장 왼쪽 키가 꼭 필요할까?**
  - 그림: `1 7`의 1, `1 3 5`의 1처럼 맨 왼쪽 키는 불필요 → 다음 슬라이드부터 제거된 형태(`7`, `3 5`, `9`)

### Disk layout *(p.16)*
- **Indexed File** = **Data Pages** + **Index Pages**
- 데이터 페이지 `[1,2,_] [3,4,_] … [9,10,_]`가 먼저 순차 배치되고, 인덱스 페이지(`7`, `3 5`, `9`)가 따로 있음

### Status Check — ISAM *(p.17)*
- 목표 점검:
  - Sequential scan?
  - High Fan-out?
  - Static? …
- 이 구조가 **ISAM (Indexed Sequential Access Method)** — 초기 IBM 인덱싱 기술

## 4. ISAM 삽입과 한계 *(p.18~24)*

### Insert 11 *(p.18~19)*
- 위치 찾기(Find location)
- Heap 페이지에 넣기(Place in heap-page)
  - 페이지를 재정렬 … → `[9,10,11]`

### Insert 12 *(p.20)*
- 위치 찾기 → Heap 페이지에 넣기
- 필요하면 **Overflow page 추가** → `[9,10,11]` 뒤에 Overflow Page `[12,_,_]`가 체인으로 붙음

### Recap *(p.21)*
- Data entry가 **정렬된 heap file**에 있음
- **고 fan-out 정적(static) 트리 인덱스**
- 빠른 탐색 + 좋은 locality
  - **아무것도 안 바뀐다는 가정 하에**
- 삽입은 **overflow page**로

### Quick Check: ISAM 점수 *(p.22~23)*
| 항목 | 평가 |
|---|---|
| 1-record lookup by search key | 👍 (overflow page가 없다면!) |
| Scan all records | 👍 |
| Scan a range of records by search key | 👍 (overflow page가 없다면!) |
| Balance after insertion | 👎 |

- Balance 👎 이유: **Overflow pages? Gimme a break** / **Degenerate case?** (한 곳에 몰아서 삽입하면 overflow chain이 길게 늘어진 퇴화 케이스)

### A Note of Caution *(p.24)*
- ISAM은 **구식 아이디어**
  - 1960년대 IBM이 도입
  - 보통 **B+ tree가 더 좋음**
    - 항상 그렇진 않음(나중에 다시 다룸)
- 하지만 출발점으로 좋음
  - B+ tree보다 단순하고, 많은 아이디어를 공유
- 결론
  - 이력서에 ISAM 자랑하지 말 것
  - ISAM과 B+ tree의 **tradeoff는 이해**할 것

## 5. B+ Tree 구조 *(p.25~30)*

### Enter the B+ Tree *(p.26)*
- **ISAM과 비슷**
  - 같은 내부 노드 구조
    - **<Key, Page Ptr> 쌍**, 같은 보장(Key Invariant)
  - 같은 탐색 루틴
- **Dynamic Tree Index**
  - **항상 균형(Always Balanced)**
  - 효율적인 삽입·삭제 지원
    - **리프가 아니라 루트에서 자람!**
  - 두 API 호출(insert/delete) 모두 비쌈
    - 신중하게 계획!
- **"+"의 의미**: **data entry를 리프에만 저장하는 B-tree**

### Example of a B+ Tree *(p.27)*
- 구조는 ISAM과 비슷
- **Occupancy Invariant**
  - 각 내부 노드는 최소한 부분적으로 차 있음:
    - **d <= #entries <= 2d**
    - **d: 트리의 order** (최대 fan-out = **2d + 1**)
  - 이 예시에서 d = **2**
  - 루트는? → **루트는 예외(Root is special)**
- 맨 아래 데이터 페이지는 **논리 순서대로 저장될 필요 없음**
  - **next / prev 포인터**로 연결
  - 왜 순차적이지 않나? → **데이터 페이지가 동적으로 할당되기 때문**
- 그림:
  - Root(Page 1): `17`
  - Page 4: `5 13` / Page 6: `24 30`
  - 리프: Page 2 `2* 3*`, Page 3 `5* 7* 8*`, Page 5 `14* 16*`, Page 7 `19* 20* 22*`, Page 8 `24* 27* 29*`, Page 9 `33* 34* 38* 39*`

### B+ Trees and Scale *(p.28~29)*
- 높이 2짜리 B+ tree는 얼마나 클까?
  - d = 2 → Fan-out = 2d + 1 = **5**
  - (리프당 4개 레코드)
  - Height 1: 5 × 4 = **20** Records
  - Height 2: 5² × 4 = **100** Records
  - Height 3: 5³ × 4 = **625** Records

### B+ Trees in Practice *(p.30)*
- 일반적인 order: **1600**, 일반적인 fill-factor: **67%**
  - 평균 fan-out = **2144**
  - (128 Kbytes 페이지, 레코드당 40 Bytes 가정)
- 일반적인 용량에서
  - Height 1: 2144² = **4,596,736** records
  - Height 2: 2144³ = **9,855,401,984** records
- **상위 레벨은 buffer pool에 올려 둘 수 있는 경우가 많음**
  - Level 1 = 1 page = 128 Kbytes
  - Level 2 = 2144 pages = 274.4 Mbytes
    - → **588.38 Gigabytes**의 리프(data entry) 페이지를 주소 지정 가능

### Searching the B+ Tree *(p.31~34)*
- ISAM과 같음
- key = 27 찾기
  - 각 노드에서 split 지점을 찾음(**각 페이지에서 binary search**)
  - 포인터 따라 다음 노드로
  - Root `17` → 27 ≥ 17이므로 오른쪽 `24 30` → 24 ≤ 27 < 30이므로 `24* 27* 29*` 리프
- **끝났나? (fetching records)** *(p.31~33)*
  - 아님 — 리프의 data entry는 (key, recordId)이므로, 실제 레코드는 **heap file 페이지**에서 가져와야 함
  - 그림(p.33): Heap 페이지 Page 1 `(20, Tim) (7, Dan)`, Page 2 `(5, Kay) (3, Jim)`, Page 3 `(27, Joe) (34, Kit)`, Page 4 `(1, Kim) (42, Hal)` — 27*은 Page 3의 `(27, Joe)`를 가리킴
- 삽입은? (준비됐나?) *(p.34)*

### Quick Check: B+ tree 점수 *(p.35~36)*
- 1-record lookup by search key / Scan all records … / Scan a range of records by search key / **Balance after insertion → "Let's see!"** (삽입 과정을 보고 판단)

## 6. B+ Tree 삽입 *(p.37~53)*

### Inserting 25* *(p.37~38)*
- 시작 트리: Root `13 17 24 30` / 리프 `2* 3* 5* 7*`, `14* 16*`, `19* 20* 22*`, `24* 27* 29*`, `33* 34* 38* 39*`
- 올바른 리프 찾기 → `24* 27* 29*`
- **리프에 자리가 있으면 그냥 추가**
  - **리프 페이지를 키로 정렬** → `24* 25* 27* 29*`

### Inserting 8* *(p.39~46)*
- 올바른 리프 찾기 → `2* 3* 5* 7*` (꽉 참) *(p.39)*
- **자리가 없으면 리프 split** *(p.40)*
- **엔트리를 고르게 재분배** → `2* 3*` / `5* 7* 8*` *(p.41)*
- **next/prev 포인터 수정** *(p.41)*
- **가운데 키를 copy up** → 5가 부모로 복사됨(리프 `5*`에도 그대로 남음) *(p.42)*
- **인덱스 노드를 재귀적으로 split** *(p.43~45)*
  - 루트 `13 17 24 30`에 5가 들어가야 하는데 꽉 참 → split
  - **오른쪽 d개 키 재분배** → `24 30` *(p.43)*
  - **가운데 키를 push up** → 17이 새 루트로 올라감(자식에는 안 남음) *(p.44~45)*
- 결과 *(p.46)*: Root `17` / `5 13`, `24 30` / 리프 `2* 3*`, `5* 7* 8*`, `14* 16*`, `19* 20* 22*`, `24* 25* 27* 29*`, `33* 34* 38* 39*`
- **불변식 확인(Check Invariants)**:
  - **Key Invariant**: Node[…, (KL, PL), …] → PL 서브트리의 모든 K에 대해 **KL <= K**
  - **Occupancy Invariant**: **d <= # entries <= 2d**

### Inserting a Data Entry into a B+ Tree (일반 절차) *(p.47)*
- 올바른 리프 L을 찾음
- data entry를 L에 넣음
  - L에 공간이 충분하면 **끝!**
  - 아니면 L을 split(**L과 새 노드 L2**)
    - 엔트리를 고르게 재분배, **가운데 키 copy up**
    - L2를 가리키는 index entry를 **L의 부모에 삽입**
- 이 과정은 **재귀적으로** 일어날 수 있음
  - 인덱스 노드 split: 고르게 재분배하되 **가운데 키를 push up** (리프 split과 대비)
- Split이 트리를 "키움"; **루트 split은 높이를 증가**시킴
  - 트리 성장: **넓어지거나, 맨 위에서 한 레벨 높아짐**

### Before and After Observations *(p.48)*
- Before: Root `13 17 24 30` → After: Root `17` / `5 13`, `24 30`
- **루트가 split되어 높이가 증가**
  - **리프가 아니라 루트에서 자람**
  - **루트에서 리프까지 모든 경로의 길이가 같음**
- Occupancy invariant 유지되나?
  - 루트 제외 모든 노드가 최소 반은 차 있음
  - **Yes!**
  - "증명"?

### Before Proof … Quick Check *(p.49)*
- B+ tree 점수 매기기(1-record lookup / Scan all / Range scan / Balance after insertion) → **Let's prove it…**

### Splitting a Leaf *(p.50)*
- 꽉 찬 리프(2d 엔트리)에서 시작 (d = 2)
  - 2d + 1번째 엔트리(8*) 추가 → `2* 3* 5* 7* 8*`
- **(d, d+1) 엔트리의 리프 두 개로 split** → `2* 3*` (d entries) / `5* 7* 8*` (d+1 entries)
  - 키를 부모로 **copy up** → `5`
- 왜 push가 아니라 copy인가?
  - **키에 값이 붙어 있음(5*)** — 리프의 5*는 실제 data entry라서 리프에서 없애면 안 됨
- **split 후에도 Occupancy invariant 유지**

### Splitting an interior node *(p.51~52)*
- 꽉 찬 내부 노드(2d 엔트리)에서 시작 (d = 2)
  - 2d + 1번째 엔트리 추가 → `13 17 24 30` + `5`
- **(d, d) 엔트리의 노드 두 개로 split** → `5 13` (d entries) / `24 30` (d entries)
  - 키를 부모로 **push up** → `17`
- 왜 copy가 아니라 push인가?
  - **라우팅 키는 자식에 필요 없음** (내부 노드 키는 길 안내용일 뿐 데이터가 아님)
- **split 후에도 Occupancy invariant 유지**

### Nice Animation Online *(p.53)*
- B+ Tree 애니메이션: https://www.cs.usfca.edu/~galles/visualization/BPlusTree.html
- 작은 차이 하나
  - 노드의 **가장 왼쪽 값을 삭제하면 부모의 index entry를 갱신**함
  - → **불필요한 추가 write** 발생

## 7. B+ Tree 삭제 *(p.54~57)*

### Deleting a Data Entry from a B+ Tree *(p.55~56)*
- 루트에서 시작해 엔트리가 있는 리프 L을 찾음
- 엔트리 삭제
  - L이 **최소 반 이상 차 있으면 끝!**
  - L의 엔트리가 **d-1개**뿐이면,
    - **재분배 시도**: sibling(L과 **같은 부모를 가진 인접 노드**)에서 빌려옴
    - 재분배 실패하면 **L과 sibling을 merge**
- merge가 일어났으면, **L의 부모에서 (L 또는 sibling을 가리키는) 엔트리를 삭제**해야 함
- merge는 **루트까지 전파되어 높이를 줄일 수 있음**
- 세부는 교과서 참고
- **실제로는**: 많은 시스템이 half-full 보장에 신경 쓰지 않음. 페이지가 서서히 비게 두고, **완전히 비면 트리에서 삭제하고 불균형 상태로 둠** *(p.56)*

### Questions to Ponder *(p.57)*
- 삽입 시에는 불변식을 보장하는데, 삭제 시에는 왜 안 하나?
- 삭제 시 재균형을 안 하면 어떤 보장을 줄 수 있나?
- 그게 얼마나 나쁜가?

## 8. Bulk Loading *(p.58~68)*

### 그냥 insert를 반복하면? *(p.59~60)*
- 큰 테이블에 인덱스를 만들고 싶다고 하자
- insert를 반복 호출하는 게 효율적일까? → **No … 왜?**
- **랜덤 순서**: `CLZARNDXEKFWIUB`, Order 2 *(p.59)*
  - **매번 리프를 탐색해야 함**
  - **랜덤 페이지 수정 → 캐시 효율 나쁨**
  - **리프와 노드가 대부분 반만 참**
- **정렬된 순서**: `ABCDEFIKLNRUWXZ`, Order 2 *(p.60)*
  - 여전히 **매번 리프를 탐색해야 함**
  - **트리의 오른쪽 가지만 수정 → 캐시 효율 좋음**
  - **리프는 여전히 반만 참**
- 직접 해보기: https://www.cs.usfca.edu/~galles/visualization/BPlusTree.html

### Smarter Bulk Loading a B+ Tree *(p.61~66)*
- **입력 레코드를 키로 정렬**: 1*, 2*, 3*, 4*, …
  - 좋은 디스크 기반 정렬 알고리즘은 곧 배움!
- **리프 페이지를 어떤 fill factor(예: ¾)까지 채움**
  - **부모가 꽉 찰 때까지 부모를 갱신** *(p.61)*
    - 그림: Root `4 7 10 13` / 리프 `1* 2* 3*`, `4* 5* 6*`, `7* 8* 9*`, `10* 11* 12*`, `13* 14* 15*`, `16* 17* 18*`
  - **부모를 split하고 sibling으로 복사해서 fill factor 달성** *(p.62)*
    - 16이 들어갈 자리가 없음 → `4 7 10 13` | `16`
  - **부모 split** *(p.63)*
    - 새 루트 `13` / `4 7 10`, `16`
    - **왼쪽 부분은 다시는 건드리지 않음(Never touched again)**
    - **오른쪽 끝 가지에서는 occupancy invariant가 성립하지 않음**에 주목
  - 계속 진행 *(p.64)*: Root `13` / `4 7 10`, `16 19 22 25` / 리프 … `19* 20* 21*`, `22* 23* 24*`, `25* 26* 27*`
  - 최종 *(p.66)*: Root `13 25` / `4 7 10`, `16 19 22`, `28` / 리프 1*~30*
- 효과 *(p.66)*
  - **데이터 페이지를 순차적으로 채움**
  - **단순한 I/O 패턴** — 대부분 순차적
  - **캐싱, prefetching에 유리**

### An Optimization (시험 범위 아님) *(p.65)*
- *This material was not covered in class and will not be on the exam.*
- 리프 노드가 B+-tree 파일에서 **촘촘하게 순차적**이길 원한다면? (즉 왼쪽부터 리프가 파일의 1, 2, … k 페이지에 위치)
- 방법:
  - heap 튜플을 정렬하면서 본 튜플 수 **R**을 셈
  - (key, recordId) 형태 data entry의 크기 **D** 계산
  - 블록 크기 **B**
  - 리프 레벨 페이지마다 오버헤드 공간 필요(페이지 헤더, next 포인터 등) → 상수 **ε**
  - 리프 레벨 저장에 **R·D/(B−ε)** 페이지 필요
- split으로 새 페이지를 만들 때:
  - 리프 페이지면: disk space manager에 **가장 낮은 번호의 빈 페이지** 요청
  - 내부 페이지면: **R·D/(B−ε)보다 큰** 가장 낮은 번호의 빈 페이지 요청
  - → 리프 레벨이 파일의 처음 R·D/(B−ε) 페이지를 차지
- 사실 별로 중요하지 않음
  - 그냥 가장 낮은 번호 빈 페이지를 계속 할당해도 리프는 순서대로 놓임 … 내부 노드 때문에 약간의 틈만 생김

### Summary of Bulk Loading *(p.67)*
- **Option 1: Multiple inserts**
  - 느림
  - 리프의 순차 저장을 보장하지 않음
- **Option 2: Bulk Loading**
  - 빌드 중 I/O가 적음 (왜?)
  - 리프가 **순차적으로 저장**됨(물론 링크도 됨)
  - 페이지의 **"fill factor"를 조절** 가능

### Bulk-loaded B+tree… Quick Check *(p.68)*
- Bulk-load한 B+ tree를 1-record lookup / Scan all records / Range scan / Balance after insertion 기준으로 점수 매기기

## 9. 요약 1: ISAM vs. B+ Tree *(p.69~70)*

### Summary *(p.69)*
- **ISAM은 정적 구조**
  - 리프 페이지만 수정됨; **overflow page 필요**
  - 데이터 크기·분포가 일정하지 않으면 **overflow chain이 성능을 떨어뜨림**
- **B+ Tree는 동적 구조**
  - insert/delete 후에도 **height-balanced**; **log_F N 비용**
  - **높은 fanout(F)** → 깊이가 3~4를 넘는 일이 드묾
  - 정렬 파일을 유지하는 것보다 거의 항상 나음
  - 평균적으로 약 **67% occupancy**
  - 보통 ISAM보다 선호됨; 성장에 유연하게 적응

### Summary *(p.70)*
- 큰 데이터셋에 B+ tree를 만들 때 **Bulk loading이 반복 insert보다 훨씬 빠를 수 있음**
- B+ tree는 **다재다능해서** 널리 쓰임
  - DBMS에서 가장 최적화된 컴포넌트 중 하나

## 10. 저장 계층과 연결: 리프 노드의 3가지 대안 *(p.71~77)*

### Overview *(p.71)*
- 지난 시간 B+ tree 소개
- 오늘:
  - B+ tree를 **데이터 페이지와 연결**
  - B+ tree를 구성하는 **여러 방법** 논의
  - 트리를 **쿼리에 사용**
  - 트리 연산의 **비용 계산**

### Connecting Back to the Storage Layer *(p.72)*
- 지금까지는 B+ tree가 heap file의 **정렬 안 된 페이지**를 가리키는 경우만 다룸
- 이게 유일한 방법은 아님
- 다음에 대한 여러 대안:
  - **리프 노드** (인덱스와 데이터 사이의 인터페이스)
  - **Heap file** (실제 데이터)

### Three basic alternatives for leaf nodes *(p.73)*
- B+ tree 외의 다른 인덱스의 data entry에도 적용됨
- 세 가지 기본 대안(교과서와 같은 번호!)
  - **Alternative 1: By Value**
  - **Alternative 2: By Reference** ← 지금까지 본 것
  - **Alternative 3: By List of references**

### Alternative 1: By Value *(p.74)*
- **리프 페이지가 레코드를 직접 저장**
  - **포인터를 따라갈 필요 없음**
- 그림: Root `17` / `5`, `24` / 리프 `(2, Joe) (3, Jim) (5, Kay) (7, Dan) (20, Tim) (24, Kit)` — 테이블(uid, name) 자체가 리프에 들어감

### Alternative 2: By Reference Pairs *(p.75)*
- 각 k마다 매칭되는 데이터 레코드의 **recordId를 쌍으로** 저장
  - 리프의 각 엔트리: **<k, recordId>**
    - **recordId = [page id, slot id]**
  - 앞에서 써 온 방식
- 그림: 리프 `(2, [1,1]) (3, [1,2]) (5, [2,1]) (7, [2,2]) (20, [3,1]) (24, [3,2])` → heap 페이지 `(2, Joe) (3, Jim)` | `(5, Kay) (7, Dan)` | `(20, Tim) (24, Kit)`
- 인덱스는 **(Key, Record Id) 쌍**을 담음

### Alternative 3: By Reference List *(p.76)*
- 각 k마다 매칭되는 레코드들의 **recordId를 리스트로** 저장
  - 리프의 각 엔트리: **<k, {매칭 데이터 레코드의 rid 리스트}>**
  - **Alternative 2보다 compact**
    - 매우 큰 rid 리스트는 여러 블록에 걸칠 수 있어 관리(bookkeeping) 필요
    - **non-unique search key를 처리 가능**
- 그림: `(2, {[1,1], [1,2], [2,1]})`, `(3, {[2,2], [3,1]})`, … `(20, {[3,2]})` → heap `(2, Joe) (2, Jim)` | `(2, Kay) (3, Dan)` | `(3, Tim) (20, Kit)`
- 인덱스는 **(Key, {list of record Id}) 쌍**을 담음

### By Value vs. By Reference *(p.77)*
- Alternative 2와 3은 둘 다 **by reference**로 데이터를 인덱싱
- **테이블당 여러 인덱스를 지원하려면 by reference가 필수**
  - 아니면 튜플 전체를 복제하게 됨
  - Q: 복제가 왜 문제?
  - **데이터 복제는 update 시 복잡도를 높이므로 피하고 싶음**
    - 모든 복사본이 동기화되도록 보장해야 함

## 11. Clustered vs. Unclustered Index *(p.78~86)*

### Connecting Back to the Storage Layer *(p.78)*
- 대안 논의 대상: 리프 노드, 그리고 **Heap file (인덱스 밖에 데이터가 있을 때의 실제 데이터) ← 이번 주제**

### Clustered vs. Unclustered Index *(p.79)*
- **By-reference 인덱스(Alt 2, 3)는 clustered 또는 unclustered일 수 있음**
  - 사실은 **인덱스에 연결된 heap file의 속성**!
- **Clustered index**: heap file 레코드가 인덱스의 search key 순서대로 **대체로(mostly) 정렬**되어 유지되는 인덱스
  - heap file 순서가 완벽할 필요 없음: **성능 힌트일 뿐**
  - 인덱스를 통한 레코드 검색 비용은 **clustered 여부에 따라 크게 달라짐!**
- 주의: AI/ML의 "clustering"(고차원 공간·네트워크에서 가까운 항목 그룹핑)과는 **무관**

### Visualization 1~5 *(p.80~84)*
- Clustered index를 만들려면 **먼저 heap file을 정렬**
  - 앞으로의 삽입을 위해 **각 블록에 빈 공간을 남김**
  - 이후 이 순서를 **"가능한 한"** 지킴
- Unclustered index에는 그런 제약이 없음 *(p.80)*
- 어떤 key range의 레코드를 원할 때 *(p.81~82)*
  - Clustered: 인덱스 리프의 포인터들이 인접한 heap 페이지로 몰림 → **3개 heap file 페이지**
  - Unclustered: 포인터가 흩어짐 → **5개 페이지**
  - **일반적으로 unclustered는 임의로 나빠질 수 있음(arbitrarily bad)!**
- **파일 끝의 블록이 삽입에 필요할 수 있음** *(p.83~84)*
  - 예: 들어가야 할 블록이 꽉 찼다면 → 파일 끝 블록에 들어감
  - 데이터 레코드 순서는 정렬 순서에 **"가깝지만" 동일하지는 않음**

### Clustered Index Pros *(p.85)*
- **Range search에 효율적** — locality 이점
  - 순차 디스크 접근, prefetching 등

### Clustered Index Cons *(p.86)*
- **유지 비용이 더 큼**
  - 유지하지 않으면 많은 삽입 후 **unclustered에 가까워짐**
  - 유지하려면 주기적으로 heap file 순서를 갱신해야 함
    - **즉시(on the fly)**: update당 비용 큼, 대신 lookup 성능이 계속 좋음
    - **느긋하게(lazily)**: update당 비용 작음, 대신 성능이 저하될 수 있음
- 유지 비용을 줄이려고 heap file은 보통 **2/3(또는 1보다 작은 어떤 비율)만 채워** 삽입에 대비

## 12. Query Support *(p.87~91)*

### Indexes: Basic Selection *(p.88)*
- 기본 selection: **`<key> <op> <constant>`**
  - **Equality selection** (op가 =)
  - **Range selection** (op가 <, >, <=, >=, BETWEEN 중 하나)
  - **B+-tree는 둘 다 지원**
- 다른 종류의 selection도 유용할 수 있음: regex match, 공간(원형) match, …
- 여기서는 전통적인 **1-d range search**에 집중
  - equality는 그 특수 케이스
  - B+-tree처럼
  - 다차원 인덱스는 나중에

### Search Key and Ordering *(p.89)*
- **컬럼들의 임의의 순서 있는 부분집합**으로 인덱스를 만들 수 있음. **순서가 중요!**
  - 지원하는 쿼리가 결정됨
- 순서 있는 인덱스(예: B+-tree)에서 키는 search key 컬럼 기준 **사전식(lexicographic) 순서**
  - 1번째 컬럼 기준 정렬
  - 1번째 컬럼이 같은 항목 2개? → 2번째 기준
  - 1, 2번째가 같으면? → 3번째 기준
  - 등등
- 예: 키 **<Age, Salary>** 로 정렬된 테이블

| SSN | Last Name | First Name | Age | Salary |
|---|---|---|---|---|
| 123 | Adams | Elmo | 31 | $300 |
| 443 | Grouch | Oscar | 32 | $400 |
| 244 | Oz | Bert | 55 | $140 |
| 134 | Sanders | Ernie | 55 | $400 |

### Some Types of Queries Easier than Others *(p.90)*
- Search Key `<Age, Salary>`:
  1. (35, 70000)
  2. (35, 73400)
  3. (35, 75000)
  4. (37, 68000)
  5. (38, 35000)
  6. (38, 75000)
  7. (40, 50000)
- 쿼리별:
  - `Age = 35` → **Yes, [1-3]**
  - `Age > 35` → **Yes, [4-7]**
  - `Age = 38 and Salary > 20000` → **Yes, [5-6]**
  - `Salary > 50000` → **No, 인덱스가 쓸모 없음** (첫 컬럼 Age 조건이 없어서 연속 구간이 안 나옴)

### Search Key and Ordering, Pt 2. *(p.91)*
- 정의: composite search key **(k1, k2, …, kn)** 이 쿼리와 **"matches"** 하려면:
  - 쿼리가 **m >= 0개의 equality 절의 conjunction**:
    - `k1 = <val1> AND k2 = <val2> AND .. AND km = <valm>`
  - 그리고 **최대 1개의 range 절**:
    - `AND km+1 op <val>`, op는 {<, >} 중 하나
- 왜 "match"인가? → **사전식 순서로 lookup 후 scan**
  - equality conjunct로 lookup해서 **첫 매칭 data entry를 찾음**
  - (m+1번째 conjunct가 있으면) 리프에서 **연속된 data entry를 scan**

## 13. B+ Tree Refinement: 가변 길이 키 *(p.92~94)*

### Variable Length Keys & Records *(p.93)*
- 지금까지는 정수 키를 사용
- **가변 길이 키**면 occupancy invariant는 어떻게 되나?
  - 예: 내부 노드 키 `13 25` 대신 `Dan Ha`, `Danielle Yogurt`, `Davey Jones`, `David Yu`, `Diana Murthy`
- 리프 페이지의 데이터는?
  - 예: `Dan Ha : {3, 14, 30, 50, 75, 90}`, `Dan Ham: {1}`, `Danielle Yogurt: {12, 13}`, `Dannon Smith: {1}` — 엔트리마다 길이가 다름

### Redefine Occupancy Invariant *(p.94)*
- 가변 길이 엔트리에서는 **order(d)가 별 의미 없음**
  - 노드마다 엔트리 수가 다름
  - 인덱스 페이지는 리프 페이지보다 훨씬 많은 엔트리를 담는 경우가 많음
  - 고정 길이 필드여도 **Alternative 1과 3은 가변 길이 data entry**를 만듦
- 실제로는 **물리적 기준**을 씀: **최소 half-full**
  - **바이트 단위로 측정**
- 많은 실제 시스템은 이보다 더 느슨함
  - **페이지가 완전히 비었을 때만 공간 회수**
  - 앞에서 설명한 삭제 정책과 사실상 같음

## 14. B+ Tree 비용 *(p.95~114)*

### Recall: Cost of Operations *(p.96)*
- 인덱스로 더 잘할 수 있을까?
- 변수
  - **B**: 데이터 블록 수
  - **R**: 블록당 레코드 수
  - **D**: 디스크 블록 하나 read/write 평균 시간
- **평균 케이스**에 관심
- 디스크 **읽기와 쓰기 모두 I/O 비용!**

| | Heap File | Sorted File |
|---|---|---|
| Scan all records | B·D | B·D |
| Equality Search | 0.5·B·D | (log2 B)·D |
| Range Search | B·D | ((log2 B) + pages)·D |
| Insert | 2·D | ((log2 B) + B)·D |
| Delete | (0.5·B + 1)·D | ((log2 B) + B)·D |

### Index Assumptions *(p.97)*
- **By reference로 저장 (Alternative 2)**
- **Clustered index, heap file 페이지는 2/3만 참** (앞으로의 삽입 공간 확보)
  - Clustered → heap file은 처음에 정렬된 상태
  - 내부 노드의 **Fan-out (F)** (branching factor):
    - <key, pointer> 쌍으로 된 페이지 ~ **O(R)** [R: 블록당 레코드 수]
    - 실제로는 꽤 큼. 왜? (내부 노드는 레코드 전체가 아니라 작은 <key, ptr>만 담으니까)
  - **정적 인덱스 가정**
    - insert / update / delete 없음
- 추가 변수 *(p.101)*
  - **F**: 내부 노드 평균 fanout
  - **E**: 리프당 평균 data entry 수

### Scan all the Records *(p.99~100)*
- 인덱스가 필요한가? → **No**
- 비용 = **1.5 · B · D**
  - 왜? clustered 인덱스 가정에서 **heap file 페이지가 2/3만 차 있음** → 같은 데이터가 B·3/2 페이지에 퍼져 있음
- Clustered Index 칸: **3/2 · B · D**

### Equality Search: key 3인 레코드 찾기 *(p.101~105)*
- 두 단계 *(p.102)*
  1. 인덱스를 탐색해 페이지와 record-id를 찾음
  2. heap file에서 record-id로 레코드를 가져옴
- **인덱스 탐색 I/O = 인덱스 높이 + 1** *(p.103)*
  - = log_F(# of leaves) + 1 = **log_F(B·R/E) + 1**
    - B·R = 전체 레코드 수, 따라서 B·R/E = 리프 수
    - **왜 +1?** 루트를 읽는 비용까지 포함
      - 예: F = 4, BR/E = 16
      - 트리 높이: log_4(16) = 2
      - 하지만 총 I/O는 **3**! (root, intermediate, leaf)
- **heap file에서 record-id로 레코드 찾는 I/O: 1** *(p.104)*
  - record-id = <page, slot #>
- 총 비용 = (# of I/Os) · D
  - = (인덱스 탐색 I/O + heap file 읽기 I/O) · D
  - = (log_F(BR/E) + 1 + 1) · D
  - = **(log_F(BR/E) + 2) · D**

### Range Search: key 3~7인 레코드 찾기 *(p.106~108)*
- 세 단계 *(p.107)*
  1. 인덱스를 탐색해 **읽을 첫 리프 페이지**를 찾음
  2. **인덱스 리프 페이지를 scan**해서 읽을 heap file 페이지를 파악
  3. heap file에서 해당 레코드를 읽음
- 1의 I/O: **log_F(B·R/E) + 1** [+1은 인덱스 리프 페이지]
- 3의 I/O: **3/2 · #pages** [#pages: 3~7 레코드를 저장하는 페이지 수]
- 2의 I/O: **3/2 · #pages** [과대 근사해서 3과 같다고 가정]
- 총 비용: ((log_F(B·R/E) + 1) + 2·(3/2·#pages) − 1) · D = **(log_F(B·R/E) + 3·#pages) · D**
  - **왜 −1?** 첫 리프 페이지 접근을 1과 2에서 **중복으로 셈**

### Insert: key 4.5인 레코드 삽입 *(p.109~111)*
- 세 단계 *(p.110)*
  1. 인덱스를 탐색해 수정할 heap file 페이지를 찾음
  2. 해당 페이지를 읽어서 메모리에서 수정
  3. 수정된 **인덱스 리프와 heap file 페이지를 write back**
- 1의 I/O: log_F(B·R/E) + 1
- 2의 I/O: 1
- 3의 I/O: 2 [인덱스 리프 1, heap file 페이지 1]
- 총 비용: **(log_F(B·R/E) + 4) · D**

### Delete *(p.112)*
- Insert와 같음: **(log_F(BR/E) + 4) · D**

### 최종 비용 표 *(p.112)*

| | Heap File | Sorted File | Clustered Index |
|---|---|---|---|
| Scan all records | B·D | B·D | 3/2·B·D |
| Equality Search | 0.5·B·D | (log2 B)·D | (log_F(BR/E) + 2)·D |
| Range Search | B·D | ((log2 B) + pages)·D | (log_F(BR/E) + 3·pages)·D |
| Insert | 2·D | ((log2 B) + B)·D | (log_F(BR/E) + 4)·D |
| Delete | (0.5·B + 1)·D | ((log2 B) + B)·D | (log_F(BR/E) + 4)·D |

### Big O Notation *(p.113)*

| | Heap File | Sorted File | Clustered Index |
|---|---|---|---|
| Scan all records | O(B) | O(B) | O(B) |
| Equality Search | O(B) | O(log2 B) | O(log_F B) |
| Range Search | O(B) | O(log2 B) | O(log_F B) |
| Insert | O(1) | O(B) | O(log_F B) |
| Delete | O(B) | O(B) | O(log_F B) |

### Constant factors matter! *(p.114)*
- **순차 I/O 100번 = 랜덤 I/O 1번** 시간이라고 가정
- 특정 lookup에서 B+-tree가 full-table scan보다 나은가?
  - **매우 "selective"해야 함!**
    - **전체 페이지의 ~1% 미만**만 방문해야
  - 그렇게 만드는 두 가지 방법:
    - **Clustered index**를 써서 대부분의 읽기를 순차로
    - **SSD**를 써서 랜덤·순차 읽기 비용을 같게

## 15. Summary *(p.115~116)*

### Summary *(p.115)*
- **Query Structure**
  - composite search key 이해
  - 사전식 순서와 search key prefix
- **Data Storage**
  - Data Entries: **Alt 1 (tuples), Alt 2 (recordIds), Alt 3 (lists of recordIds)**
  - Clustered vs. Unclustered
    - **Alt 2 & 3에만 해당!**

### Summary *(p.116)*
- 가변 길이 키 refinement
  - 가변 길이 키를 위한 fill factor
- **B+-tree 비용 모델**
  - 매력적인 big-O
  - 하지만 **랜덤 I/O의 상수 계수**를 잊지 말 것
    - **매우 selective하지 않으면 scan의 순차 I/O를 이기기 어려움**
  - 더 복잡한 탐색을 위한 B+-tree 이외의 인덱스들

---

## 수업에서 다룬 섹션

1. 동기: Heap File에서 값으로 찾기
2. Index 정의
3. 고 fan-out 탐색 트리 만들기 (목차 비유, 재귀 인덱싱, Key Invariant, left key 최적화, 디스크 배치, ISAM)
4. ISAM 삽입과 한계 (overflow page, degenerate case)
5. B+ Tree 구조·규모·탐색 (Occupancy Invariant, order d, fan-out 2d+1)
6. B+ Tree 삽입 (leaf split copy up, interior split push up, 루트 split)
7. B+ Tree 삭제 (redistribute/merge, 실제 시스템 정책)
8. Bulk Loading
9. 요약 1: ISAM vs B+ Tree
10. 리프 노드의 3가지 대안 (Alt 1/2/3)
11. Clustered vs Unclustered Index
12. Query Support (composite search key, match 조건)
13. 가변 길이 키
14. B+ Tree 비용 모델
15. Summary
