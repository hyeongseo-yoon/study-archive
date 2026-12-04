# Lecture 18: Buffer Management — 수업노트

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

정리 노트: `notes/기말고사/lecture-18-buffer-management.md` (R & G 9.4, PDF p.2~79)
목표: 페이지를 요청하고 해제할 때 Buffer Manager 안에서 뭐가 바뀌는지 설명하고, LRU·MRU·Clock을 손으로 돌릴 수 있다.

## 0. 선수 개념 점검

- **Page**: 메모리/디스크에서 데이터를 저장하고 옮기는 단위. 디스크는 이 단위로 읽으므로 튜플 하나만 필요해도 page 통째로 읽는다.
- **Dirty page**: RAM에서 수정돼 디스크와 달라진 page. 내보낼 때 디스크에 써야 한다.
- **Sequential read가 빠른 이유**: 연속으로 적혀 있어 이어서 읽으면 seek(arm 이동)와 rotational latency(회전 대기)를 블록마다 다시 내지 않는다.
- **캐시 hit / miss**: 찾는 데이터가 캐시에 있으면 hit, 없으면 miss.

### Buffer pool *(17강 p.36~37)*

질문: 디스크에서 한 번 읽어온 page를 또 쓰게 되면, 다시 디스크까지 가야 할까?

**Buffer pool**: 디스크에서 읽은 page를 담아 두는 RAM 영역.
**Frame**: buffer pool 안의 page 한 칸.

```
getPage(P1)   // pool에 없음 → miss → 디스크에서 읽어 frame에 올림
getPage(P1)   // pool에 있음 → hit  → 디스크에 안 감
```

frame 2개짜리 빈 pool:

| 순서 | 요청 | pool 상태 (요청 처리 후) | 결과 | 누적 디스크 read |
|---|---|---|---|---|
| 시작 | | [ 빈칸, 빈칸 ] | | 0 |
| 1 | P1 | [ P1, 빈칸 ] | miss | 1 |
| 2 | P2 | [ P1, P2 ] | miss | 2 |
| 3 | P1 | [ P1, P2 ] | hit | 2 |

- 한 번 올라온 page는 내보내기 전까지 pool에 남는다. 다 썼다고 바로 지우지 않는다.
- 위 계층은 항상 똑같이 "page 줘"라고 요청하고, 디스크에 갈지는 buffer manager가 정한다.

Q. buffer pool은 캐시인 건가?
A. 맞다. 디스크에 있는 page를 RAM에 복사해 두는 캐시다. "캐시"는 특정 하드웨어가 아니라 역할 이름이다.

| | CPU cache | Buffer pool |
|---|---|---|
| 빠른 쪽 | SRAM (CPU 안) | RAM |
| 느린 쪽 | RAM | 디스크 |
| 단위 | cache line | page |
| 관리 주체 | 하드웨어 | DBMS (소프트웨어) |

그래서 hit, miss, 교체 정책(LRU 등)이 그대로 나온다. 다만 buffer pool은 위 계층이 page를 **읽고 수정하는 작업 공간**이기도 하다. 디스크의 데이터는 직접 못 고치니 RAM에 올려 고치고 나중에 써 내려간다. dirty page가 생기는 이유다.

### 확인 문제

Q. 비어 있고 frame이 충분한 pool에서 3페이지 테이블 R을 두 번 scan하면 요청, hit, miss, 디스크 read는?
A. 요청 6번, miss 3번, hit 3번, 디스크 read 3번.

## 1. Buffer Manager의 위치와 역할 *(p.2~12)*

**Buffer Manager**: 디스크 page를 RAM의 frame에 올려 관리해서, 위 계층이 page를 메모리에서 바로 읽고 고치는 것처럼 느끼게 해주는 계층.

### 위치 *(p.2~4)*

```
Files and Index Management   ← page를 쓰는 쪽
        │  Read Page / Write Page
        ▼
Buffer Management            ← 지금 여기 (RAM)
        │  Read Page / Write Page
        ▼
Disk Space Management        ← 17강 (디스크)
        ▼
Database
```

### API *(p.7)*

위아래 인터페이스 이름이 똑같이 **Read Page / Write Page**다. 슬라이드에는 이름만 있고 파라미터나 반환값 원형은 없다.

- **위 → Buffer Manager**: "page 1 쓰게 해줘." RAM에 이미 있으면 디스크까지 안 간다.
- **Buffer Manager → Disk Space Manager**: "page 1을 실제 디스크에서 가져와." 진짜 I/O가 일어난다.

### 페이지 매핑 *(p.8~12)*

| 요청 | Frame 상태 |
|---|---|
| (시작) | [ ], [ ], [ ] |
| Read page 1 | [P1], [ ], [ ] |
| Read page 2 | [P1], [P2], [ ] |
| Read page 3 | [P1], [P2], [P3] |

슬라이드의 표현은 **illusion(환상)** 이다 *(p.6)*. 위 계층은 디스크 page를 가리키고 수정할 수 있는 것처럼 쓰지만, 실제로는 Buffer Manager가 RAM에 올린 사본을 만진다.

Q. 디스크 page를 주소로 가리킨다고? 디스크 주소를 말하는 거 아닌가?
A. 주소가 두 종류라 나눠야 한다.

| | page ID | 메모리 주소 (pointer) |
|---|---|---|
| 가리키는 것 | 디스크의 어느 page인지 | 그 page의 사본이 있는 RAM 위치 |
| 누가 쓰나 | 위 계층이 요청할 때 | 요청 결과로 돌려받아 실제 읽고 수정할 때 |
| 바뀌나 | page마다 고정된 번호 | 올라간 frame에 따라 매번 달라질 수 있음 |

```
위 계층:         "page 1 줘"            ← page ID로 요청
Buffer Manager:  page 1을 frame에 올림
                 그 frame의 주소 반환    ← 예: 0x7f00 (임의의 값)
위 계층:         0x7f00을 읽고 수정      ← 실제로는 RAM을 만짐
```

디스크 위치는 포인터로 직접 접근할 수 없다. page ID로 요청하면 바로 쓸 수 있는 메모리 주소가 나온다는 뜻이고, Buffer Manager는 **디스크 page ID → RAM 주소**로 매핑하는 간접 계층이다 *(p.78)*.

### 확인 문제

Q. `page 5`를 요청했는데 이미 frame에 있다. (1) Disk Space Manager에게 Read Page를 보내나? (2) 요청자는 뭘 돌려받나? (3) 원래 pool에 있었는지 방금 올라왔는지 구분해서 코드를 짜야 하나?
A. (1) 안 보낸다. (2) 해당 frame의 주소. (3) 아니다. 주소만 받으면 되고, pool에 없으면 Buffer Manager가 알아서 올려서 알려준다.

## 2. 답해야 할 두 질문 *(p.13~16)*

1. **Dirty page**: 수정된 page는 어떻게 하지?
2. **Page replacement**: frame이 다 찼는데 새 page가 필요하면 뭘 내보내지?

### Dirty page 처리 *(p.14~15)*

**Dirty bit**: frame의 page가 수정돼 디스크 원본과 달라졌는지 표시하는 1비트.

- 아는 방법: dirty bit
- 처리: **Disk Space Manager를 통해 write back** (Buffer Manager가 디스크에 직접 쓰지 않고 아래 계층에 맡긴다)

write back은 **내보낼 frame으로 골랐을 때** 한다 *(p.22)*. P2를 내보내고 P7을 올리는 경우:

| 단계 | 디스크 P2 | frame 내용 | dirty |
|---|---|---|---|
| P2 수정된 상태 | A | P2 = B | 1 |
| P7 요청, 이 frame이 교체 대상 | A | P2 = B | 1 |
| ① write back | B | P2 = B | 0 |
| ② P7을 그 frame에 읽어옴 | B | P7 | 0 |

쓰기는 복사라서 디스크에 썼다고 frame 내용이 저절로 사라지지 않는다. frame을 따로 비우는 단계 없이 새 page를 읽어 덮어쓴다.

슬라이드 밖 참고: 실제 DBMS는 교체와 상관없이 dirty page를 미리 써두기도 한다(background flush, checkpoint 등). 그때는 page가 frame에 남고 dirty만 0이 된다. 시험에서는 eviction 때 write back으로 기억하면 된다.

### 더 어려운 질문 *(p.16)*

| 상황 | 문제 | 담당 |
|---|---|---|
| 같은 page를 여럿이 동시에 읽고 수정 | 서로의 수정이 꼬임 | **Concurrency Control** |
| write back 전에 시스템 crash | RAM의 수정 내용이 사라짐 | **Recovery** |

둘 다 여러 계층에 걸쳐 있는(cross-cutting) 모듈이다.

## 3. BufMgr 상태 *(p.17~20)*

Buffer Manager는 page를 담는 큰 **buffer pool**과, 각 frame의 상태를 적는 작은 **메타데이터 테이블**을 메모리에 들고 있다.

### 메모리 영역 두 개 *(p.18~19)*

둘 다 DBMS 서버가 부팅할 때 `malloc`으로 잡는다.

| | Buffer pool | 메타데이터 |
|---|---|---|
| 크기 | 큼 (MB ~ GB) | 작은 배열 |
| 담는 것 | page 내용 그 자체 (frame들) | frame마다의 상태 정보 |

### 메타데이터 테이블

| FrameId | PageId | Dirty? | Pin Count |
|---|---|---|---|
| 1 | 1 | N | 0 |
| 2 | 2 | Y | 1 |
| 3 | 3 | N | 0 |
| 4 | 6 | N | 2 |
| 5 | 4 | N | 0 |
| 6 | 5 | N | 0 |

- **FrameId**: pool의 몇 번째 칸인지
- **PageId**: 그 칸에 어느 page가 들어 있는지
- **Dirty?**: 수정됐는지
- **Pin Count**: 지금 이 page를 사용 중인 요청자 수. 0이면 아무도 안 쓰는 중.

FrameId와 PageId는 서로 다르다. 위 표에서 page 6은 4번 frame에 있다 *(p.20 그림도 같은 상태)*.

### Hash table *(p.19)*

요청은 page ID로 들어오는데 표는 frame 순서다. 매번 처음부터 훑지 않도록 **PageId → frame을 바로 찾는 in-memory hash table**을 유지한다.

```
getPage(6)
  → hash table에서 6 조회 → Frame 4      (있음: hit)
getPage(9)
  → hash table에서 9 조회 → 없음          (miss: 디스크에서 읽어야 함)
```

## 4. 페이지 요청과 해제: pin count *(p.21~26)*

질문: 지금 읽고 있는 page를 Buffer Manager가 내보내면 안 된다. 사용 중인지 어떻게 알까?

**Pin count**: 그 frame의 page를 지금 사용 중인 요청자 수. `0`일 때만(iff) 내보낼 수 있다.

```
getPage(P1)    // pin_count++  → 1   "나 쓰는 중"
... 사용 ...
unpin(P1)      // pin_count--  → 0   "다 썼음"
```

(`unpin`은 설명용 이름. 슬라이드에는 함수 원형이 없다.)

### 두 요청자가 같은 page를 쓸 때

| 순서 | 사건 | P1 pin count | P1 dirty | 교체 가능? |
|---|---|---|---|---|
| 1 | A가 P1 요청 | 1 | 0 | X |
| 2 | B가 P1 요청 | 2 | 0 | X |
| 3 | A가 unpin | 1 | 0 | X |
| 4 | B가 P1 수정 | 1 | 1 | X |
| 5 | B가 unpin | 0 | 1 | O (write back 필요) |

1비트가 아니라 개수인 이유가 3번 줄이다. A가 끝났어도 B는 아직 쓰고 있다.

### 요청이 들어오면 *(p.22)*

1. 요청한 page가 pool에 **없으면**
    - a. `pin_count == 0`인 frame을 하나 고른다
    - b. 그 frame이 dirty면 디스크에 쓰고 clean으로 표시
    - c. 요청한 page를 그 frame에 읽어온다
2. page를 **pin**하고 **주소를 반환** (pool에 있었으면 바로 여기부터)

sequential scan처럼 다음 요청이 예측되면 여러 page를 미리 읽어둘 수 있다(**pre-fetch**).

### 다 쓴 다음, 요청자가 할 일 *(p.24)*

- 수정했으면 **dirty bit set**
- **unpin**, 가능한 한 빨리

| 일 | 누가 |
|---|---|
| pin (`pin_count++`) | Buffer Manager |
| unpin | 요청자 |
| dirty bit set | 요청자 |
| 교체할 frame 선택, write back | Buffer Manager |

요청자가 unpin 하는 이유: Buffer Manager는 요청자가 언제 다 썼는지 알 수 없다. 주소를 넘긴 뒤의 읽기·쓰기는 메모리에 직접 접근하는 것이라 Buffer Manager를 거치지 않는다.

교체할 때는 **Concurrency Control과 Recovery** 쪽에서 추가 I/O를 만들 수 있다. **Write Ahead Log** 프로토콜(나중에 배움).

### 확인 문제 *(p.24, p.26)*

Q1. 목적과 메커니즘 짝짓기 (i. Dirty bit / ii. Pin count / iii. 둘 다 아님)

| 목적 | 답 |
|---|---|
| A. page의 인기도(popularity) 추적 | iii |
| B. 사용 중인 page가 교체되지 않도록 보장 | ii |
| C. eviction 때 write back 하도록 보장 | i |

A: P1은 100번 요청됐지만 매번 unpin 해서 pin count 0, P2는 처음 요청돼 사용 중이라 1이다. pin count는 지금 이 순간의 사용자 수라서 인기도를 알 수 없다.

Q2. Buffer Manager가 page를 pin 하는 시점은? (A. 매 요청마다 / B. 디스크에서 frame으로 읽을 때)
A. A.

Q3. Buffer Manager가 page를 unpin 하는 시점은? (A. eviction 때 / B. dirty 될 때 / C. 절대 안 함)
A. C. unpin은 요청자가 한다.

Q4. Buffer Manager가 page가 dirty인 걸 아는 이유는? (A. Write 요청이 왔으니까 / B. file/index management 코드가 dirty bit를 set 했으니까 / C. 둘 다)
A. B.

Q5. 다 쓰고도 unpin을 안 하면?
A. 그 page는 frame에서 못 나간다. 모든 frame이 pinned면 내보낼 후보가 없어 새 요청을 처리하지 못한다. 기다리게 할지 에러를 낼지는 슬라이드에 없다.

## 5. 교체 정책: LRU와 Clock *(p.27~39)*

교체 대상을 고르는 규칙이 **replacement policy**다. 슬라이드에는 **LRU, Clock, MRU(Most Recently Used)** 가 나온다. 정책에 따라 I/O 횟수가 크게 달라질 수 있고, 이는 **접근 패턴**에 달려 있다 *(p.27)*.

### LRU *(p.27~29)*

**LRU**: unpinned frame 중에서 가장 오래전에 사용이 끝난 page를 내보내는 정책.

`Last Used`는 마지막으로 unpin 된 시각. 각 요청이 바로 unpin 된다고 가정, 괄호 안이 Last Used.

| 시각 | 요청 | Frame 1 | Frame 2 | Frame 3 | 결과 |
|---|---|---|---|---|---|
| 1 | P1 | P1 (1) | | | miss |
| 2 | P2 | P1 (1) | P2 (2) | | miss |
| 3 | P3 | P1 (1) | P2 (2) | P3 (3) | miss |
| 4 | P1 | P1 (4) | P2 (2) | P3 (3) | hit |
| 5 | P4 | P1 (4) | P4 (5) | P3 (3) | miss, P2 교체 |

P1이 가장 먼저 들어왔지만 시각 4에 다시 써서 살아남았다. 기준은 들어온 순서가 아니라 **마지막으로 쓴 시점**이다.

- **장점**: 직관적이고 단순. 인기 page를 반복 접근하는 경우(**temporal locality**)에 좋다.
- **단점**: 비용이 클 수 있다. 교체할 때마다 Last Used의 최솟값을 찾아야 한다(find min, **priority heap** 필요).

그래서 LRU를 근사하면서 더 싸게 만든 것이 **CLOCK**이다.

### 확인 문제 *(p.28)*

| FrameId | PageId | Dirty? | Pin Count | Last Used |
|---|---|---|---|---|
| 1 | 1 | N | 0 | 43 |
| 2 | 2 | Y | 1 | 21 |
| 3 | 3 | N | 0 | 22 |
| 4 | 6 | N | 2 | 11 |
| 5 | 4 | N | 0 | 24 |
| 6 | 5 | N | 0 | 15 |

Q. page 7을 요청하면 몇 번 frame을 교체하나? write back이 필요한가?
A. 6번 frame. 4번은 Last Used가 가장 작지만 pin count 2라 후보에서 빠진다. 남은 1·3·5·6 중 가장 작은 것이 6번(15). dirty N이라 write back은 필요 없다.

### Clock *(p.30~37)*

질문: 정확한 사용 시각을 다 비교하지 않고, "최근에 썼는지"만 대충 알 수는 없을까?

**Clock**: frame을 원형으로 놓고 바늘을 돌리면서, 최근에 참조된 frame에는 한 번 더 기회를 주는 LRU 근사 정책.

- **clock hand**: 다음에 검사할 frame (pool 전체에 하나)
- **reference bit**: frame마다 1비트, 최근에 참조됐는지 표시

| 보고 있는 frame | 할 일 |
|---|---|
| pin count > 0 | 그냥 skip |
| pin count 0, ref bit 1 | ref bit를 0으로 바꾸고 skip (**second chance**) |
| pin count 0, ref bit 0 | **교체** |

슬라이드 예제 `Read page 7` *(p.32~37)*, 시작 **hand = 1**:

| Frame | PageId | Pin | Ref |
|---|---|---|---|
| 1 | 1 | 1 | 1 |
| 2 | 2 | 1 | 1 |
| 3 | 3 | 0 | 1 |
| 4 | 4 | 0 | 0 |
| 5 | 5 | 0 | 0 |
| 6 | 6 | 0 | 1 |

| hand | 상태 | 행동 | 바뀌는 것 | 슬라이드 |
|---|---|---|---|---|
| 1 | pin 1 | skip | 없음 | p.33 |
| 2 | pin 1 | skip | 없음 | p.33 |
| 3 | pin 0, ref 1 | second chance | Frame 3의 ref → 0 | p.34 |
| 4 | pin 0, ref 0 | 교체 | page 4 → page 7 | p.35 |

교체할 때 하는 일 *(p.36~37)* (victim이 dirty면 먼저 write back):

1. page 7을 Frame 4에 읽어옴
2. **pin** (pin count 1)
3. **ref bit = 1**
4. **hand를 5로** 이동
5. Frame 4의 **pointer 반환**

Frame 6은 바늘이 안 갔으니 ref bit 1 그대로다.

ref bit가 1이 되는 시점은 자료마다 표현이 다르다. 이 슬라이드는 page를 요청받아 올리고 pin 할 때 set 하고(p.36, p.38 코드), 교재 R&G는 pin count가 0이 될 때로 설명하는 것으로 기억한다. 시험은 슬라이드 기준.

### 확인 문제

page 7은 unpin 됐고 **hand = 5**.

| Frame | PageId | Pin | Ref |
|---|---|---|---|
| 1 | 1 | 1 | 1 |
| 2 | 2 | 1 | 1 |
| 3 | 3 | 0 | 0 |
| 4 | 7 | 0 | 1 |
| 5 | 5 | 0 | 0 |
| 6 | 6 | 0 | 1 |

Q. `Read page 8`, `Read page 9`가 차례로 온다(사이에 unpin 없음). 각각 몇 번 frame에 들어가고, 끝난 뒤 hand는 어디며, ref가 1 → 0이 된 frame은?
A. page 8은 5번(hand → 6). page 9는 6번의 ref를 0으로, 1·2번은 pinned라 skip, 3번을 교체(hand → 4). ref가 바뀐 frame은 6번.

### Clock pseudocode *(p.38)*

슬라이드 오타를 고친 버전.

```c
page *clock_request_page(int &clk_hand, int pg_num) {
    retval = NULL;
    while (retval == NULL) {
        current = frame_table[clk_hand];
        // 교체 가능: pin 0, ref 0
        if (current.pin_count == 0 && current.refbit == 0) {
            if (current.dirty == 1)
                write_page(fi.page, frames[clk_hand]);
            read_page(pg_num, frames[clk_hand]);
            retval = frames[clk_hand];
            current.dirty = 0;
            current.pin_count = 1;
            current.refbit = 1;
        }
        // second chance
        else if (current.pin_count == 0 && current.refbit == 1) {
            current.refbit = 0;
        }
        // else: pinned, skip

        clk_hand = (clk_hand + 1) % MAX_FRAME;
    }
    return retval;
}
```

| 항목 | 뜻 |
|---|---|
| 이름 | Clock 정책으로 page를 요청 |
| `int &clk_hand` | 바늘 위치. 참조로 받아 다음 호출에도 이어짐 |
| `int pg_num` | 요청한 page 번호 |
| 반환값 | page가 올라간 frame의 포인터 |
| 실패 반환 | 없음. 전부 pinned면 이 코드는 계속 돈다 |

이 함수는 요청한 page가 **pool에 없을 때**의 처리만 담고 있다. `fi.page`는 지금 그 frame에 들어 있는 page. `clk_hand` 갱신이 `if` 바깥이라 교체에 성공해도 바늘은 한 칸 나아간다.

| 슬라이드 원문 오타 | 의도 |
|---|---|
| `current.refbit == 0;` | `current.refbit = 0;` |
| `clk_hand += (clk_hand + 1) % MAX_FRAME;` | `clk_hand = ...` |
| `// else pin_count > 1` | `pin_count > 0` |

### 확인 문제 *(p.39)*

(A. Neighbor pointer / B. Last use time / C. Reference Bit / D. Dirty Bit / E. Current Frame)

| 질문 | 답 |
|---|---|
| LRU가 frame마다 추가로 유지하는 정보 1개 | B |
| Clock이 추가로 유지하는 정보 2개 | C, E (E는 clock hand로 pool 전체에 하나) |
| LRU보다 CLOCK을 선호하는 이유 | LRU를 그럭저럭 흉내 내면서 비용이 낮다 |
| reference bit의 목적 (A. 사용 중인 page 교체 방지 / B. 이 page보다 덜 최근에 사용된 page 식별 / C. write back 보장) | B |

## 6. Sequential flooding: LRU vs MRU *(p.40~72)*

### 문제 상황 *(p.40~54)*

frame 6개, 파일은 page 1~7, 처음부터 끝까지 반복 scan, LRU, 읽고 바로 unpin. page 1~6까지 읽은 직후에서 `7 → 1 → 2 → 3`을 요청하면 전부 miss이고 1, 2, 3, 4가 차례로 쫓겨난다. **바로 다음에 필요한 page를 매번 방금 내보내는** 구조다.

**Sequential flooding**: buffer pool보다 큰 파일을 반복해서 sequential scan할 때, LRU가 곧 필요한 page를 계속 내보내 hit rate가 0%가 되는 현상 *(p.55)*.

- 반복 sequential scan은 DB에서 매우 흔하다. 나중에 배울 **nested-loops join**이 대표적.
- LRU의 근사인 Clock도 같은 문제를 겪는다.

### MRU *(p.56~71)*

**MRU(Most Recently Used)**: unpinned frame 중에서 가장 최근에 사용한 page를 내보내는 정책.

방금 쓴 page(다음에 가장 늦게 필요한 쪽)를 내보내므로 나머지가 남아 hit가 난다.

| 요청 | 결과 | 요청 후 pool | 누적 hit / 요청 |
|---|---|---|---|
| 1~6 (첫 scan) | miss | 1 2 3 4 5 6 | 0 / 6 |
| 7 | miss, 6 교체 | 1 2 3 4 5 7 | 0 / 7 |
| 1~5 | 전부 hit | 1 2 3 4 5 7 | 5 / 12 |
| 6 | miss, 5 교체 | 1 2 3 4 6 7 | 5 / 13 |
| 7 | hit | 1 2 3 4 6 7 | 6 / 14 |
| 1~4 | 전부 hit | 1 2 3 4 6 7 | 10 / 18 |
| 5 | miss, 4 교체 | 1 2 3 5 6 7 | 10 / 19 |

### 일반식 *(p.72)*

frame $B$개, 파일 $N$ page ($N > B$)

| 구간 | pass당 hit |
|---|---|
| 첫 pass | $0$ |
| 다음 $B-1$개 pass | $B$ |
| 다음 $N-B$개 pass | $B-1$ |
| 이후 | 위 두 구간 반복 |

첫 pass를 빼면 한 주기는 $N-1$개 pass, 요청 $N(N-1)$번이다.

$$\text{hit rate} = \frac{B(B-1) + (B-1)(N-B)}{N(N-1)} = \frac{B-1}{N-1}$$

예제는 $B=6$, $N=7$이므로 $5/6$, 약 83%. LRU는 0%.

## 7. Prefetch *(p.73~74)*

**Prefetch**: page 하나를 요청할 때 곧 필요할 연속된 page 묶음(run)까지 Disk Space Manager에게 함께 요청하는 기법.

```
prefetch 없음:  P1 요청 → 읽기 → 처리 → P2 요청 → 읽기 → 처리 → ...
prefetch 있음:  P1~P5 한 번에 요청 → P1 처리 → P2 처리 → ...
```

### 왜 도움이 되나

1. **random I/O 비용을 나눠 낸다(amortize).** seek와 rotational latency를 한 번 내고 여러 page를 가져온다.
2. **I/O가 도는 동안 계산할 수 있다.** disk와 CPU는 "병렬 장치"다.

| 읽는 방식 (17강 숫자) | 시간 |
|---|---|
| 1KB 하나 | 약 14.23ms |
| 64KB 연속 | 약 18.33ms |

교체 정책이 "뭘 남길까"라면 prefetch는 "뭘 미리 가져올까"다. 둘 다 miss 비용을 줄이려는 것.

Q. "뒤의 page를 읽는 동안 CPU는 앞의 page를 처리한다"는 게 무슨 말인가?
A. 디스크에서 읽어오는 일은 CPU가 직접 하지 않는다. CPU는 읽기를 시켜만 놓고, disk controller가 RAM으로 옮긴 뒤 알려준다(DMA). 그동안 CPU는 다른 일을 할 수 있다.

읽기 한 칸과 처리 한 칸이 같은 시간이라고 단순화하면(`R` 읽기, `C` 처리):

하나씩 요청:

```
시간    1    2    3    4    5    6
disk   R1   --   R2   --   R3   --
CPU    --   C1   --   C2   --   C3
```

미리 요청:

```
시간    1    2    3    4
disk   R1   R2   R3   --
CPU    --   C1   C2   C3
```

P1이 frame에 다 올라오면 CPU는 P1을 처리하고, 그 사이 disk는 P2를 다음 frame으로 옮긴다. 한 page를 읽으면서 그 page를 처리하는 게 아니라 **서로 다른 page를 두 장치가 동시에** 맡는다. CPU가 P2를 필요로 할 때는 이미 올라와 있거나 읽기가 먼저 시작돼 있어 대기가 줄어든다. 처리가 읽기보다 빠르면 CPU가 여전히 기다릴 수 있다.

### 확인 문제 *(p.74)*

| 질문 | 답 |
|---|---|
| Sequential flooding은 교체 정책과 상관없이 hit rate를 망친다 | F |
| MRU는 모든 경우에 LRU보다 우세하다 | F |

| 접근 패턴 | LRU | MRU |
|---|---|---|
| A. pool보다 큰 파일 반복 scan | Bad | Good |
| B. pool보다 작은 파일 반복 scan | Good | Good |
| C. pool보다 큰 파일에 독립 랜덤 접근 | Good | Bad |
| D. pool보다 작은 파일에 독립 랜덤 접근 | Good | Good |

- B, D: 파일이 pool에 다 들어가면 처음 한 번씩 miss 난 뒤 전부 hit다. victim을 고를 일이 없어 정책이 상관없다.
- C: hot page가 있다고(hot/cold) 가정한 답. 모든 page가 같은 확률로 요청되면 어떤 정책이든 hit rate가 대략 `frame 수 / page 수`로 비슷하다.

교체 정책이 일하는 시점:

```
page 요청
 ├─ pool에 있음        → 그대로 사용 (정책 안 씀)
 └─ pool에 없음
     ├─ 빈 frame 있음  → 거기에 올림 (정책 안 씀)
     └─ 빈 frame 없음  → 여기서만 정책이 victim을 고름
```

## 8. Hybrid 정책 *(p.75~76)*

접근 패턴마다 유리한 정책이 달라서, 현대 DBMS는 정책을 섞거나 더 정교한 정책을 쓰기도 한다.

| 접근 패턴 | 유리한 쪽 | 예 |
|---|---|---|
| 랜덤 접근 (hot/cold 있음) | LRU | 단순 lookup |
| 큰 파일 반복 sequential scan | MRU | 특정 join들 |

1. **DBMS가 아는 정보로 buffer manager에 힌트 주기**
    - 큰 쿼리는 처리 알고리즘을 알기 때문에 I/O 패턴을 예측할 수 있다.
    - 단순 lookup은 LRU가 대체로 잘 된다.
2. **더 정교한 확률적(stochastic) 정책**
    - **2Q, LRU-2, ARC** (슬라이드는 이름만 소개)
    - Wikipedia의 Page Replacement Algorithm 참고. 단 OS 중심 서술이라는 점 감안.

- hybrid는 드물지 않다. 예: index는 특수 처리, 나머지는 LRU-2
- **PostgreSQL은 CLOCK** 사용 (슬라이드 작성 시점 기준)
- AWS Aurora 같은 큰 클라우드 DBMS의 workload도 상상해보라고 한다.

## 9. DBMS vs OS buffer cache *(p.77)*

질문: OS 파일 시스템도 page를 캐시하는데, 왜 DBMS가 또 만들까?

OS 캐시에 맡기면 언제 디스크에 쓸지, 무엇을 남기고 미리 읽을지를 DBMS가 원하는 대로 통제할 수 없어서 자체 buffer manager를 둔다.

1. **Portability**: 파일 시스템마다 동작이 달라, OS에 기대면 환경에 따라 성능과 동작이 달라진다.
2. **강제 쓰기(force)**: "이 page를 지금 디스크에 써라"를 할 수 있어야 한다. OS의 write는 OS 버퍼에만 담기고 디스크에는 나중에 갈 수 있다. **Recovery**에 필요.
3. **참조 패턴을 DBMS가 안다**

| | OS | DBMS |
|---|---|---|
| 아는 것 | 지금까지 어떤 블록이 요청됐나 | 실행 중인 쿼리가 앞으로 뭘 읽을지 |

예: **B+-tree의 leaf scan**. 다음 leaf가 디스크에서 바로 옆이 아닐 수 있어 OS는 알 수 없지만, DBMS는 index 구조를 보고 안다. **교체와 prefetch 둘 다** 더 잘할 수 있다. (B+-tree는 index용 트리 구조, 21강)

## 10. 요약 *(p.78~79)*

Buffer Manager는 **디스크 page ID를 RAM 주소로 매핑하는 간접 계층**이다.

| 하는 일 | 수단 |
|---|---|
| 쓰는 동안 page를 RAM에 붙잡아 둠 | pin / unpin (unpin은 caller 책임) |
| 수정 사항을 잃지 않음 | dirty bit, write back |
| 참조될 가능성이 낮은 page를 내보냄 | LRU, Clock, MRU |
| 참조될 가능성이 높은 page를 미리 가져옴 | prefetch |

| | set / 증가 | unset / 감소 |
|---|---|---|
| Pin count | 요청 때, Buffer Manager | 다 쓴 뒤, 위 계층(요청자) |
| Dirty bit | 수정했을 때, 위 계층(요청자) | write back 하거나 새 page를 올릴 때, Buffer Manager |

- LRU, MRU, Clock을 손으로 돌릴 수 있어야 한다.
- Clock: 교체 대상 조건, ref bit의 set/unset 시점, ref bit의 목적
- Sequential flooding이 LRU(Clock)와 MRU에서 어떻게 나타나는지
- LRU와 Clock은 꽤 비슷하게 동작하고 비용은 Clock이 싸다 *(p.40)*. 슬라이드는 둘이 다르게 동작하는 경우를 직접 찾아보라고 한다.

### 마무리 확인

| 질문 | 답 |
|---|---|
| Buffer Manager가 하는 일 | 위 계층이 요청한 page의 메모리 주소를 준다. 없으면 pool에 올린다 |
| 빈 frame이 없을 때 miss 처리 순서 | victim 선택(pin 0) → dirty면 write back → 요청 page 읽기 → pin → 주소 반환 |
| Clock ref bit가 0이 되는 시점 | 바늘이 pin 0, ref 1인 frame을 볼 때 |
| DBMS가 buffer manager를 따로 두는 이유 | OS 정책에 따른 성능 차이를 막고, DBMS가 아는 접근 정보를 활용 |

## Self-study

1. unpin은 왜 Buffer Manager가 알아서 안 하고 **요청자가** 해야 할까?
2. sequential flooding이 뭐고, MRU는 왜 거기서 나아?
