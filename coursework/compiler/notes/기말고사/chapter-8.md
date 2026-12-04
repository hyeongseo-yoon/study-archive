# Chapter 8: Dataflow Analysis

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

*2026 Fall, Hunjun Lee*

기준 자료: `08. Dataflow Analysis (modified 2026.11.11).pdf` (구버전 42쪽 + p.44~48 추가). 슬라이드 쪽번호는 우측 하단 번호 기준이며, 원본에 p.14 번호가 없다(p.13 다음이 p.15). 이 강의는 **최적화의 기본 단위(BB, CFG)와 최적화 범위/종류**, **local optimization 기법들**, 그리고 global optimization을 위한 **Dataflow Analysis**(Reaching Definition, Liveness Analysis, Constant Propagation, Common Subexpression Elimination)를 다룬다.

## 1. 컴파일러 전체 구조에서의 위치 *(p.2~3)*

- Source Code → **Front end**(Lexical Analysis(Scanner) → Syntax Analysis(Parser) → Semantic Analysis) → Code Generation-1 (**Machine Independent**) → **Back end**: Control/DataFlow Analysis ⇄ Optimization → Code Generation-2 (**Machine Dependent**) → Assembly Code
- 전 과정에서 **Context & Symbol Table & CFG**와 상호작용
- p.3: 이번 강의의 초점은 **Control/DataFlow Analysis**와 **Optimization** (둘이 서로 피드백하며 반복)

## 2. Optimization Overview *(p.4)*

- **Optimization**: 프로그램의 자원 사용(resource utilization)을 개선하는 것
  - Execution time (가장 흔함)
  - Code size (embedded system 고려)
  - Network messages sent
- 최적화는 **프로그램이 계산하는 결과를 바꾸면 안 된다** — 답은 같아야 함

## 3. Basic Block과 CFG *(p.5~7)*

### 3-1. Basic Block (BB) *(p.5)*

- **Basic block (BB)**: 다음 조건을 만족하는 **최대 길이(maximal)**의 명령어 시퀀스
  - label 없음 (첫 명령어 제외)
  - jump 없음 (마지막 명령어 제외)
- BB 안의 모든 명령어는 **고정된 control flow**를 가진다
  - BB = **single-entry, single-exit, straight-line** 코드 조각
  - BB 안으로 jump해 들어올 수 없다
  - BB 밖으로 jump해 나갈 수 없다

### 3-2. Control Flow Graph (CFG) *(p.6)*

- **CFG**: (한 procedure의) directed graph
  - 각 basic block이 CFG의 node
  - A → B edge: A의 마지막 명령어에서 B의 첫 명령어로 가는 실행 흐름이 존재함
- 그림 예: Entry → BB1 → {BB2, BB3} → BB4 → {BB5, BB6} → BB7 → Exit

### 3-3. CFG Example *(p.7)*

```c
x = z – 2;
y = 2 * z;
if (c) {
    x = x + 1;
    y = y + 1;
}
else {
    x = x – 1;
    y = y – 1;
}
z = x + y
```

↓ CFG로 변환

```
B1: x = z – 2;
    y = 2 * z;
    if (c) B2 else B3
        ├──→ B2: x = x + 1;          └──→ B3: x = x – 1;
        │       y = y + 1;                   y = y – 1;
        │       goto B4                      goto B4
        └──────────────→ B4: z = z + y  ←────┘
```

- 소스의 각 부분(노랑: 공통 앞부분, 초록: then, 하늘: else, 분홍: 마지막 문장)이 각각 B1, B2, B3, B4로 대응
- 슬라이드 표기 그대로: 소스는 `z = x + y`, B4는 `z = z + y`

## 4. Optimization Scope와 Types *(p.8~10)*

### 4-1. Optimization Scope *(p.8)*

- 최적화의 세 가지 granularity
  - **Local optimizations**: basic block 하나에 독립적으로 적용
  - **Global optimizations** (실제로 "global"은 아님): control-flow graph(한 함수)에 적용
  - **Inter-procedural optimizations**: procedure 경계를 넘어 적용
- 컴파일러의 목표: **최소 비용으로 최대 이득**

### 4-2. Optimization Types *(p.9~10)*

- **Dataflow optimization**
  - Dataflow = 코드가 데이터를 어떻게 조작하는가
  - 중복 계산 제거, 계산 단순화
- **Control flow optimization**
  - Control flow = 코드 실행 순서 (예: 분기 구조)
  - unreachable code 제거, 계산량을 줄이도록 코드 변경 등
- p.10: 이번 강의는 **Dataflow optimization**에 집중 (control flow 부분은 흐리게 처리)

## 5. Local Optimization *(p.11~18)*

### 5-1. Algebraic Simplification *(p.11)*

- 삭제 가능한 명령어

```
x := x + 0
x := x * 1
```

- 단순화 가능한 명령어

```
// Assume that x is integer
x := x * 0      ➔ x := 0
y := y ** 2     ➔ y := y * y
x := x * 8      ➔ x := x << 3
x := x * 15     ➔ t := x << 4; x := t - x
```

### 5-2. Constant Folding *(p.12)*

- **Constant folding**: 상수끼리의 연산을 **컴파일 타임에** 계산

```
// Assume that x is integer
x := 2 + 2      ➔ x := 4
if 2 < 0 jump L ➔ nop
if 2 > 0 jump L ➔ jump L
```

- **cross-compilation에서 위험**할 수 있다
  - Arch x에서 컴파일: `x := 1.5 + 3.7 ➔ 5.2`
  - 컴파일된 코드를 Arch y에서 실행하면 원래는 `x := 1.5 + 3.7 ➔ 5.19`
  - 즉 컴파일하는 머신과 실행하는 머신의 부동소수점 연산 결과가 다르면 결과가 바뀐다

### 5-3. Unreachable Code *(p.13)*

- 초기 block에서 도달할 수 없는 basic block 제거
  - 프로그램이 작아지고, 따라서 잠재적으로 빨라짐
- unreachable block이 생기는 이유
  - 배포 버전에서 디버깅 코드 제거 (`if (DEBUG) …`)
  - 라이브러리 함수 중 일부만 사용
  - 다른 최적화의 결과

### 5-4. Dead Code Elimination *(p.15)*

- 할당된 register가 프로그램 어디에서도 사용되지 않으면 그 코드는 **dead**이고 제거 가능

```
b := z + y        b := z + y        b := z + y
a := b       ➔    a := b       ➔    x := 2 * b
x := 2 * a        x := 2 * b
```

- 1단계: `a := b`이므로 `x := 2 * a`를 `x := 2 * b`로 (copy propagation)
- 2단계: 이제 `a`를 쓰는 곳이 없으므로 `a := b` 제거 (dead code elimination)

### 5-5. Class Exercise 1 *(p.16)*

```
a := 5
x := 2 * a    ➔   x := 10        (constant propagation/folding)
y := x + 6    ➔   y := 16        (constant propagation/folding)
t := x * y    ➔   t := x * 16    (constant propagation/folding)
                  t := x << 4    (algebraic simp)
                  t := 160       (constant propagation/folding)
```

### 5-6. Complete Optimization Procedure *(p.17)*

- 각 최적화 하나만으로는 하는 일이 적다
- 여러 최적화가 **상호작용**한다 (copy propagation이 dead code elimination을 가능하게 한 것처럼)
- 최적화 = **더 이상 적용할 것이 없을 때까지** 최적화 기법을 반복 적용하는 것

### 5-7. Class Exercise 2 *(p.18)*

단계별 변화 (각 단계에서 바뀐 줄은 슬라이드에서 파란색):

```
(1)             (2)             (3)             (4)
a := x ** 2     a := x * x      a := x * x      a := x * x
b := 3          b := 3          b := 3          b := 3
c := x          c := x          c := x          c := x
d := c * c      d := c * c      d := x * x      d := x * x
e := b * 2      e := b << 1     e := 3 << 1     e := 6
f := a + d      f := a + d      f := a + d      f := a + d
g := e * f      g := e * f      g := e * f      g := e * f
```

```
(5)             (6)             (7)             (8)
a := x * x      a := x * x      a := x * x      a := x * x
b := 3          b := 3          f := a + a      g := 12 * a
c := x          c := x          g := 6 * f
d := a          d := a
e := 6          e := 6
f := a + d      f := a + a
g := e * f      g := 6 * f
```

- (1→2) algebraic simplification: `x ** 2 → x * x`, `b * 2 → b << 1`
- (2→3) copy/constant propagation: `c → x`, `b → 3`
- (3→4) constant folding: `3 << 1 → 6`
- (4→5) common subexpression: `d := x * x` → `d := a`
- (5→6) copy/constant propagation: `f := a + a`, `g := 6 * f`
- (6→7) dead code elimination: 쓰이지 않는 b, c, d, e 제거
- (7→8) `g := 6 * (a + a) = 12 * a`, f 제거

## 6. Global Optimization *(p.19~21)*

### 6-1. 개념 *(p.19)*

- control-flow graph 전체에 걸쳐 최적화할 수 있는 경우가 있다

```
왼쪽 CFG                          오른쪽 CFG
      x := 3                            x := 3
      B > 0                             B > 0
     /      \                          /      \
y := z + w   y := 0           y := z + w      y := 0
     \      /                 x := 4         /
    A := 2 * x  ⇨ A := 6           \        /
                                  A := 2 * x  ⇨ A := ?
```

- 왼쪽: 두 경로 모두 x = 3 → `A := 6`으로 바꿀 수 있음
- 오른쪽: 한 경로에서 `x := 4` → 바꿀 수 없음 (`A := ?`)

### 6-2. Constant Propagation *(p.20)*

- x를 상수 k로 바꾸려면: x를 사용하는 지점까지 가는 **모든 경로에서 마지막 할당이 `x := k`**여야 한다
- 그림: 왼쪽은 두 경로(파란색) 모두 마지막 할당이 `x := 3` → 가능. 오른쪽은 왼쪽 경로(주황색)의 마지막 할당이 `x := 4` → 불가

### 6-3. Features of Global Optimization *(p.21)*

- Global optimization의 공통 특징
  - 프로그램 실행 중 특정 지점에서 어떤 **property X**를 아는 것에 의존
    - 예) X ➔ 변수 x가 상수이다
  - 임의의 지점에서 X를 증명하려면 **프로그램 전체**에 대한 지식이 필요 (매우 비쌈)
  - 대부분의 컴파일러는 **conservative(보수적)** 방법에 의존 ➔ 최적화에 X가 참이어야 한다면
    - X가 확실히 참 ➔ 참
    - 참인지 모름 ➔ 거짓으로 간주할 수 있음

## 7. Dataflow Analysis 개요 *(p.22~24)*

### 7-1. Dataflow Analysis *(p.22)*

- **Dataflow analysis**: 함수가 데이터를 어떻게 조작하는지에 대한 global 정보를 **각 instruction 경계마다** 계산
  - 컴파일러는 각 instruction에 어떤 definition이 도달(reach)할 수 있는지 계산
  - reaching definition 계산은 **conservative**해야 한다 (잘못된 정보 → 잘못된 최적화)
  - 다양한 global optimization에 사용 (예: common subexpression elimination, code motion …)
- 두 계층
  - **Global analysis**: 각 **BB 경계**에서 정보 계산
  - **Local analysis**: 각 BB 안의 **각 instruction**에서 정보 계산

### 7-2. Local Dataflow Analysis *(p.23)*

- BB 내부의 정보를 평가
  - 한 BB 안의 중복 명령어 탐색
  - 각 instruction의 효과 분석 (예: Kill / Generate definitions)
  - 여러 instruction의 효과를 합성해서, BB의 시작(또는 끝)부터 각 instruction까지의 정보를 유도

```
// Dataflow info 1
Inst 1
// Dataflow info 2
Inst 2
…
// Dataflow info n
Inst n
```

### 7-3. Global Dataflow Analysis *(p.24)*

- global analysis가 BB 경계마다 정보를 계산하는 방법
  - BB 하나의 효과를 **마치 instruction 하나인 것처럼 요약**
  - CFG의 control flow를 고려하여, 시작(또는 끝)부터 BB 경계마다 BB들의 효과를 합성
- 그림: `// Dataflow at BB0 header` → BB0 → `// Dataflow at BB1 header` → BB1 → `// Dataflow at BB2 header` → BB2 (BB1 → BB1 자기 루프, BB0 → BB2 우회 edge 존재)
- 이 dataflow 정보는 **reaching definition**과 **live variable** 평가에 사용 가능

## 8. Reaching Definition *(p.25~33)*

### 8-1. 정의 *(p.25)*

- 변수 x의 **definition**: x에 값을 할당하거나, 할당**할 수도 있는**(예: 조건부 실행) instruction
- definition d가 지점 p에 **reach**한다: d 바로 다음 지점에서 p까지 가는 경로 중, 그 경로 위에서 d가 **kill(재정의)되지 않는** 경로가 존재

```
          1: a = 10
          2: b = 11
          3: c = 4
          if e
         /        \
   4: a = 1     6: a = 4
   5: b = 2
         \        /
   What are reaching definitions here?
```

- (답) 왼쪽 경로: 3, 4, 5 / 오른쪽 경로: 2, 3, 6 → 합류 지점에서는 **{2, 3, 4, 5, 6}**

### 8-2. Effects of an Instruction (Local Analysis) *(p.26)*

- 같은 instruction도 **대상 최적화에 따라 효과가 다르다**
- instruction `3: a = b + c`의 경우

```
1: a = 4
   ↓
2: a = 3
3: a = b + c
```

  - **Kills**: a의 모든 이전 definition (1, 2)
  - **Generates**: 새로운 a의 definition (3)
- instruction의 효과를 적용해서, instruction을 지나는(thru/across) dataflow 정보를 계산할 수 있다

### 8-3. Effects of a Basic Block (Global Analysis) *(p.27)*

- BB 경계에서 instruction들의 효과를 합친 것
  - BB 경계 전후로 어떤 definition이 used / killed / generated 되는지 계산

```
1: a = 4
   ↓
2: a = 3   ┐
3: b = 5   │  Local analysis (one-by-one)
4: a = b + c┘
…
generates: {2,3,4} → 2는 4에 의해 kill되므로 {3,4}  (슬라이드에서 2에 취소선)
kills: {1}
```

- 오른쪽 그림: predecessor 블록 `1: a = 6`, `2: a = y + z`가 `3: a = 3 / 4: b = 5 / 5: a = b + c` 블록으로 합류 — 이 블록 입장에서 들어오는(generates로 표시된) definition은 **{1, 2}**

### 8-4. Problem Statement *(p.28)*

- 문제: 각 basic block b에 대해, 함수 안의 어떤 definition이 b에 도달하는지 결정
  - b의 시작 정보 **IN[b]**, 끝 정보 **OUT[b]** 필요
- 표현: IN[b], OUT[b] = reaching definition의 **집합**
- 두 가지 타입
  - **Forward**: IN[b]로 OUT[b] 계산 (예: reaching definition)
  - **Backward**: OUT[b]로 IN[b] 계산 (예: liveness analysis)

### 8-5. Transfer Function *(p.29)*

- reaching definition에 필요한 함수
  - **GEN[b]**: b 안에서 지역적으로 생성된 definition 집합
  - **KILL[b]**: 프로그램의 나머지 부분에 있는 definition 중 b의 definition에 의해 kill되는 것의 집합
- basic block b의 transfer function f_b
  - **OUT[b] = GEN[b] ∪ (IN[b] – KILL[b])**

```
   ↓ IN[BB1]
//BB1
1: a = 10
2: b = 3
   ↓ OUT[BB1]
```

### 8-6. Meet Operator *(p.30)*

- predecessor(들어오는 edge)를 바탕으로 IN[b]를 계산하는 함수도 필요
- reaching definition: predecessor들의 OUT의 **합집합**
  - **IN[b] = OUT[p1] ∪ OUT[p2] … ∪ OUT[pn]** (p1~pn은 b의 predecessor)
- **cyclic graph**를 지원하려면 **반복 계산**이 필요

```
OUT[p1]  OUT[p2] ……… OUT[pn]
     \      |          /
      → IN[BB] → BB
```

### 8-7. Reaching Definition Example - 1 *(p.31)*

CFG: entry → BB1 → {BB2, BB3} → exit

```
//BB1           //BB2              //BB3
1: a = 10       3: a = c + d       5: c = 6
2: b = 3        4: b = 6           6: a = 8
```

|     | GEN   | KILL    |
| --- | ----- | ------- |
| BB1 | {1,2} | {3,4,6} |
| BB2 | {3,4} | {1,2,6} |
| BB3 | {5,6} | {1,3}   |

```
IN[BB1]  = {}
OUT[BB1] = {1,2}
IN[BB2]  = {1,2}
OUT[BB2] = {3,4}
IN[BB3]  = {1,2}
OUT[BB3] = {2,5,6}
IN[exit] = {2,3,4,5,6}
```

### 8-8. Reaching Definition Algorithm *(p.32)*

```
// Input : control flow graph = (N, E, Entry, Exit)
// Initialize
OUT[Entry] = {}
for all nodes i: OUT[i] = {}
worklist = {1 … N}
// Iterate
while worklist != empty {
       pop i from worklist
       IN[i] = U(OUT[p]) // Union of all predecessors
       OUT_Prev = OUT[i]
       OUT[i] = GEN[i] U (IN[i] – KILL[i])
       if (OUT_prev != OUT[i]) { // If change
              for all successors s of i
                     add s to worklist
       }
}
```

- OUT이 바뀐 노드의 **successor**만 다시 worklist에 넣는다 (forward)

### 8-9. Class Exercise *(p.33)*

CFG: entry → BB1 → BB2 → {BB3, BB4}, BB3 → BB4, BB4 → BB2 (**back edge, loop**), BB4 → exit

```
//BB1            //BB2             //BB3          //BB4
1: i = m - 1     4: i = i + 1      6: a = u2      7: i = u3
2: j = n         5: j = j - 1
3: a = u1
```

|     | GEN     | KILL      |
| --- | ------- | --------- |
| BB1 | {1,2,3} | {4,5,6,7} |
| BB2 | {4,5}   | {1,2,7}   |
| BB3 | {6}     | {3}       |
| BB4 | {7}     | {1,4}     |

1회차 → 2회차 (loop 때문에 값이 바뀜):

```
IN[BB1]  = {}
OUT[BB1] = {1,2,3}
IN[BB2]  = {1,2,3}     ➔ {1,2,3,5,6,7}
OUT[BB2] = {3,4,5}     ➔ {3,4,5,6}
IN[BB3]  = {3,4,5}     ➔ {3,4,5,6}
OUT[BB3] = {4,5,6}     ➔ {4,5,6}
IN[BB4]  = {3,4,5,6}   ➔ {3,4,5,6}
OUT[BB4] = {3,5,6,7}   ➔ {3,5,6,7}
```

## 9. Liveness Analysis *(p.34~38)*

### 9-1. 개념 *(p.34)*

- **Liveness analysis**: dead code 제거에 사용
  - **liveness**: 할당된 변수가 **미래에 사용된다**는 것
  - x에 대한 할당 뒤에 x가 dead이면, 그 할당은 dead

```
      x := 3        ← This assignment is no longer used
      B > 0
     /      \
y := z + w   y := 0
     \      /
     A := 6
```

- (constant propagation으로 `A := 2 * x`가 `A := 6`이 된 뒤) x를 쓰는 곳이 없어서 `x := 3`은 dead

### 9-2. Transfer Function *(p.35)*

- liveness analysis에 필요한 함수
  - **USE[b]**: b에서 사용되는 변수 집합
  - **DEF[b]**: b에서 정의되는 변수 집합
  - **IN[b] / OUT[b]**: live variable 집합
- basic block b의 transfer function f_b
  - **IN[b] = USE[b] ∪ (OUT[b] – DEF[b])**

```
x := 3                x := 3
   ↓ x is dead           ↓ x is live
x := 4                z := x
   ↓ x is live           ↓ x is live
y := x                y := x
```

- 왼쪽: `x := 3` 뒤에 x가 쓰이기 전에 `x := 4`로 재정의 → x is dead
- 오른쪽: `x := 3` 뒤에 `z := x`에서 사용 → x is live

### 9-3. Meet Operator *(p.36)*

- successor(들)를 바탕으로 OUT[b]를 계산하는 함수 필요
- successor들의 IN의 **합집합** (슬라이드에는 "For reaching definition"이라 적혀 있으나 liveness에 대한 내용)
  - **OUT[b] = IN[s1] ∪ IN[s2] … ∪ IN[sn]** (s1~sn은 b의 successor)
  - 변수는 **적어도 하나의 경로**에서 live이면 live
- **cyclic graph**를 지원하려면 **반복 계산**이 필요

### 9-4. Liveness Analysis Algorithm *(p.37)*

```
// Input : control flow graph = (N, E, Entry, Exit)
// Initialize
IN[exit] = {}
for all nodes i: IN[i] = {}
worklist = {1 … N}
// Iterate
while worklist != empty {
       pop i from worklist
       OUT[i] = U(IN[s]) // Union of all successors
       IN_Prev = IN[i]
       IN[i] = USE[i] U (OUT[i] – DEF[i])
       if (IN_prev != IN[i]) {
              for all predecessors p of i
                     add p to worklist
       }
}
```

- IN이 바뀐 노드의 **predecessor**를 다시 worklist에 넣는다 (backward)

### 9-5. Class Exercise *(p.38)*

reaching definition 실습(p.33)과 같은 CFG

|     | USE      | DEF     |
| --- | -------- | ------- |
| BB1 | {m,n,u1} | {i,j,a} |
| BB2 | {i,j}    | {i,j}   |
| BB3 | {u2}     | {a}     |
| BB4 | {u3}     | {i}     |

1회차 → 2회차 (backward이므로 BB4부터 역순):

```
OUT[BB4] = {}              ➔ {i,j,u2,u3}
IN[BB4]  = {u3}            ➔ {j,u2,u3}
OUT[BB3] = {u3}            ➔ {j,u2,u3}
IN[BB3]  = {u2,u3}         ➔ {j,u2,u3}
OUT[BB2] = {u2,u3}         ➔ {j,u2,u3}
IN[BB2]  = {i,j,u2,u3}     ➔ {i,j,u2,u3}
OUT[BB1] = {i,j,u2,u3}     ➔ {i,j,u2,u3}
IN[BB1]  = {m,n,u1,u2,u3}  ➔ {m,n,u1,u2,u3}
```

## 10. Constant Propagation (Complex Example) *(p.39~43)*

### 10-1. 개념과 세 가지 값 *(p.39)*

- **Constant propagation**: 어떤 지점에서 변수를 상수로 바꿀 수 있는지 결정
- 변수 값의 세 가지 타입
  - **x = T** (top, 모름)
  - **x = c** (상수, x = c)
  - **x = ⊥** (bottom, 상수가 아님)

```
x = T →  x := 3
x = 3 →  B > 0
x = 3 →     /                \
x = 3 →  y := z + w           x = 3 →  y := 0
x = 3 →  x := 4               x = 3 →
x = 4 →         \            /
         x = ⊥ →  A := 2 * x
         x = ⊥ →
```

- 합류 지점에서 3과 4가 만나 x = ⊥

### 10-2. Transfer Function *(p.40)*

- constant propagation에 필요한 함수
  - **IN/OUT[b][x]**: b 전후에서 변수 x의 값
  - **SET[b]**: b 안의 변수(x)와 할당된 값(c) 목록
    - x에 상수가 아닌 값이 할당되면: 값은 T (슬라이드 표기 그대로)
- 더 복잡한 transfer function 필요

```
OUT[b] = IN[b]
for SET[b]:
     // SET[b] has the form
     // x = e(w1, w2, …, wn)
     if any wi == ⊥: OUT[b][x] = ⊥
     elif any wi == T:     OUT[b][x] = T
     else:                 OUT[b][x] = eval result (constant)
```

### 10-3. Meet Operator *(p.41)*

- edge에 대해서도 더 복잡한 transfer function 필요

```
IN[b] = OUT[p1]
for (pk in p2 … pn)
     for (x, v in OUT[pk])
           if v == T:               continue
           else if v == ⊥:          IN[b][x] = ⊥
           else if v == IN[b][x]:   IN[b][x] = v
           else if v != IN[b][x]:   IN[b][x] = ⊥
```

- T는 무시, ⊥는 전파, 같은 상수면 유지, 다른 상수면 ⊥

### 10-4. Constant Propagation Algorithm *(p.42)*

```
// Input : control flow graph = (N, E, Entry, Exit)
// Initialize
OUT[Entry] = {x = b for each variable x}
for all nodes i: OUT[i] = {x = b for each variable x}
worklist = {1 … N}
// Iterate
while worklist != empty {
       pop i from worklist
       IN[i] = transfer_edge(OUT[p]) // Union of all predecessors
       OUT_Prev = OUT[i]
       OUT[i] = transfer_block(IN[i])
       if (OUT_prev != OUT[i]) {
              for all successors s of i
                     add s to worklist
       }
}
```

- reaching definition과 같은 forward 구조, 합집합 대신 transfer_edge(meet) / transfer_block 사용

### 10-5. Class Exercise *(p.43)*

CFG: entry → BB1 → {BB2, BB3} → BB4 → exit

```
//BB1        //BB2          //BB3       //BB4
x := 3       y := z + w     y := 0      A := 2 * x
B > 0        x := 4
```

```
IN[BB1]  = {x = T, y = T, A = T}
OUT[BB1] = {x = 3, y = T, A = T}
IN[BB2]  = {x = 3, y = T, A = T}
OUT[BB2] = {x = 4, y = ⊥, A = T}
IN[BB3]  = {x = 3, y = T, A = T}
OUT[BB3] = {x = 3, y = 0, A = T}
IN[BB4]  = {x = ⊥, y = ⊥, A = T}
OUT[BB4] = {x = ⊥, y = ⊥, A = ⊥}
```

## 11. Common Frameworks for Dataflow Analysis *(p.44)*

|                    | Reaching Definition          | Liveness Analysis            |
| ------------------ | ---------------------------- | ---------------------------- |
| Domain             | Set of definitions           | Set of variables             |
| Analysis Direction | forward                      | backward                     |
| Transfer Function  | out[b] = Gen ∪ (in[b] – Kill) | in[b] = Use ∪ (out[b] – Def) |
| Meet Operation     | ∪                            | ∪                            |
| Boundary           | out[entry] = {}              | in[exit] = {}                |
| Initial Condition  | out[b] = {}                  | in[b] = {}                   |

## 12. Common Subexpression Elimination *(p.45~48)*

### 12-1. Availability *(p.45)*

- 지점 P에서 식 E의 **availability**를 평가해야 한다
  - E가 적어도 한 번은 계산되어 있어야 함 (적어도 시작 부분에서)
  - 마지막 계산 이후 E의 어떤 변수도 재정의되면 안 됨

```
             x = a + b
             y = c + d
            /          \
     x = 0               z = e + f
     w = c + d           a = 1
            \          /
             k = a + b
             l = c + d
             m = e + f
```

- 합류 블록: `l = c + d`(파란색)는 두 경로 모두에서 available → 제거 가능 / `k = a + b`, `m = e + f`(빨간색)는 불가

### 12-2. Problem Formulation *(p.46)*

- **Domain**: 각 식이 available한지 나타내는 **bit vector**
- **Forward vs. Backward**: **Forward**
- **Meet Operator**: **Element-wise AND**
- **Initial Condition**: (00000…0) → 아무것도 정의되지 않음

### 12-3. Transfer Function *(p.47)*

- **OUT[b] = GEN[b] ∪ (IN[b] – KILL[b])**
  - Gen: 새로 계산된 식
  - Kill: 변수가 재정의된 식
- 예 (p.45와 같은 CFG): 오른쪽 블록의 `a = 1`은 `a + b`를 kill, `z = e + f`는 `e + f`를 gen. 왼쪽 블록의 `w = c + d`는 `c + d`를 gen

### 12-4. Meet Operator *(p.48)*

- **Element-wise meet!** (AND)
- 합류 지점에서
  - 왼쪽 경로: **a+b defined**
  - 오른쪽 경로: **a+b undefined** (`a = 1`로 kill)
  - AND → a+b는 합류 블록에서 available하지 않음 → `k = a + b`는 제거 불가

---

## 수업에서 다룬 섹션 (2026-12-04)

1. 컴파일러 전체 구조에서의 위치, Optimization Overview
2. Basic Block과 CFG
3. Optimization Scope와 Types
4. Local Optimization
5. Global Optimization
6. Dataflow Analysis 개요
7. Reaching Definition
8. Liveness Analysis
9. Constant Propagation
10. Common Frameworks for Dataflow Analysis
11. Common Subexpression Elimination
