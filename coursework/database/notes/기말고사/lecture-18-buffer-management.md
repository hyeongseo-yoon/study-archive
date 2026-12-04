# Lecture 18: Buffer Management

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

*Database Systems & its Applications — Buffer Management (R & G - Chapter 9.4)*

아래 `p.N`은 PDF 페이지 순서 기준(슬라이드에 쪽번호가 인쇄돼 있지 않음).
구성: **① DBMS 하위 아키텍처와 Buffer Manager의 위치 → ② Buffer Manager의 역할·API·페이지 매핑 → ③ 두 가지 질문(Dirty page / Page replacement) → ④ BufMgr 상태(메타데이터 테이블) → ⑤ 페이지 요청·해제 절차(pin count) → ⑥ 교체 정책: LRU, Clock → ⑦ Sequential flooding: LRU vs MRU → ⑧ Prefetch → ⑨ Hybrid 정책, DBMS vs OS 버퍼 캐시 → ⑩ 요약**

## 1. DBMS 아키텍처에서 Buffer Management의 위치 *(p.2~4)*

### Architecture of a DBMS: What we've learned *(p.2)*
- 계층: SQL Client → Query Parsing & Optimization → Relational Operators → Files and Index Management → **Buffer Management** → Disk Space Management → Database
- 완료(Completed): SQL Client, Disk Space Management
- **현재 위치(You are here!)**: Buffer Management

### Lower Architecture of a DBMS *(p.3)*
- 하위 계층만 보면: Files and Index Management → Buffer Management → Disk Space Management → Database

### Buffer Management Levels of Abstraction *(p.4)*
- Buffer Management는 **위로는 RAM**(Files and Index Management가 사용), **아래로는 Disk**(Disk Space Management가 관리) 사이에 위치

## 2. Buffer Manager의 역할 *(p.5~12)*

### Buffer Management, cont *(p.5)*
- Buffer Manager는 RAM 안에 여러 개의 **Frame**(페이지 하나를 담는 메모리 슬롯)을 가짐
- 아래의 Disk Space Manager는 디스크 위의 Page 1~6을 관리

### Buffer Management Read *(p.6)*
- 디스크 페이지(Page 1, 4, 3)를 Frame에 올려 둠
- Buffer Manager의 역할: **디스크 페이지를 메모리에서 주소 지정하고 수정하는 것 같은 환상(illusion)**을 제공

### APIs *(p.7)*
- 위쪽(상위 계층 ↔ Buffer Manager): **Read Page**, **Write Page**
- 아래쪽(Buffer Manager ↔ Disk Space Manager): **Read Page**, **Write Page**

### Mapping Pages Into Memory *(p.8~12)*
- 상위 계층의 API Request(Message)에 따라 페이지가 Frame에 매핑되는 과정
  - p.8: `Request: Read page 1` → 모든 Frame이 비어 있음
  - p.9: Page 1이 첫 Frame에 올라감 / 다음 요청 `Request: Read page 2`
  - p.10: Page 2가 두 번째 Frame에 올라감
  - p.11: `Request: Read page 3`
  - p.12: Page 3이 세 번째 Frame에 올라감

## 3. 답해야 할 두 가지 질문 *(p.13~16)*

### Questions We Need to Answer *(p.13)*
1. **Dirty page** 처리
2. **Page replacement**(페이지 교체)

### Q1: Dirty Pages? *(p.14)*
- 그림: Frame에 올라간 Page 2를 연필로 수정(빨간 줄) → 메모리의 Page 2가 디스크의 Page 2와 달라짐

### Handling Dirty Pages *(p.15)*
- Buffer Manager는 어떻게 알아내나?
  - 페이지의 **Dirty bit**
- Dirty page는 어떻게 하나?
  - **Disk manager를 통해 write back**

### Advanced Questions *(p.16)*
- 한 페이지에 대한 **동시 연산(concurrent operations)**
  - **Concurrency Control 모듈**이 해결
- **write-back 전에 시스템 crash**
  - **Recovery 모듈**이 해결
- 그림: Concurrency Control과 Recovery 모듈이 Files and Index Management ~ Disk Space Management 계층 옆에 걸쳐 있음

## 4. BufMgr State *(p.17~20)*

### BufMgr State *(p.17)*
- Frame 6개에 Page 1, 2, 3, 6, 4, 5가 올라가 있는 상태

### BufMgr State: Explicit *(p.18~19)*
- **Buffer pool**: DBMS 서버 부팅 시 `malloc`으로 할당하는 **큰 메모리 영역**(MBs~GBs), Frame들로 나뉨
- **Buffer Manager metadata**: DBMS 서버 부팅 시 `malloc`으로 할당하는 **작은 배열**(in memory). Frame마다 다음 정보를 가짐

| FrameId | PageId | Dirty? | Pin Count |
|---|---|---|---|
| 1 | 1 | N | 0 |
| 2 | 2 | Y | 1 |
| 3 | 3 | N | 0 |
| 4 | 6 | N | 2 |
| 5 | 4 | N | 0 |
| 6 | 5 | N | 0 |

- **PageId에 대한 in-memory index(hash table)**를 유지 → 페이지가 어느 Frame에 있는지 빠르게 찾음

### BufMgr State: Illustrated *(p.20)*
- 위 표를 그림으로: Page 2는 수정됨(빨간 줄 = dirty) + 핀 1개, Page 6은 핀 2개(pin count 2)

## 5. 페이지 요청과 해제 *(p.21~26)*

### Page Replacement Terminology Review *(p.21)*
- Buffer manager는 페이지가 "사용 중(in use)"인지 어떻게 아나?
  - **Page pin count**
- Buffer manager가 가득 차면 어떤 페이지를 교체하나?
  - **Page replacement policy**

### When a Page is Requested … *(p.22)*
1. 요청된 페이지가 pool에 **없으면**:
   a. 교체할 **un-pinned(pin_count = 0)** Frame을 고른다
   b. Frame이 **"dirty"**면 현재 페이지를 디스크에 쓰고 **"clean"으로 표시**
   c. 요청된 페이지를 Frame으로 읽어 들인다
2. 페이지를 **pin**하고 그 **주소를 반환**
- 요청을 예측할 수 있으면(예: sequential scan) 페이지를 **pre-fetch** 할 수 있음
  - **한 번에 여러 페이지!**

### Q2: Page Replacement *(p.23)*
- 그림: `Request: Read page 7` → 버퍼가 가득 찬 상태에서 Page 2가 있던 Frame이 Page 7로 교체되고, pin 된 뒤 그 Frame의 `*pointer`가 반환됨 (Page 4는 핀 2개)

### After Requestor Finishes *(p.24)*
1. 페이지를 요청한 쪽(requestor)이 해야 할 일:
   - 페이지를 수정했다면 **dirty bit를 set**
   - 페이지를 **unpin** (가능한 한 빨리!)
     - 왜 requestor가 unpin 하나?
     - 빨리 안 하면 어떻게 되나?
2. pool 안의 페이지는 여러 번 요청될 수 있음
   - 그래서 **pin count**를 사용
   - 페이지를 pin 하려면: `pin_count++`
   - 페이지는 **`pin_count == 0`("unpinned")일 때, 그리고 그때만(iff)** 교체 후보
3. **CC & recovery**가 교체 시 추가 I/O를 할 수 있음
   - **Write Ahead Log** 프로토콜 (나중에 더!)

### Answers to Our Previous Questions *(p.25)*
1. Dirty page 처리
   - Buffer manager는 어떻게 알아내나? → 페이지의 **Dirty bit**
   - Dirty page는 어떻게 하나? → **Disk manager를 통해 write back**
2. Page replacement
   - 페이지가 "사용 중"인지 어떻게 아나? → **Page pin count**
   - Buffer manager가 가득 차면 어떤 페이지를 교체하나? → **Page replacement policy**

### Quick Checks *(p.26)*
1. 목적과 메커니즘을 짝지어라 (i. Dirty bit / ii. Pin count / iii. neither)
   - A. 페이지의 인기도(popularity) 추적
   - B. 사용 중인 페이지가 교체되지 않도록 보장
   - C. eviction 시 페이지를 디스크에 write back 하도록 보장
2. Buffer Manager가 페이지를 pin 하는 시점:
   - A. 매 요청마다
   - B. 디스크에서 Frame으로 페이지를 읽을 때
3. Buffer Manager가 페이지를 unpin 하는 시점:
   - A. eviction 시
   - B. 페이지가 dirty 될 때
   - C. 절대 안 함
4. Buffer Manager가 페이지가 dirty임을 아는 이유:
   - A. 페이지를 Write 하라는 요청이 왔으므로
   - B. file/index management 코드가 dirty bit를 set 했으므로
   - C. 위 모두

## 6. 페이지 교체 정책: LRU와 Clock *(p.27~39)*

### Page Replacement Policy Intro *(p.27)*
- 교체할 페이지는 **replacement policy**로 고름
  - **Least-recently-used (LRU)**, **Clock**
  - **Most-recently-used (MRU)**
- 정책은 **#I/O에 큰 영향**을 줄 수 있음
  - **접근 패턴(access pattern)에 따라 다름**

### LRU Replacement Policy *(p.28)*
- **Least Recently Used (LRU)**
  - **Pinned Frame**: 교체 대상 아님
  - 각 Frame이 **마지막으로 unpin 된 시각(사용 종료 시점)**을 추적
  - **가장 오래전에 사용된(least recently used)** Frame을 교체

| FrameId | PageId | Dirty? | Pin Count | Last Used |
|---|---|---|---|---|
| 1 | 1 | N | 0 | 43 |
| 2 | 2 | Y | 1 | 21 |
| 3 | 3 | N | 0 | 22 |
| 4 | 6 | N | 2 | 11 |
| 5 | 4 | N | 0 | 24 |
| 6 | 5 | N | 0 | 15 |

- 이 표에서 교체 대상: pin count 0인 Frame 1, 3, 5, 6 중 Last Used가 가장 작은 **Frame 6 (Page 5, 15)** — Frame 4(11)는 pinned라 제외

### LRU Replacement Policy, Pt 2 *(p.29)*
- 매우 흔한 정책: 직관적이고 단순
  - **인기 페이지에 대한 반복 접근(temporal locality)**에 좋음
  - **비용이 클 수 있음.** 왜?
    - Last used 속성에 대해 **"find min"**을 해야 함 (**priority heap** 자료구조)
- **근사 LRU: CLOCK policy**

### BufMgr State: Illustrated *(p.30)*
- Frame 6개(Page 1, 2, 3 / 6, 4, 5)를 Clock 그림으로 옮기기 전의 상태

### Clock Policy State: Illustrated *(p.31)*
- Frame들을 **원형(시계)**으로 배치
- **clock hand**: **다음에 고려할 페이지**를 가리킴
- **reference bits**: 각 Frame에 1비트, **최근 참조된 페이지**를 표시

### Clock Policy State: Explicit *(p.32)*

| FrameId | PageId | Dirty? | Pin Count | Ref Bit |
|---|---|---|---|---|
| 1 | 1 | N | 1 | 1 |
| 2 | 2 | N | 1 | 1 |
| 3 | 3 | N | 0 | 1 |
| 4 | 4 | N | 0 | 0 |
| 5 | 5 | N | 0 | 0 |
| 6 | 6 | N | 0 | 1 |

- **Clock Hand = 1**

### Clock 동작 예시: `Request: Read page 7` *(p.33~37)*
- p.33 (hand → Frame 1, 그다음 Frame 2): **현재 Frame의 pin-count > 0 → Skip**
- p.34 (hand → Frame 3): **현재 Frame이 pin 안 됨, Ref bit set → Ref bit를 clear하고 Skip** (second chance)
- p.35 (hand → Frame 4): **현재 Frame이 pin 안 됨, Ref bit unset → Replace**
- p.36: Page 4 자리에 Page 7을 올림 → **Replace, Set pinned, Set ref bit, Advance clock**
- p.37: hand가 Frame 5로 이동, Page 7 Frame의 **pointer를 반환** → **Replace, Set pinned, Set ref bit, Advance clock, Return pointer**

### Clock Policy Pseudocode *(p.38)*
```c
page *clock_request_page(int &clk_hand, int pg_num) {
    retval = NULL;
    while (retval == NULL) {
        current = frame_table[clk_hand];
        // the happy case: replace current page
        if (current.pin_count == 0 && current.refbit == 0) {
            if (current.dirty == 1)
                write_page(fi.page, frames[clk_hand]);
            read_page(pg_num, frames[clk_hand]);
            retval = frames[clk_hand];
            current.dirty = 0;
            current.pin_count = 1;
            current.refbit = 1; // referenced!
        }
        // second chance: unset reference bit
        else if (current.pin_count == 0 && current.refbit == 1) {
            current.refbit == 0;
        }
        // else pin_count > 1, so skip

        clk_hand += (clk_hand + 1) % MAX_FRAME; // advance clock hand
    }
    return retval;
}
```
- 슬라이드 코드에 그대로 있는 오타들 (의도대로 읽으면):
  - `current.refbit == 0;` → 의도는 대입 `current.refbit = 0;`
  - `clk_hand += (clk_hand + 1) % MAX_FRAME;` → 의도는 `clk_hand = (clk_hand + 1) % MAX_FRAME;`
  - `// else pin_count > 1` → 의도는 `pin_count > 0` (pin 된 Frame은 skip)
  - `fi.page` → 현재 Frame에 들어 있는 페이지(`current`의 페이지)

### Quick Checks *(p.39)*
1. LRU에서 bufmgr가 Frame마다 유지하는 추가 정보 1개를 오른쪽 목록에서 고르라
2. Clock에서 bufmgr가 유지하는 추가 정보 2개를 오른쪽 목록에서 고르라
   - 목록: A. Neighbor pointer / B. Last use time / C. Reference Bit / D. Dirty Bit / E. Current Frame
3. 왜 LRU보다 CLOCK을 선호하나?
4. CLOCK reference bit의 목적은?
   - A. 사용 중인 페이지의 교체를 막기 위해
   - B. 이 페이지보다 덜 최근에 사용된 페이지를 식별하기 위해
   - C. 페이지를 디스크에 write back 하도록 보장하기 위해

## 7. Sequential Flooding: LRU vs MRU *(p.40~72)*

### Is LRU/Clock Always Best? *(p.40)*
- 매우 흔한 정책: 직관적이고 단순
- **인기 페이지에 대한 반복 접근**에 잘 동작
  - **Temporal locality**
- **LRU는 비용이 클 수 있음 ↔ Clock은 저렴**
  - 둘은 상당히 비슷
  - 원한다면 둘이 다르게 동작하는 경우를 찾아봐라
- 언제 성능이 나쁠까?
  - **큰 파일을 반복해서 scan하면?**

### Repeated Scan (LRU) *(p.41~54)*
- 설정: Frame **6개**, 파일은 Page 1~7 (**7페이지 > 6 Frame**), 처음부터 끝까지 반복 scan

| 슬라이드 | 요청 | 결과 | Cache Hits | Attempts |
|---|---|---|---|---|
| p.41 | (시작) | 모든 Frame 비어 있음 | 0 | 0 |
| p.42~47 | Page 1~6 | 빈 Frame에 차례로 적재 (miss) | 0 | 1~6 |
| p.48 | Page 7 | miss, LRU인 Page 1 교체 → [7, 2, 3, 4, 5, 6] | 0 | 7 |
| p.49 | Reset to beginning | | 0 | 7 |
| p.50 | Page 1 (again) | miss, LRU인 Page 2 교체 → [7, 1, 3, 4, 5, 6] | 0 | 8 |
| p.51 | Page 2 (again) | miss, Page 3 교체 → [7, 1, 2, 4, 5, 6] | 0 | 9 |
| p.52 | Page 3 (again) | miss, Page 4 교체 → [7, 1, 2, 3, 5, 6] | 0 | 10 |
| p.53 | Page 4 (again) | miss, Page 5 교체 → [7, 1, 2, 3, 4, 6] | 0 | 11 |
| p.54 | Page 5 | miss, Page 6 교체 → [7, 1, 2, 3, 4, 5] | 0 | 12 |

- 매번 **바로 다음에 필요한 페이지를 쫓아냄** → 히트 0

### Sequential Scan + LRU *(p.55)*
- **Sequential flooding**
- **캐시 hit rate 0%!**
- **반복 sequential scan은 DB 워크로드에서 매우 흔함**
  - **nested-loops join**에서 보게 될 것
- 더 나은 방법은?

### Repeated Scan (MRU) *(p.56~71)*
- 같은 설정(Frame 6개, Page 1~7)에서 **MRU(Most Recently Used, 가장 최근에 쓴 페이지를 교체)**로 반복 scan

| 슬라이드 | 요청 | 결과 | Cache Hits | Attempts |
|---|---|---|---|---|
| p.56 | Page 1~6 적재 후 | [1, 2, 3, 4, 5, 6] | 0 | 6 |
| p.57 | Page 7 | miss, MRU인 Page 6 교체 → [1, 2, 3, 4, 5, 7] | 0 | 7 |
| p.58 | Reset | | 0 | 7 |
| p.59 | Page 1 (again) | **hit** | 1 | 8 |
| p.60 | Page 2 (again) | **hit** | 2 | 9 |
| p.61 | Page 3 (again) | **hit** | 3 | 10 |
| p.62 | Page 4 (again) | **hit** | 4 | 11 |
| p.63 | Page 5 (again) | **hit** | 5 | 12 |
| p.64 | Page 6 (again) | miss, MRU인 Page 5 교체 → [1, 2, 3, 4, 6, 7] | 5 | 13 |
| p.65 | Page 7 (again) | **hit** | 6 | 14 |
| p.66 | Reset (again) | | 6 | 14 |
| p.67 | Page 1 (again x2) | **hit** | 7 | 15 |
| p.68 | Page 2 (again x2) | **hit** | 8 | 16 |
| p.69 | Page 3 (again x2) | **hit** | 9 | 17 |
| p.70 | Page 4 (again x2) | **hit** | 10 | 18 |
| p.71 | Page 5 (again x2) | miss, MRU인 Page 4 교체 → [1, 2, 3, 5, 6, 7] | 10 | 19 |

### General Case: SeqScan + MRU *(p.72)*
- **B** buffers, 파일은 **N > B** 페이지
  - 첫 pass (N attempts): **0 hits**
  - 다음 (B − 1) pass: 각 **B hits**
  - 다음 (N − B) pass: 각 **(B − 1) hits**
  - 다음 (B − 1) pass: 각 **B hits**
  - …
- 극한에서 hit rate: (B(B−1) + (B−1)(N−B)) / (N × (N−1)) = **(B−1)/(N−1)**

## 8. Sequential Scan 개선: Prefetch *(p.73~74)*

### Improvement for sequential scan: prefetch *(p.73)*
- **Prefetch**: Disk space manager에게 **연속된 페이지 묶음(run)**을 요청
  - 예: Page 1 요청 시 Page 2~5도 요청
- 왜 도움이 되나?
  - **랜덤 I/O 오버헤드를 분산(amortize)**
  - **I/O가 백그라운드에서 진행되는 동안 계산 가능**
    - Disk와 CPU는 **"병렬 장치"**

### Quick Checks *(p.74)*
1. True or False: Sequential flooding은 교체 정책과 상관없이 캐시 hit rate를 망친다
2. True or False: MRU는 모든 경우에 LRU보다 우세하다(dominates)
3. LRU에 대해, 오른쪽 접근 패턴 각각을 캐시 hit rate 관점에서 "Good" 또는 "Bad"로 평가하라
4. MRU에 대해, 오른쪽 접근 패턴 각각을 캐시 hit rate 관점에서 "Good" 또는 "Bad"로 평가하라
   - A. buffer pool보다 **큰** 파일을 반복 scan
   - B. buffer pool보다 **작은** 파일을 반복 scan
   - C. buffer pool보다 **큰** 파일에 독립적인 랜덤 접근
   - D. buffer pool보다 **작은** 파일에 독립적인 랜덤 접근

## 9. Hybrid 정책과 DBMS vs OS *(p.75~77)*

### We seem to need a hybrid! *(p.75)*
- **LRU는 랜덤 접근에서 이김 (hot vs. cold)**
  - 언제 그런 동작을 볼까?
- **MRU는 반복 sequential에서 이김**
  - 예: 특정 join들

### Two General Approaches *(p.76)*
- **DBMS 정보를 이용해 BufMgr에 힌트를 줌**
  - 큰 쿼리: 곧 배울 몇 가지 쿼리 처리 알고리즘으로부터 **I/O 패턴을 예측** 가능
  - 단순 lookup: **LRU가 대체로 잘 동작**
- **더 정교한 확률적(stochastic) 정책**을 찾기
  - 예: **2Q, LRU-2, ARC**
  - Wikipedia의 Page Replacement Algorithm 참고 — 단, OS 중심의 역사에 주의
- **현대 DBMS에서 hybrid는 드물지 않음**
  - 예: 인덱스는 특수 처리, 나머지는 LRU-2
  - 참고로 **PostgreSQL은 현재 CLOCK 사용**
  - AWS Aurora 같은 큰 클라우드 DBMS의 워크로드를 상상해 봐라!

### DBMS vs OS Buffer Cache *(p.77)*
- 파일 시스템(OS)도 버퍼와 페이지를 관리하지 않나?
- 문제점:
  - **Portability**: 파일 시스템마다 동작이 다름
  - **OS 한계: DBMS는 페이지를 디스크에 강제로 쓰는(force) 능력이 필요**
    - Recovery에 필요 (나중에 보게 됨)
  - **OS 한계: DBMS는 자기 페이지 참조 패턴을 예측할 수 있음**
    - 예: B+-tree의 leaf들을 scan하는 경우
    - **페이지 교체와 prefetching 둘 다**에 영향

## 10. Summary *(p.78~79)*

### Summing Up *(p.78)*
- Buffer Manager는 **간접 계층(level of indirection)**을 제공
  - **디스크 page Id → RAM 주소**로 매핑
- 요청된 각 페이지가 RAM에 **"pinned"** 되도록 보장
  - (잠깐) 메모리 안에서 조작되기 위해
  - 그리고 **호출자(caller)가 unpin!**
- **"cache miss"를 최소화**하려 함
  - **참조될 가능성이 낮은 페이지를 교체**해서
  - **참조될 가능성이 높은 페이지를 prefetch**해서

### Make Sure You Know *(p.79)*
- **Pin count와 Dirty bit**
  - 언제 set/unset 되나?
  - 시스템의 어느 계층이 하나?
- **LRU, MRU, Clock**
  - 손으로 각각 돌릴 수 있어야 함
  - Clock에 대해:
    - 어떤 페이지가 교체 대상이 될 수 있나
    - reference bit는 언제 set/unset 되나
    - reference bit의 목적은?
- **Sequential flooding**
  - 그리고 LRU(Clock), MRU에서 각각 어떻게 동작하나

---

## 수업에서 다룬 섹션

1. Buffer Manager의 위치와 역할 (API, 페이지 매핑)
2. 답해야 할 두 질문 (Dirty page, Page replacement)
3. BufMgr 상태 (buffer pool, 메타데이터, hash table)
4. 페이지 요청과 해제 (pin count)
5. 교체 정책: LRU와 Clock (pseudocode 포함)
6. Sequential flooding: LRU vs MRU
7. Prefetch
8. Hybrid 정책
9. DBMS vs OS buffer cache
10. 요약
