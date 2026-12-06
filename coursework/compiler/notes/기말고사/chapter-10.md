# Chapter 10: Register Allocation

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

*2026 Fall, Hunjun Lee*

기준 자료: `10. Register Allocation.pdf` (31쪽). 슬라이드 쪽번호는 우측 하단 번호 기준. 이 강의는 무한 개의 가상 레지스터를 가정한 IR을 **유한한 실제 머신 레지스터로 매핑**하는 **Register Allocation**(Liveness → RIG → Graph Coloring → Spilling)과 spilling 비용 줄이기, 그리고 microarchitecture를 고려한 컴파일러를 다룬다.

## 1. ISA: What the Compiler Knows *(p.2)*

- **"software view"**에서 CPU는 **compute units**, **register file**, **memory**로 구성된다
  - **Compute Units**: 어떤 종류의 계산이 가능한가 (Add / Sub …)
  - **Register File**: **Fast Access & Limited Capacity**
  - **Memory**: **Slow Access & Large Capacity**
  - Compute unit ↔ Register File: Add/Sub 등 / Register File ↔ Memory: **Load / Store**
- 메모리 레이아웃: Low Addr 쪽에 **Code (Instructions)**, High Addr 쪽에 **Data**

## 2. Storage Class Selection Problem *(p.3)*

- **Storage Class Selection**: 데이터를 **어디에 둘지**(register file vs. memory) 결정하는 문제
- **Standard approach**
  - Globals / Statics ➔ **memory**
  - Locals:
    - Composite types (structs, arrays 등) ➔ **memory**
    - 나머지 ➔ **Virtual register** (이후 강의(=이번 강의)에서 실제 레지스터로 매핑)
- **All memory approach**
  - 모든 변수를 memory에 둔다

## 3. Code Generation of IR *(p.4)*

- **igen(e, t)** (stack machine에서 봤던 것과 같은 형태)
  - e의 값을 계산해서 레지스터 **t**에 넣는 코드를 생성
- 간단한 예시:

```
igen(e1 + e2, t) =
    // t1 and t2 are fresh reg
    igen(e1, t1)
    igen(e2, t2)
    t := t1 + t2
```

- 레지스터 개수가 **무한(unlimited)**하다고 가정하므로 단순하다

## 4. Register Allocation *(p.5)*

- 지금까지는 **레지스터가 무한한 IR**을 가정했다
  - code generation과 optimization이 단순해짐
  - 하지만 IR을 최종 assembly로 바꾸는 **추가 과정**이 필요
- **Register Allocation**: 중간 코드를 **머신 레지스터 개수 이하의 temporary만 사용하도록** 다시 쓰는 것
  - 예) 32-bit x86 ISA는 general-purpose register가 **8개**
  - 레지스터 개수를 제한한 뒤에도 **프로그램 동작이 바뀌면 안 된다**

## 5. Recall: Liveness Analysis *(p.6~8)*

### 5-1. Liveness와 dead code *(p.6)*

- Liveness analysis는 **dead code 제거**에 쓰인다
  - liveness = 대입된 변수가 **앞으로 사용됨**을 의미
  - x에 대한 대입은, 대입 직후 x가 dead이면 **dead**
- 예시 CFG:

```
            x := 3        ← 이 대입은 더 이상 사용되지 않음 (dead)
            B > 0
           /      \
   y := z + w    y := 0
           \      /
            A := 6
```

### 5-2. USE / DEF / IN / OUT과 transfer function *(p.7)*

- Liveness analysis에 필요한 함수
  - **USE[b]**: b에서 **사용(use)**되는 변수 집합
  - **DEF[b]**: b에서 **정의(define)**되는 변수 집합
  - **IN[b] / OUT[b]**: live variable 집합
- basic block b에 대한 **transfer function f_b**:
  - **IN[b] = USE[b] ∪ (OUT[b] − DEF[b])**
- 예시:

```
x := 3            x := 3
   x is dead         x is live
x := 4            z := x
   x is live         x is live
y := x            y := x
```

- 왼쪽: `x := 3` 직후 x는 `x := 4`로 덮어써지므로 dead / 오른쪽: `z := x`에서 쓰이므로 live

### 5-3. Liveness로 레지스터 간 interference 계산 *(p.8)*

이후 계속 쓰이는 예제 CFG (각 명령어 앞뒤의 live 변수 집합 표시):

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

## 6. Registers in Architecture vs. Microarchitecture *(p.9~10)*

### 6-1. Architecture 관점 *(p.9)*

- 레지스터가 4개짜리인 물리 register file이 있다고 단순히 상상할 수 있다 ➔ **이게 맞을까?**

```
4-Register Code        Register File (r1, r2, r3, r4) ↔ ALU(+), Main Memory
r1 := r1 + 1
r2 := r1 + 2
r3 := 4
r1 := r3 + r2
r4 := r3 + 4
…
```

### 6-2. Microarchitecture 관점 *(p.10)*

- 실제 modern CPU에는 **100개 이상의 physical register**가 있지만, ISA는 **64-bit general-purpose register 8개**만 노출한다
- **Virtual RF**(r1~r4) → **Register Renaming (rx → py)** → **Physical RF**(p1~p100) → ALU
- 즉, ISA에 보이는 레지스터는 하드웨어가 renaming으로 더 많은 physical register에 매핑한다

## 7. When to Reuse Registers? *(p.11)*

- **dead temporary의 레지스터는 재사용 가능**하다
  - temporary t1과 t2는 프로그램의 **"어느 지점에서도"** 둘이 **동시에 live가 아니면** 같은 레지스터를 공유할 수 있다
- 예시:

```
         live: {b,c,d}
a := c + d          →   r1 := r1 + r2
         live: {a,b}
e := a + b          →   r1 := r1 + r3
         live: {e}
f := e + 1          →   r1 := r1 + 1
         live: {}
```

- a, c, e, f가 동시에 live인 지점이 없으므로 모두 **r1** 하나를 공유 (b → r3, d → r2)

## 8. Register Interference Graph (RIG) *(p.12)*

- liveness를 이용해 레지스터 간 interference를 계산하고 **무방향 그래프**를 만든다
  - 각 **temporary를 node**로
  - 어떤 지점에서 **동시에 live인 temporary끼리 edge로 연결**
- p.8 예제 CFG의 RIG:

| node | 이웃 (interference) | 차수 |
|---|---|---|
| a | c, f | 2 |
| b | c, e, f | 3 |
| c | a, b, d, e, f | 5 |
| d | c, e, f | 3 |
| e | b, c, d, f | 4 |
| f | a, b, c, d, e | 5 |

- edge 목록: a-c, a-f, b-c, b-e, b-f, c-d, c-e, c-f, d-e, d-f, e-f

## 9. Graph Coloring *(p.13~15)*

### 9-1. Register allocation = RIG coloring *(p.13)*

- **Register allocation은 RIG를 coloring하는 것과 같다**
  - **연결된 node끼리 같은 색을 갖지 않도록** 색칠
  - register file이 8개면 색은 **최대 8개**까지 쓸 수 있다
- 예시 coloring (4색):
  - f → **r1**, a → **r2**, e → **r2**, b → **r3**, d → **r3**, c → **r4**
  - a와 e, b와 d는 서로 인접하지 않으므로 같은 레지스터 공유 가능

### 9-2. 어려움 *(p.14)*

- Graph coloring은 **NP-hard**이고 완벽한 알고리즘은 알려져 있지 않다 ➔ **heuristic** 사용
- 주어진 레지스터 개수로는 **coloring이 존재하지 않을 수도** 있다 (나중에 다룸)
  - target machine에 레지스터가 충분하지 않은 경우

### 9-3. Problem reduction heuristic *(p.15)*

- **Problem reduction**
  - RIG에서 **이웃(edge)이 k개 미만인 node n**을 고른다
  - n과 그 edge를 RIG에서 제거한다
  - 결과 그래프가 **k-colorable이면 원래 그래프도 k-colorable**이다
  - (그림) k == 3일 때 a는 이웃이 2개(c, f)뿐이므로 **a에는 항상 색을 배정할 수 있다**
- **Reduction heuristic 사용**
  - node n을 제거해서 문제를 줄인다
  - n을 **stack에 push**하고 RIG에서 제거
  - 그래프가 빌 때까지 반복 (항상 빈 그래프가 된다고 가정)
- **stack을 pop하면서** node에 색을 배정한다

## 10. Graph Coloring Example *(p.16~17)*

### 10-1. Simplify (stack에 push) — k = 4 *(p.16)*

p.12의 RIG에 대해 k=4 coloring:

| Step | 제거 node (제거 시점 차수) | 남은 그래프 | Stack (top → bottom) |
|---|---|---|---|
| 1 | a (2) | b, c, d, e, f | a |
| 2 | d (3) | b, c, e, f | d, a |
| 3 | c (3) | b, e, f (f-b, f-e, e-b) | c, d, a |
| 4 | b (2) | e, f (f-e) | b, c, d, a |
| 5 | e (1) | f | e, b, c, d, a |
| 6 | f (0) | (empty) | f, e, b, c, d, a |

### 10-2. Select (stack에서 pop하며 색 배정) *(p.17)*

- pop 순서(Order): **f → e → b → c → d → a**
  - f: 파랑
  - e: 초록 (f와 인접)
  - b: 노랑 (f, e와 인접)
  - c: 주황 (f, e, b와 인접)
  - d: 노랑 (c, e, f와 인접, b와는 비인접 → b와 같은 색)
  - a: 초록 (c, f와 인접, e와는 비인접 → e와 같은 색)
- 4색으로 coloring 성공

## 11. Optimistic Coloring *(p.18)*

- 실패하면(차수 < k인 node가 없으면) **spill할 node를 하나 골라서 계속 진행**한다
- 그 뒤 heuristic이 틀렸을 경우를 대비해 **optimistic coloring**을 수행한다 (실제로는 해가 존재할 수도 있음)
- 예시: **K = 2**, 사각형 그래프 (a-b, b-d, d-c, c-a, 모든 node 차수 2)
  - Step 1: 차수 < 2인 node가 없음 → **a를 spill 후보로 선택**(optimistic)
  - Step 2: a를 stack에 push → 남은 그래프 b-d-c
  - Step 3: b push → stack [b, a]
  - Step 4: c push → stack [c, b, a], d만 남음
  - pop하며 색칠: d 주황, c 파랑, b 파랑, **a**: 이웃 b, c가 모두 파랑이므로 **주황 배정 가능**
  - 결과: a, d = 주황 / b, c = 파랑 → **K=2로 coloring 성공** (실제로 spill할 필요 없었음)

## 12. Register Spilling *(p.19~26)*

### 12-1. Spilling이 필요한 경우 *(p.19)*

- heuristic이 coloring을 못 찾는 경우가 있다
  - 어느 시점에서 **이웃이 k개 미만인 node n을 찾지 못함**
- 이 경우 모든 값을 레지스터에 담을 수 없다
  - 일부 값은 **memory로 spill**된다

### 12-2. Spill 방법 *(p.20)*

- optimistic coloring도 실패하면, f를 spill하기 위해:
  - f를 위한 **memory 위치(fa)**를 할당 (보통 **현재 stack frame** 안)
  - f를 **읽기 전에** load 연산 `f := load fa` 삽입
  - f를 **쓴 후에** store 연산 `store fa := f` 삽입
  - 각 사용마다 변수 f를 **다른 이름**으로 바꾼다 (예: f1, f2, …)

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
    a := b + c
                           {a,c}
    d := -a
                           {c,d}
    f1 := load fa
                           {c,d,f1}
    e := d + f1
  → BB2 ({e,c}),  BB3 ({c,d,e})

BB2:                       {e,c}
    f2 := 2 * e
                           {c,f2}
    store fa := f2
  → BB4 ({c})

BB3:                       {c,d,e}
    b := d + e
                           {b,c,e}
    e := e + 1
                           {b,c}
  → BB4 ({c}),  exit ({b})

BB4:                       {c}
    f3 := load fa
                           {c,f3}
    b := f3 + c
  → BB1 ({b,c}),  exit ({b})
```

- 새 RIG edge: a-c, b-c, b-e, c-d, c-e, c-f1, c-f2, c-f3, d-e, d-f1
- f가 f1, f2, f3로 쪼개지면서 각 live range가 짧아져 interference가 크게 줄어든다

### 12-4. 어떤 변수를 spill할 것인가 *(p.22)*

- 문제는 **어느 레지스터를 spill할지** 고르는 것
  - 어떤 선택도 **정확성(correct)**은 보장하지만, 어떤 선택은 (1) **추가 spilling**을 유발하거나 (2) spilling으로 인한 **overhead가 더 클** 수 있다
- Heuristic
  - **conflict가 가장 많은**(edge 수가 가장 많은) temporary를 spill
  - **정의(definition)와 사용(use)이 적은** temporary를 spill
  - **inner loop 안의 temporary는 spill을 피한다** (load/store가 많이 발생)

### 12-5. a를 spill하면? *(p.23)*

```
BB1:                       {b,c,f}
    a1 := b + c
                           {a1,c,f}
    store aa := a1
                           {c,f}
    a2 := load aa
                           {a2,c,f}
    d := -a2
                           {c,d,f}
    e := d + f
                           {c,d,e,f}
  → BB2 ({c,e}),  BB3 ({c,d,e,f})

BB2:  f := 2 * e           {c,e} → {c,f}
BB3:  b := d + e           {c,d,e,f} → {b,c,e,f}
      e := e + 1           → {b,c,f}
BB4:  b := f + c           {c,f} → {b}
```

- RIG: a가 a1, a2로 나뉘고, 각각 c, f와 interference (a1-c, a1-f, a2-c, a2-f)
- 나머지 구조(b, c, d, e, f 간 edge)는 그대로
- coloring: f 파랑, a1·a2·e 초록, b·d 노랑, c 주황 → 여전히 **4색이 필요** (c, d, e, f가 동시에 live인 지점이 그대로 있음) ➔ a를 spill해도 레지스터 수 감소에 도움이 안 됨

### 12-6. c를 spill하면? *(p.24)*

```
BB1:                       {b,f}
    c1 := load ca
                           {b,c1,f}
    a := b + c1
                           {a,f}
    d := -a
                           {d,f}
    e := d + f
                           {d,e,f}
  → BB2 ({e}),  BB3 ({d,e,f})

BB2:                       {e}
    f := 2 * e
                           {f}
  → BB4

BB3:                       {d,e,f}
    b := d + e
                           {b,e,f}
    e := e + 1
                           {b,f}
  → BB4 ({f}),  exit ({b})

BB4:                       {f}
    c2 := load ca
                           {c2,f}
    b := f + c2
  → BB1 ({b,f}),  exit ({b})
```

- 새 RIG edge: a-f, b-c1, b-e, b-f, c1-f, c2-f, d-e, d-f, e-f

### 12-7. c를 spill한 RIG를 k = 3으로 coloring *(p.25)*

- 제거 순서(push): **a → c2 → d → c1 → e → b → f**
  - 1) a 제거 (이웃 f 1개)
  - 2) c2 제거 (이웃 f 1개)
  - 3) d 제거 (이웃 e, f)
  - 4) c1 제거 (이웃 b, f) → 남은 그래프 f, b, e (f-b, f-e, e-b)
  - 5) e 제거 → f-b
  - 6) b 제거 → f
  - 7) f 제거
- Stack (top → bottom): f, b, e, c1, d, c2, a
- 결과 coloring (3색):
  - f: 파랑
  - a, b, d: 주황
  - c1, c2, e: 초록
- c를 spill하면 **k = 3으로 coloring 가능**

### 12-8. 어느 쪽이 더 나은가? *(p.26)*

- 왼쪽: **f를 spill**

```
BB1:                 BB2:                 BB3:            BB4:
a := b + c           f2 := 2 * e          b := d + e      f3 := load fa
d := -a              store f2, fa         e := e + 1      b := f3 + c
f1 := load fa
e := d + f1
```

- 오른쪽: **c를 spill**

```
BB1:                 BB2:                 BB3:            BB4:
c1 := load ca        f := 2 * e           b := d + e      c2 := load ca
a := b + c1                               e := e + 1      b := f + c2
d := -a
e := d + f
```

- f spill: load 2개 + store 1개 / c spill: load 2개 (c는 루프 안에서 다시 정의되지 않아 store가 필요 없음)

## 13. Reducing Spilling Cost *(p.27~28)*

### 13-1. Split live range — 짧은 구간은 레지스터에 유지 *(p.27)*

- **Split live range**: spill할 **변수**를 고르는 대신, **쪼갤 live range**를 고른다
- 왼쪽 (변수 a 전체를 spill):

```
          a := b + c
          store aa := a
         /              \
a := load aa          a := load aa
x := a + b            x := a + 2
…                     …
     |                     |
     …                     …
          \              /
          a := load aa
          y := a + 3
          …
```

- 오른쪽 (live range split): 정의 직후의 **짧은 구간(Short Range)**은 a를 레지스터에 그대로 둠

```
          a := b + c            ┐
          store aa := a         │ Short Range
         /              \       │ (a를 레지스터에 유지,
x := a + b            x := a + 2┘  load 불필요)
…                     …
     |                     |
     …                     …
          \              /
          a := load aa
          y := a + 3
          …
```

- 바로 뒤 블록들의 `a := load aa`가 사라지고, 멀리 떨어진 사용 지점에서만 load

### 13-2. Split live range — 루프 밖으로 load 분리 *(p.28)*

- 왼쪽: 루프 블록 안에서 매번 load

```
a := b + c
store aa := a
      ↓
a := load aa
x := a + 2
…
      ↓
a := load aa   ◄─┐
y := a + 3       │ (loop)
…              ──┘
```

- 오른쪽: load를 **루프 진입 전 별도 블록**으로 분리 → 루프 안에서는 load 없음

```
a := b + c
store aa := a
      ↓
a := load aa
x := a + 2
…
      ↓
a := load aa        (루프 밖, 한 번만 실행)
      ↓
y := a + 3   ◄─┐
…            ──┘ (loop)
```

## 14. Register Keyword *(p.29)*

- C에는 **`register` 키워드**가 있다
  - 컴파일러가 변수를 (stack으로 spill하지 않고) **register file에 유지하도록 강제**할 수 있다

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

## 15. Microarchitecture-Aware Compiler *(p.30~31)*

### 15-1. Cache *(p.30)*

- CPU memory system은 register file과 main memory 사이에 **cache**를 둔다
  - 이런 microarchitecture 세부사항은 **컴파일러에 노출되지 않는다** (하지만 일부 컴파일러는 이 정보를 활용한다)
- 계층: **Register File → Cache → Main Memory**
  - 아래로 갈수록 **Higher Capacity**
  - 위로 갈수록 **Faster, Consume Less Energy**

### 15-2. Working set 최소화 *(p.31)*

- cache를 최대한 활용하려면 **working set을 최소화**해야 한다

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

- Unoptimized: 안쪽 루프가 1000만 개 원소를 매번 훑으므로 a[i], b[i]가 다음 j 반복 때는 이미 cache에서 밀려나 있음
- Optimized: 루프 순서를 바꿔(loop interchange) 같은 a[i], b[i]를 10번 연속 사용 → working set이 작아져 cache hit 증가

---

## 수업에서 다룬 섹션

1. ISA: What the Compiler Knows
2. Storage Class Selection Problem
3. Code Generation of IR
4. Register Allocation
5. Recall: Liveness Analysis
6. Registers in Architecture vs. Microarchitecture
7. When to Reuse Registers?
8. Register Interference Graph (RIG)
9. Graph Coloring
10. Graph Coloring Example
11. Optimistic Coloring
12. Register Spilling
13. Reducing Spilling Cost
14. Register Keyword
15. Microarchitecture-Aware Compiler

---

## 수업에서 다룬 섹션 (2026-12-06)

1. ISA: 컴파일러가 아는 것
2. Storage Class Selection
3. IR의 Code Generation
4. Register Allocation
5. Liveness Analysis 복습
6. Architecture vs. Microarchitecture 관점의 레지스터
7. 레지스터를 언제 재사용할 수 있나
8. Register Interference Graph (RIG)
9. Graph Coloring
10. Graph Coloring 예제
11. Optimistic Coloring
12. Register Spilling
13. Spilling 비용 줄이기 (Split live range)
14. `register` 키워드
15. Microarchitecture-aware 컴파일러
