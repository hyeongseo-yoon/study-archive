# Lecture 23: Query Evaluation Overview & External Sorting/Hashing

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

*Database Systems & its Applications — Query Evaluation Overview (R & G - Chapter 12 Part 1), Sorting and Hashing (Chapter 13)*

아래 `p.N`은 PDF 페이지 순서 기준(슬라이드에 쪽번호가 인쇄돼 있지 않음).
구성: **① DBMS 아키텍처에서의 위치 → ② Query Plan과 Iterator 인터페이스 → ③ Iterator 예제(Select / Heap Scan / Sort / Group By) → ④ 전체 Query Plan의 호출 흐름 → ⑤ 왜 정렬하나 & Out-of-Core 알고리즘 → ⑥ Streaming과 Double Buffering → ⑦ External Merge Sort → ⑧ External Hashing → ⑨ Sort vs Hash 비교 · 병렬화 · 요약**

## 1. DBMS 아키텍처에서의 위치 *(p.2)*

### Architecture of a DBMS *(p.2)*
- 계층: SQL Client → Query Parsing & Optimization → **Relational Operators** → Files and Index Management → Buffer Management → Disk Space Management → Database
- 완료(Completed): SQL Client, Files and Index Management (및 그 아래 Buffer / Disk Space Management)
- **이번에 방문(And We'll Visit)**: **Relational Operators**

## 2. Query Plan과 Iterator 인터페이스 *(p.3~6)*

### Recall from Last Lecture *(p.3)*
- SQL Query:
```sql
SELECT S.name
FROM Reserves R, Sailors S
WHERE R.sid = S.sid
  AND R.bid = 100
  AND S.rating > 5
```
- Query Parser & Optimizer → **Relational Algebra**: π_S.name(σ_bid=100 ∧ rating>5(Reserves ⋈_R.sid=S.sid Sailors))
- 이와 동등한(Equivalent to) **(Logical) Query Plan**:
  - π_S.name
  - └ σ_R.bid=100 ∧ S.rating>5
  - └ ⋈_R.sid=S.sid
  - └ Reserves, Sailors
- "But actually will produce…" → **Optimized (Physical) Query Plan**: 각 노드에 실제 **Operator Code**(iterator)가 배정됨
  - π_S.name → **On-the-fly Project Iterator**
  - σ_S.rating>5 → **On-the-fly Select Iterator**
  - ⋈_R.sid=S.sid → **Indexed Nested Loop Join Iterator**
  - σ_R.bid=100 (Reserves 쪽) → **B+-Tree Indexed Scan Iterator**
  - Sailors → **Heap Scan Iterator**
- 즉 bid=100 선택은 Reserves의 인덱스 스캔으로 내려가고(push-down), rating>5 선택은 join 뒤로 분리됨

### Relational Operators and Query Plans *(p.4)*
- 예시 식: π_sname(π_sid(π_bid(σ_color='red'(Boats)) ⋈ Res) ⋈ Sailors)
- **Query plan**
  - **Edge**: 튜플의 "흐름(flow)"을 표현
  - **Vertex**: 관계대수 연산자
  - **Source vertex**: 테이블 접근 연산자(table access operators)
- **dataflow graph**라고도 부름
- 그림 트리: π_sname ← ⋈ ← (π_sid ← ⋈ ← (π_bid ← σ_color='red' ← Boats, Reserves), Sailors)

### Query Executor Instantiates Operators *(p.5)*
- **Query optimizer가 연산자(구현)를 선택**
- 각 operator instance는:
  - **iterator 인터페이스를 구현**
  - 연산자 로직을 효율적으로 실행하며 튜플을 다음 연산자로 넘김(forwarding)
- p.4 plan의 물리 버전:
  - π_sname → On-the-fly Project Iterator
  - ⋈ (위) → Index NL Join Iterator
  - π_sid → On-the-fly Project Iterator
  - ⋈ (아래) → Index NL Join Iterator
  - π_bid → On-the-fly Project Iterator
  - σ_color='red' → On-the-fly Select Iterator
  - Boats / Reserves / Sailors → 각각 **B+-Tree Indexed Scan Iterator**

### Iterator Interface *(p.6)*
- 관계 연산자들은 `Iterator` 클래스의 서브클래스로 구현됨:
```java
abstract class iterator {
    void setup(List<Iterator> inputs);  // dataflow를 "배선(wiring)"할 때 호출
    void init(args);                    // next 호출 전에 호출
    tuple next();                       // 반복 호출
    void close();                       // 끝났을 때 호출
}
```
- **Pull-based 계산 모델**
  - 예: Console이 `init`과 `next`를 호출하면 그래프 아래로 전파됨
- `init`/`next`는 두 종류 알고리즘 중 하나가 될 수 있음:
  - **streaming ("on-the-fly")**: 호출당 작고 일정한 양의 작업
  - **blocking ("batch")**: **입력 전체를 소비하기 전까지 출력을 내지 않음**
- **Encapsulation**: 어떤 iterator든 다른 어떤 iterator의 입력이 될 수 있음
- **State**: iterator는 상당한 "내부" 상태를 가질 수 있음
  - 예: hash table, running count, 큰 정렬 파일 …

## 3. Iterator 예제 *(p.7~11)*

### Example: Select (on-the-fly) *(p.7)*
```
init(predicate):
    child.init()
    pred = predicate;
    current = NULL;

next():
    while (current != EOF && !pred(current)) {
        current = child.next();
    }
    return current;

close():
    child.close()
```
- 자식에서 튜플을 하나씩 당겨와 predicate를 만족하는 튜플이 나오면 바로 반환 → streaming

### Example: Heap Scan *(p.8)*
```
init(relation):
    heap = open heap file for this relation;
    cur_page = heap.first_page();        // first page
    cur_slot = cur_page.first_slot();    // first slot on that page

next():
    if (cur_page == NULL) return EOF;    // End Of Fun
    current = [cur_page, cur_slot];      // we will return this recordId
    // advance the slot
    cur_slot = cur_slot.next();
    if (cur_slot == NULL) {
        // advance to next page, first slot
        cur_page = cur_page.next();
        if (cur_page != NULL)
            cur_slot = cur_page.first_slot();
    }
    return current;

close():
    heap.close()
```
- 반환값은 record id `[page, slot]`. 슬롯을 다 돌면 다음 페이지 첫 슬롯으로 이동
- source vertex(테이블 접근 연산자)이므로 자식이 없음

### Example: Sort (2-pass) *(p.9)*
```
init(keys):   // pass 0 전체를 init에서 수행 — blocking call
    child.init()
    repeatedly call child.next() and generate the sorted runs on disk, until child gives EOF
    // set up for pass 1, assumes enough buffers to merge
    open each sorted run file and load into input buffer for pass 1

next():       // pass 1 (assumes enough buffers to merge)
    output = min tuple across all buffers
    if min tuple was last one in its buffer, fetch next page from that run into buffer
    return output (or EOF -- "End of Fun" -- if no tuples remain)

close():
    deallocate the runs files
    child.close()
```
- **init이 blocking**: 입력 전체를 읽어 디스크에 sorted run을 만든 뒤에야 반환
- next는 각 run 버퍼 중 최소 튜플을 하나씩 내보내는 merge 단계

### Postgres Version *(p.10)*
- `src/backend/executor/nodeSort.c`
  - `ExecInitSort` (init)
  - `ExecSort` (next)
  - `ExecEndSort` (close)
- Encapsulation 구조가 Postgres C 코드에 **하드코딩**되어 있음
  - Postgres는 C++보다도 오래됨!
  - `src/backend/execProcNode.c`에서 "메서드 디스패치"를 명시적으로 하는 코드를 볼 수 있음

### Example: Group By on Sorted input *(p.11)*
```
init(group_keys, aggs):
    child.init()
    cur_group = NULL;

next():
    result = NULL
    do {
        tup = child.next();
        if (group(tup) != cur_group) {   // New group!
            if (cur_group != NULL)       // Form a result for current group
                result = [cur_group, final() of all aggs]
            cur_group = group(tup);
            call init() on all the aggs
        }
        call merge(tup) on all the aggs
    } while (!result);
    return result;

close():
    child.close()
```
- 입력이 **정렬돼 있다고 가정** (plan: GroupBy ← Sort) → 같은 그룹이 연속으로 들어오므로 그룹 키가 바뀌는 순간 직전 그룹 결과를 확정
- 집계 함수별 상태와 함수:

| agg_type | state | init | merge(x) | final |
|---|---|---|---|---|
| COUNT | count | 0 | count++ | count |
| SUM | sum | 0 | sum += x | sum |
| AVG | [count, sum] | [0, 0] | [count++, sum+=x] | sum / count |
| MIN | min | +infinity | min > x ? x : min | min |

## 4. A Full Query Plan *(p.12)*
- Plan: **GroupBy ← Sort ← Select ← HeapScan**
- **Query Plan은 single-threaded!**
- 호출 추적해보기:
  - root GroupBy에 `init()` 호출 → init()이 체인 아래로 어떻게 재귀하고 반환되는가?
  - root에 `next()` 호출 → next()가 체인 아래로 어떻게 재귀해 튜플을 반환하는가?
- **blocking 연산자(sort)**가 다른 **streaming 연산자**들과 어떻게 상호작용하는지 주목
  - (Sort의 init이 아래쪽 Select/HeapScan의 next를 끝까지 당겨 run을 만들고, 이후 GroupBy의 next 요청에 merge 결과를 하나씩 공급)
- 연산자 출력을 디스크에 저장하지 않음 → **튜플은 plan의 call stack을 통해 흘러감**
  - 단, Sort 같은 일부 연산자는 **내부적으로** 디스크를 사용

## 5. 왜 정렬하나 & Out-of-Core 알고리즘 *(p.13~15)*

### Sorting and Hashing — Chapter 13 *(p.13)*

### Why Sort? *(p.14)*
- **"Rendezvous"** (같은 값끼리 모으기)
  - 중복 제거 (`DISTINCT`)
  - 요약을 위한 그룹화 (`GROUP BY`)
  - 곧 배울 **sort-merge join** 알고리즘
- **Ordering**
  - 출력이 정렬돼야 하는 경우 (`ORDER BY`)
    - 예: 관련도 내림차순으로 결과 반환
  - **tree index bulk-loading의 첫 단계**
- 문제: **1GB RAM으로 100GB 데이터를 정렬**하라
  - 왜 virtual memory를 쓰면 안 되나? (페이지 폴트 기반 랜덤 I/O → 매우 느림)

### Out-of-Core Algorithms *(p.15)*
- 두 가지 테마:
  1. **Single-pass streaming**: 데이터를 RAM을 통해 한 번 흘려보냄
  2. **Divide (RAM 크기 청크로) and Conquer**

## 6. Single-pass Streaming과 Double Buffering *(p.16~19)*

### Single-pass Streaming *(p.16)*
- 단순한 경우: **"Map"**
  - 목표: 각 레코드에 f(x)를 계산해 결과를 씀
  - 과제: **RAM 최소화, read/write 호출을 드물게**
- 접근:
  - INPUT에서 청크를 **Input Buffer**로 읽음
  - 각 항목의 f(x)를 **Output Buffer**에 씀
  - Input Buffer를 다 소비하면 다음 청크를 읽음
  - Output Buffer가 차면 OUTPUT으로 씀
- 그림: INPUT → [Input Buffer] → f(x) → [Output Buffer] → OUTPUT (버퍼는 RAM)

### Better: Double Buffering *(p.17~18)*
- **Main thread**는 I/O 버퍼 한 쌍에 대해 f(x) 실행
- **두 번째 I/O thread**가 사용 중이지 않은 I/O 버퍼들을 **병렬로** 비우고(drain)/채움(fill)
  - 왜 병렬성이 가능한가? (CPU 작업과 디스크 I/O는 서로 다른 자원)
  - 테마: **I/O 처리는 보통 별도 스레드를 둘 가치가 있음**
- Main thread가 새 버퍼 준비되면? → **Swap!**
- *(p.18)* 이후 모든 논의에서 사용 가능
  - 단, 남는 RAM 버퍼가 있다는 가정 하에!
  - 단순화를 위해 앞으로는 다시 언급하지 않음
- 그림: Input Buffers / Output Buffers가 각각 2벌, 한 벌은 f(x)가 쓰고 다른 벌은 I/O가 처리

### Quick Check *(p.19)*
- T/F: 입력·출력 디스크가 분리된 single-pass streaming은 거의 전부 sequential I/O다.
- T/F: Single-pass streaming은 고정된 양의 RAM만 필요하다.
- T/F: Double buffering은 수행하는 I/O 횟수를 줄인다.
- T/F: Double buffering은 디스크가 CPU와 병렬로 일하게 한다.

## 7. External Merge Sort *(p.20~28)*

### Sorting & Hashing: Formal Specs *(p.20)*
- **주어진 것**:
  - 파일 F:
    - 레코드 **multiset R**을 포함
    - **N 블록**의 저장공간 차지
  - 두 개의 "scratch" 디스크
    - 각각 N 블록보다 훨씬 많은(>> N) 여유 공간
  - 고정된 양의 RAM 공간
    - 디스크 **B 블록**에 해당하는 메모리 용량
- **Sorting**
  - 출력 파일 F_S 생성
  - 내용 R이 주어진 정렬 기준 순서대로 저장됨
- **Hashing**
  - 출력 파일 F_H 생성
  - 내용 R을, 비교 불가능한(정렬 순서상 "같은") 두 레코드 사이에 더 크거나 작은 레코드가 끼지 않도록 디스크에 배치
  - 즉, **일치하는 레코드들은 항상 F_H 안에 "연속으로 저장"**됨

### Sorting: 2-Way (a strawman) *(p.21~22)*
- **Pass 0 (conquer a batch)**:
  - 페이지 하나를 읽어 **정렬(sort in place)**하고 씀
  - **버퍼 페이지 1개만 사용**
  - 반복되는 "batch job"
- *(p.22)* **Pass 1, 2, 3, … (merge via streaming)**:
  - **버퍼 페이지 3개 필요** (Input Buffer 2개 + Output Buffer 1개)
  - 주의: **double buffering과는 무관!**
  - run 쌍을 병합해 **두 배 길이의 run** 생성
  - 앞 슬라이드의 **streaming 알고리즘**과 같은 방식
  - 데이터가 흘러가는 동안 버퍼를 비우고 채움

### Two-Way External Merge Sort *(p.23)*
- **Conquer and Merge**: 서브파일을 정렬하고 병합
- 예제 (페이지당 2레코드, 7페이지):
  - Input file: `3,4 | 6,2 | 9,4 | 8,7 | 5,6 | 3,1 | 2`
  - PASS 0 → 1-page runs: `3,4 | 2,6 | 4,9 | 7,8 | 5,6 | 1,3 | 2`
  - PASS 1 → 2-page runs: `2,3 4,6 | 4,7 8,9 | 1,3 5,6 | 2`
  - PASS 2 → 4-page runs: `2,3 4,4 6,7 8,9 | 1,2 3,5 6`
  - PASS 3 → 8-page runs: `1,2 2,3 3,4 4,5 6,6 7,8 9`
- 각 pass마다 파일의 모든 페이지를 **읽고 + 씀 → 2N**
- 파일 페이지 수 N일 때 **pass 수 = ⌈log₂N⌉ + 1**
- **총 비용 = 2N(⌈log₂N⌉ + 1)**

### General External Merge Sort *(p.24)*
- 버퍼 페이지가 3개보다 많다면 어떻게 활용?
  - **Pass 0에서는 큰 batch, merge pass에서는 많은 stream**
- N페이지 파일을 B개 버퍼 페이지로 정렬:
  - **Pass 0**: B개 버퍼 전부 사용 → **길이 B인 sorted run ⌈N/B⌉개** 생성
  - **Pass 1, 2, …**: 한 번에 **B-1개 run을 병합** (B-1개 입력 버퍼 + 1개 출력 버퍼)
- 그림: Pass 0 (Conquer, B) → Sorted Runs length B (1 … ⌈N/B⌉) → Pass 1 (Merge, B-1 입력) → Sorted Runs length B(B-1)

### Cost of External Merge Sort *(p.25)*
- **pass 수 = 1 + ⌈log_(B-1) ⌈N/B⌉⌉**
- **Cost = 2N × (pass 수)**
- 예: 버퍼 5페이지로 108페이지 파일 정렬
  - Pass 0: ⌈108/5⌉ = **22개 sorted run** (각 5페이지, 마지막 run만 3페이지)
  - Pass 1: ⌈22/4⌉ = **6개 sorted run** (각 20페이지, 마지막 run만 8페이지)
  - Pass 2: **2개 sorted run**, 80페이지와 28페이지
  - Pass 3: 108페이지 정렬된 파일
  - 공식 확인: 1 + ⌈log₄22⌉ = 1 + 3 → **4 passes** √

### # of Passes of External Sort *(p.26)*
- (I/O 비용은 2N × pass 수)

| N | B=3 | B=5 | B=9 | B=17 | B=129 | B=257 |
|---|---|---|---|---|---|---|
| 100 | 7 | 4 | 3 | 2 | 1 | 1 |
| 1,000 | 10 | 5 | 4 | 3 | 2 | 2 |
| 10,000 | 13 | 7 | 5 | 4 | 2 | 2 |
| 100,000 | 17 | 9 | 6 | 5 | 3 | 3 |
| 1,000,000 | 20 | 10 | 7 | 5 | 3 | 3 |
| 10,000,000 | 23 | 12 | 8 | 6 | 4 | 3 |
| 100,000,000 | 26 | 14 | 9 | 7 | 4 | 4 |
| 1,000,000,000 | 30 | 15 | 10 | 8 | 5 | 4 |

- 버퍼가 조금만 늘어도 pass 수가 급격히 줄어듦

### Memory Requirement for External Sorting *(p.27)*
- **두 pass로 얼마나 큰 테이블을 정렬할 수 있나?**
  - Phase 0 후 각 sorted run의 크기는 B
  - Phase 1에서 최대 B-1개 run 병합 가능
- **답: B(B-1)**
  - N페이지 데이터를 약 **B = √N** 공간으로 정렬 가능

### Quick Check *(p.28)*
- T/F: Two-way external sort는 실제 시스템에 좋은 선택이다.
- B개 버퍼가 있을 때, 파일이 ______ 보다 작으면 external merge sort를 1 pass에 할 수 있다: 1. B 2. Sqrt(B) 3. B(B-1)
- B개 버퍼가 있을 때, 파일이 ______ 보다 작으면 external merge sort를 2 pass에 할 수 있다: 1. B 2. Sqrt(B) 3. B(B-1)
- T/F: external merge sort는 Pass 0에서 문제를 나누고(divide) 하위 문제를 정복한다(conquer).
- T/F: external merge sort는 merge pass에서 one-pass streaming을 사용한다.

## 8. External Hashing *(p.29~40)*

### Alternative: Hashing *(p.29~30)*
- 아이디어:
  - **순서가 필요 없는 경우**가 많음
    - 예: 중복 제거
    - 예: 그룹 형성
- 대개 일치하는 것끼리 **rendezvous**만 하면 됨
- **Hashing이 이걸 해줌**
  - 그리고 정렬보다 **쌀 수도** 있음
  - 하지만 **out-of-core로는 어떻게?**

### Divide & Conquer *(p.31~32)*
- **Streaming Partition (divide)**: 해시 함수 **h_p**로 레코드를 디스크 partition들로 stream
  - **일치하는 레코드는 모두 같은 partition에서 만남**
  - 각 h_p partition은 여러 값이 크게 섞여 있음
  - partition을 디스크에 만드는 streaming 알고리즘:
    - 출력 버퍼를 통해 partition을 디스크로 **"Spill"**
- *(p.32)* **ReHash (conquer)**: partition을 하나씩 RAM 해시 테이블로 읽어들임, 해시 함수 **h_r** 사용
  - 각 h_r partition은 적은 수의 값만 가짐
  - 각 partition을 쓰기 전에 **완전히 해싱** 가능
  - **모든 중복 값이 연속으로 배치**됨

### Two Phases *(p.33~34)*
- **Partition (Divide)**:
  - Original Relation → INPUT 버퍼 1개 → hash function h_p → **OUTPUT 버퍼 B-1개** → 디스크의 Partitions 1 … B-1
  - B main memory buffers 사용
  - 결과: 크기 **약 N/(B-1)**의 h_p hash partition들
- *(p.34)* **Rehash (Conquer)**:
  - 각 partition R_i(k ≤ B pages)를 읽어 hash function h_r로 **메모리 내 hash table** 구성 → Output Relation으로 씀
  - B main memory buffers 사용
  - 결과: h_r hash partitions — **Fully hashed!**

### Cost of External Hashing *(p.35)*
- Divide (h_p): 입력 → B-1개 partition (크기 ~N/(B-1))
- Conquer (h_r): 각 partition을 B 버퍼 해시 테이블로 → fully hashed 출력
- **cost = 2·N·(#passes) = 4·N I/O** (초기 read와 최종 write 포함)

### Memory Requirement *(p.36)*
- **두 pass로 얼마나 큰 테이블을 해싱할 수 있나?**
  - Pass 1에서 **B-1개 partition** 생성
  - 각 partition은 **B페이지 이하**여야 함 (conquer 단계에서 메모리에 올라가야 하므로)
  - **답: B(B-1)**
    - N페이지 테이블을 약 **√N** 공간으로 해싱 가능
  - 주의: **해시 함수가 레코드를 균등하게 분배한다고 가정!**
- **더 큰 테이블은? → Recursive partitioning!**

### Recursive Partitioning *(p.37~38)*
- h_p로 나눈 partition 중 하나가 **B 페이지보다 크면(">(B-1) big!")** → 그 partition만 다른 해시 함수 **h_p1**로 다시 divide
- *(p.38)* 충분히 작아진 partition들은 이후 h_r로 conquer

### A Wrinkle: Duplicates *(p.39)*
- **매우 자주 나오는 키**가 있는 데이터셋을 생각해보자
  - 예: 큰 테이블의 **gender** 컬럼
- recursive partitioning 중에 무슨 일이 생기나?
  - 그림: h_p로 M / F / other로 나눈 뒤 M partition이 너무 커서 h_p1로 다시 나누지만, 전부 같은 값 M이라 **다시 한 partition으로 몰림** → 아무리 재분할해도 크기가 줄지 않음

### Quick Check *(p.40)*
- B개 버퍼가 있을 때, 파일이 ______ 보다 작으면 external hashing을 1 pass에 할 수 있다: 1. B 2. Sqrt(B) 3. B(B-1)
- B개 버퍼가 있을 때, 파일이 ______ 보다 작으면 external hashing을 2 pass에 할 수 있다: 1. B 2. Sqrt(B) 3. B(B-1)
- T/F: external hashing은 키 값과 무관하게 동작한다.
- T/F: external hashing은 초기(partitioning) pass들에서 문제를 나눈다(divide).
- T/F: external hashing은 마지막(rehash) pass에서 정복한다(conquer).

## 9. Sort vs Hash 비교 · 병렬화 · 요약 *(p.41~49)*

### How does external hashing compare with external sorting? *(p.41~43)*
- *(p.42)* **External Hashing**: Divide → Conquer, **cost = 4·N I/O** (초기 read, 최종 write 포함)
- *(p.43)* **External Sorting**: Divide → Merge, **cost = 4·N I/O** (초기 read, 최종 write 포함)
- 2-pass 기준 **I/O 비용 동일**, 단 순서가 반대: hashing은 먼저 나누고(divide) 나중에 정복, sorting은 먼저 정복(run 정렬)하고 나중에 병합

### Parallelize me! Hashing *(p.44~45)*
- **Phase 1: 데이터를 머신들에 shuffle (h_n)**
  - 스캔하면서 네트워크로 streaming 전송
  - 이 레코드는 어느 머신으로? → (또 다른) **독립 해시 함수 h_n** 사용
- *(p.45)* 수신 측은 데이터가 들어오는 대로 phase 1(h_p) 진행
  - 로컬 디스크와 네트워크 양쪽에서 입력을 받음 → 이후 h_r로 conquer

### Parallelize me! Sorting *(p.46~47)*
- **Pass 0: 데이터를 머신들에 shuffle**
  - 스캔하면서 네트워크로 streaming 전송
  - 이 레코드는 어느 머신으로? → **값 범위(range)로 분할** (예: [-∞,10], [11,100], [101, ∞])
- *(p.47)* 수신 측은 데이터가 들어오는 대로 pass 0 진행
- **A Wrinkle**: 각 range가 **같은 페이지 수**를 갖도록 어떻게 보장?
  - 즉, **data skew를 어떻게 피하나?**

### So which is better?? *(p.48)*
- 가장 단순한 분석:
  - 2 pass에 필요한 **메모리 요구량 같음**
  - **I/O 비용 같음**
  - 하지만 조금 더 파고들 수 있음…
- **Sorting 장점**:
  - 입력이 **이미 정렬돼 있으면** 매우 좋음
  - 어차피 **출력이 정렬돼야 하면** 매우 좋음
  - **중복값이나 "나쁜" 해시 함수에 민감하지 않음**
- **Hashing 장점**:
  - 중복 제거 시 **값의 개수(# of values)**에 비례해 확장
    - h_p로 partitioning하는 **첫 pass에서 중복 제거** 가능
    - vs. sort는 **항목 개수(# of items)**에 비례해 확장!
  - 병렬 환경에서 **균등하게 shuffle하기 쉬움**

### Summary *(p.49)*
- **Sort/Hash Duality**
  - **Hashing은 Divide & Conquer**
  - **Sorting은 Conquer & Merge**
- **Rendezvous에는 정렬이 과함(overkill)**
  - 그래도 가끔은 이득일 때가 있음
- 정렬은 **내부 정렬 알고리즘에 민감**
  - Quicksort vs. HeapSort
  - 실제로는 **QuickSort가 이기는 경향**
- **Double buffering 잊지 말 것**
  - I/O 지연을 CPU 작업 뒤로 "숨길" 수 있음
