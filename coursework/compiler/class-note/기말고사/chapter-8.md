# Chapter 8: Dataflow Analysis — 수업노트

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

*수업일: 2026-12-04 / 대응 정리노트: `notes/기말고사/chapter-8.md`*

**목표**: 코드를 basic block과 CFG로 나누고, local 최적화를 적용하고, reaching definition·liveness 같은 dataflow 분석의 IN/OUT 집합을 직접 계산할 수 있게 된다.

## 0. 선수 개념

- **three-address code**: 명령 하나에 결과 1개와 operand 최대 2개 (`x := y op z`, `x := op y`). `a = (b + c) * d` → `e := b + c; a := e * d`
- `A = {1,2,3}`, `B = {3,4}`, `C = {2}`: `A ∪ (B - C) = {1,2,3,4}`, `(A ∪ B) - C = {1,3,4}`
- edge `P → X`, `Q → X`, `X → R`, `X → P`: X의 predecessor는 P, Q / successor는 R, P
- `x << 3` = `x * 8`
- `i := 0; L: i := i + 1; if i < 10 jump L; x := i` → i가 10이 되면 loop를 빠져나와 `x = 10`

## 1. 위치와 Optimization 개요 *(p.2~4)*

```
Front end (Lexical → Syntax → Semantic)
        ↓
Code Generation-1 (machine independent, IR)
        ↓
Control/Dataflow Analysis ⇄ Optimization    ← 이번 강의
        ↓
Code Generation-2 (machine dependent)
        ↓
Assembly
```

**Optimization**: 프로그램이 계산하는 결과는 그대로 두고 자원 사용을 개선하는 것.

- 개선 대상: execution time(가장 흔함), code size(embedded), 네트워크 메시지 수
- 절대 조건: **답이 바뀌면 안 된다**
- Analysis와 Optimization은 서로 주고받으며 반복된다. 분석해야 고칠 수 있고, 고치면 다시 분석할 거리가 생긴다.

## 2. Basic Block과 CFG *(p.5~7)*

**Basic block(BB)**: 중간에 들어오거나 나갈 수 없이, 처음부터 끝까지 일직선으로 실행되는 최대 길이의 명령어 묶음.

- label은 **첫 명령어**에만 (single-entry)
- jump는 **마지막 명령어**에만 (single-exit)
- **maximal**: 조건을 깨지 않는 한 최대한 길게 묶는다

**Control Flow Graph(CFG)**: basic block을 node로, 블록 사이의 가능한 실행 흐름을 edge로 나타낸 방향 그래프.

- 보통 함수(procedure) 하나당 하나
- `A → B` edge: A의 마지막 명령어에서 B의 첫 명령어로 실행이 넘어갈 수 있음

**예시 (p.7)**
```c
x = z - 2;
y = 2 * z;
if (c) {
    x = x + 1;
    y = y + 1;
} else {
    x = x - 1;
    y = y - 1;
}
z = x + y;
```

```
B1: x = z - 2
    y = 2 * z
    if (c) B2 else B3
       ↓              ↓
B2: x = x + 1    B3: x = x - 1
    y = y + 1        y = y - 1
    goto B4          goto B4
       ↓              ↓
B4: z = x + y
```

슬라이드 CFG의 B4 `z = z + y`는 원본 소스(`z = x + y`)와 다르므로 오타.

**확인 문제: BB 나누기**
```
    i := 0
    s := 0
L:  if i >= n jump E
    t := i * 4
    s := s + t
    i := i + 1
    jump L
E:  r := s
```

```
B1:     i := 0
        s := 0

B2: L:  if i >= n jump E

B3:     t := i * 4
        s := s + t
        i := i + 1
        jump L

B4: E:  r := s
```

블록을 자르는 지점: **label이 있는 줄 앞**, **jump 명령 뒤**.

## 3. Optimization의 범위와 종류 *(p.8~10)*

| 범위 | 대상 |
|---|---|
| **Local** | basic block 하나, 독립적으로 |
| **Global** | CFG 전체, 즉 한 함수 (이름과 달리 프로그램 전체는 아님) |
| **Inter-procedural** | 함수 경계를 넘어서 |

컴파일러의 목표는 **최소 비용으로 최대 이득**.

- **Dataflow optimization**: 데이터를 다루는 방식을 개선 (중복 계산 제거, 계산 단순화)
- **Control flow optimization**: 실행 순서를 개선 (unreachable code 제거 등)

이번 강의는 **dataflow optimization** 중심.

## 4. Local Optimization *(p.11~18)*

**Algebraic simplification (p.11)**: 수학적 성질로 명령을 없애거나 더 싼 연산으로 바꾸는 것.
```
x := x + 0     →  삭제
x := x * 1     →  삭제
x := x * 0     →  x := 0          (x가 정수일 때)
y := y ** 2    →  y := y * y
x := x * 8     →  x := x << 3
x := x * 15    →  t := x << 4;  x := t - x
```

shift는 **2의 거듭제곱인 상수**를 곱할 때만. `x << k`는 `x × 2^k`라서 `x << x`는 `x * x`가 아니다 (`x = 3`이면 24 ≠ 9).

**Constant folding (p.12)**: 상수끼리의 연산을 컴파일할 때 미리 계산하는 것.
```
x := 2 + 2         →  x := 4
if 2 < 0 jump L    →  nop
if 2 > 0 jump L    →  jump L
```
**cross-compilation** 주의: 컴파일 머신에서 `1.5 + 3.7 = 5.2`인데 실행 머신에서 `5.19`라면 미리 계산하는 순간 결과가 바뀐다.

**Unreachable code 제거 (p.13)**: 시작 블록에서 도달할 수 없는 basic block을 지우는 것.
- 프로그램이 작아지고, 그래서 빨라질 수도 있다
- 생기는 이유: 배포판에서 꺼둔 디버깅 코드(`if (DEBUG) …`), 라이브러리의 일부 함수만 사용, 다른 최적화의 결과

**Dead code elimination (p.15)**: 결과가 어디에서도 사용되지 않는 명령을 지우는 것.
```
b := z + y        b := z + y        b := z + y
a := b       →    a := b       →    x := 2 * b
x := 2 * a        x := 2 * b
```
1. `a`를 쓰는 자리를 `b`로 바꾼다 (**copy propagation**: 변수의 복사본을 원래 변수로)
2. `a`를 쓰는 곳이 없으니 `a := b` 삭제 (**dead code elimination**)

**constant propagation**은 값이 **상수**인 것을 대입하는 것.

**Class Exercise 1 (p.16)**
```
a := 5
x := 2 * a    →   x := 10        (constant propagation / folding)
y := x + 6    →   y := 16        (constant propagation / folding)
t := x * y    →   t := x * 16 → x << 4 (algebraic simp) → t := 160
```

**전체 최적화 절차 (p.17)**: 더 이상 적용할 게 없을 때까지 최적화 기법을 반복 적용하는 것.
- 기법 하나만으로는 효과가 작다
- 한 최적화가 다른 최적화의 기회를 만든다 (propagation → folding → dead code 제거)

**Common subexpression elimination**: 이미 계산한 식을 다시 계산하지 않고 결과를 재사용하는 것 (사이에 `m, n, p`가 안 바뀌었을 때만).
```
p := m + n          p := m + n
q := m + n    →     q := p
```

**Class Exercise 2 (p.18)** — 블록 뒤에서 `g`만 사용
```
a := x ** 2          a := x * x       // algebraic simplification
b := 3               b := 3
c := x               c := x
d := c * c     →     d := a           // copy propagation(x * x) → common subexpression
e := b * 2           e := 6           // constant propagation → constant folding
f := a + d           f := a + a       // copy propagation
g := e * f           g := 6 * f       // constant propagation
```

dead code `b, c, d, e` 제거 후 `f`까지 합치면 `g := 6 * (a + a) = 12 * a`.
```
a := x * x
g := 12 * a
```

## 5. Global Optimization *(p.19~21)*

**Global optimization**: basic block 하나를 넘어 CFG 전체의 정보를 이용해 최적화하는 것.

```
   경우 1                      경우 2
   x := 3                      x := 3
   B > 0                       B > 0
   ↓      ↓                    ↓            ↓
y := z+w  y := 0            y := z+w      y := 0
   ↓      ↓                 x := 4          ↓
   A := 2 * x                  A := 2 * x
   → A := 6 가능                → 바꿀 수 없음
```

**Constant propagation의 조건 (p.20)**: `x`를 상수 `k`로 바꾸려면 사용 지점에 도달하는 **모든 경로**에서 `x`의 마지막 할당이 `x := k`여야 한다. 경우 2는 왼쪽 경로의 마지막 할당이 `x := 4`.

**공통 특징 (p.21)**
- 특정 지점에서 **성질 X**(예: "x는 상수다")가 참인지 알아야 한다
- 정확히 증명하려면 프로그램 전체를 알아야 해서 비용이 크다
- 그래서 **conservative(보수적)** 하게 판단: 확실히 참 → 참 / 모르겠음 → **거짓으로 간주**해도 됨
- 최적화를 놓치는 건 괜찮지만 틀린 최적화로 결과가 바뀌면 안 된다

## 6. Dataflow Analysis 개요 *(p.22~24)*

**Dataflow analysis**: 함수가 데이터를 어떻게 조작하는지에 대한 전역 정보를 각 명령어 경계마다 계산하는 것.

- 최적화의 근거가 되므로 **conservative**해야 한다
- common subexpression elimination, code motion 같은 global optimization에 사용

| 층 | 계산하는 곳 | 방법 |
|---|---|---|
| **Local analysis** (p.23) | BB 안의 **각 명령어** 경계 | 명령어 하나의 효과를 분석하고 차례로 합성 |
| **Global analysis** (p.24) | **BB** 경계 | BB 전체를 명령어 하나처럼 요약하고 CFG 흐름을 따라 합성 |

## 7. Reaching Definition *(p.25~33)*

**Definition**: 변수에 값을 할당하는(또는 할당할 수도 있는) 명령어.

**Reaching definition**: definition `d` 바로 다음에서 지점 `p`까지, 중간에 `d`가 **kill**(같은 변수 재정의)되지 않는 경로가 하나라도 있으면 `d`는 `p`에 도달한다.

**명령어 하나의 효과 (p.26)**
```
1: a = 4
2: a = 3
3: a = b + c
```
`3`번은 **Kills** `{1, 2}`, **Generates** `{3}`. 효과는 대상 최적화에 따라 다르고 이건 reaching definition 기준.

**BB 하나의 효과 (p.27)**
```
이전 블록    1: a = 4
                ↓
BB           2: a = 3
             3: b = 5
             4: a = b + c
```
- **generates `{3, 4}`**: `2`는 같은 블록의 `4`에 의해 kill
- **kills `{1}`**: 블록 밖에서 들어온 `a`의 definition

**확인 문제 (p.25)**
```
        1: a = 10
        2: b = 11
        3: c = 4
        if e
       /        \
 4: a = 1     6: a = 4
 5: b = 2
       \        /
         (지점 p)
```
```
왼쪽 경로:   {3, 4, 5}    (1은 4에, 2는 5에 kill)
오른쪽 경로: {2, 3, 6}    (1은 6에 kill)
합집합:      {2, 3, 4, 5, 6}
```

**Q. 분기에 따라 달라지는데 왜 합치나?** 실행할 때는 한쪽만 타지만 컴파일러는 `e`를 컴파일 시점에 모른다. 그래서 **올 가능성이 있는 definition 전부**를 구한다. 왼쪽만 보고 `a`를 1로 바꾸면 오른쪽으로 실행될 때 틀린다. 합치면 `a`의 definition이 `{4, 6}`이고 값이 달라 바꾸지 않는다.

**문제 정의 (p.28)**: 각 basic block `b`의 시작 집합 **IN[b]**, 끝 집합 **OUT[b]**를 구한다.

| 방향 | 계산 | 예 |
|---|---|---|
| **Forward** | IN[b]로 OUT[b]를 구함 | reaching definition |
| **Backward** | OUT[b]로 IN[b]를 구함 | liveness analysis |

**Transfer function (p.29)**: 블록 하나를 통과할 때 집합이 어떻게 바뀌는지 나타내는 함수.
- **GEN[b]**: `b` 안에서 생성돼 끝까지 살아남는 definition
- **KILL[b]**: 프로그램의 다른 곳에 있는 definition 중 `b`의 definition이 kill하는 것

```
OUT[b] = GEN[b] ∪ (IN[b] - KILL[b])
```

**Meet operator (p.30)**: 여러 경로의 정보를 합류 지점에서 합치는 연산.
```
IN[b] = OUT[p1] ∪ OUT[p2] ∪ … ∪ OUT[pn]     (p1~pn: b의 predecessor)
```
CFG에 cycle(loop)이 있으면 반복 계산이 필요하다.

**Class Exercise (p.31)**
```
        entry
          ↓
   BB1:  1: a = 10
         2: b = 3
        /         \
BB2: 3: a = c + d   BB3: 5: c = 6
     4: b = 6            6: a = 8
        \         /
          exit
```

| | GEN | KILL | IN | OUT |
|---|---|---|---|---|
| BB1 | {1,2} | {3,4,6} | {} | {1,2} |
| BB2 | {3,4} | {1,2,6} | {1,2} | {3,4} |
| BB3 | {5,6} | {1,3} | {1,2} | {2,5,6} |

`IN[exit] = {2,3,4,5,6}`

**Worklist algorithm (p.32)**: 다시 계산해야 할 블록 목록을 두고, 목록이 빌 때까지 하나씩 꺼내 계산하는 반복 알고리즘.
```
OUT[Entry] = {}
for all node i: OUT[i] = {}
worklist = {1 … N}

while worklist != empty:
    pop i from worklist
    IN[i] = ∪ OUT[p]              // 모든 predecessor
    OUT_prev = OUT[i]
    OUT[i] = GEN[i] ∪ (IN[i] - KILL[i])
    if OUT_prev != OUT[i]:
        add all successors of i to worklist
```
OUT이 **바뀐 블록의 successor만** 다시 넣는다.

**Class Exercise (p.33)**
```
BB1:  1: i = m - 1       BB2:  4: i = i + 1
      2: j = n                 5: j = j - 1
      3: a = u1

BB3:  6: a = u2          BB4:  7: i = u3
```
edge: `entry→BB1`, `BB1→BB2`, `BB2→BB3`, `BB2→BB4`, `BB3→BB4`, `BB4→BB2`, `BB4→exit`

| | GEN | KILL | IN (최종) | OUT (최종) |
|---|---|---|---|---|
| BB1 | {1,2,3} | {4,5,6,7} | {} | {1,2,3} |
| BB2 | {4,5} | {1,2,7} | {1,2,3,5,6,7} | {3,4,5,6} |
| BB3 | {6} | {3} | {3,4,5,6} | {4,5,6} |
| BB4 | {7} | {1,4} | {3,4,5,6} | {3,5,6,7} |

`IN[exit] = {3,5,6,7}`

- 2회차 `IN[BB2] = OUT[BB1] ∪ OUT[BB4] = {1,2,3} ∪ {3,5,6,7} = {1,2,3,5,6,7}`
- **Q. IN의 5가 KILL에 없는데 GEN에도 5가 있으면?** `GEN`의 5는 IN과 무관하게 OUT에 들어간다. IN의 5는 loop를 돌아온 같은 명령의 definition이고, 집합이라 한 번만 적는다. 자기 블록이 생성한 definition은 KILL 대상이 아니다.
- BB2의 OUT은 `{3,4,5}` → `{3,4,5,6}`으로 바뀌지만 BB3, BB4의 OUT은 그대로라서 수렴.

## 8. Liveness Analysis *(p.34~38)*

**Liveness**: 어떤 지점에서 변수의 현재 값이 **미래에 사용될 수 있으면** live, 아니면 dead.

dead code 제거에 사용. `x`에 할당한 직후 `x`가 dead면 그 할당은 지워도 된다.
```
x := 3                x := 3
  (x는 dead)            (x는 live)
x := 4                z := x
  (x는 live)            (x는 live)
y := x                y := x
```

**Transfer function (p.35)**
- **USE[b]**: `b`에서 사용되는 변수 (`b` 안에서 정의하기 전에 읽는 것)
- **DEF[b]**: `b`에서 정의되는 변수
- **IN[b] / OUT[b]**: live variable 집합

```
IN[b] = USE[b] ∪ (OUT[b] - DEF[b])
```

**Meet operator (p.36)**
```
OUT[b] = IN[s1] ∪ IN[s2] ∪ … ∪ IN[sn]     (s1~sn: b의 successor)
```
successor 중 하나의 경로에서라도 쓰이면 live. (p.36의 "For reaching definition"은 liveness 얘기)

**왜 backward인가**: liveness는 "앞으로 쓰이냐"를 묻기 때문에 지점 뒤의 코드를 봐야 안다.
```
1: x := 3
2: y := 1
3: z := x + y

3번 뒤: {z}라고 하면
3번 앞: {x, y}
2번 앞: {x}
1번 앞: {}
```

| | 묻는 것 | 방향 | 합류에서 모으는 곳 |
|---|---|---|---|
| Reaching definition | 과거에 온 definition | forward | predecessor |
| Liveness | 미래의 사용 | backward | successor |

- Reaching definition의 IN: 이 시점에 살아 도착한 **정의들** (과거에서 온 정보)
- Liveness의 IN: 이 시점부터 쓰일 **변수들** (미래에서 온 정보)

**알고리즘 (p.37)**
```
for all node i: IN[i] = {}
IN[exit] = {}
worklist = {1 … N}

while worklist != empty:
    pop i from worklist
    OUT[i] = ∪ IN[s]              // 모든 successor
    IN_prev = IN[i]
    IN[i] = USE[i] ∪ (OUT[i] - DEF[i])
    if IN_prev != IN[i]:
        add all predecessors of i to worklist
```
**IN이 바뀌면 predecessor**를 다시 넣는다.

**Class Exercise (p.38)** — p.33과 같은 CFG

| | USE | DEF |
|---|---|---|
| BB1 | {m,n,u1} | {i,j,a} |
| BB2 | {i,j} | {i,j} |
| BB3 | {u2} | {a} |
| BB4 | {u3} | {i} |

| (BB4부터 역순) | 1회차 | 2회차 (최종) |
|---|---|---|
| OUT[BB4] | {} | {i,j,u2,u3} |
| IN[BB4] | {u3} | {j,u2,u3} |
| OUT[BB3] | {u3} | {j,u2,u3} |
| IN[BB3] | {u2,u3} | {j,u2,u3} |
| OUT[BB2] | {u2,u3} | {j,u2,u3} |
| IN[BB2] | {i,j,u2,u3} | {i,j,u2,u3} |
| OUT[BB1] | {i,j,u2,u3} | {i,j,u2,u3} |
| IN[BB1] | {m,n,u1,u2,u3} | {m,n,u1,u2,u3} |

- `OUT[BB4] = IN[BB2] ∪ IN[exit]`
- `IN[BB4] = {u3} ∪ ({i,j,u2,u3} - {i})`
- BB2의 `i = i + 1`은 읽고 나서 쓰므로 `i, j`가 IN에 남는다
- `a`는 어느 집합에도 없다 → `a = u1`, `a = u2`는 **dead code**

## 9. Constant Propagation *(p.39~43)*

**Constant propagation 분석**: 각 지점에서 변수를 상수로 바꿔도 되는지 결정하는 forward dataflow 분석.

| 값 (p.39) | 의미 |
|---|---|
| `T` (top) | 아직 모름 |
| `c` | 상수 c |
| `⊥` (bottom) | 상수가 아님 |

**Transfer function (p.40)**: `x = e(w1, …, wn)`마다
```
어떤 wi가 ⊥  →  x = ⊥
어떤 wi가 T  →  x = T
그 외        →  x = 계산한 상수
```
(p.40에 상수 아닌 값 할당 시 `T`라고 적힌 부분이 있으나 "상수 아님"은 `⊥`)

**Meet operator (p.41)**

| 만나는 값 | 결과 |
|---|---|
| `T`와 무엇이든 | 상대 값 (T는 무시) |
| `⊥`와 무엇이든 | `⊥` |
| 같은 상수 | 그 상수 |
| 다른 상수 | `⊥` |

(p.41 pseudo code는 첫 값이 `T`, 다음이 상수면 `⊥`가 되게 적혀 있어 "T는 무시"와 어긋남)

**확인 문제**
```
p1: x = 2,  y = T,  z = 5
p2: x = 2,  y = 7,  z = 6
p3: x = T,  y = 7,  z = T
→   x = 2,  y = 7,  z = ⊥
```

**알고리즘 (p.42)**
```
OUT[Entry] = {모든 변수 = T}
for all node i: OUT[i] = {모든 변수 = T}
worklist = {1 … N}

while worklist != empty:
    pop i from worklist
    IN[i] = transfer_edge(OUT[p])     // meet: 모든 predecessor
    OUT_prev = OUT[i]
    OUT[i] = transfer_block(IN[i])
    if OUT_prev != OUT[i]:
        add all successors of i to worklist
```
(정리노트의 초기값 `x = b` 표기는 p.43이 `T`에서 시작하므로 `T`로 본다)

**Class Exercise (p.43)** — `z, w`는 바깥에서 들어와 `⊥`
```
          entry
            ↓
     BB1:  x := 3
           B > 0
          /      \
BB2: y := z + w   BB3: y := 0
     x := 4
          \      /
     BB4:  A := 2 * x
            ↓
          exit
```

| | IN (x, y, A) | OUT (x, y, A) |
|---|---|---|
| BB1 | T, T, T | 3, T, T |
| BB2 | 3, T, T | 4, ⊥, T |
| BB3 | 3, T, T | 3, 0, T |
| BB4 | ⊥, ⊥, T | ⊥, ⊥, ⊥ |

값이 안 정해진 변수도 `T`로 전부 적는다.

## 10. 공통 framework *(p.44)*

| | Reaching Definition | Liveness |
|---|---|---|
| Domain | definition 집합 | 변수 집합 |
| 방향 | forward | backward |
| Transfer | OUT = GEN ∪ (IN - KILL) | IN = USE ∪ (OUT - DEF) |
| Meet | ∪ | ∪ |
| Boundary | OUT[entry] = {} | IN[exit] = {} |
| 초기값 | OUT[b] = {} | IN[b] = {} |

**domain, 방향, transfer function, meet, boundary, 초기값**을 정하면 dataflow analysis 하나가 만들어진다.

## 11. Common Subexpression Elimination *(p.45~48)*

### 예시로 따라가기

느낌: **아까 계산해 둔 값, 지금도 믿고 꺼내 써도 되나?**

**1단계: 일직선 코드**
```
1: p = c + d
2: q = c + d      ← 1번 결과를 그대로 쓰면 됨: q = p
```
```
1: p = c + d
2: c = 100        ← 재료가 바뀜
3: q = c + d      ← 식 모양은 같아도 값이 다름. 다시 계산해야 함
```
- 식을 계산하면 → "이 값 갖고 있음" (**GEN**)
- 식의 재료(`c`나 `d`)가 바뀌면 → "그 값은 상함" (**KILL**)

**2단계: 갈림길 (p.45)**
```
          B1:  x = a + b
               y = c + d
              /          \
B2:  x = 0            B3:  z = e + f
     w = c + d             a = 1
              \          /
          B4:  k = a + b
               l = c + d
               m = e + f
```

| 걷는 위치 | a+b | c+d | e+f |
|---|---|---|---|
| B1 끝 | O | O | X |
| 왼쪽 `x = 0` | O | O | X |
| 왼쪽 `w = c + d` | O | O | X |
| 오른쪽 `z = e + f` | O | O | O |
| 오른쪽 `a = 1` | **X** | O | O |

- `x = 0`은 영향 없음. `x`는 `a + b`의 **결과를 담은 곳**이지 재료가 아니다.
- `a = 1`은 `a`가 **재료**라서 `a + b`가 상한다.

**3단계: B4에서 만남** — 어느 길로 왔는지 모르므로 **두 길 모두 O인 것만** 믿는다.

| | a+b | c+d | e+f |
|---|---|---|---|
| 왼쪽에서 옴 | O | O | X |
| 오른쪽에서 옴 | X | O | O |
| **IN[B4] (AND)** | X | **O** | X |

O = 1, X = 0으로 쓰면 bit vector `010`.

**4단계: 코드 고치기**
```
B4:  k = a + b      // 다시 계산
     l = y          // c + d 재사용
     m = e + f      // 다시 계산
```
`y`는 B1에서 `c + d`를 담았고 두 길에서 안 바뀌어 그대로 쓸 수 있다. `y`가 중간에 덮였다면 임시 변수 `t`에 따로 보관해야 한다 (식이 available한 것과는 별개 문제).

### 정리

**Available expression**: 지점 P까지 오는 **모든 경로**에서 식 E가 이미 계산됐고, 그 뒤로 E의 변수가 재정의되지 않았으면 E는 P에서 available하다.

| 항목 (p.46) | 내용 |
|---|---|
| Domain | 식마다 1bit인 **bit vector** |
| 방향 | forward |
| Meet | **element-wise AND** (p.48) |
| 초기값 | 000…0 |

**Transfer function (p.47)**
```
OUT[b] = GEN[b] ∪ (IN[b] - KILL[b])
```
- **GEN**: 블록에서 새로 계산한 식
- **KILL**: 식의 변수가 블록에서 재정의된 식

초기값 000…0은 슬라이드 그대로인데, loop가 있으면 AND 때문에 available한 식을 놓칠 수 있다. 보통 교재는 entry만 0, 나머지는 1로 시작.

**확인 문제 (p.45)** — bit 순서 `(a+b, c+d, e+f)`
```
          B1:  x = a + b
               y = c + d
              /          \
B2:  x = 0            B3:  z = e + f
     w = c + d             a = 1
              \          /
          B4:  k = a + b
               l = c + d
               m = e + f
```

| 집합 | 값 | 이유 |
|---|---|---|
| OUT[B1] | 110 | `a+b`, `c+d` 계산 |
| OUT[B2] | 110 | `c+d` 재계산, `x`는 세 식에 안 쓰여 kill 없음 |
| OUT[B3] | 011 | `e+f` 생성, `a = 1`이 `a+b` kill |
| IN[B4] | 010 | 110 AND 011 |

B4에서 다시 계산하지 않아도 되는 건 **`c + d`뿐**.
- `a + b`: B3 경로에서 `a`가 바뀜
- `e + f`: B2 경로에서 계산한 적 없음

**AND인 이유**: 재사용하려면 어느 경로로 오든 값이 있어야 한다.

## 종료 확인

| 분석 | 방향 | Meet |
|---|---|---|
| Reaching definition | forward | ∪ |
| Liveness | backward | ∪ |
| Available expression | forward | ∩ (AND) |

반복 계산은 **집합이 더 이상 바뀌지 않을 때** 멈춘다.

## Self-study

1. 아래 코드를 basic block으로 나눴을 때 CFG의 edge를 `B1 → B2` 식으로 전부 적어봐.
   ```
       i := 0
       s := 0
   L:  if i >= n jump E
       t := i * 4
       s := s + t
       i := i + 1
       jump L
   E:  r := s
   ```
2. (p.18) 이 블록 뒤에서는 `g`만 사용된다. 끝까지 최적화하고 단계마다 기법 이름을 적어줘.
   ```
   a := x ** 2
   b := 3
   c := x
   d := c * c
   e := b * 2
   f := a + d
   g := e * f
   ```
3. reaching definition은 forward였는데 liveness는 backward야. 왜 뒤에서부터 계산해야 하는지 네 말로 설명해봐.
4. (p.38) p.33의 CFG에서 각 블록의 USE, DEF와 최종 IN / OUT을 구해줘.
5. (p.45) bit 순서를 `(a+b, c+d, e+f)`로 두고 `OUT[B1]`, `OUT[B2]`, `OUT[B3]`, `IN[B4]`를 구해줘. B4에서 다시 계산하지 않아도 되는 식은 뭐야?
6. loop가 있는 CFG에서는 왜 한 번 계산으로 안 끝나?
7. (p.45) B2의 `w = c + d`를 `d = 5`로 바꾸면, B4에서 `c + d`는 재사용할 수 있을까? 이유까지 말해봐.
