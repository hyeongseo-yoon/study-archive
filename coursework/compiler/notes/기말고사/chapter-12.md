# Chapter 12: Instruction Scheduling

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

*2026 Fall, Hunjun Lee*

기준 자료: `12. Instruction Scheduling.pdf` (51쪽). 슬라이드 쪽번호는 우측 하단 번호 기준. 이 강의는 superscalar CPU에서 명령어를 재배치해 **ILP**를 끌어내는 **Instruction Scheduling**을 다룬다. 제약(resource / program dependence)과 그 극복(speculative code motion, register renaming, forward substitution), basic block 안의 **List Scheduling**(DPG, priority, forward/backward), 블록을 넘나드는 **Global Scheduling**, **Loop Unrolling**과 스케줄링의 관계까지.

## 1. Instruction Scheduling 개요 *(p.2)*

- scheduling과 reordering(순서 재배치)으로 성능을 높일 기회가 있다
- instruction scheduling은 프로그램의 **기능(결과)을 바꾸면 안 된다**
- **dependency** 때문에 모든 명령어를 마음대로 재배치할 수는 없다

## 2. CPU Microarchitecture (Superscalar) *(p.3)*

- 2-way superscalar 그림: PC → I-cache → Reg File Read → ALU(Pipe A / Pipe B) → D-cache → Reg File Write
- 각 단계가 2배: **2X fetch bandwidth**, **2X read ports**, **2X logic**(ALU 2개), **2X write ports**
- 지연: Load 1 cycle, Store 1 cycle, ALUOp 1 cycle

## 3. ILP: Instruction-level parallelism *(p.4)*

- **ILP**: 명령어 시퀀스를 병렬/동시에 실행하는 것
  - 서로 의존하는(inter-dependent) 명령어는 병렬로 실행할 수 없다
- **Program ILP** = 평균 (명령어 수 / cycle(step)) — 동시에 병렬 실행되는 명령어 수

```
code1:                       code2:
addi $r1, $r2, 1             addi $r1, $r2, 1
divi $r3, $r1, 17            divi $r3, $r9, 17
sub  $r4, $r0, $r3           sub  $r4, $r0, $r10
Max ILP = 1 (순차 실행)       Max ILP = 3 (병렬 실행)
```

- code1: `$r1` → `divi` → `$r3` → `sub`로 체인 의존 → 한 번에 하나
- code2: 세 명령어가 서로의 결과를 안 씀 → 셋 다 동시에

## 4. Pipeline + SuperScalar *(p.5~6)*

### 4-1. Pipelining *(p.5)*

- 여러 명령어를 겹쳐서(병렬로) 실행
- Operation latency = 1, Peak IPC = 1
- HW ILP = 명령어 수 / 필요한 cycle 수 = 1
- 그림: Inst0~4가 IF-ID-EX-M-WB 5단계를 한 cycle씩 밀려서 진행

### 4-2. Superscalar (+ pipelined) *(p.6)*

- Operation latency = 1 baseline cycle
- Peak IPC = N (baseline cycle당)
- HW ILP = N
- 그림: 3-way — Inst0~2가 t0에 동시에 IF, Inst3~5가 t1에, Inst6~8이 t2에

## 5. Hazards in the dual-issue CPU *(p.7~8)*

### 5-1. EX data hazard / Load-use hazard *(p.7)*

- 더 많은 명령어가 병렬로 실행되므로 hazard도 늘어난다
- **EX data hazard**: 같은 packet 안에서 ALU 결과를 load/store에 쓸 수 없다
  ```
  Slot 0  add  $t0, $s0, $s1
  Slot 1  load $s2, 0($t0)      ; 같은 packet에서 $t0 사용 불가
  ```
- **Load-use hazard**: 여전히 1 cycle use latency
  ```
  Slot 0  load $t0, 0($s0)
  Slot 1  add  $t2, $t0, $s1    ; 1 cycle stall
  ```

### 5-2. False dependency (WAW) *(p.8)*

- false dependency 문제도 있다
- **Write after write hazard**: 한 packet에 묶인 두 명령어가 같은 register에 쓸 수 없다
  ```
  load $t0, 0($s0)
  add  $t0, $t1, $s1
  ```

## 6. Scheduling Constraints *(p.9~10, 14)*

- **Resource Constraints**: 프로세서 자원은 유한 → 같이 쓸 수 있는 방식에 제한
  - Fixed issue width (4~8 instructions)
  - 명령어 종류별 functional unit 개수 제한
  - functional unit 안의 pipelining 제한 (division?)
- **Program Constraints** (Dependence, Precedence …): 프로그램 안의 순서 관계
  - Dependence #1: **Data Dependence**
  - Dependence #2: **Control Dependence**
  - dependency를 극복하는 공격적인(aggressive) scheduling 기법들이 있다

## 7. Resource Constraints *(p.11~13)*

### 7-1. Finite Issue Width *(p.11)*

- superscalar 머신은 한 cycle에 N개보다 많은 명령어를 issue할 수 없다
- Operation Latency: 1, Issuing Rate: N, Superscalar Degree: N

### 7-2. Limited FUs per Inst. Type *(p.12~13)*

- 해당 functional unit이 꽉 차 있으면 그 종류의 명령어를 issue할 수 없다 *(p.12)*
  - 예: 4-way superscalar, INT unit 2개, MEM unit 1개, FLOAT unit 1개
  - 명령어 열: INT FLOAT MEM INT FLOAT INT FLOAT MEM INT FLOAT MEM FLOAT (INT 4, MEM 3, FLOAT 5)
  - 결과: FLOAT unit이 1개라 FLOAT 5개가 5 cycle에 걸쳐 한 줄씩 → FLOAT가 병목. INT는 첫 cycle에 2개, MEM은 몇 cycle 비면서 흩어짐
- 추가 조건: floating-point 연산이 **2 cycle** 걸린다 *(p.13)*
  - FLOAT가 한 칸씩 건너뛰며 배치(2 cycle마다 1개) → 전체가 9 cycle로 늘어남
  - 그림은 명령어 열을 **in-order로 issue**한 결과: FLOAT가 유닛 점유로 막히면 뒤의 INT/MEM도 추월 못 해서 듬성듬성 배치됨 (cycle 0: INT FLOAT MEM INT / 2: FLOAT INT / 4: FLOAT MEM INT / 6: FLOAT MEM / 8: FLOAT)
  - 순서를 바꿔 INT/MEM을 앞에 몰아도 FLOAT 유닛이 병목이라 총 9 cycle은 같음

## 8. Program Constraints: Control Dependence *(p.15~19)*

### 8-1. Dependencies Limit Parallelization *(p.15)*

- control / data dependency가 있으면 연속된 명령어를 병렬 실행할 수 없다

```
Data Dependency          Control Dependency
z = z + 1  ┐ Parallel    z = z + 1  ┐ Parallel
x = y + 1  ┘ Group       x = y + 1  ┘ Group
w = x * 10               if (cc)
                             w = w + 1
```

- 왼쪽: `w = x * 10`은 `x`에 의존 → 같은 그룹에 못 들어감
- 오른쪽: `w = w + 1`은 `cc`에 control dependent → 같은 그룹에 못 들어감

### 8-2. Control Dependence *(p.16)*

- control dependence가 있으면 병렬화할 수 없다
  - branch 안의 `b = a * a`를 (branch 밖으로) 옮길 수 없다

```
z = z + 1   ┐ Parallel Group
x = y + 1   ┘
if (a > t) then {
    b = a * a
}
c = a * d
```

### 8-3. Overcoming Control Dependence - 1: Speculative code motion *(p.17)*

- control-dependent 명령어를 branch 앞으로 옮겨서, parallel group 안에서 **speculative**하게 실행
- `b`가 branch 이후 **dead**(뒤에서 안 쓰임)라면 그냥 올리면 된다

```
변환 전                      변환 후
… / d = d + 1  (Group)      … / d = d + 1 / b = a * a  (Group)
if (a > t) then {           if (a > t) then {
    b = a * a                   b = a * a
}                           }
c = a + d                   c = a + d
```

### 8-4. Overcoming Control Dependence - 2: Speculative code motion w/ correction *(p.18)*

- branch 이후 `b`가 **live**(뒤에서 `c = a + b`로 쓰임)라면, 그냥 올리면 branch가 안 탔을 때 `b`가 망가짐
- → 새 이름 `b'`에 계산해두고, branch 안에서 `b = b'`로 보정
- **store에는 적용 불가** (speculative store는 없다)

```
변환 전                      변환 후
… / d = d + 1  (Group)      … / d = d + 1 / b' = a * a  (Group)
if (a > t) then {           if (a > t) then {
    b = a * a                   b = a * a
}                               b = b'
c = a + b                   }
                            c = a + b
```

### 8-5. Speculative Code Motion Summary *(p.19)*

- **Speculative code motion**: control-dependent 명령어를 branch 앞으로 옮겨 parallel group에서 speculative하게 실행
- 효과:
  - Branch taken: GOOD (이미 계산돼 있음)
  - Branch not-taken: 손해 없음 (Nothing to lose)
  - 놀고 있는(underutilized) 자원을 활용하려고 하는 것
- **Correctness Problem**: **Liveness**, **Exception** (예: division), **Permanency** (예: store)

## 9. Program Constraints: Data Dependence *(p.20~22)*

### 9-1. Data Dependence *(p.20)*

- 같은 위치에 대한 접근 순서를 유지해야 한다
  - **True dependence**: write → read (RAW)
  - **Anti dependence**: read → write (WAR)
  - **Output dependence**: write → write (WAW)
- data dependence가 있으면 명령어를 옮길 수 없다

```
r1 = r4 + r5
r2 = r1 + 1     ; r1에 true dependence
```

### 9-2. False Data Dependence → Register renaming *(p.21)*

- copy를 이용해 register를 rename → false dependence 제거 후 명령어 이동

```
변환 전                       변환 후
r1 = r4 + r5  ┐ Group        r1 = r4 + r5   ┐
…             ┘              …              │ Group
r2 = r1 + 1                  r1' = r3 - 2   ┘
r1 = r3 - 2                  r2 = r1 + 1
                             r1 = r1'
```

- `r2 = r1 + 1`(read)과 `r1 = r3 - 2`(write)는 anti dependence(WAR) → `r1'`로 이름을 바꿔 위로 올림

### 9-3. True Data Dependence → Forward substitution *(p.22)*

- forward substitution으로 true dependence를 완화

```
변환 전           변환 후
…                 …
r2 = r1           r3 = r1 + 1
…                 …
r3 = r2 + 1       r2 = r1
```

- `r3 = r2 + 1`의 `r2`를 원본 `r1`으로 바꿔 쓰면 `r2 = r1`을 기다릴 필요가 없다

## 10. Basic Block Scheduling 로드맵 *(p.23, 41)*

- Basic block scheduling
  - List scheduling
  - Interaction between register allocation and scheduling
- Global scheduling
  - Cross-block code scheduling
- Software pipelining

## 11. Virtual CPU Model *(p.24)*

- 모든 register는 cycle **시작에 읽고**, cycle **끝에 쓴다**
- 예: 아래 두 명령어는 병렬 실행 가능
  ```
  load r2 0(r1)
  add  r1 r3, r4
  ```
  - load는 (add가 쓰기 전의) 옛 `r1` 값을 쓴다 → WAR는 같은 cycle에 묶어도 된다

## 12. List Scheduling *(p.25~28)*

### 12-1. 개요 *(p.25)*

- basic block 안에서 명령어를 스케줄링하는 가장 흔한 기법
  - control flow는 신경 안 씀 (뒤에서 다룸)
- data dependence와 hardware resource를 신경 씀
- **NP-hard** 문제

### 12-2. Input / Output *(p.26)*

- Input:
  - **Data Precedence Graph (DPG)**: 명령어 간 의존 관계에 따른 그래프
  - **Machine Parameters**: 사용 가능한 자원, 실행 latency …
- Output: 성능을 최대화하도록 묶인(grouped) 스케줄된 명령어 코드

### 12-3. Ready list와 반복 *(p.27)*

- **ready list**: 실행 준비된 명령어 목록
  - Req #1. 모든 operand가 준비됨 (false dependence 없음)
  - Req #2. 대상 resource가 사용 가능
  - (p.33 알고리즘 기준: Req #1을 만족하면 ready list에 들어가고, Req #2는 매 cycle 고를 때 확인. 자원이 없으면 ready list에 남아 다음 cycle에 재시도)
- cycle 단위로 반복:
  - list에서 대상 명령어를 골라 할당
  - list를 갱신하고 같은 절차 반복
- 예: Target List — INT: i0, i4 / FLOAT: i1

### 12-4. Key Challenge *(p.28)*

- ready 명령어는 여러 개인데 자원이 부족하면 문제 (**contention**)
- 예: Target List INT: i0, i2, i4 / FLOAT: i1, i3 → 누구를 먼저? → priority 필요

## 13. Data Precedence Graph (DPG) *(p.29~30)*

### 13-1. DPG - 1 *(p.29)*

- nodes: 명령어 / edges: data dependence 제약
- 지연: **Add 2 cycles**, Others 1 cycle

```
 0: a = 1
 1: f = a + x
 2: b = 7
 3: c = 9
 4: g = f + b
 5: d = 13
 6: e = 19
 7: h = f + c
 8: j = d + y
 9: z = -1
10: j L1
```

- Edges: 0→1, 1→4, 2→4, 1→7, 3→7, 5→8, {4, 7, 6, 8, 9}→10
- add 노드(2 cycle, 빨강): 1, 4, 7, 8 / 나머지(1 cycle, 파랑): 0, 2, 3, 5, 6, 9, 10

### 13-2. DPG - 2: edge 종류 *(p.30)*

- DPG의 edge는 두 종류: **True dependency**, **False dependency**

```
0: x = 1
1: y = x
2: x = 2
3: z = x
```

- 0→1: True Dep. (x RAW) / 1→2: False Dep. (x WAR) / 2→3: True Dep. (x RAW)
- Q1. RAW와 WAR를 따로 취급해야 하나? (→ Virtual CPU Model상 WAR는 같은 cycle에 묶을 수 있으니 구분함)
- Q2. WAW는? → basic block 안에서 **dead code elimination** 후 사라져야 한다

## 14. Determining Priorities in Contention *(p.31~32)*

### 14-1. True dependence만 있을 때 *(p.31)*

- 모든 edge가 true dependence라고 가정
- Priority: **latency-weighted depth**

$$priority(x) = latency(x) + \max_{(x,y)\in E} priority(y)$$

- 즉, x에서 끝(sink)까지 가는 가장 긴 경로의 latency 합 (critical path 길이)

### 14-2. Anti-dependence까지 고려 *(p.32)*

- anti-dependent인 두 명령어는 (predecessor를 기다리지 않고) **한 번에** 스케줄할 수 있다

$$priority(x) = \max\Big(latency(x) + \max_{(x,y)\in E} priority(y),\ \max_{(x,y)\in E'} priority(y)\Big)$$

- E: true edge, E': anti edge. anti edge 쪽은 latency를 더하지 않는다
- 그림: 기존 DPG에 anti edge(점선) 0⇢3, 3⇢5 추가

## 15. List Scheduling Algorithm *(p.33)*

```
cycle = 0
ready-list = root nodes in DPG       // ready list
inflight-list = {}                   // 실행 중(파이프라인 안)인 명령어

while (ready-list or inflight-list not empty) {
    for op = (all nodes in ready-list in decreasing priority order) {   // What if there is a tie?
        if (an FU exists for op to start at cycle) {
            remove op from ready-list and add to inflight-list
            add op to schedule at time cycle
            if (op has an outgoing anti-edge)
                add all targets of op's anti-edges that are ready to ready-list
        }
    }
    cycle = cycle + 1
    for op = (all nodes in inflight-list)
        if (op finishes at time cycle) {
            remove op from inflight-list
            check nodes waiting for op & add to ready-list if all operands available
        }
    }
}
```

## 16. Discussions on Breaking Ties *(p.34~35)*

- 기계: 2-wide(한 cycle에 2개), Add 2 cycles, Others 1 cycle, p.32의 DPG + anti edge

### 16-1. 낮은 instruction number로 tie-break *(p.34)*

| cycle | slot 0 | slot 1 | Ready List |
|---|---|---|---|
| 0 | 0 | 2 | 0, 2, 3, 5, 6, 9 |
| 1 | 1 | 3 | 1, 3, 5, 6, 9 |
| 2 | 5 | 6 | 5, 6, 9 |
| 3 | 4 | 7 | 4, 7, 8, 9 |
| 4 | 8 | 9 | 8, 9 |
| 5 | | | |
| 6 | 10 | | 10 |

- 총 7 cycle

### 16-2. 다른 tie-break ("What about this?") *(p.35)*

| cycle | slot 0 | slot 1 | Ready List |
|---|---|---|---|
| 0 | 0 | 2 | 0, 2, 3, 5, 6, 9 |
| 1 | 1 | 5 | 1, 3, 5, 6, 9 |
| 2 | 3 | 8 | 3, 6, 8, 9 |
| 3 | 4 | 7 | 4, 6, 7, 9 |
| 4 | 6 | 9 | 6, 9 |
| 5 | 10 | | 10 |

- 총 6 cycle → tie를 어떻게 깨느냐에 따라 결과가 달라진다 (5를 먼저 해서 2-cycle짜리 8을 일찍 시작)

## 17. Alternative Approach: Backward Scheduling *(p.36~37)*

### 17-1. Scheduling from backwards *(p.36)*

- start time 대신 **finish time**을 스케줄
- Forward Scheduling 그래프 vs Backward Scheduling 그래프(edge 방향을 뒤집음, 10이 root)

### 17-2. Backward List Scheduling *(p.37)*

- edge 방향을 뒤집고 finish time을 스케줄
- 결과는 경우에 따라 좋을 수도, 나쁠 수도 있다 (randomly good or bad)

| (위→아래 = 시간순) | slot 0 | slot 1 | Ready List |
|---|---|---|---|
| | (빈 줄) | | |
| | 0 | 5 | 0, 5 |
| | 1 | 3 | 1, 3, 5 |
| | 2 | 8 | 2, 3, 8 |
| | 4 | 7 | 4, 7, 8 |
| | 6 | 9 | 6, 9 |
| | 10 | | 10 |

- 아래(10)부터 위로 채워나간 결과. Ready List도 아래에서 위 방향으로 읽음

## 18. List Scheduling 예제: Forward vs Backward *(p.38~39)*

- 가정: pipelined HW, FU 3종류(1 cyc / 2 cyc / 3 cyc), 각 1개
- DPG:
  - 0~4: 1 cyc (파랑) / 5~10: 2 cyc (빨강) / 11~15: 3 cyc (초록) / 16: 1 cyc (파랑)
  - Edges: 0→5, 1→5, 1→6, 2→6, 1→7, 3→7, 4→8, 5→11, 6→12, 7→13, 8→14, 9→15, {10, 11, 12, 13, 14, 15}→16

### 18-1. Forward Scheduling *(p.38)*

| cycle | 1 cyc | 2 cyc | 3 cyc | Ready List |
|---|---|---|---|---|
| 0 | 0 | 9 | | 0, 1, 2, 3, 4, 9, 10 |
| 1 | 1 | 10 | | 1, 2, 3, 4, 10 |
| 2 | 2 | 5 | 15 | 2, 3, 4, 5, 15 |
| 3 | 3 | 6 | | 3, 4, 6 |
| 4 | 4 | 7 | 11 | 4, 7, 11 |
| 5 | | 8 | 12 | 8, 12 |
| 6 | | | 13 | 13 |
| 7 | | | 14 | 14 |
| 8 | | | | - |
| 9 | | | | - |
| 10 | | | 16 | 16 |

- 총 11 cycle

### 18-2. Backward Scheduling *(p.39)*

| cycle | 1 cyc | 2 cyc | 3 cyc | Ready List |
|---|---|---|---|---|
| 0 | 4 | | | 4 |
| 1 | 3 | 9 | | 3, 4, 9 |
| 2 | 1 | 8 | | 1, 3, 8 |
| 3 | 2 | 7 | 15 | 2, 7, 15 |
| 4 | 0 | 6 | 14 | 0, 6, 14, 15 |
| 5 | | 5 | 13 | 5, 13, 14, 15 |
| 6 | | | 12 | 12, 13, 14, 15 |
| 7 | | | 11 | 11, 12, 13, 14, 15 |
| 8 | | 10 | | 10 |
| 9 | | | | - |
| 10 | | | 16 | 16 |

- 같은 DPG라도 forward / backward 결과가 다르다

## 19. Advanced Approaches *(p.40)*

- **RBF scheduling**:
  - 각 basic block을 M번 forward와 backward로 스케줄
  - 매 시도마다 tie를 random하게 깸 (→ 가장 좋은 결과 채택)

## 20. Global Scheduling *(p.42~48)*

### 20-1. Global Scheduling Example *(p.42)*

- Machine Model:
  - Fully-pipelined execution path — LD 2 cycles, 나머지 1 cycle
  - 두 개의 병렬 general-execution path

```
B1:  lw r0 0(r5)    | nop
     nop            | nop
     beqz r0, L     | nop
B2:  lw r1 0(r6)    | nop
     nop            | nop
     sw 0(r7), r1   | nop
B3:  lw r2 0(r8)    | nop
     nop            | nop
     add r2 r2 r2   | nop
     sw 0(r8) r2    | nop
```

- 각 block 안에서만 스케줄하면 nop 투성이 (두 번째 path는 전부 놀고 있음)

### 20-2. Basic Features *(p.43)*

- **Control equivalence**: i1과 i2가 control equivalent ⇔ i1이 실행되면 i2도 실행되고, 그 역도 성립
- **Speculation**: 어떤 명령어가 자신이 control-dependent한 명령어들이 모두 실행되기 전에 실행되면 speculative 실행
  - 조건: (1) side-effect 없음, (2) exception 없음, (3) data dependence 위반 없음

### 20-3. Code Motion *(p.44)*

- 목표: 실행 빈도에 따라 확률적으로 실행 시간을 줄이기
- 두 가지 방향:
  - 명령어를 **아래로**(successor basic block으로) 옮기기
  - 명령어를 **위로**(predecessor basic block으로) 옮기기
- Problem: 어디로, 어떻게 옮길 것인가?

### 20-4. Global Scheduling Basics *(p.45)*

- **innermost loop부터** 스케줄: 가장 많이 실행되는 basic block에서 명령어를 빼내야 함
- upward code-motion을 두 경우에 적용:
  - **Non-speculative**: control-equivalent block으로
  - **Speculative**: dominating predecessor의 control-equivalent block으로

### 20-5. Scheduling Algorithm *(p.46)*

```
Compute data dependences;
For each B in BB list in R (in topological order w/o back edge) {
    CandInsts = ready instructions in NonSpeculative(B) U Speculative(B)
    // All the incoming dependences have already been scheduled
    For t slots until all the instructions in B has been scheduled {
        For n in CandInsts in priority order {
        // Prioritize non-speculative over speculative
            if (ok to move n to B && n has no resource conflicts @t) {
                // OK: do not speculatively move exception & store …
                // Same as the List Scheduling
                Schedule the inst to (B, t)
                Update resource commitments & dependences
            }
        }
    }
    Update CandInsts // some insts may become ready!
}
```

### 20-6. Scheduling Example *(p.47~48)*

- Machine Model: fully-pipelined, LD 2 cycles / 나머지 1 cycle, 두 개의 병렬 path *(p.47)*
- Priority order: B1, B2, B3
- Control equivalence: {B1, B3}, {B2}
- Non-speculative(B1) = {B1, B3}
- Speculative(B1) = {B2}
- Candidates = {i1, i3, i5}

```
B1: i1 lw r0 0(r5) / (nop) / i2 beqz r0, L
B2: i3 lw r1 0(r6) / (nop) / i4 sw 0(r7), r1
B3: i5 lw r2 0(r8) / (nop) / i6 add r2 r2 r2 / i7 sw 0(r8) r2
```

- 이동 과정 *(p.48)*:
  - ① B3의 i5(`lw r2 0(r8)`)를 B1 첫 줄 두 번째 slot으로 (non-speculative, control equivalent)
  - ② B2의 i3(`lw r1 0(r6)`)를 B1 둘째 줄 nop 자리로 (speculative — load라 OK)
  - ③ B3의 i6(`add r2 r2 r2`)를 B1 셋째 줄 두 번째 slot으로 (non-speculative)
- 결과:

```
B1:  lw r0 0(r5)   | lw r2 0(r8)
     lw r1 0(r6)   | nop
     beqz r0, L    | add r2 r2 r2
B2:  sw 0(r7), r1  | nop                 (lw r1, nop 제거)
B3:  sw 0(r8) r2   | nop                 (lw r2, nop, add 제거)
```

- store(i4, i7)는 옮기지 않는다 (speculative store 불가, i7은 B3에 남음)

## 21. Unrolling and Instruction Scheduling *(p.49~51)*

### 21-1. Unrolling - 1 *(p.49)*

- 가정:
  - 두 개의 general purpose pipeline
  - mem + alu: 2 cycles / branch & copy: 1 cycle
- Unrolling은 새로운 scheduling 기회를 만든다

```
Loop:
1: add r0 r0 1
2: load r1 0(r0)
3: add r1 r1 1
4: store r1 0(r0)
5: bne r1 0 Loop
```

| cycle | Path0 | Path1 |
|---|---|---|
| 0 | | 1 |
| 1 | | |
| 2 | 2 | |
| 3 | | |
| 4 | | 3 |
| 5 | | |
| 6 | 4 | 5 |

- 체인 의존(1→2→3→4)이라 두 path가 있어도 거의 못 씀 — 반복당 7 cycle

### 21-2. Unrolling - 2: 2번 펼치기 + Register renaming *(p.50)*

```
원래 루프               2회 unroll
1: add r0 r0 1          1: add r0 r0 1
2: load r1 0(r0)        2: load r1 0(r0)
3: add r1 r1 1          3: add r1 r1 1
4: store r1 0(r0)       4: store r1 0(r0)
5: bne r1 0 Loop        5: beq r1 0 Exit
                        6: add r2 r0 1
                        7: load r3 0(r2)
                        8: add r3 r3 1
                        9: store r3 0(r2)
                        10: mv r0 r2
                        11: mv r1 r3
                        12: bne r1 0 Loop
```

- 두 번째 몸체는 `r0 → r2`, `r1 → r3`로 **register renaming**해서 false dependency 제거
- 끝에서 `mv r0 r2`, `mv r1 r3`로 원래 이름에 되돌려 놓음
- 첫 번째 몸체 끝의 branch는 `beq r1 0 Exit`(조건 반전)로 바뀜

### 21-3. Unrolling - 2: 스케줄 결과 *(p.51)*

| cycle | Path0 | Path1 |
|---|---|---|
| 0 | 1: add r0 r0 1 | - |
| 1 | | |
| 2 | 2: load r1 0(r0) | 6: add r2 r0 1 |
| 3 | | |
| 4 | 3: add r1 r1 1 | 7: load r3 0(r2) |
| 5 | | |
| 6 | 4: store r1 0(r0) | 5: beq r1 0 Exit |
| 7 | 8: add r3 r3 1 | 10: mv r0 r2 |
| 8 | | |
| 9 | 11: mv r1 r3 | 9: store r3 0(r2) |
| 10 | 12: bne r1 0 Loop | |

- 두 번째 반복의 명령어(초록, 6~12)가 첫 번째 반복의 빈 slot에 끼어든다 → 2반복을 11 cycle에 (unroll 전 2×7 = 14 cycle)

---

## 수업에서 다룬 섹션 (2026-12-07~08)

1. Instruction Scheduling 개요
2. CPU Microarchitecture (Superscalar)
3. ILP: Instruction-level parallelism
4. Pipeline + SuperScalar
5. Hazards in the dual-issue CPU
6. Scheduling Constraints
7. Resource Constraints (Finite Issue Width, Limited FUs per Inst. Type)
8. Program Constraints: Control Dependence (Speculative code motion)
9. Program Constraints: Data Dependence (Register renaming, Forward substitution)
10. Basic Block Scheduling 로드맵
11. Virtual CPU Model
12. List Scheduling
13. Data Precedence Graph (DPG)
14. Determining Priorities in Contention
15. List Scheduling Algorithm
16. Discussions on Breaking Ties
17. Alternative Approach: Backward Scheduling
18. List Scheduling 예제: Forward vs Backward
19. Advanced Approaches (RBF)
20. Global Scheduling
21. Unrolling and Instruction Scheduling
