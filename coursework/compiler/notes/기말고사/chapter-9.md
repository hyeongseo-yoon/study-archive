# Chapter 9: Control Flow Analysis

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

*2026 Fall, Hunjun Lee*

기준 자료: `09. Control Flow Analysis.pdf` (46쪽). 슬라이드 쪽번호는 우측 하단 번호 기준. 이 강의는 **Control Flow Analysis**(Dominator, Natural Loop 탐지, Preheader/Exit edge)와 이를 이용한 **control flow optimization**(LICM, Unreachable Code Elimination, Loop Unrolling, Profile-Based Optimization)을 다룬다.

## 1. 컴파일러 전체 구조에서의 위치 *(p.2~3)*

- Source Code → **Front end**(Lexical Analysis(Scanner) → Syntax Analysis(Parser) → Semantic Analysis) → Code Generation-1 (**Machine Independent**) → **Back end**: Control/DataFlow Analysis ⇄ Optimization → Code Generation-2 (**Machine Dependent**) → Assembly Code
- 전 과정에서 **Context & Symbol Table & CFG**와 상호작용
- p.3: 이번 강의의 초점은 **Control/DataFlow Analysis**와 **Optimization**

## 2. Optimization Types *(p.4)*

- **Dataflow optimization**
  - Dataflow = 코드가 **데이터를 어떻게 조작하는가**
  - 중복 계산 제거, 계산 단순화
- **Control flow optimization**
  - Control flow = **코드 실행 순서** (예: 분기 구조)
  - unreachable code 제거, 계산량을 줄이도록 코드 변경 등

## 3. Control Flow Analysis *(p.5)*

- **Control Flow Analysis**: 프로그램 **분기 구조(branch structure)의 성질**을 결정하는 것
- 컴파일러는 **런타임 분기 조건과 무관하게** 성립하는 성질을 찾는다
  - 런타임 최적화는 런타임에 하는 것이고, 여기서는 **컴파일 타임의 정적(static) 성질**에 집중
- CFG를 사용하며, control flow 구조의 효율을 최적화할 여지가 있다

## 4. Recall: CFG *(p.6~7)*

### 4-1. Control flow 용어 *(p.6)*

- **Control transfer** = branch (taken 또는 fall-through)
- **Control flow**
  - 애플리케이션의 분기 동작
  - 어떤 명령어 시퀀스가 실행될 수 있는가
- **Execution → Dynamic control flow**
  - 특정 분기 인스턴스의 방향
  - Predict, speculate 등
- **Compiler → Static control flow**
  - 프로그램을 실행하지 않음
  - 입력을 모르므로 **일어날 수 있는 모든 경우(worst case)**를 고려

### 4-2. CFG Exercise *(p.7)*

```
1:  r7 = load r8
2:  r1 = r1 + r2
3:  beq r1, 0, L10
4:  r4 = r5 * r6
5:  r1 = r1 + 1
6:  beq r1 100 L2
7:  beq r2 100 L10
8:  r5 = r9 + 1
9:  r7 = r7 & 3
10: r9 = load r3
11: store(r9, r1)
```

- BB 구분 (line 2가 L2, line 10이 L10 라벨 → leader)
  - BB1 = {1}, BB2 = {2, 3}, BB3 = {4, 5, 6}, BB4 = {7}, BB5 = {8, 9}, BB6 = {10, 11}
- Edge
  - 1 → 2
  - 2 → 3 (fall-through), 2 → 6 (`beq r1, 0, L10`)
  - 3 → 4 (fall-through), 3 → 2 (`beq r1 100 L2`, 루프)
  - 4 → 5 (fall-through), 4 → 6 (`beq r2 100 L10`)
  - 5 → 6

## 5. Dominator *(p.8~12)*

### 5-1. 정의와 성질 *(p.8)*

- **Dominator**: CFG(V, E, Entry, Exit)가 주어졌을 때, **Entry에서 y로 가는 모든 경로가 x를 포함**하면 x가 y를 dominate한다
- Dominator의 세 가지 성질
  - 각 BB는 자기 자신을 dominate한다
  - x가 y를 dominate하고 y가 z를 dominate하면, x는 z를 dominate한다 (추이성)
  - x와 y가 모두 z를 dominate하면, x가 y를 dominate하거나 y가 x를 dominate한다 (* BB2는 BB4를 dominate하지 않음)
- 그림: Entry → BB1 → {BB2, BB3} → BB4 → {BB5, BB6} → BB7 → Exit, BB7 → BB4 (back edge)

### 5-2. Dominator Analysis 알고리즘 *(p.9)*

- **dom(BBi)**: BBi를 dominate하는 BB들의 집합
- 초기화: **Dom(entry) = {entry}**, **Dom(나머지) = 모든 노드**, 이후 반복 계산

```
while change {
  change = false;
  for BB in BBs (except entry) {
    tmp(BB) = BB + {Intersection of all predecessors (BBp) of dom(BBp)}
    if (tmp(BB) != dom(BB)) {
      dom(BB) = tmp(BB);
      change = true; }}}
```

- 즉 **dom(BB) = {BB} ∪ (모든 predecessor p의 dom(p)의 교집합)**

### 5-3. Dominator Analysis Example *(p.10)*

- CFG: p.8과 같음 (Entry=0, BB1~BB7, Exit=8)

| BB | 초기 | 결과 |
|---|---|---|
| dom(0) | {0} | {0} |
| dom(1) | {0~8} | {0,1} |
| dom(2) | {0~8} | {0,1,2} |
| dom(3) | {0~8} | {0,1,3} |
| dom(4) | {0~8} | {0,1,4} |
| dom(5) | {0~8} | {0,1,4,5} |
| dom(6) | {0~8} | {0,1,4,6} |
| dom(7) | {0~8} | {0,1,4,7} |
| dom(8) | {0~8} | {0,1,4,7,8} |

### 5-4. Class Exercise *(p.11~12)*

- CFG edge: Entry(BB0) → BB1, BB1 → BB2, BB1 → BB4, BB3 → BB4, BB4 → BB3, BB2 → BB5, BB2 → BB6, BB4 → BB5, BB5 → BB6, BB3 → BB7, BB6 → BB7, BB7 → BB1, BB7 → Exit(BB8)
- 반복 과정 (p.11): 1회차에서는 아직 값이 갱신되지 않은 predecessor가 있어 결과가 다르고, 2회차에서 수렴

| BB | 초기 | 1회차 | 2회차 (최종) |
|---|---|---|---|
| dom(0) | {0} | {0} | {0} |
| dom(1) | {0~8} | {0,1} | {0,1} |
| dom(2) | {0~8} | {0,1,2} | {0,1,2} |
| dom(3) | {0~8} | {0~8} | {0,1,3,4} |
| dom(4) | {0~8} | {0,1,4} | {0,1,4} |
| dom(5) | {0~8} | {0,1,5} | {0,1,5} |
| dom(6) | {0~8} | {0,1,6} | {0,1,6} |
| dom(7) | {0~8} | {0,1,6,7} | {0,1,7} |
| dom(8) | {0~8} | {0,1,6,7,8} | {0,1,7,8} |

- 1회차 dom(3) = {0~8}: BB3의 유일한 predecessor인 BB4가 아직 계산 전({0~8})이므로 그대로
- 1회차 dom(7) = {0,1,6,7}: BB3이 아직 {0~8}이라 교집합이 dom(6)으로 결정됨 → 2회차에 dom(3)이 갱신되며 {0,1,7}로 줄어듦
- 최종 답 (p.12): dom(0)={0}, dom(1)={0,1}, dom(2)={0,1,2}, dom(3)={0,1,3,4}, dom(4)={0,1,4}, dom(5)={0,1,5}, dom(6)={0,1,6}, dom(7)={0,1,7}, dom(8)={0,1,7,8}

## 6. Natural Loops *(p.13~19)*

### 6-1. Natural loop의 성질 *(p.13)*

- **header**라는 **single-entry point**가 존재하며, header는 루프의 모든 블록을 dominate한다
- **Backedge**: **target이 source를 dominate하는 edge**. back edge는 반드시 최소 하나의 루프에 속한다
- **Backedge의 natural loop**: backedge의 target과 source를 포함하고, **header의 predecessor를 제외하면 집합 밖에 predecessor가 없는** 가장 작은 노드 집합

### 6-2. Natural loop 찾는 알고리즘 *(p.14~15)*

- **Step #1)** CFG에서 dominator 관계를 구한다 (p.15: 앞에서 다룸)
- **Step #2)** back edge를 찾는다
- **Step #3)** 각 back edge에 대응하는 natural loop를 찾는다

### 6-3. Step #2) Back edge 찾기 *(p.16)*

- CFG를 **DFS**해서 **backward edge**를 찾는다
  - backward edge = **자손(descendant)에서 조상(ancestor)으로 가는 edge**
- 각 backward edge에 대해 **destination이 source의 dominator인지** 확인한다

### 6-4. Back Edge Example *(p.17)*

- CFG: Entry(BB0) → BB1 → BB2 → BB3, BB3 → BB4, BB3 → BB5, BB4 → BB3, BB4 → BB5, BB5 → BB3, BB5 → BB6, BB2 → BB6, BB6 → BB2, BB6 → Exit(BB7)
- dom(1)={0,1}, dom(2)={0,1,2}, dom(3)={0,1,2,3}, dom(4)={0,1,2,3,4}, dom(5)={0,1,2,3,5}, dom(6)={0,1,2,6}
- BE = target dominates source

| Edge | Back edge? |
|---|---|
| E → 1 | No |
| 1 → 2 | No |
| 2 → 3 | No |
| 2 → 6 | No |
| 3 → 4 | No |
| 3 → 5 | No |
| **4 → 3** | **Yes** |
| 4 → 5 | No |
| **5 → 3** | **Yes** |
| 5 → 6 | No |
| **6 → 2** | **Yes** |
| 6 → 7 | No |

### 6-5. Step #3) Natural loop 찾기 *(p.18)*

- back edge (x → y)마다 루프를 구한다
  - destination 노드(y)가 **loop header**가 된다
  - destination 노드와 그 in/out edge를 삭제한다
  - **source 노드에 도달할 수 있는 노드들**을 찾는다
  - 이 노드들 + source + destination이 natural loop (**Loop BB**)
- 최적화를 위해 **같은 loop header를 가진 루프는 합친다**
  - Loop Backedge = Loop Backedge1 + Loop Backedge2
  - Loop BB = Loop BB1 + Loop BB2
- 중요한 성질: **header는 모든 Loop BB를 dominate한다**

### 6-6. Loop Detection Example *(p.19)*

- p.17과 같은 CFG
- **Loop1**: Loop BB = {**2**,3,4,5,6}, Loop Backedge = 6 → 2
- **Loop2**: Loop BB = {**3**,4}, Loop Backedge = 4 → 3
- **Loop3**: Loop BB = {**3**,4,5}, Loop Backedge = 5 → 3
- **Loop2/3** (header 3이 같으므로 병합): Loop BB = {**3**,4,5}, Loop Backedge = 4 → 3, 5 → 3
- (굵은 숫자 = header)

## 7. 루프의 중요한 개념들 *(p.20~21)*

### 7-1. 개념 정리 *(p.20)*

- **Header**와 **Loop BB**
- **Back Edges**
- **Exit Edges**
  - 각 Loop BB의 나가는 edge를 모두 검사
  - edge의 destination이 Loop BB에 없으면 exit edge
- **Preheader (Preloop)**
  - header 앞에 **새 블록을 생성** (header로 fall-through)
  - 루프가 실행될 때마다 preheader가 실행된다
  - 하지만 **반복(iteration) 중에는 실행되지 않는다**
  - header로 들어오는 모든 edge(back edge 제외)를 preheader로 **retarget**

### 7-2. Exit BB and Preheader Example *(p.21)*

- p.17 CFG에 preheader를 삽입한 결과
- 변환 전: Entry(BB0) → BB1 → BB2 → BB3 → … → BB6 → Exit
- 변환 후: Entry(BB0) → BB1 → **Pre1** → BB2 → **Pre2/3** → BB3 → {BB4, BB5} → BB6 **(Exit 2/3)** → Exit **(Exit 1)**
  - Pre1: Loop1(header BB2)의 preheader
  - Pre2/3: Loop2/3(header BB3)의 preheader
  - Loop2/3의 exit edge 목적지는 BB6, Loop1의 exit edge 목적지는 Exit

## 8. Loop-Invariant Code Motion (LICM) *(p.22~31)*

### 8-1. Loop-Invariant Computation *(p.22)*

- 제어가 루프 안에 머무는 동안 **값이 변하지 않는** 계산들이 있다
- 예: header → {`a = b + c; f = a + 2`, `e = 3`} → `d = a + 1` → header로 back edge
  - `e = 3`은 루프 전체에서 e = 3

### 8-2. LICM *(p.23)*

- loop invariant 코드를 **preheader로 옮길 수 있다**
- 예: Preheader → Header → … 구조에서 invariant 코드를 preheader로 이동

### 8-3. LICM Formulation *(p.24)*

- LICM이 풀어야 할 두 문제
  - **loop-invariant 코드 식별**
  - 그중 **어떤 것을 preheader로 옮길 수 있는지** 식별
- 관찰
  - **Loop invariant**: 모든 피연산자가 루프 밖에서 정의되었거나, loop invariant에 의해 정의되었거나, 상수
  - **Code motion**: 모든 invariant 문장을 preheader로 옮길 수 있는 것은 아니다

### 8-4. Detecting Loop Invariant *(p.25)*

- `A = B + C`를 invariant로 표시하는 조건
  - B의 **모든 reaching definition이 루프 밖**에 있거나, B의 reaching definition이 **정확히 하나**이고 그것이 **루프 안의 loop-invariant 문장**에서 온 것
  - C도 같은 방식으로 검사
- loop-invariant 문장 집합에 **변화가 없을 때까지 반복**

### 8-5. Loop Invariant Example - 1 *(p.26)*

- CFG: header → {`A = B + C; F = A + 2`, `E = 3`} → `D = A + 1` → header
- `A = B + C`: **YES** (B, C가 루프 밖에서 정의)
- `F = A + 2`: **YES** (A의 reaching def가 하나이고 invariant인 `A = B + C`)
- `E = 3`: **YES** (상수)
- `D = A + 1`: **NO** (A의 reaching definition이 오른쪽 경로에서는 루프 밖, 왼쪽 경로에서는 루프 안 → 하나가 아님)

### 8-6. Loop Invariant Exercise *(p.27)*

- CFG: `A = B + C` → {`E = 2`, `E = 3`} → `D = A + 1; F = E + 2` → `A = B + C`로 back edge
- 답 (오른쪽 그림)
  - invariant: `A = B + C`, `E = 2`, `E = 3`, `D = A + 1`
  - invariant 아님: `F = E + 2` (E의 reaching definition이 `E = 2`, `E = 3` 두 개)

### 8-7. Conditions for Code Motion - 1 *(p.28)*

- invariant 코드를 **전부 옮기지는 않는다!**
- 단순한 형태로, `d = a + b`를 옮기기 위한 세 가지 기본 조건
  - a, b가 수치 상수
  - a, b가 루프 밖에서 정의됨
  - a, b가 loop invariant
- 이것만이 조건인가?

### 8-8. Conditions for Code Motion - 2 *(p.29)*

- 다음 예에서 `d = a + b`를 옮길 수 있는가? (모두 위에 `d = 0`, 루프 뒤에 `x = d`)
  - **예 1**: 루프 `{i = i + 1; d = a + b; M[i] = d; i < N}` → 옮길 수 있음
  - **예 2**: `i >= N` 검사 블록 → `{i = i + 1; d = a + b; M[i] = d}` → 다시 검사 블록. 루프 exit이 검사 블록에서 나가므로 `d = a + b` 블록이 **모든 exit을 dominate하지 않음** → 루프가 0번 돌면 x = 0이어야 하는데 옮기면 x = a + b가 됨
  - **예 3**: `{i = i + 1; d = a + b; M[i] = d; d = 0; M[j] = d; i < N}` → d가 루프 안에서 **두 번 정의**됨 → 옮기면 이후 반복에서 `d = 0`이 덮어써 `M[i] = d`가 틀려짐
  - **예 4**: `{M[j] = d; i = i + 1; d = a + b; M[i] = d; d = 0; i < N}` → **루프 진입 전에 d가 live** (`M[j] = d`가 첫 반복에서 바깥의 `d = 0`을 사용) → 옮기면 첫 반복의 `M[j]`가 틀려짐

### 8-9. Conditions for Code Motion - 3 *(p.30)*

- `d = a + b`를 옮기기 위한 추가 조건
  - 그 계산이 **모든 loop exit을 dominate** (예 2)
  - d가 **루프 안에서 한 번만 정의** (예 3)
  - d가 **루프 이전에 live하지 않음** (예 4)

### 8-10. More Aggressive Optimizations *(p.31)*

- **Liveness-aware relaxation** (예 2 관련)
  - 루프를 빠져나간 뒤 그 변수가 **live하지 않다면** exit에 대한 dominance 조건을 완화할 수 있다
  - 그림: `a = b + c; e = a + d` 블록은 모든 exit을 dominate할 필요 없음 (그 exit에서 **a is not live**)
- **Landing Pads** (예 2 관련)
  - 루프 진입 전에 조건을 두어 code motion 기회를 최대화
  - `while p do s` ⇒

```
if (p) {
    preheader
    repeat
        s
    until not p}
```

## 9. Unreachable Code Elimination *(p.32)*

- Entry에서 출발해 successor를 따라가며 도달 가능한 BB를 표시 → 표시되지 않은 BB는 제거

```
//Mark entry BB visited
entry.visited = True
visit = {entry}
while not visit.empty():
     curr = visit.pop()
     for BB in curr.successor:
          if BB.visited == False:
               BB.visited = True
               visit += BB
}
```

- 예: Entry → BB1, BB1 → BB4, BB4 → BB2, BB2 → BB5, BB3 → BB3(self loop), BB3 → BB5
  - 방문 순서: Entry → BB1 → BB4 → BB2 → BB5
  - **BB3**은 들어오는 edge가 자기 자신뿐이라 Entry에서 도달 불가 → unreachable → 제거

## 10. Loop Unrolling *(p.33~41)*

### 10-1. 개요 *(p.33)*

- **가장 유명한 control flow optimization**
- Unrolling은 **instruction level parallelism(ILP)**을 높일 수 있다
  - 분기 명령어 최소화
  - 고도로 병렬적인 실행 가능
  - 의존성 감소
- 세 가지 변형
  - **Type 1**: 알려진 trip count의 배수로 unroll
  - **Type 2**: remainder loop와 함께 unroll
  - **Type 3**: while loop unroll
- 예시 루프

```
Loop:
load r1 0(r2)
r4 = r1 * r5
r6 = r4 << 2
store r6 0(r3)
r2 = r2 + 1
blt r2 100 Loop
```

### 10-2. Type 1 *(p.34)*

- **컴파일 타임에 모든 것을 아는 경우**: 루프 변수, 증가량, 초기값, 최종 count
- 원래 루프를 2번 복제 → 중간 분기 제거 → 오프셋/증가량 조정

```
Loop:                       Loop:
load r1 0(r2)               load r1 0(r2)
r4 = r1 * r5                r4 = r1 * r5
r6 = r4 << 2                r6 = r4 << 2
store r6 0(r3)              store r6 0(r3)
r2 = r2 + 1                 load r1 1(r2)
load r1 0(r2)               r4 = r1 * r5
r4 = r1 * r5          →     r6 = r4 << 2
r6 = r4 << 2                store r6 0(r3)
store r6 0(r3)              r2 = r2 + 2
r2 = r2 + 1                 blt r2 100 Loop
blt r2 100 Loop
```

### 10-3. Type 2 *(p.35)*

- **컴파일 타임에 일부만 아는 경우**: 루프 변수? 증가량? 초기값? 최종 count?
- 원래 루프:

```
Loop:
load r1 0(r2)
r4 = r1 * r5
r6 = r4 << 2
store r6 0(r3)
r2 = r2 + x
blt r2 y Loop
```

- 변환: trip count를 런타임에 계산하고, 나머지(rem)를 **remainder loop**에서 먼저 처리한 뒤 unroll된 루프 실행

```
tc = final – initial
tc = tc / increment
rem = tc % N
fin = rem * increment

RemLoop:
load r1 0(r2)
r4 = r1 * r5
r6 = r4 << 2
store r6 0(r3)
r2 = r2 + X
blt r2 fin RemLoop

Loop:
load r1 0(r2)
r4 = r1 * r5
r6 = r4 << 2
store r6 0(r3)
load r1 x(r2)
r4 = r1 * r5
r6 = r4 << 2
store r6 0(r3)
r2 = r2 + (2*X)
blt r2 Y Loop
```

### 10-4. Type 3 *(p.36)*

- **Non counted loops**: pointer chasing 등
- 원래 루프:

```
add r0 r0 1
load r1 0(r0)
add r1 r1 1
store r1 0(r0)
bne r1 0 Loop
```

- 단순 unroll: **분기를 제거할 수 없다** (중간에 `beq r1 0 Exit` 필요)

```
Loop:
add r0 r0 1
load r1 0(r0)
add r1 r1 1
store r1 0(r0)
beq r1 0 Exit
add r0 r0 1
load r1 0(r0)
add r1 r1 1
store r1 0(r0)
bne r1 0 Loop
Exit:
```

- **Reduce Data Dependency**: 두 번째 복제본에 다른 레지스터(r2, r3)를 사용해 의존성 감소

```
Loop:
add r0 r0 1
load r1 0(r0)
add r1 r1 1
store r1 0(r0)
beq r1 0 Exit
add r2 r0 1
load r3 0(r2)
add r3 r3 1
store r3 0(r2)
add r0 r2 0
bne r1 0 Loop
Exit:
```

### 10-5. Superscalar CPU *(p.37)*

- 파이프라인 2개 (Pipe A, Pipe B): PC → I-cache → Reg File Read → ALU → D-cache → Reg File Write
- 각 단계가 2배: **2X fetch bandwidth**, **2X read ports**, **2X Logic**, **2X write ports**
- Load: 1 Cycle, Store: 1 Cycle, ALUOp: 1 Cycle
- 두 파이프 사이 forwarding("?")

### 10-6. Unrolling and Instruction Scheduling - 1 *(p.38)*

- 가정
  - **memory pipeline 2개 + ALU(+branch) pipeline 2개**
  - copy는 1 cycle, 나머지는 2 cycle
- Unrolling은 **새로운 스케줄링 기회**를 만든다
- 원래 루프 `1: add r0 r0 1 / 2: load r1 0(r0) / 3: add r1 r1 1 / 4: store r1 0(r0) / 5: bne r1 0 Loop`의 스케줄 (각 행 = cycle)

| Cycle | MEM0 | MEM1 | ALU0 | ALU1 |
|---|---|---|---|---|
| 1 | | | 1 | |
| 2 | | | | |
| 3 | 2 | | | |
| 4 | | | | |
| 5 | | | 3 | |
| 6 | | | | |
| 7 | 4 | | 5 | |

- 모든 명령어가 앞 명령어에 의존 → 병렬 실행 불가

### 10-7. Unrolling and Instruction Scheduling - 2 *(p.39)*

- Type 3 unroll (중간 `beq r1 0 Exit`) 후, 두 번째 복제본을 다른 레지스터로 바꾼 코드

```
1: add r0 r0 1
2: load r1 0(r0)
3: add r1 r1 1
4: store r1 0(r0)
5: beq r1 0 Exit
6: add r2 r0 1
7: load r3 0(r2)
8: add r3 r3 1
9: store r3 0(r2)
10: add r0 r2 0
11: bne r3 0 Loop
```

| Cycle | MEM0 | MEM1 | ALU0 | ALU1 |
|---|---|---|---|---|
| 1 | | | 1 | |
| 2 | | | | |
| 3 | 2 | | 6 | |
| 4 | | | | |
| 5 | 7 | | 3 | |
| 6 | | | | |
| 7 | 4 | | 5 | 8 |
| 8 | | | | |
| 9 | 9 | | 10 | 11 |

- 두 반복의 명령어가 겹쳐 실행됨 (원래 1반복에 7 cycle → 2반복에 9 cycle)

### 10-8. Unrolling and Instruction Scheduling - 2 (재배치) *(p.40)*

- **가정!: 루프 이후 레지스터들은 dead**
- 명령어를 재배치해 분기 앞쪽으로 끌어올림

```
1: add r0 r0 1
2: load r1 0(r0)
6: add r2 r0 1
7: load r3 0(r2)
3: add r1 r1 1
4: store r1 0(r0)
8: add r3 r3 1
5: beq r1 0 Exit
---
9: store r3 0(r2)
10: add r0 r2 0
11: bne r3 0 Loop
```

- 스케줄은 p.39와 같음 (1 / 2,6 / 7,3 / 4,5,8 / 9,10,11)
- 6, 7, 8이 `beq r1 0 Exit` 앞으로 올라와도 루프를 빠져나간 뒤 r2, r3가 dead이므로 안전

### 10-9. Loop Unroll Summary *(p.41)*

- **Type 1이 가장 효과적**
  - 중간 분기 전부 제거, 코드 증가 최소
  - 일부 루프에만 적용 가능
- **Type 2도 거의 비슷하게 효과적**
  - trip count를 컴파일 타임에 모르므로 remainder loop 필요
  - rem loop에서 시간을 많이 쓰지 않도록 해야 함
- **Type 3도 효과적일 수 있다**
  - 분기는 제거되지 않음
  - 그래도 반복 간 overlap 가능
  - **항상 적용 가능** (대부분의 루프가 이 범주!)
  - 평균 trip count로 unroll 양을 결정 (profiling 활용?)

## 11. Profile-Based Optimization *(p.42~46)*

### 11-1. Profile-Based Optimization - 1 *(p.42)*

- 컴파일 타임에 분기의 taken/non-taken 횟수를 **profiling**할 수 있다 (런타임에도 비슷하다고 가정)
- 예: BB1 → BB2 (**T: 80**), BB1 → BB3 (**NT: 20**) → BB4 → BB5 (**T: 70**), BB4 → BB6 (**NT: 30**) → BB7

### 11-2. Profile-Based Optimization - 2 *(p.43)*

- 분기 taken 시
  - **Taken**: 비연속(non-contiguous) 메모리 영역에 배치
  - **Not-Taken**: 연속(contiguous) 메모리 영역에 배치 (fall-through)
- 기본 배치 (Inst Mem): BB1, BB3, BB4, BB6, BB7 연속 / BB2, BB5는 떨어진 곳

### 11-3. Review on the Cache *(p.44)*

- 캐시는 **한 cache block 안의 여러 word**(보통 4~8 word)를 한 번에 읽도록 설계됨
- CPU는 4~8개 명령어를 병렬로 접근 가능 (**같은 블록 안에 있을 때만**)
- 그림: Mem Address의 MSBs → Row Decoder로 Cache Row 선택, LSBs → Column Decoder로 블록 내 word 선택 (Single Block = Target Block)

### 11-4. Profile-Based Optimization - 3 *(p.45)*

- **자주 접근하는 코드를 메모리에 연속으로** 두는 것이 낫다
- 비교 (T: 80/NT: 20, T: 70/NT: 30)
  - 왼쪽: 연속 = BB1, **BB3**, BB4, **BB6**, BB7 / 떨어짐 = BB2, BB5 → 자주 가는 BB2, BB5가 떨어져 있음
  - 오른쪽: 연속 = BB1, **BB2**, BB4, **BB5**, BB7 / 떨어짐 = BB3, BB6 → **자주 실행되는 경로가 연속** (더 좋음)

### 11-5. Linearizing a Trace *(p.46)*

- 프로그램 블록을 수정해 **공간적으로 지역적인(spatially local) trace**를 만들 수 있다
- 변환 전: 연속 trace(점선) = BB1 → BB3 → BB4 → BB6 → BB7 (NT 쪽이 fall-through)
- 변환 후: 분기 조건을 뒤집어 **BB1 → BB2 → BB4 → BB5 → BB7**(T: 80, T: 70인 자주 가는 경로)이 fall-through trace가 되도록 함 → BB3, BB6이 trace 밖으로

---

## 수업에서 다룬 섹션 (2026-12-05)

1. 컴파일러 전체 구조에서의 위치, Optimization Types, Control Flow Analysis
2. CFG 복습
3. Dominator
4. Natural Loops
5. Exit Edge와 Preheader
6. Loop-Invariant Code Motion
7. Unreachable Code Elimination
8. Loop Unrolling
9. Profile-Based Optimization
