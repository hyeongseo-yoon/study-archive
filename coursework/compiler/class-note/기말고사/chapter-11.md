# Chapter 11: Memory Allocation — 수업노트

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

*수업일: 2026-12-07 / 대응 정리노트: `notes/기말고사/chapter-11.md`*

---

## 0. 선수 지식 점검

- **Activation record(frame)**: saved FP, 지역변수, (호출 규약에 따라) 인자·return address가 들어간다. **함수 호출 시** sp가 frame 크기만큼 이동해서 frame이 생기고, **return 시** sp가 그만큼 되돌아가면서 frame이 통째로 사라진다.
- **heap이 필요한 이유**: 함수가 끝나면 frame이 사라지므로, 함수보다 오래 살아야 하는 데이터는 stack에 둘 수 없다.
- **Dangling pointer**: free된 메모리를 여전히 가리키고 있는 포인터. 그걸 **역참조하는 순간** 버그가 난다. NULL로 바꾸는 건 피해를 줄이는 방법.
- **그래프 탐색**: DFS/BFS + 방문 기록으로 cycle을 막는다. 오늘 mark phase가 정확히 이 구조.
- **Free list**: heap에서 지금 비어 있는 블록들을 연결 리스트로 이어둔 것.

```
heap:  [사용중][빈칸 16B][사용중][빈칸 64B][사용중]
free list: head → 빈칸16B → 빈칸64B → NULL
```

`malloc(32)`가 오면 free list를 따라가다 32B 이상인 블록(64B)을 찾아 앞쪽 32B를 내주고, 남은 32B는 free list에 남긴다. `free`하면 그 블록이 free list에 다시 들어간다.

---

## 1. Review: Storage Organization *(p.2~5)*

**Storage organization**: 프로그램의 메모리는 Code / Static Data / Stack / Heap으로 나뉘고, 컴파일러는 코드 생성뿐 아니라 이 데이터 영역을 어떻게 쓸지도 책임진다.

```
Low Addr
┌──────────────┐
│ Code         │  p.2: 코드가 아래 데이터를 조작함
├──────────────┤
│ Static Data  │  p.4: static/global 변수는 code 바로 다음
├──────────────┤
│ Stack        │  p.3: AR(main) → AR(f) → AR(g) 순으로 쌓임
│   ↓          │
│              │
│ Heap         │  p.5: 동적 할당 데이터
└──────────────┘
High Addr
```

- **p.2**: 컴파일러가 하는 일은 **코드 생성**과 **데이터 영역 사용 조율** 두 가지.
- **p.3**: 함수 호출 하나를 관리하는 정보 = **activation record(AR) = frame**. 호출마다 하나씩 쌓이고 return하면 사라진다.
- **p.4**: static 변수는 프로그램 내내 살아야 하므로 frame에 못 넣는다 → code 바로 뒤에 고정 영역(Static Data).
- **p.5**: 동적 할당된 값은 **그걸 만든 함수보다 오래 산다** (먼저 delete하지 않는 한). frame에도 못 넣고 크기도 컴파일 타임에 모르니 **heap**에 둔다.

⚠️ 슬라이드는 stack이 "low address부터 아래로(high 쪽으로) 자란다"고 그린다. 실제 x86-64 Linux는 stack이 high address에 있고 low 쪽으로 자란다. **시험은 슬라이드 그림 기준**으로 답한다.

이번 챕터의 주제는 결국 **heap을 누가, 언제 정리하느냐**다. stack은 return하면 알아서 정리되고 static은 정리할 필요가 없지만, heap은 그렇지 않다.

---

## 2~3. Manual vs. Automatic Memory Management *(p.6~7)*

두 슬라이드는 하나의 질문에 답한다. **"heap 메모리는 누가 free하냐?"**

### Manual: 프로그래머가 한다 *(p.6)*

**Manual memory management**: C/C++처럼 할당과 해제를 프로그래머가 직접 책임지는 방식이고, 그래서 버그가 나기 쉽다.

```c
// ① free를 잊음 → memory leak
void f() {
    int *p = malloc(100);
    return;              // p가 사라지면서 100B는 영영 회수 불가
}

// ② dangling pointer 역참조
int *p = malloc(4);
free(p);
*p = 3;                  // 이미 해제된 메모리에 씀
```

이 버그들이 찾기 어려운 이유: **"The bugs occur later in time."** 원인이 있는 곳과 증상이 나타나는 곳이 시간적으로 떨어져 있어서 큰 시스템에서는 추적이 정말 어렵다. (UAF 익스플로잇이 이 성질을 이용한다.)

**Q&A — 다른 malloc이 그 메모리를 가져가서 덮어쓰면 괜찮은 거 아닌가?**

순서에 따라 두 경우가 있고, **어느 쪽이든 깨진다.**

경우 1: 다른 malloc이 먼저 가져가고, 그 다음 `*p = 3`

```c
int *p = malloc(4);
free(p);
int *q = malloc(4);   // 같은 주소를 q가 받음
*q = 100;             // q 주인은 100을 넣어둠
*p = 3;               // ← p로 q의 데이터를 덮어씀
...
printf("%d", *q);     // 한참 뒤: 100인 줄 알았는데 3
```

깨지는 쪽은 **q를 쓰는 코드**다. q 코드는 잘못한 게 없는데 값이 바뀌었다. 버그는 `*p = 3` 줄에 있는데 증상은 `printf(*q)`에서 나온다.

경우 2: `*p = 3` 먼저, 그 다음 다른 malloc이 가져가서 덮어씀

```c
free(p);
*p = 3;
int *q = malloc(4);
*q = 100;             // 3이 덮어써짐
printf("%d", *p);     // p 주인은 3인 줄 아는데 100
```

3은 덮어써지지만 p는 아직 그 주소를 쓰고 있다고 믿는다 → **p 쪽 코드가 엉뚱한 값을 읽는다.** 덮어써진다는 것 자체가 "누군가의 데이터가 사라졌다"는 뜻이다.

추가로, malloc 구현은 free된 블록 안에 **free list 포인터(next)**를 저장한다. 다른 malloc이 가져가기 전에 `*p = 3`을 하면 그 next를 3으로 덮어쓰고, 다음 malloc이 free list를 따라가다 주소 3을 블록으로 착각해 크래시가 난다. 이것도 버그 위치와 크래시 위치가 다르다.

정리: free된 메모리는 **이미 남의 것**(다른 데이터든 allocator의 관리 정보든)이라서 거기에 쓰는 것도, 거기서 읽는 것도 둘 다 깨진다.

### Automatic: 런타임이 한다 *(p.7)*

**Automatic memory management**: 다시는 사용되지 않을 데이터를 런타임이 찾아서 대신 free해주는 방식.

- **Java(1990년대)** 이후 대중화.
- 핵심 작업은 "**다시는 사용되지 않을 데이터**"를 찾는 것 하나. 찾기만 하면 free는 그냥 하면 된다.

### "다시는 사용되지 않는다"를 정확히 판단할 수 없는 이유

```java
Obj x = new Obj();
int n = scanner.nextInt();   // 사용자 입력
if (n == 42)
    x.use();
// if문 이후로 x는 다시 안 나옴
```

`nextInt()` 직전 시점에서 x가 다시 쓰일지는 **아직 일어나지 않은 입력 n의 값에 달려 있다** (42면 쓰이고, 아니면 안 쓰인다). 코드를 전부 읽어도 확정할 수 없다. 일반적으로 "이 데이터가 미래에 쓰일까?"는 프로그램의 미래 실행을 알아야 답할 수 있어서 정확히 판정하는 건 불가능하다 (halting problem과 같은 종류의 문제).

그래서 GC는 질문을 바꾼다. "미래에 쓰일까?" 대신 **"지금 찾아갈 수 있나?"** → reachability.

---

## 4. Object Reachability *(p.8~9)*

### 직관

"프로그램이 **지금 손에 쥐고 있는 포인터들**만 가지고 이 객체까지 찾아갈 수 있나?"

### 최소 예시 *(p.8)*

```cpp
Obj * x = new Obj(A);
Obj * y = new Obj(B);
x = y;                 // A를 가리키던 유일한 포인터가 사라짐 → A unreachable
```

한 줄만 추가하면 결과가 달라진다.

```cpp
Obj * x = new Obj(A);
Obj * z = x;           // ← 추가
Obj * y = new Obj(B);
x = y;                 // z가 아직 A를 가리킴 → A reachable
```

### 추적 (p.8 코드)

| 실행 후 | x → | y → | A를 가리키는 포인터 | A 상태 |
|---|---|---|---|---|
| `x = new Obj(A)` | A | - | x | reachable |
| `y = new Obj(B)` | A | B | x | reachable |
| `x = y` | B | B | **없음** | **unreachable → garbage** |

A는 아직 메모리에 그대로 있지만, 그 주소를 아는 포인터가 하나도 없으니 **프로그램이 다시 A에 접근할 방법이 없다.** 그래서 안전하게 free해도 된다.

### 정의

**Reachable**: 객체 x가 reachable하다 ⟺ 레지스터(또는 stack의 포인터)가 x를 직접 가리키거나, **다른 reachable 객체 y가 x를 가리키는 포인터를 갖고 있을 때**. Unreachable 객체는 절대 사용될 수 없으므로 **garbage**다.

정의가 재귀적이라 실제로 찾을 때는 그래프 탐색이 된다 *(p.9)*.

- **Root**: 탐색 시작점. **register file, stack, global memory에 있는 포인터들**. 프로그램이 변수 이름으로 직접 접근할 수 있는 곳들.
- root에서 출발해 reachable 객체 안의 포인터를 계속 따라간다.

```
Register File, Frame1~3 (root)
      │ 직접 가리킴
      ▼
  B, C, E (파란색)  ──포인터 따라감──▶  A, G   → 여기까지 reachable
  D, F (빗금): 어떤 경로로도 도달 불가   → garbage
```

### 중요한 포인트: reachable ≠ 앞으로 쓰임

`n == 42` 예시에서 사용자가 7을 입력해도 x는 여전히 **reachable**이다 (변수 x가 root). 실제로는 다시 안 쓰이는데도 GC는 이 객체를 못 치운다.

| | 실제로 다시 쓰임 | 다시 안 쓰임 |
|---|---|---|
| **unreachable** | 불가능 (접근할 길이 없음) | ✅ GC가 수거 |
| **reachable** | GC가 남겨둠 (정상) | ⚠️ GC가 남겨둠 (낭비) |

reachability는 **안전한 쪽으로 근사**한 기준이다. unreachable이면 **100% 안 쓰이는 게 보장**되니 잘못 free할 일은 없고, 대신 일부 garbage는 놓친다. 이 오른쪽 아래 칸이 p.37의 "`x = NULL`로 직접 끊어줘야 한다"로 이어진다.

### Q&A — "직접 끊는다"는 건 개발자가 넣어줘야 한다는 뜻? GC로 안 되니까?

맞다. GC는 reachable한 건 절대 안 건드리니까, **"이건 이제 안 쓴다"는 걸 아는 사람(개발자)이 포인터를 직접 끊어서 unreachable로 만들어줘야** 한다.

```java
class Server {
    static List<Request> history = new ArrayList<>();

    void handle(Request r) {
        history.add(r);
        process(r);
    }
}
```

줄별 해석:

- **`class Server { ... }`**: 서버 역할 클래스. 변수 하나, 함수 하나.
- **`static List<Request> history = new ArrayList<>();`**
  - `List<Request>`: Request 객체들을 담는 리스트 타입. C로 치면 크기가 자동으로 늘어나는 `Request*` 배열.
  - `new ArrayList<>()`: 그 리스트를 heap에 실제로 하나 만든다.
  - `history`: 그 리스트를 가리키는 변수.
  - **`static`**: 클래스에 딱 하나 있는 변수 = **C의 전역 변수**. 프로그램이 끝날 때까지 살아 있고, GC 입장에서 **root**.
- **`void handle(Request r)`**: 요청이 들어올 때마다 호출. `r`은 heap의 Request 객체를 가리키는 지역 변수(포인터).
- **`history.add(r);`**: r이 가리키는 객체의 **주소를 리스트 안에 하나 더 저장**. 이제 그 객체를 가리키는 포인터가 두 개(지역변수 `r`, 리스트 안).
- **`process(r);`**: 요청 처리. 끝나면 이 Request는 더 이상 필요 없다.

함수가 끝난 뒤: `handle`이 return하면 frame이 사라지니 `r`도 사라진다. 그런데

```
root: history (static)
        │
        ▼
   [ArrayList] ── Request1, Request2, Request3, ... (요청 올 때마다 하나씩 추가)
```

| 질문 | 답 |
|---|---|
| Request 객체가 다시 쓰이나? | 처리 끝났으니 안 쓰임 |
| 이 객체를 가리키는 포인터가 남아 있나? | **리스트 안에 남아 있음** |
| 그 리스트는 reachable한가? | `history`가 root니까 reachable |
| GC 판정은? | root → 리스트 → Request로 도달 가능 → **reachable → 안 치움** |

요청이 백만 개 들어오면 Request 객체 백만 개가 전부 heap에 남는다. GC가 있는데도 메모리가 계속 는다 = **GC 언어의 memory leak**.

해결:

```java
void handle(Request r) {
    history.add(r);
    process(r);
    history.remove(r);   // ← 리스트에서 직접 빼줌 → 포인터가 끊김 → unreachable
}
```

변수 하나면 `= null`로, 리스트 안에 있으면 `remove`로 끊는다. p.37의 "개발자가 참조를 직접 바꿔줘야 한다"(`x = NULL`)와 같은 얘기.

C 스타일로 같은 상황을 보면 (GC가 있는 C라고 상상):

```c
int *g;                  // 전역 변수 → root

void f() {
    g = new_int(5);      // heap에 객체 하나 만들고 g가 가리킴
    printf("%d", *g);    // 여기서 한 번 쓰고
    g = NULL;            // ← 직접 끊어야 GC가 치울 수 있음
}
```

C의 leak과 비교하면 성격이 반대다.
- **C**: 포인터를 잃어버려서(unreachable) free를 못 함
- **GC 언어**: 포인터를 쓸데없이 쥐고 있어서(reachable) GC가 못 치움

(슬라이드 밖) 실제 JVM은 지역변수에 대해 8장의 **liveness analysis**로 "이후 안 읽히는 지역변수"를 root에서 빼기도 한다. 하지만 global이나 컬렉션 안의 참조는 컴파일러가 판단할 수 없으니 결국 개발자 몫. 시험은 슬라이드 기준 "`x = NULL`로 직접 끊어줘야 한다"만 기억.

### 확인 문제에서 나온 포인트

- 서로 가리키는 E ⇄ F도 **root에서 들어오는 경로가 없으면** garbage. cycle이 있다고 살아나지 않는다.
- G → C처럼 reachable 객체를 가리켜도, **G로 들어오는 경로가 없으면** garbage. reachability는 **root에서 나가는 방향**으로만 따진다.
- `x->next = y; y = NULL;` 이후 B는 x → A → B로 도달 가능하므로 reachable.

---

## 5~6. Garbage Collection 개요와 종류 *(p.10~11)*

**Garbage collection**: 필요할 때마다 객체를 할당하다가 공간이 부족해지면 unreachable 객체를 free하는 메커니즘.

- **두 단계** *(p.10)*: ① 새 객체 공간을 필요할 때 할당 → ② **공간이 바닥나면** unreachable 객체를 free.
- 일부 전략은 **공간이 바닥나기 전에** 미리 수거한다 (reference counting이 그 예).
- 종류 *(p.11)*: **Mark and Sweep / Stop and Copy / Conservative Collection / Reference Counting**.

---

## 7. Mark and Sweep *(p.12~21)*

**Mark and Sweep**: root에서 도달 가능한 객체에 표시(mark)를 하고, 표시가 없는 객체를 전부 free하는 2단계 GC.

### 7-1~7-2. Mark Phase *(p.12~13)*

직관: "root에서 출발해서 갈 수 있는 객체마다 **'살아있음' 도장**을 찍자."

준비물 *(p.12)*: 객체마다 **mark bit 1개**를 추가로 둔다. 처음엔 전부 0, mark phase에서 reachable 객체만 1로.

```
set todo = {all pointers accessible from root}
while (todo != empty)
    pop v in todo;
    if mark(v) = 0 then
        mark(v) = 1;
        for vi for the pointers in v
            todo = todo + {vi}
```

그래프 탐색 그대로다. `todo`가 탐색할 객체 목록(stack/queue), **mark bit가 방문 기록**.

**한 줄을 빼면?** A → B, B → A로 cycle이 있을 때
- 원래 코드: A mark, B를 todo에 → B mark, A를 todo에 → A pop, `mark(A) = 1`이라 **건너뜀** → 종료.
- `if mark(v) = 0` 줄을 빼면: A → B → A → B → … **무한 루프**.

**추적 (p.16 예제의 mark 부분)**: Root → A, 포인터 A → C, C → E, B → D. 처음엔 전부 mark 0.

| 단계 | pop | mark 검사 | 동작 | todo | mark된 객체 |
|---|---|---|---|---|---|
| 초기 | - | - | root가 가리키는 A를 넣음 | {A} | - |
| 1 | A | 0 | A ← 1, A 안의 포인터 C 추가 | {C} | A |
| 2 | C | 0 | C ← 1, C 안의 포인터 E 추가 | {E} | A, C |
| 3 | E | 0 | E ← 1, E 안에 포인터 없음 | {} | A, C, E |
| 끝 | todo가 비었으니 종료 | | | | **A, C, E = 1** / B, D = 0 |

B → D 포인터는 한 번도 안 따라갔다. B에 도달조차 못 했으니까.

**확인 문제 포인트**: root {A, D}, A → B, B → C, D → B일 때 queue로 돌리면 pop 순서가 A, D, B, B, C이고, 두 번째 B는 mark bit가 이미 1이라 건너뛴다. 그래서 mark phase는 reachable 객체 수만큼만 일하고 끝난다.

### 7-3~7-5. Sweep Phase *(p.14~16)*

**Sweep phase**: heap 전체를 처음부터 끝까지 훑으면서 mark 0인 블록은 free list에 넣고, mark 1인 블록은 다음 GC를 위해 0으로 되돌린다.

직관: "도장 안 찍힌 건 다 버리고, 도장 찍힌 건 다음 검사 때문에 도장을 지워두자."

```
// sizeof(p) is the size of the block starting at p

p = bottom(heap)
while p < top(heap)
    if mark(p) = 1
        mark(p) = 0;
    else
        add block p…(p+sizeof(p)-1) to freelist
    p = p + sizeof(p)
```

- `bottom(heap)`부터 `top(heap)`까지 **블록 단위로 전부** 순회.
- `p = p + sizeof(p)`: 블록이 heap에 빈틈없이 붙어 있어서 크기만큼 건너뛰면 다음 블록 시작.
- mark phase는 reachable 객체만 건드리지만, **sweep은 garbage 포함 heap 전체**를 건드린다. → Stop and Copy와 비교할 때 중요.

**reset을 빼면?** GC 1회차에 A가 mark 1을 받고, 이후 A가 garbage가 됐다고 하자. GC 2회차에서 mark phase는 A에 도달 못 하지만 **A의 mark는 1회차 값 1이 그대로** → sweep이 살아있다고 판단해서 안 치움 → leak. mark bit는 "**이번 GC에서** 도달했다"는 뜻이어야 하므로 sweep이 매번 0으로 지워준다.

**추적 (p.16)**: mark phase가 끝난 상태에서 시작. F는 원래 free 블록.

| p | mark | 동작 | free list |
|---|---|---|---|
| A | 1 | mark ← 0 | F |
| B | 0 | **free list에 추가** | F, B |
| C | 1 | mark ← 0 | F, B |
| D | 0 | **free list에 추가** | F, B, D |
| E | 1 | mark ← 0 | F, B, D |
| F | (이미 free) | - | F, B, D |

```
A(0)  B(0)  C(0)  D(0)  E(0)  F(0)
      ^free       ^free       ^free
```

- 살아남은 A, C, E는 **mark가 다시 0**. 그림에서 전부 (0)인 이유.
- B → D 포인터는 B 안에 남아 있지만 B 자체가 free 블록이 됐으니 의미 없음.
- free list 연결 순서는 구현마다 다를 수 있음. 중요한 건 **B, D가 free list에 들어갔다**는 것.

### 7-6. Class Exercise *(p.17)*

Root → A, 포인터 A → B, A → E, B → C, C → B, D → F, F → D. 처음 free list: H, G.

- Mark 후 mark 1: **A, B, C, E**
- Sweep 후 free list: **H, G, D, F** (원래 있던 H, G + 새로 추가된 D, F), 모든 객체 mark 0
- B ⇄ C는 살아남고 D ⇄ F는 수거된다. 차이는 **root에서 도달할 수 있느냐**.

### 7-7. Practical Implementation Issues *(p.18)*

- GC는 보통 **메모리가 바닥났을 때** 호출된다.
- 그런데 mark phase는 `todo`를 만들어야 하고, 그것도 메모리가 필요하다. reachable 객체 백만 개가 길게 연결돼 있으면 `todo`(DFS stack)도 그만큼 커질 수 있다.
- 즉 **메모리가 없어서 GC를 부른 건데 GC가 메모리를 달라고 하는** 모순. → **todo가 추가 메모리를 쓰면 안 된다.**

### 7-8. Pointer Reversal *(p.19~20)*

**Pointer reversal**: DFS로 내려갈 때 방금 따라간 포인터를 부모를 가리키도록 뒤집어두고, 돌아올 때 원래대로 복구해서 별도의 stack 없이 탐색하는 기법.

직관: "돌아갈 길을 따로 적어둘 종이가 없으면, **지나온 길 자체에 표시**를 해두자."

**일반 DFS vs pointer reversal** (A → B → C 체인)

일반 DFS: 돌아갈 곳을 stack에 쌓는다. 추가 메모리 O(n).

```
A 방문 → stack [A]
B 방문 → stack [A, B]
C 방문 → C에 더 갈 곳 없음 → stack에서 B 꺼내서 복귀 → A 복귀
```

Pointer reversal: stack 대신 변수 `prev` 하나.

```
A → B로 내려갈 때:  prev = A
B → C로 내려갈 때:  B의 포인터(원래 → C)를 → A로 뒤집음,  prev = B
```

이 시점의 돌아갈 길:

```
prev ──▶ B ──(뒤집힌 포인터)──▶ A
```

`prev`에서 출발해 뒤집힌 포인터만 따라가면 root까지 돌아간다. **stack이 객체들 안에 체인으로 들어가 있는 셈**이라 추가 메모리 O(1). 돌아올 때는 뒤집은 포인터를 **원래 방향으로 복구**한다.

**추적 (p.19~20)**: 객체 = `[mark bit | 포인터 필드1 | 포인터 필드2 | …]`. 처음 포인터: 0x100.필드1 → 0x200, 0x100.필드2 → 0x400, 0x200.필드1 → 0x300.

| 단계 | 슬라이드 | 동작 | 0x100 필드1 | 0x200 필드1 | prev ptr | mark (100/200/300/400) |
|---|---|---|---|---|---|---|
| ① | p.19 왼쪽 | 0x100 mark. 필드1을 따라 내려갈 준비 | → 0x200 | → 0x300 | - | 1/0/0/0 |
| ② | p.19 가운데 | **0x200으로 내려감**, mark. 돌아올 곳 0x100을 prev에 기록 | → 0x200 | → 0x300 | **0x100** | 1/1/0/0 |
| ③ | p.19 오른쪽 = p.20 왼쪽 | **0x300으로 내려감**, mark. 0x200.필드1을 **부모 0x100 쪽으로 뒤집고**, prev = 0x200 | → 0x200 | **→ 0x100 (뒤집힘)** | **0x200** | 1/1/1/0 |
| ④ | p.20 오른쪽 | 0x300에 더 갈 곳 없음 → prev(0x200)로 복귀하며 **0x200.필드1을 → 0x300으로 복구**. 0x100까지 올라가 **필드2(→ 0x400)** 탐색 | → 0x200 | **→ 0x300 (복구)** | 비워짐 | 1/1/1/(다음에 1) |

③ 시점의 경로:

```
prev ptr (변수) = 0x200
0x200.필드1     = 0x100   ← 뒤집힘
0x300           = 아무것도 안 바뀜 (방금 도착했으니까)

돌아가는 경로:  prev → 0x200 → (뒤집힌 필드1) → 0x100
```

0x300으로 가는 길은 따로 안 남겨도 된다. 지금 0x300에 있으니까, 돌아올 때 "방금 있던 곳 = 0x300" 값으로 0x200.필드1을 복구한다. **경로 저장의 시작은 prev 변수고, 그 다음부터는 뒤집힌 포인터가 이어준다.**

복구하지 않으면? GC가 끝나고 프로그램이 `0x200.필드1`을 읽으면 0x300 대신 0x100이 나온다 → 프로그램이 바로 엉뚱한 객체를 건드린다 (다음 GC도 망가짐). 그래서 복구가 필수.

**두 번째 trick: free list도 공짜로** *(p.19 두 번째 bullet)*: **free 블록 안에 다음 free 블록 주소를 적어둔다.** free 블록은 어차피 빈 공간이라 손해가 없다. (dangling pointer Q&A에서 나온 allocator의 next 포인터가 이 구조.)

**Q&A — todo는 "앞으로 방문할 곳"을 적는 건데, 그것도 종이가 필요한 거 아냐?**

pointer reversal에서는 "앞으로 갈 길"을 따로 적을 필요가 없다. **이미 객체 안에 적혀 있다.** ③ 시점에 앞으로 방문할 곳은 0x400인데, 일반 DFS라면 `todo = [0x400]`으로 0x100.필드2를 복사해뒀을 것이다. 하지만 0x400은 **0x100.필드2에 원래부터 있다.** 돌아갈 길만 확보하면 앞으로 갈 길은 자동으로 해결된다 (④에서 0x100으로 돌아가 필드2를 읽은 것).

| | 일반 DFS (todo/stack) | Pointer reversal |
|---|---|---|
| 앞으로 갈 길 | todo에 복사해둠 | 객체 필드에 원래 있음 → 다시 가서 읽음 |
| 돌아갈 길 | stack에 쌓음 | 뒤집힌 포인터 체인 + `prev` |
| 추가 메모리 | O(n) | O(1) |

비유를 고치면: "**앞으로 갈 길은 이정표(객체 필드)에 이미 적혀 있으니 따로 적을 필요가 없고, 그 이정표까지 돌아가는 길만 지나온 길 위에 표시해두면 된다.**"

(슬라이드 밖) 돌아왔을 때 "몇 번째 필드까지 처리했지?"도 알아야 하는데, 실제 구현(Deutsch-Schorr-Waite)은 객체 헤더 비트 몇 개에 저장한다. 시험 범위 아님.

**Q&A — 앞으로 갈 길을 적는 게 BFS, 갔던 길을 적는 게 DFS?**

그렇게 나뉘지 않는다. 반복문 BFS/DFS는 **둘 다 앞으로 갈 길(todo)을 적고**, 다른 건 꺼내는 순서뿐이다.

| | todo 자료구조 | 꺼내는 순서 |
|---|---|---|
| BFS | queue | 먼저 넣은 것부터 (FIFO) → 가까운 것부터 넓게 |
| DFS | stack | 나중에 넣은 것부터 (LIFO) → 한 갈래 끝까지 |

BFS의 queue에 있는 게 "앞으로 가야 할 길을 적은 종이"인 건 맞다. stack을 쓰는 반복문 DFS도 같은 종이를 쓴다. 슬라이드 pseudocode의 `pop`은 어느 쪽인지 정하지 않았다.

"갔던 길을 적는" 건 **재귀 DFS**다.

```c
void dfs(Obj *v) {
    if (mark(v)) return;
    mark(v) = 1;
    for (each pointer vi in v)
        dfs(vi);          // call stack에 "v의 몇 번째 필드까지 했는지"가 남음
}
```

- **앞으로 갈 길을 적는 방식**: todo를 쓰는 BFS, todo를 쓰는 DFS
- **갔던 길을 적는 방식**: 재귀 DFS, **pointer reversal** (call stack 대신 뒤집힌 포인터에 경로 저장)

pointer reversal이 DFS 전용인 이유: DFS는 현재 위치까지 오는 **경로가 딱 한 줄**이라 그 한 줄을 뒤집어두면 돌아갈 수 있다. BFS는 옆 갈래로 점프하므로 미방문 지점들이 여기저기 흩어져 있어 "지나온 길 하나"로 찾을 수 없다. 그래서 BFS는 frontier를 따로 저장할 수밖에 없다.

### 7-9. Memory Allocation in Mark and Sweep *(p.21)*

**Mark and Sweep의 할당**: free list에서 충분히 큰 블록을 잘라 할당하므로 fragmentation이 생기지만, 객체를 옮기지 않으니 포인터를 고칠 필요가 없고 C/C++에서도 쓸 수 있다.

```
할당 전:  Free → [ 8B ] → [  32B  ] → [ 8B ]
16B 요청: 32B 블록 선택 → 앞 16B 할당, 남은 16B는 free list에 남음
할당 후:  Free → [ 8B ] → [16B] → [ 8B ]     (그림의 빗금 = 할당된 부분)
```

**단점: fragmentation**. sweep은 garbage를 **있던 자리 그대로** free list에 넣는다.

```
[사용][free 8B][사용][free 8B][사용][free 8B]
```

free 공간이 합쳐서 24B인데 16B를 할당 못 한다 (연속된 16B 블록이 없음). 그래서 붙어 있는 free 블록은 **가능할 때마다 병합(merge)**한다.

**장점: 객체가 안 움직인다.** 살아남은 A, C, E는 원래 주소 그대로 → 포인터 수정 불필요 → **C/C++에도 적용 가능** (C에서는 포인터가 정수로 cast되거나 어디 숨어 있을지 몰라 옮기면 다 찾아 고칠 수 없다).

**Q&A — free 블록을 병합하면 살아남은 객체를 옮겨서 포인터를 고쳐야 하는 거 아냐?**

아니다. 병합은 **붙어 있는** free 블록끼리만 합친다.

```
병합 전:  [사용 A][free 8B][free 8B][사용 C]
병합 후:  [사용 A][   free 16B    ][사용 C]
```

A, C 주소는 그대로고, 바뀐 건 free list 기록뿐이다. 그래서 병합에는 한계가 있다. free 블록 사이마다 살아 있는 객체가 끼어 있으면 병합할 수 없다. 살아 있는 객체를 한쪽으로 모는 건 **compaction**이고, 이건 객체를 옮기니 포인터를 고쳐야 해서 Mark and Sweep은 하지 않는다.

| | 하는 일 | 객체 이동 | 포인터 수정 |
|---|---|---|---|
| 병합 (merge / coalescing) | 붙어 있는 free 블록끼리 합침 | 없음 | 불필요 |
| Compaction | 살아 있는 객체를 한쪽으로 몰아 빈 공간을 하나로 만듦 | 있음 | 필요 |

compaction을 GC 과정에서 공짜로 해버리는 게 **Stop and Copy**다.

**확인 문제 포인트**: `[사용 A][free][free][사용 B][free][사용 C][free][free][free]` (블록당 8B)에서 병합 후 최대 블록은 24B → 24B 요청은 되고 32B는 안 된다. free 공간 합계는 48B인데도 32B를 못 받는 게 fragmentation의 핵심.

---

## 8. Stop and Copy *(p.22~31)*

**Stop and Copy**: heap을 old/new 두 공간으로 나누고, old가 가득 차면 살아 있는 객체만 new로 연속 복사한 뒤 두 공간의 역할을 바꾸는 GC.

### 8-1~8-2. 구성과 복사 *(p.22~23)*

직관: "방이 꽉 차면, **필요한 물건만 빈 방으로 이사**시키고 옛 방은 통째로 비워버리자."

```
            Heap Ptr
               ↓
[ Allocated   |  빈 공간 ][          (예비)            ]
└──────── Old Space ─────┘└──────── New Space ─────────┘
```

- **Old space**: 실제로 할당하는 공간.
- **New space**: 평소엔 안 쓰고 GC 때를 위해 비워둔 예비 공간.
- **Heap pointer**: old space의 다음 빈 word.

할당이 얼마나 싼가:

```
Mark and Sweep 할당:  free list 순회 → 충분히 큰 블록 탐색 → 자르기 → 남은 부분 다시 넣기
Stop and Copy 할당:   obj = heap_ptr;  heap_ptr += size;     // 끝
```

빈 공간이 항상 heap pointer 뒤에 한 덩어리로 있으니 free list가 필요 없다.

**추적 (p.23)**: Old space A~F, root → A, A → C, C → F. reachable = A, C, F.

| 단계 | Old Space | New Space | Heap Ptr |
|---|---|---|---|
| GC 시작 (old 가득 참) | A B C D E F | (비어 있음) | old 끝 |
| reachable 식별 + 복사 | A B C D E F (그대로 둠) | **A C F** (연속으로) | F 다음 |
| **역할 교체** | → 새 **New space** (Invalid data) | → 새 **Old space**: A C F | F 다음 |

- **Garbage(B, D, E)는 아무것도 안 하고 남겨둔다.** 역할 교체로 그 영역은 새 new space(예비)가 되고, **다음 GC 때** 살아 있는 객체들이 거기로 복사되며 덮어써지니 지울 필요가 없다.
- 빈틈없이 붙여 복사하므로 살아 있는 객체가 앞쪽에 모이고 빈 공간은 뒤쪽 한 덩어리 → compaction이 자동으로 됨 → **fragmentation 없음.**

대가:
- 항상 heap의 **절반은 놀고 있다** (예비 new space).
- 객체가 이사 가니 **주소가 바뀐다.** 옛 포인터를 그대로 두면 안 쓰는 영역을 가리키게 되고, 그 영역은 다음 GC 때 다른 객체로 덮어써지므로 엉뚱한 객체를 읽게 된다 (dangling pointer와 같은 상황).

### 8-3. Pointer Adjustment: Forwarding Pointer *(p.24)*

**Forwarding pointer**: 객체를 new space로 복사할 때 old space의 원래 자리에 새 주소를 적어두는 것. 이후 옛 주소를 들고 온 포인터를 그 값으로 고칠 수 있다.

직관: "이사 갈 때 **옛 집 문에 새 주소를 붙여두자.**" (우편물 전송 서비스)

왜 필요한가: 객체 위치가 바뀌면 가리키던 **모든 포인터를 고쳐야** 하는데, 그 포인터들을 찾으려면 메모리 전체를 뒤져야 해서 **엄청 느리다.** 그래서 미리 다 찾지 않고 **만날 때 고치는(lazy update)** 방식을 쓴다.

**중요: 아래의 "포인터를 따라간다"는 프로그램이 접근하는 게 아니라 GC가 탐색하면서 따라가는 것이다.** 전부 old space가 가득 차서 GC가 시작된 뒤에 일어난다.

```
[프로그램 실행 중]
  new Obj() → heap_ptr 증가 → new Obj() → ... → old space 가득 참
  여기까지는 아무리 A에 접근해도 복사 안 일어남

[GC 시작 — 프로그램 멈춤]   ← 이름이 "Stop" and Copy인 이유
  root부터 포인터를 따라가며 reachable 객체 탐색
    p를 따라감 → A 발견 → 복사 + FWD 기록 + p 수정
    q를 따라감 → FWD 발견 → q만 수정
    ...
  역할 교체

[프로그램 재개]
  이제 p, q 모두 새 주소를 들고 있음
```

| | 포인터를 따라가서 객체를 발견하면 |
|---|---|
| Mark and Sweep | mark bit = 1 |
| Stop and Copy | new space로 복사 + old 자리에 FWD 기록 |

"포인터를 따라갔다 = reachable한 객체를 찾았다 = 살려야 한다 = 이사시킨다."

**주소로 한 단계씩** (p, q가 둘 다 A를 가리킴):

```
old space                 new space
0x100: [A의 내용]          0x900: (비어 있음)
p = 0x100, q = 0x100
```

1. GC가 p를 따라감 → 0x100에 A가 있음 (아직 복사 안 됨)
2. A의 내용을 **그대로** new space에 복사 (`0x900: [A의 내용]`, 이게 A')
3. old 자리에 새 주소를 덮어씀 = forwarding pointer (`0x100: [FWD → 0x900]`). 내용은 이미 옮겼으니 잃는 게 없다.
4. `p = 0x900`
5. GC가 q를 따라감 → 0x100에 FWD가 있음 → **복사하지 않고** `q = 0x900`

결과: p, q 둘 다 0x900의 **같은 객체 하나**를 가리킨다.

forwarding pointer가 없으면: 5에서 q가 0x100에 갔을 때 A의 내용이 그대로 있으니 한 번 더 복사(0x904)해버린다 → p는 0x900, q는 0x904 → **객체가 둘로 쪼개짐** ❌

그래서 forwarding pointer의 역할은 두 가지:
1. **새 주소 알려주기**: 옛 주소를 들고 온 포인터를 새 주소로 고친다.
2. **"이미 복사됨" 표시**: 두 번 복사하지 않게 막는다 = Mark and Sweep의 **mark bit 역할**. ("Stop and Copy에는 mark bit가 없는데 중복 방문을 어떻게 막냐"의 답)

**p.24 그림**:

```
[Fwd A][Invalid][Fwd C][Invalid][Invalid][Fwd F] | [A][C][F][        ]
└──────────── New Space (예전 old) ───────────┘   └── Old Space (예전 new) ──┘
```

- 살아 있던 A, C, F 자리에는 **Fwd(새 주소)**.
- garbage였던 B, D, E 자리는 **Invalid**. 아무도 올 일이 없으니 쪽지도 불필요.
- 포인터가 아직 예전 old 영역(지금의 new space)을 가리키면 그 자리의 Fwd를 읽어 고친다 ("update the pointer using the pointer in the new space").

**확인 문제 포인트**: old 0x200에 `[FWD → 0xA40]`이 있으면 GC는 복사하지 않고 포인터만 0xA40으로 고친다. "lazy"인 이유는 늦게 온 포인터들이 그 자리 값을 보고 알아서 바꾸기 때문이고, 반대 방식은 해당 주소를 참조하는 포인터를 메모리 전체에서 일일이 찾아야 해서 느리다.

### 8-4~8-6. Scan / Alloc 포인터와 구현 *(p.25~30)*

**Scan/alloc 방식**: new space를 start / scan / alloc 세 포인터로 나눠서, scan과 alloc 사이 구간을 todo 목록으로 써서 추가 메모리 없이 탐색한다.

직관: Mark and Sweep에서 todo가 추가 메모리를 쓰는 게 문제였다 → "**복사해 놓은 new space 자체를 todo 목록으로 쓰자.**"

```
start              scan              alloc
  ↓                  ↓                 ↓
  [ Copied+Scanned  ][ Copied only    ][   Empty   ]
                      └─ Work list ─┘
```

| 구간 | 의미 |
|---|---|
| start ~ scan | 복사도 했고, **안의 포인터도 처리 완료** |
| scan ~ alloc | 복사만 했고, **안의 포인터는 아직 안 봄** → **work list (= todo)** |
| alloc ~ | 비어 있음. 다음 복사는 여기에 |

- **복사**하면 alloc 위치에 붙이고 alloc 전진 → todo에 **추가**
- **scan** 위치 객체의 포인터를 처리하고 scan 전진 → todo에서 **pop**
- **scan == alloc**이면 todo가 빈 것 → 종료

scan ~ alloc 구간은 **queue**다 (뒤(alloc)에 넣고 앞(scan)에서 꺼냄). 그래서 이 방식은 **BFS**고, "앞으로 갈 길을 적은 종이"를 new space가 공짜로 제공하는 셈.

**mark pseudocode와 대응** *(p.26)*

| Mark phase | Stop and Copy |
|---|---|
| `todo = {root가 가리키는 것}` | root가 가리키는 객체를 복사 (Step #1) |
| `pop v in todo` | scan 위치의 객체를 꺼냄 |
| `if mark(v) = 0` | old 자리에 FWD가 없으면 |
| `mark(v) = 1` | 복사 + FWD 기록 |
| `todo = todo + {vi}` | alloc 위치에 붙임 |
| `while (todo != empty)` | `while (scan != alloc)` |

**추적 (p.27~30)**: Old space A~F, root → A, A → C, C → F, F → A (B → A, B → D 등은 garbage 쪽). reachable = A, C, F.

| 단계 | 슬라이드 | scan이 처리하는 객체 | 동작 | new space `[scanned \| work list]` |
|---|---|---|---|---|
| Step #1 | p.27 | - | root가 가리키는 **A 복사**, old A에 FWD | `[ \| A ]` |
| Step #2 | p.28 | A | A → C: old C에 FWD 없음 → **C 복사**, FWD 기록, **A의 포인터를 새 C로 수정** | `[ A \| C ]` |
| 반복 | p.29 | C | C → F: FWD 없음 → **F 복사**, FWD 기록, C의 포인터 수정 | `[ A C \| F ]` |
| 끝 | p.30 | F | F → A: **old A에 FWD 있음** → 복사 안 하고 F의 포인터만 새 A로 수정 (**lazy update**) | `[ A C F \| ]` → **scan == alloc → 종료** |

B, D, E는 한 번도 따라가지 않았다 → **복사도, 확인도 안 하고 그냥 버려진다.**

**Q&A — WL에 A가 있을 때, A를 scanned로 옮기고 C를 WL로 복사하는 건가?**

**A는 물리적으로 안 움직인다.** 구간 경계인 scan 포인터가 A 뒤로 넘어갈 뿐. 순서는 C 복사가 먼저, scan 전진이 나중 (A의 포인터를 다 처리해야 A가 scanned가 되니까).

```
처리 전:
          scan        alloc
           ↓           ↓
new:      [ A ]       [         ]
           └ WL ┘

① A 안의 포인터를 봄 → C를 가리킴, old C에 FWD 없음
② C를 alloc 위치에 복사, alloc 전진, old C에 FWD 기록
          scan              alloc
           ↓                 ↓
new:      [ A ][ C ]        [   ]
           └─ WL ──┘
③ A의 포인터를 새 C 주소로 고침
④ A의 포인터를 다 처리했으니 scan 전진
                scan        alloc
                 ↓           ↓
new:      [ A ][ C ]        [   ]
          scanned  └ WL ┘
```

A에 포인터가 여러 개면 ①~③을 포인터마다 반복하고 마지막에 ④를 한 번.
- **"WL에 넣는다"** = alloc 위치에 **복사**하고 alloc 전진
- **"scanned로 만든다"** = 그 객체의 포인터를 다 처리하고 scan 전진

객체는 복사될 때 딱 한 번만 움직이고, 이후엔 포인터 두 개가 지나가며 상태만 바뀐다.

**Q&A — 그럼 빈 공간/객체가 차곡차곡 쌓이는 형태? scanned는?**

new space는 앞에서부터 **빈틈없이 차곡차곡** 쌓인다.

```
start                 scan            alloc
  ↓                    ↓                ↓
  [ 객체 ][ 객체 ][ 객체 ][ 객체 ][ 객체 ][      빈 공간      ]
  └──── scanned ─────┘└─── WL ───┘
```

scanned 객체는 **할 일이 다 끝난 객체**: 이미 최종 위치, 안의 포인터도 전부 새 주소로 고쳐짐, GC가 끝날 때까지 다시 안 건드림. 종료 시점(scan == alloc):

```
start                      scan = alloc
  ↓                             ↓
  [ A ][ C ][ F ]               [       빈 공간       ]
  └── 전부 scanned ──┘
```

역할 교체 후 이 공간이 새 old space가 되고, **alloc 위치가 그대로 heap pointer**가 된다 (p.23 그림에서 Heap Ptr이 F 바로 뒤에 있던 이유).

**Q&A — 각 포인터가 처음에 어디서 시작하나?**

시작할 때는 **세 개 다 new space 맨 앞, 같은 위치**다 (p.27 위쪽 그림의 "Scan / Alloc"). 객체 하나 = 한 칸:

| 시점 | start | scan | alloc | new space |
|---|---|---|---|---|
| GC 시작 | 0 | 0 | 0 | `[ ][ ][ ]` 전부 비어 있음 |
| Step #1: root의 A 복사 | 0 | 0 | **1** | `[A][ ][ ]` |
| A scan → C 복사 | 0 | 0 | **2** | `[A][C][ ]` |
| A 처리 끝 | 0 | **1** | 2 | `[A][C][ ]` |
| C scan → F 복사 | 0 | 1 | **3** | `[A][C][F]` |
| C 처리 끝 | 0 | **2** | 3 | `[A][C][F]` |
| F scan → A는 FWD 있음, 포인터만 수정 | 0 | 2 | 3 | `[A][C][F]` |
| F 처리 끝 | 0 | **3** | 3 | scan == alloc → **종료** |

- **start**: 절대 안 움직임. new space 시작점 표시.
- **alloc**: **복사할 때마다** 전진.
- **scan**: **객체 하나를 처리 끝낼 때마다** 전진.

scan은 항상 alloc을 뒤에서 쫓아가고, 둘이 만나면 끝. **alloc − scan = WL에 남은 객체 수.**

**확인 문제 포인트**: Old P Q R S T, root → Q, Q → S, Q → P, S → Q, P → T, R → S → 최종 new space는 **Q S P T**. S를 scan할 때 S → Q를 따라가면 old Q에 FWD가 있으므로 복사 없이 포인터만 수정. R은 root에서 도달 불가라 한 번도 따라가지지 않고, R → S 포인터도 아예 읽히지 않는다.

### 8-7. Stop and Copy 정리 *(p.31)*

**Stop and Copy의 특성**: 할당이 포인터 증가뿐이고 수거도 살아 있는 객체만 건드려서 가장 빠른 GC로 여겨지지만, 객체를 옮기기 때문에 C/C++에는 쓸 수 없다.

1. **일반적으로 가장 빠른 GC 기법**. 이유가 2, 3.
2. **할당이 매우 싸다**: `heap_ptr += size` 한 줄. free list 탐색 불필요.
3. **수거가 비교적 싸다, 특히 garbage가 많을 때**: **reachable 객체만 건드린다.**

| | 일하는 양 |
|---|---|
| Mark and Sweep | mark: reachable 수 + **sweep: heap 전체** |
| Stop and Copy | **reachable 수만** |

heap에 객체 100만 개 중 살아 있는 게 100개면 Stop and Copy는 100개만 복사하고 끝. 대부분의 객체는 금방 죽는 경우가 많아 이 상황이 흔하다.

4. **C/C++은 객체를 복사해서 위치를 바꾸는 걸 허용하지 않는다.** C에서는 포인터를 정수로 바꿔 저장하거나 주소로 해시를 만들 수 있어서, 옮기면 그런 값들을 찾아 고칠 방법이 없다.

| | Mark and Sweep | Stop and Copy |
|---|---|---|
| 할당 | free list 탐색 (느림) | heap ptr 증가 (빠름) |
| 수거 비용 | heap 전체에 비례 | reachable 객체에만 비례 |
| fragmentation | 있음 (병합으로 완화) | 없음 (연속 복사) |
| 객체 이동 | 없음 → 포인터 수정 불필요 | 있음 → forwarding pointer 필요 |
| 메모리 효율 | heap 전체 사용 | **절반만 사용** (new space 예비) |
| todo 메모리 문제 | pointer reversal로 해결 | scan~alloc 구간으로 해결 |
| C/C++ | 가능 | 불가능 |

**확인 문제 포인트**: 매번 95%가 살아 있으면 **Mark and Sweep이 유리**. Stop and Copy는 95%를 전부 복사해야 하고 heap 절반을 예비로 비워둬야 한다. Mark and Sweep은 어차피 살아 있는 걸 대부분 훑는 거라 sweep 비용 손해가 적다.

---

## 9~10. GC and Types → Conservative Collection *(p.32~33)*

### 문제 *(p.32)*

reachable 객체를 찾으려면 **객체 안에서 포인터를 찾아야** 한다. C/C++에서는 포인터가 동적으로 cast돼서, 어떤 word가 포인터인지 정수인지 **타입 정보로 알 수 없다.** Java는 런타임이 "이 객체의 2번째 필드는 참조 타입"이라는 걸 정확히 알지만, C는 그런 정보가 남아 있지 않다.

**Conservative collection**: 포인터인지 알 수 없는 word가 포인터처럼 생겼으면 일단 포인터라고 가정하는 GC 방식.

직관: "이 8바이트가 포인터인지 정수인지 모르겠으면, **혹시 모르니까 포인터라고 치고 살려두자.**"

```c
long a = (long)malloc(16);   // 주소를 정수 변수에 저장 → 진짜 포인터 역할
long b = 0x7f0010;           // 그냥 정수인데, 우연히 객체 X의 주소와 같음
```

GC 입장에서는 둘 다 그냥 `long`이고 "heap 주소처럼 생겼다"는 점에서 구분이 안 된다.
- a를 포인터로 안 보면 → 살아 있는 객체를 free → **프로그램이 깨짐** ❌
- b를 포인터로 보면 → X가 garbage인데 살려둠 → **메모리 조금 낭비** (프로그램은 정상)

틀려도 안전한 쪽(살려두기)으로 판단하는 게 "conservative"의 뜻.

### 판정 기준 *(p.33)*

1. **정렬(aligned)**되어 있음 (예: 8의 배수)
2. **유효한 주소** (heap 범위 안, 실제 객체가 있는 위치)

| word 값 | aligned? | heap 범위 안? | 판정 |
|---|---|---|---|
| `0x7f0010` | ✅ | ✅ (객체 X 위치) | 포인터로 간주 → X reachable |
| `0x7f0013` | ❌ | ✅ | 포인터 아님 |
| `42` | ✅ | ❌ | 포인터 아님 |

### 결과

- reachable 객체를 **과대평가(overestimate)** → garbage가 남을 수 있고 **쓸 수 있는 메모리가 준다.**
- **그래도 C/C++에 Stop and Copy는 못 쓴다.** 객체를 옮기면 그 주소를 들고 있는 word를 새 주소로 고쳐야 하는데, b처럼 **진짜 정수일 수도 있는 값을 고치면 프로그램의 데이터 자체가 바뀐다.** "포인터일 수도 있다"까지는 판단해도 "포인터가 확실하다"는 모르니 값을 건드릴 수 없다.
- 그래서 conservative collection은 객체를 안 옮기는 **Mark and Sweep과 조합**한다. (슬라이드 밖: 실제 C/C++용 Boehm GC가 이 방식.)

---

## 11. Reference Counting *(p.34~36)*

### 11-1~11-2. 개념과 계산법 *(p.34~35)*

**Reference counting**: 객체마다 자신을 가리키는 포인터 수를 저장해두고, 대입할 때마다 그 수를 갱신하다가 0이 되는 즉시 free하는 방식.

직관: "메모리가 바닥날 때까지 기다리지 말고, **아무도 나를 안 가리키게 되는 바로 그 순간** 버리자." Mark and Sweep, Stop and Copy는 **공간이 부족할 때 한꺼번에** 수거하지만 reference counting은 **그때그때** 수거한다 (p.10의 "공간이 바닥나기 전에 수거하는 전략").

- **`new`는 reference count 1인 객체를 반환** (만들자마자 대입되는 변수 하나가 가리키니까).
- `rc(x)`: x의 reference count.
- x가 o를, y가 p를 가리킬 때 **모든 대입 `x = y;`는**:

```
rc(p) = rc(p) + 1;          // p를 가리키는 포인터가 하나 늘어남 (x)
rc(o) = rc(o) - 1;          // o를 가리키던 포인터가 하나 줄어듦 (x가 떠남)
if (rc(o) == 0) {free o;}   // 아무도 안 가리키면 즉시 free
x = y;
```

**왜 증가를 먼저 하나?** x와 y가 **이미 같은 객체**를 가리킬 때(o == p) `x = y;`를 실행하면 (rc는 1이라고 단순화):

```
원래 순서 (증가 먼저):
  rc(p) = 1 + 1 = 2
  rc(o) = 2 - 1 = 1    → 0 아님, 안전 ✅

순서를 바꾸면 (감소 먼저):
  rc(o) = 1 - 1 = 0    → free o   ← 아직 쓰는 객체를 해제!
  rc(p) = ...          → 이미 free된 객체의 rc를 수정 ❌
```

`x = x;` 같은 자기 대입에도 안전하려면 증가가 먼저여야 한다.

**추적**

```
x = new Obj(A);
y = new Obj(B);
z = x;
x = y;
z = y;
```

| 실행 후 | x | y | z | rc(A) | rc(B) | 일어난 일 |
|---|---|---|---|---|---|---|
| `x = new Obj(A)` | A | - | - | 1 | - | new는 rc 1 |
| `y = new Obj(B)` | A | B | - | 1 | 1 | |
| `z = x` | A | B | A | **2** | 1 | A를 가리키는 게 x, z 두 개 |
| `x = y` | B | B | A | 1 | **2** | A는 1 감소, B는 1 증가 |
| `z = y` | B | B | B | **0** | 3 | **A의 rc가 0 → 즉시 free** |

A가 free되는 시점은 메모리가 부족해서가 아니라 **마지막 포인터(z)가 떠나는 그 순간**이다.

**확인 문제 포인트**:

```cpp
a = new Obj(P);   // rc(P)=1
b = new Obj(Q);   // rc(Q)=1
a->next = b;      // rc(P)=1, rc(Q)=2
b = NULL;         // rc(P)=1, rc(Q)=1
a = NULL;         // rc(P)=0 → P free → P 안의 next도 사라짐 → rc(Q)=0 → Q free
```

P가 free되면 **P 안에 있던 포인터도 같이 사라지니까** Q의 rc도 연쇄적으로 줄어든다. 실제 구현도 free할 때 그 객체의 필드들이 가리키던 객체의 rc를 하나씩 줄인다.

### 11-3. 장단점 *(p.36)*

**Reference counting의 장단점**: 구현이 쉽고 큰 pause 없이 조금씩 수거하지만, 순환 구조를 수거하지 못하고 매 대입마다 rc를 갱신하느라 느리다.

**장점 ① 구현이 쉽다.** 대입마다 숫자 두 개 바꾸고 0인지 보면 끝. root 탐색, pointer reversal, forwarding pointer 다 필요 없다.

**장점 ② 큰 pause 없이 점진적(incremental)으로 수거 → QoS 유지에 유리**

| | 수거 시점 | 프로그램이 멈추는 시간 |
|---|---|---|
| Mark and Sweep / Stop and Copy | 메모리가 바닥났을 때 한꺼번에 | heap 크기나 reachable 수만큼 **한 번에 길게** |
| Reference counting | 대입할 때마다 조금씩 | **매번 아주 짧게** |

게임이나 실시간 서비스에서 GC 때문에 0.5초 멈추면 사용자가 바로 느낀다. reference counting은 긴 멈춤이 없어 **응답 시간 품질(QoS)**을 지키기 좋다. (60fps 게임 예: 총 작업량은 rc 비용만큼 늘지만 비용이 프레임마다 잘게 쪼개져서 화면이 뚝 끊기지 않는다.)

**단점 ① 순환 구조를 수거할 수 없다.** reachability 기준으로는 garbage인데 reference counting은 못 잡는다.

```
x ──▶ [객체1 rc=2] ──▶ [객체2 rc=1]
           ▲                │
           └────────────────┘
```

| 시점 | rc(객체1) | rc(객체2) | reachable? |
|---|---|---|---|
| 처음 | 2 (x, 객체2) | 1 (객체1) | 둘 다 reachable |
| `x = NULL` | **1** (객체2) | 1 (객체1) | **둘 다 unreachable** |

**서로가 서로를 세주고 있어서** rc가 영원히 1 → free 안 됨 → **memory leak**. 해결은 슬라이드 그림 아래 문장 **"Needs to set the pointer to NULL before x is not used"**: x를 버리기 전에 **개발자가 순환 고리 안의 포인터를 직접 NULL로 끊어야** 한다.

```
객체1->next = NULL;   // 먼저 순환을 끊음 → rc(객체2) = 0 → 객체2 free
x = NULL;             // rc(객체1) = 0 → 객체1 free
```

(A → B → C → A 순환 + r → A일 때: 처음 rc 2/1/1, `r = NULL` 후 1/1/1로 수거 불가. 같은 상황에서 Mark and Sweep은 root에서 도달 불가이므로 수거한다.)

**단점 ② 느리다.** **모든 대입**마다 rc를 읽고, 더하고, 빼고, 비교한다. `x = y;` 한 줄이 메모리 접근 여러 번짜리 코드가 된다. tracing GC는 평소 대입에 추가 비용이 없고 GC할 때만 비용을 낸다.

---

## 12. 자동 메모리 관리의 장단점 *(p.37)*

**자동 메모리 관리의 trade-off**: 심각한 storage 버그를 막아주지만, 프로그래머의 제어권을 줄이고 실시간 환경에서 문제가 될 수 있으며 leak을 완전히 막지도 못한다.

**장점**: dangling pointer, free 누락 같은 **심각한 storage 버그를 막는다.**

| 단점 | 오늘 배운 어디서 나왔나 |
|---|---|
| **프로그래머 제어권 감소**: 메모리 레이아웃, 해제 시점을 정할 수 없음 | Stop and Copy는 객체 주소를 마음대로 바꾸고, 언제 GC가 돌지도 런타임이 정함 |
| **실시간 애플리케이션에서 문제** | tracing GC는 한 번에 길게 멈춤 |
| **최적이 아닌 GC (memory leak)**: 안 쓰는 객체 참조를 개발자가 **명시적으로 끊어야** 함 (`x = NULL`) | `history` 리스트 예시, reference counting의 순환 구조 |

마지막 줄이 오늘 계속 나온 주제다. **GC가 판단하는 건 "reachable"이지 "앞으로 쓸지"가 아니므로**, 그 차이는 결국 개발자가 메워야 한다.

---

## 13. Optimizing Garbage Collection *(p.38)*

| 전략 | 설명 | 해결하려는 문제 |
|---|---|---|
| **Concurrent** | GC 중에도 프로그램이 계속 실행됨 | 긴 멈춤 |
| **Generational** | 오래 살아남은(long-lived) 객체는 매번 스캔하지 않음 | 매번 같은 객체를 반복해서 훑는 낭비 |
| **Real time** | 멈추는 시간의 **상한**을 보장 | 실시간 애플리케이션 문제 |
| **Parallel** | 여러 collector가 동시에 작동 | GC 자체 속도 |

Generational은 Stop and Copy 장점과 이어서 기억: 대부분의 객체는 금방 죽고, 오래 산 객체는 앞으로도 오래 살 가능성이 높다. 그래서 새 객체만 자주 수거하고 (garbage가 많으니 Stop and Copy가 유리), 오래된 객체는 가끔만 본다.

---

## Self-study

1. `x = y;`를 바꾼 reference counting 코드에서 rc 증가를 감소보다 먼저 하는 이유를 한 문장으로 말해봐.
2. 아래 상황에 맞는 GC 최적화 전략을 p.38의 네 개(Concurrent / Generational / Real time / Parallel) 중에서 골라봐.
    1. 서버 heap에 몇 시간째 살아 있는 캐시 객체가 수백만 개 있는데, GC가 돌 때마다 이걸 매번 다 훑고 있다.
    2. 로봇 제어 프로그램인데, GC 때문에 멈추는 시간이 어떤 경우에도 5ms를 넘으면 안 된다.
3. (종료 질문) 오늘 배운 GC 네 가지(Mark and Sweep, Stop and Copy, Conservative Collection, Reference Counting)를 네 말로 각각 설명해봐. 각각에 대해: 어떻게 동작하는지 한두 문장 / 대표적인 장점 하나, 단점 하나 / C/C++에서 쓸 수 있는지 여부.
