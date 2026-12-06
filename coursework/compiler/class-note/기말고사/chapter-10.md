# Chapter 10: Register Allocation — 수업노트

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

*수업일: 2026-12-06 / 대응 정리노트: `notes/기말고사/chapter-10.md`*

---

## 1. ISA: What the Compiler Knows *(p.2)*

컴파일러 입장에서 CPU와 메모리는 크게 세 가지 요소로 나뉜다.

1. **Compute Units (ALU 등)**
   - Add, Sub 같은 실제 연산을 수행하는 유닛.
   - Compute Unit은 **Register File**하고만 직접 데이터를 주고받으면서 연산한다.
2. **Register File**
   - **접근 속도가 매우 빠른(Fast Access)** 대신 **용량이 매우 작다(Limited Capacity)**.
3. **Memory**
   - **용량이 아주 큰(Large Capacity)** 대신 **접근 속도가 느리다(Slow Access)**.
   - Register File ↔ Memory 사이의 데이터 이동은 오직 **Load / Store** 명령어로만 일어난다.

메모리 레이아웃 관점에서 낮은 주소(Low Addr) 쪽에 **Code (Instructions)**가 들어가고, 높은 주소(High Addr) 쪽에 **Data**가 들어간다.

결국 컴파일러가 코드를 잘 짠다는 건, **느린 Memory에 Load/Store하는 횟수를 줄이고, 빠르지만 개수가 제한된 Register File을 최대한 알뜰하게 쓰도록 만드는 것**이다.

---

## 2. Storage Class Selection Problem *(p.3)*

**Storage Class Selection**은 프로그램의 각 데이터를 **Register File에 둘지, Memory에 둘지** 결정하는 문제다.

1. **All memory approach**
   - 모든 변수를 memory에 두는 방식.
   - 구현은 제일 쉽지만 매번 Load/Store를 해야 해서 성능이 많이 떨어진다.
2. **Standard approach** (보통 컴파일러가 쓰는 방식)
   - **Globals / Statics** ➔ **Memory**에 둔다. (함수 실행이 끝나도 수명이 유지되고 여러 곳에서 접근해야 하므로)
   - **Locals (지역 변수)**:
     - **Composite types (structs, arrays 등)** ➔ **Memory**에 둔다. (크기가 크거나 인덱싱/오프셋으로 접근해야 해서 고정된 레지스터 몇 개에 담기 어렵다)
     - **나머지 스칼라 지역 변수들** ➔ 일단 **Virtual register**에 둔다.

> **Q&A — 실제로 매핑하는 것도 컴파일러가 하는 건가?**
> 그렇다. **Virtual register → 실제 ISA 레지스터**로 매핑하는 건 전부 **컴파일러(백엔드)**가 하는 일이다. 앞단에서 IR을 만들 때는 레지스터 개수 걱정 없이 `t1, t2, t3...`처럼 가상의 레지스터를 마음대로 만들어 쓰다가, 최종 어셈블리를 뽑기 전에 컴파일러가 Register Allocation 단계에서 이걸 실제 CPU가 가진 레지스터로 바꿔 넣는다. (하드웨어 CPU 내부의 Register Renaming과는 별개이며 6절에서 구분해 다룬다.)

---

## 3. Code Generation of IR *(p.4)*

중간 코드(IR)를 생성할 때 `igen(e, t)` 함수는 표현식 `e`의 값을 계산해서 레지스터 `t`에 넣는 코드를 생성한다.

```
igen(e1 + e2, t) =
    // t1 and t2 are fresh reg
    igen(e1, t1)
    igen(e2, t2)
    t := t1 + t2
```

필요할 때마다 새 레지스터(`t1`, `t2`)를 마구 뽑아서 쓴다. 이렇게 **레지스터 개수가 무한(unlimited)하다고 가정**하기 때문에, 코드 생성(code generation)이나 최적화(optimization) 로직이 단순해진다.

---

## 4. Register Allocation *(p.5)*

IR 생성과 최적화 단계까지는 레지스터가 무한하다고 가정하지만, 실제 CPU에는 레지스터가 한정돼 있으므로 최종 assembly로 내보내기 전에 줄여주는 추가 과정이 필요하다.

**Register Allocation**이란, **무한한 temporary를 쓰는 중간 코드를 실제 머신 레지스터 개수 이하의 temporary만 사용하도록 다시 쓰는 과정**이다.
- 예: 32-bit x86 ISA는 범용 레지스터(general-purpose register)가 **8개**뿐이다.
- 핵심 조건: 레지스터 개수를 제한해 넣은 뒤에도 **원래 프로그램의 동작(semantics)이 절대로 바뀌면 안 된다**.

---

## 5. Recall: Liveness Analysis *(p.6~8)*

### 5-1, 5-2. Liveness, dead code, transfer function *(p.6~7)*

- **Liveness(생존성)**란, 어떤 지점에서 변수에 들어있는 값이 **앞으로(미래에) 사용될 가능성이 있는지**를 말한다.
- **dead code 제거**: 어떤 대입문 직후에 그 변수가 dead(더 이상 사용되지 않음)라면 그 대입은 dead code다.

```
            x := 3        ← 이후 사용되지 않으므로 dead
            B > 0
           /      \
   y := z + w    y := 0
           \      /
            A := 6
```

- **USE[b]**: 블록 `b`에서 (정의되기 전에) **사용**되는 변수 집합
- **DEF[b]**: 블록 `b`에서 **정의(대입)**되는 변수 집합
- **IN[b] / OUT[b]**: 블록 `b`에 들어가기 직전 / 나온 직후의 live 변수 집합
- **transfer function**: `IN[b] = USE[b] ∪ (OUT[b] − DEF[b])`

```
x := 3            x := 3
   (x is dead)       (x is live)
x := 4            z := x
   (x is live)       (x is live)
y := x            y := x
```
- 왼쪽은 `x := 3` 직후에 바로 `x := 4`로 덮어쓰므로 첫 `x`는 dead. 오른쪽은 `z := x`에서 `x`를 읽으므로 live.

> **보충 설명 — `IN[b] = USE[b] ∪ (OUT[b] − DEF[b])` 직관과 추적**
>
> 이 공식이 묻는 질문은 **"블록 `b`에 들어가기 직전(`IN[b]`)에, 어떤 변수들의 값이 미리 살아 있어야 뒤에서 문제가 안 생길까?"**이다.
>
> 블록 끝 `OUT[b] = {x, y}`라고 가정하자 (다음 블록에서 `x, y`를 사용할 예정).
> - **경우 A (`DEF`만 있는 경우)**: `x := 10`
>   - `x`를 새로 덮어썼으므로(`DEF = {x}`) 블록 들어가기 전에 원래 `x`에 뭐가 있었는지 알 필요가 없다. 대신 `y`는 안 건드렸으니 살아 있어야 한다. → `IN[b] = {y}`
> - **경우 B (`USE`가 먼저 있는 경우)**:
>   ```
>   z := x + 1
>   x := 10
>   ```
>   - `x := 10`으로 덮어쓰기 **전에** `z := x + 1`에서 옛날 `x`를 먼저 읽었으므로(`USE = {x}`), 진입 전부터 `x` 값이 준비되어 있어야 한다. → `IN[b] = {x, y}`
>
> | 시점 | 명령어 | 살아있어야 하는 변수 | 이유 |
> |---|---|---|---|
> | 블록 끝 (`OUT[b]`) | - | `{x, y}` | 뒤 블록에서 `x, y`를 쓸 예정 |
> | 2번째 줄 직전 | `x := 10` | `{y}` | `x`를 새로 덮어쓰니 옛날 `x` 필요 없음 (`- DEF`) |
> | 1번째 줄 직전 (`IN[b]`) | `z := x + 1` | `{x, y}` | 여기서 옛날 `x`를 읽으니 살아있어야 함 (`∪ USE`) |
>
> 즉, 뒤에서 필요하다고 올라온 변수(`OUT`) 중 이 블록이 새로 값을 만들어주는 것(`DEF`)은 빼고 통과시키되, 덮어쓰기 전에 먼저 읽는 변수(`USE`)는 다시 합쳐준다.

> **확인 문제**: `OUT[b] = {a, b}`일 때, 아래 블록 `b`의 `IN[b]`는?
> ```
> c := a + 1
> a := 5
> d := c + 2
> ```
> - `c`는 쓰이기 전에 `c := a + 1`에서 먼저 정의되므로 `USE`에 들어가지 않는다.
> - `DEF = {a, c, d}`, `USE = {a}` → `IN[b] = {a} ∪ ({a, b} − {a, c, d}) = {a, b}`.

### 5-3. Liveness로 레지스터 간 interference 계산 *(p.8)*

이후 계속 쓰이는 메인 예제 CFG (각 명령어 앞뒤의 live 변수 집합 표시):

```
BB1:                       live-in {b,c,f}
    a := b + c
                           {a,c,f}
    d := -a
                           {c,d,f}
    e := d + f
                           {c,d,e,f}
  → BB2 (live-in {e,c}),  BB3 (live-in {c,d,e,f})

BB2:                       {e,c}
    f := 2 * e
                           {c,f}
  → BB4

BB3:                       {c,d,e,f}
    b := d + e
                           {b,c,e,f}
    e := e + 1
  → BB4 ({c,f}),  exit ({b})

BB4:                       {c,f}
    b := f + c
  → BB1 (back edge, {b,c,f}),  exit ({b})

exit: {b}   // b is live after exit
```

- **분기 합류 (`OUT[b]`)**: `BB1` 끝에서는 후속 블록 `BB2`의 `{e, c}`와 `BB3`의 `{c, d, e, f}`의 **합집합**인 `{c, d, e, f}`가 된다. `BB3` 끝도 `BB4`와 `exit`의 합집합인 `{b, c, f}`.
- 블록 내부 명령어 사이사이마다 "이 시점에 동시에 살아있는 변수들"을 뽑아낼 수 있다.

---

## 6. Registers in Architecture vs. Microarchitecture *(p.9~10)*

- **Architecture 관점 *(p.9)***: 4-Register 코드를 볼 때 `r1, r2, r3, r4` 4개짜리 물리 register file만 있다고 단순하게 상상하기 쉽다.
- **Microarchitecture 관점 *(p.10)***:
  - 실제 현대 CPU 내부에는 **100개 이상의 physical register**(`p1`~`p100`...)가 들어있지만, ISA 레벨에는 그중 극소수(예: 64-bit general-purpose register 8개)만 노출한다.
  - 실제 흐름: **Virtual RF (`r1~r4`) → Register Renaming (`rx → py`) → Physical RF (`p1~p100`) → ALU**
- **컴파일러**는 무한한 IR temporary를 **ISA에 노출된 제한된 레지스터 개수**로 줄여서 매핑하고(Register Allocation), **하드웨어**는 실행 중 ISA 레지스터를 내부의 더 많은 physical register로 다시 매핑(**Register Renaming**)해 병렬성을 높인다.

---

## 7. When to Reuse Registers? *(p.11)*

- **원칙**: **dead temporary의 레지스터는 재사용할 수 있다.**
- 두 temporary `t1`과 `t2`가 프로그램의 **어느 지점에서도 동시에 live가 아니라면**, 둘은 같은 레지스터를 공유할 수 있다.

```
         live: {b,c,d}
a := c + d          →   r1 := r1 + r2
         live: {a,b}
e := a + b          →   r1 := r1 + r3
         live: {e}
f := e + 1          →   r1 := r1 + 1
         live: {}
```

`a, c, e, f`는 단 한 지점에서도 동시에 live인 적이 없으므로 모두 `r1` 하나를 공유한다 (`b → r3`, `d → r2`).

> **Q&A — 대입 상황에서 왼쪽 레지스터를 우변 식에 있는 것과 같은 레지스터로 써도 된다는 뜻인가?**
> 반은 맞고 반은 조심해야 한다. 위 예시에서 `a := c + d`가 `r1 := r1 + r2`가 된 건 `c`가 이 줄에서 마지막으로 쓰이고 바로 죽었기 때문이다. 만약 뒤에서도 `c`를 또 써서 `a`와 `c`가 **동시에 live**가 된다면(`live: {a, b, c}`) 같은 레지스터를 쓰면 `c` 값이 덮어써져 망가진다.
> 반대로, 대입문 좌우가 아니더라도 **전혀 다른 위치의 두 변수(`c`와 `f`처럼)도 동시에 live인 지점이 하나도 없으면** 같은 레지스터를 공유할 수 있다. 핵심 기준은 **"두 변수가 단 한 순간이라도 동시에 live냐 아니냐"**다.

> **확인 문제**: 아래 코드에서 최소 몇 개의 레지스터가 필요한가?
> ```
> x := 1
> y := x + 2
> z := x + y
> return z
> ```
> - `y := x + 2` 직후 `x`와 `y`가 동시에 live이므로 2개 필요. `z`는 `x, y`와 동시에 live가 아니므로 기존 레지스터 재사용 가능 → **최소 2개**.

---

## 8. Register Interference Graph (RIG) *(p.12)*

**RIG**는 레지스터 간 간섭(interference)을 표현한 **무방향 그래프**다.
- **노드(Node)**: 각 temporary (변수)
- **간선(Edge)**: 프로그램의 **어느 지점에서든 동시에 live인 두 temporary**를 연결

메인 예제 CFG *(p.8)* 의 RIG:

```
        ┌──────── c
        │      / /|\
        │     / / | \
        │    a  b─e─d
        │     \ \ | /
        │      \ \|/
        └──────── f
```

| node | 이웃 (interference) | 차수 |
|---|---|---|
| a | c, f | 2 |
| b | c, e, f | 3 |
| c | a, b, d, e, f | 5 |
| d | c, e, f | 3 |
| e | b, c, d, f | 4 |
| f | a, b, c, d, e | 5 |

(전체 edge: `a-c, a-f, b-c, b-e, b-f, c-d, c-e, c-f, d-e, d-f, e-f`)
edge가 없는 쌍(`(a, b)`, `(a, d)`, `(a, e)`, `(b, d)`)은 동시에 live였던 적이 없으므로 같은 레지스터를 공유할 수 있다.

---

## 9. Graph Coloring *(p.13~15)*

### 9-1, 9-2. Register allocation = RIG coloring & 어려움 *(p.13~14)*

- **Register allocation은 RIG를 coloring하는 것과 같다.**
  - **edge로 연결된 노드끼리는 같은 색을 칠하지 않는다.**
  - **색 하나 = 물리 레지스터 하나** (예: 레지스터 8개 → 색 최대 8개).
- p.12 RIG의 4색 coloring 예시: `f → r1`, `a, e → r2`, `b, d → r3`, `c → r4`.
- **어려움**:
  1. Graph coloring은 **NP-hard**라 완벽하고 빠른 알고리즘이 없다 ➔ **heuristic** 사용.
  2. 주어진 레지스터 개수 `k`로는 **아예 coloring이 존재하지 않을 수도** 있다 (뒤에서 Spilling으로 해결).

### 9-3. Problem reduction heuristic *(p.15)*

- **핵심 원리 (Problem Reduction)**:
  - RIG에서 **이웃(edge)이 `k`개 미만(`차수 < k`, 즉 최대 `k - 1`개)인 노드 `n`**을 고른다.
  - `n`과 그 edge를 RIG에서 제거하고 남은 그래프가 `k`-colorable이면, 원래 그래프도 무조건 `k`-colorable이다.
- **2단계 알고리즘**:
  1. **Simplify**: 이웃이 `k`개 미만인 노드 `n`을 골라 **stack에 push**하고 그래프에서 제거한다 (이웃들의 차수도 1씩 줄어든다). 그래프가 빌 때까지 반복.
  2. **Select**: **stack을 pop하면서** 노드를 되돌리고 이웃들이 안 쓴 색을 배정한다.

> **Q&A — 왜 이웃이 `k`개가 아니라 `k`개 미만(`<= k - 1`)이어야 하나?**
> 예를 들어 `k = 4`색(빨, 파, 노, 초)일 때, 어떤 노드의 이웃이 `k`개(4개)라면 이웃 4명이 각각 빨·파·노·초를 다 써버려서 내가 칠할 색이 0개 남을 수 있다. 이웃이 최대 `k - 1`개(3개 이하)여야 이웃들이 모두 다른 색을 쓰더라도 최소 1개 색이 반드시 남는다.

---

## 10. Graph Coloring Example *(p.16~17)*

p.12의 RIG에 대해 **`k = 4`** coloring (시작 차수: `a(2), b(3), c(5), d(3), e(4), f(5)`):

### 10-1. Simplify (차수 < 4인 노드부터 stack에 push) *(p.16)*

| Step | 제거 node (제거 시점 차수) | 남은 그래프 | Stack (top → bottom) |
|---|---|---|---|
| 1 | `a` (2) | b, c, d, e, f | `a` |
| 2 | `d` (3) | b, c, e, f | `d, a` |
| 3 | `c` (3) | b, e, f (`f-b, f-e, e-b`) | `c, d, a` |
| 4 | `b` (2) | e, f (`f-e`) | `b, c, d, a` |
| 5 | `e` (1) | f | `e, b, c, d, a` |
| 6 | `f` (0) | (empty) | `f, e, b, c, d, a` |

처음에 `c`는 차수가 5였지만, `a`와 `d`가 빠지면서 차수가 3(`< 4`)으로 줄어 Step 3에서 제거할 수 있었다.

### 10-2. Select (pop 순서: `f → e → b → c → d → a`) *(p.17)*

- `f`: **파랑**
- `e`: **초록** (`f`와 인접)
- `b`: **노랑** (`f, e`와 인접)
- `c`: **주황** (`f, e, b`와 인접)
- `d`: **노랑** (`c, e, f`와 인접, `b`와는 비인접 → `b`와 같은 색)
- `a`: **초록** (`c, f`와 인접, `e`와는 비인접 → `e`와 같은 색)

→ **4색으로 coloring 성공**.

---

## 11. Optimistic Coloring *(p.18)*

Simplify 중 **차수 `< k`인 노드가 하나도 안 남았을 때**, 바로 spill로 포기하지 않고 **spill할 노드를 하나 골라 일단 stack에 push하고 계속 진행**한 뒤 실제로 색칠해 보는 기법.
- 이웃이 `k`개여도 그 이웃들끼리 **같은 색**을 쓰면 실제로는 색이 남을 수 있기 때문이다.

예시: **`K = 2`**, 사각형 그래프 (`a-b, b-d, d-c, c-a` — 모든 노드 차수 2)
```
a ── b
|    |
c ── d
```
1. 차수 `< 2`인 노드가 없음 → **`a`를 spill 후보로 선택**해 stack에 push (`[a]`), 남은 그래프 `b-d-c`.
2. 이제 `b, c`의 차수가 1이 되므로 차례로 push → Stack: `d, c, b, a`.
3. Select (pop하며 색칠): `d` 주황 → `c` 파랑 → `b` 파랑 → **`a`**: 이웃 `b, c`가 **모두 파랑**이므로 `a`에 **주황 배정 가능**!
4. 결과: `a, d = 주황` / `b, c = 파랑` → **spill 없이 `K = 2` coloring 성공**.

---

## 12. Register Spilling *(p.19~26)*

### 12-1, 12-2. Spilling이 필요한 경우 & 방법 *(p.19~20)*

Optimistic coloring까지 했는데도 Select에서 쓸 수 있는 색이 없으면, 일부 값을 **memory로 spill**해야 한다.
변수 `f`를 spill하는 방법:
1. `f`를 위한 **메모리 공간(`fa`)**을 할당한다 (보통 현재 **stack frame** 안).
2. `f`를 **읽기(use) 직전에** `f_i := load fa`를 삽입한다.
3. `f`를 **쓴(def) 직후에** `store fa := f_i`를 삽입한다.
4. 각 사용/정의마다 변수 이름을 **`f1, f2, f3, ...`처럼 서로 다른 이름**으로 쪼갠다.

평소에 스택에 넣어두고 쓸 때만 잠깐 레지스터로 올려 쓰므로, 각 `f_i`의 수명(live range)이 1-2줄로 크게 짧아져 다른 변수와의 간섭이 줄어든다.

```
BB1:                 BB2:                 BB4:
a := b + c           f2 := 2 * e          f3 := load fa
d := -a              store fa := f2       b := f3 + c
f1 := load fa
e := d + f1
```

### 12-3. 바뀐 변수 이름으로 RIG 다시 그리기 *(p.21)*

```
BB1:                       {b,c}
    a := b + c             {a,c}
    d := -a                {c,d}
    f1 := load fa          {c,d,f1}
    e := d + f1
  → BB2 ({e,c}),  BB3 ({c,d,e})

BB2:  f2 := 2 * e          {e,c} → {c,f2}
      store fa := f2       → BB4 ({c})

BB3:  b := d + e           {c,d,e} → {b,c,e}
      e := e + 1           → {b,c} → BB4 ({c}), exit ({b})

BB4:  f3 := load fa        {c} → {c,f3}
      b := f3 + c          → BB1 ({b,c}), exit ({b})
```

원래 `BB1` 끝과 `BB3` 시작에 `{c, d, e, f}` 4개가 동시에 살아있었으나, `f`가 쪼개지면서 동시에 살아있는 변수가 최대 3개로 줄었다. (새 edge: `a-c, b-c, b-e, c-d, c-e, c-f1, c-f2, c-f3, d-e, d-f1`)

### 12-4. 어떤 변수를 spill할 것인가 *(p.22)*

어느 변수를 spill해도 정확성은 보장되지만, 잘못 고르면 **추가 spilling**을 유발하거나 **overhead(load/store 횟수)가 커진다**.
- **Heuristic**:
  1. **conflict가 가장 많은** (edge 수가 가장 많은) temporary를 spill
  2. **정의(def)와 사용(use)이 적은** temporary를 spill
  3. **inner loop 안의 temporary는 spill을 피한다** (반복 횟수만큼 load/store 폭증)

*(그래프 관점에서 보면 노드 수는 늘리는 대신 각 노드에 연결된 간선 수를 확 줄여 `k`-colorable하게 만드는 과정이다.)*

### 12-5 ~ 12-7. `a`를 spill할 때 vs `c`를 spill할 때 (`k = 3` 목표) *(p.23~25)*

- **`a` (차수 2)를 spill하면 *(p.23)***:
  `a`를 `a1, a2`로 쪼개도 `BB1` 끝과 `BB3` 시작에 **`{c, d, e, f}` 4개가 동시에 live인 지점이 그대로 남는다**. 여전히 4색이 필요해 `k = 3` coloring 실패 (load/store만 손해).
- **`c` (차수 5)를 spill하면 *(p.24~25)***:
  ```
  BB1:                       {b,f}
      c1 := load ca          {b,c1,f}
      a := b + c1            {a,f}
      d := -a                {d,f}
      e := d + f             {d,e,f}
    → BB2 ({e}),  BB3 ({d,e,f})

  BB2:  f := 2 * e           {e} → {f}
  BB3:  b := d + e           {d,e,f} → {b,e,f}
        e := e + 1           → {b,f}
  BB4:  c2 := load ca        {f} → {c2,f}
        b := f + c2          → BB1 ({b,f}), exit ({b})
  ```
  - 새 RIG edge: `a-f, b-c1, b-e, b-f, c1-f, c2-f, d-e, d-f, e-f`
  - Simplify 순서: `a(1) → c2(1) → d(2) → c1(2) → e(2) → b(1) → f(0)`
  - 3색 coloring: `f` 파랑 / `a, b, d` 주황 / `c1, c2, e` 초록 → **`k = 3` 성공!**

### 12-8. `f` spill vs `c` spill 비교 *(p.26)*

- **`f` spill**: load 2개(`BB1, BB4`) + store 1개(`BB2`) = 메모리 접근 3번
- **`c` spill**: load 2개(`BB1, BB4`) + **store 0개** = 메모리 접근 2번
- `c`는 이 CFG 안에서 새로 정의(def)되지 않고 읽기만(use) 해서 store가 필요 없으므로, **`c`를 spill하는 쪽이 더 낫다**.

---

## 13. Reducing Spilling Cost *(p.27~28)*

**Split live range**: spill할 변수 전체를 무작정 load/store하는 대신, **변수의 live range를 쪼개서** 필요한 구간만 메모리에 두고 나머지는 레지스터에 유지해 비용을 줄인다.

### 13-1. 짧은 구간(Short Range)은 레지스터에 유지 *(p.27)*

`a := b + c` 직후 `store aa := a`를 하더라도, 방금 계산한 `a`가 아직 레지스터에 있으므로 **바로 뒤 블록들(`x := a + b`, `x := a + 2`)에서는 load 없이 레지스터에 있는 `a`를 그대로 쓴다**. 한참 뒤 멀리 떨어진 지점(`y := a + 3`)에서만 `a := load aa`를 수행한다.

### 13-2. 루프 밖으로 load 분리 *(p.28)*

루프 안에서 `a`를 읽기만 한다면 매 반복마다 load하지 않고, `a := load aa`를 루프 진입 전으로 빼낸다.

```
// Before (load inside loop)         // After (load hoisted outside loop)
loop:                                 a := load aa
    a := load aa                      loop:
    y := a + 3                            y := a + 3
    ...                                   ...
    goto loop                             goto loop
```

---

## 14. Register Keyword *(p.29)*

C에는 **`register` 키워드**가 있어서 컴파일러가 변수를 (stack으로 spill하지 않고) **register file에 유지하도록 강제(요청)**할 수 있다.

```c
#include <stdio.h>
int main()
{
    register int i = 10;
    int* a = &i;
    printf("%d", *a);
    getchar();
    return 0;
}
```
(참고: 표준 C에서는 `register` 변수의 주소 `&i`를 취할 수 없어 컴파일 에러가 나며, 현대 컴파일러는 키워드 없이도 알아서 할당한다.)

---

## 15. Microarchitecture-Aware Compiler *(p.30~31)*

### 15-1. Cache *(p.30)*

- CPU 메모리 시스템은 Register File과 Main Memory 사이에 **Cache**를 둔다.
- 계층: **Register File → Cache → Main Memory**
  - 아래(Main Memory)로 갈수록 **Higher Capacity**
  - 위(Register File)로 갈수록 **Faster, Consume Less Energy**
- 이런 microarchitecture 세부사항은 ISA에 직접 노출되지는 않지만, 일부 컴파일러는 성능을 위해 이 정보를 활용한다.

### 15-2. Working set 최소화 *(p.31)*

Cache를 최대한 활용하려면 한 시점에 접근하는 데이터 크기(**working set**)를 최소화해야 한다.

```c
// Unoptimized code
for (j = 0; j < 10; j++)
    for (i = 0; i < 10000000; i++)
        a[i] *= b[i];

// Optimized code
for (i = 0; i < 10000000; i++)
    for (j = 0; j < 10; j++)
        a[i] *= b[i];
```

- **Unoptimized**: 안쪽 루프가 1,000만 개 원소를 매번 다 훑으므로 다음 `j` 반복 때는 `a[i], b[i]`가 이미 cache에서 밀려나 있다 (cache miss).
- **Optimized**: 루프 순서를 바꿔(**loop interchange**) 같은 `a[i], b[i]`를 10번 연속으로 바로 재사용하므로 working set이 작아져 **cache hit가 증가**한다.
