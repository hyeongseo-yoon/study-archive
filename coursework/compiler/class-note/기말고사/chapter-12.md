# Chapter 12: Instruction Scheduling — 수업노트

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

*수업일: 2026-12-07~08 / 대응 정리노트: `notes/기말고사/chapter-12.md`*

**목표**: 의존성 그래프(DPG)와 기계 조건(유닛 수, latency)이 주어졌을 때 List Scheduling으로 cycle별 스케줄 표를 직접 채울 수 있다. 블록을 넘나드는 Global Scheduling과 Loop Unrolling이 왜 성능을 올리는지 설명할 수 있다.

---

## 0. 선수 지식 점검

### Basic block

**Basic block**: 들어오는 곳도 맨 위 하나, 나가는 곳도 맨 아래 하나인 명령어 묶음.

- 블록 중간으로 점프해 들어올 수 없고, 중간에서 branch로 빠져나갈 수도 없다.
- 그래서 첫 명령어가 실행되면 마지막 명령어까지 반드시 다 실행된다.
- 이 성질 덕분에 List Scheduling은 블록 안에서 control flow를 신경 안 쓰고 순서를 바꿀 수 있다.

### Dominator

"A dominates B" = entry에서 B로 가는 **모든** 경로가 A를 지난다. 뒤쪽 Global Scheduling(p.45)에서 다시 나온다.

### 선수 1. 5단계 파이프라인

**직관**: 명령어 처리를 다섯 단계로 쪼개 놓으면, 앞 명령어가 2단계에 있을 때 다음 명령어가 1단계를 시작할 수 있지 않을까? (빨래: 세탁 → 건조 → 개기를 한 바구니씩 끝까지 하지 말고, 첫 바구니가 건조기에 들어갔을 때 두 번째 바구니를 세탁기에 넣는다.)

| 단계 | 이름 | 하는 일 | `add r3, r1, r2` 기준 |
|---|---|---|---|
| **IF** | Instruction Fetch | 메모리(I-cache)에서 PC가 가리키는 명령어를 가져옴 | 명령어 비트를 읽어옴 |
| **ID** | Instruction Decode | 명령어를 해석하고 레지스터 파일에서 피연산자를 읽음 | "add구나", `r1`과 `r2` 값을 읽음 |
| **EX** | Execute | ALU로 계산 (load/store면 주소 계산) | `r1 + r2` 계산 |
| **M** | Memory | load/store일 때 D-cache 접근 | add는 할 일 없음 |
| **WB** | Write Back | 결과를 레지스터 파일에 씀 | `r3`에 결과 저장 |

파이프라인 없으면 명령어 3개 = 15 cycle. 파이프라인 있으면 (p.5 그림):

| | t0 | t1 | t2 | t3 | t4 | t5 | t6 |
|---|---|---|---|---|---|---|---|
| Inst0 | IF | ID | EX | M | WB | | |
| Inst1 | | IF | ID | EX | M | WB | |
| Inst2 | | | IF | ID | EX | M | WB |

- 3개가 7 cycle에 끝난다.
- 명령어 하나의 latency는 여전히 5 cycle. 대신 **매 cycle마다 명령어 하나씩 완료**된다 → **IPC = 1** (p.5의 "Peak IPC = 1").

**Pipelining**: 명령어 처리를 여러 단계로 나누고, 서로 다른 명령어가 서로 다른 단계를 동시에 쓰게 해서 처리량을 올리는 기법.

한 단계 더 가면 **Superscalar**: 한 cycle에 명령어 N개를 동시에 IF (p.6).

#### Q&A — IPC가 1이라는 건 모든 파이프가 동시에 돌아갈 때를 말하는 거지?

맞다. 정확히는 **파이프라인이 꽉 찬 상태(steady state)에서 stall이 없을 때**. 그래서 슬라이드도 **Peak** IPC라고 쓴다. 실제 IPC가 1보다 낮아지는 경우는 두 가지.

**1. 채우고 비우는 구간 (fill / drain)**: 명령어 N개면 N + 4 cycle (첫 명령어 5 cycle, 이후 매 cycle 하나).

| 명령어 수 | 걸리는 cycle | IPC |
|---|---|---|
| 3 | 7 | 0.43 |
| 100 | 104 | 0.96 |
| 1000 | 1004 | ≈ 1 |

**2. Stall (hazard)**: 뒤 명령어가 앞 결과를 기다리면 bubble이 생겨 그 cycle에는 아무것도 완료되지 않는다. 컴파일러가 순서를 바꿔 이 빈칸을 독립 명령어로 채우는 게 Instruction Scheduling이다.

#### Q&A — 명령어 순서를 바꾸는 건 마이크로아키텍처에서 out-of-order로 배웠는데, 그건 컴파일러가 하는 게 아니던데?

둘 다 "순서를 바꾼다"는 목표는 같고, **누가, 언제** 바꾸느냐가 다르다.

| | Static scheduling (이번 장) | Dynamic scheduling (OoO) |
|---|---|---|
| 누가 | 컴파일러 | 하드웨어 (CPU) |
| 언제 | 컴파일 타임 | 실행 중 |
| 볼 수 있는 범위 | 넓음 (함수 전체, 루프 전체) | 좁음 (ROB/issue queue 수백 개) |
| 모르는 것 | 런타임 정보 (cache miss, branch 방향) | 없음 |
| 비용 | 컴파일 시간 | 회로 면적·전력 (ROB, renaming, wakeup/select) |

- **컴파일러 스케줄링이 중요한 곳**: In-order 코어(저전력 ARM Cortex-M/A53, DSP, GPU)는 컴파일러가 순서를 잘 안 짜면 stall이 그대로 손해. **VLIW**(Itanium, DSP)는 컴파일러가 "이 cycle에 이것들을 같이 실행"이라고 packet으로 묶는다.
- **OoO 코어에서도 쓸모 있는 이유**: 하드웨어 window는 한정돼 있어서 멀리 있는 독립 명령어는 못 본다. 컴파일러가 가까이 당겨 두면 찾기 쉽다. loop unrolling, speculative code motion처럼 코드 자체를 바꾸는 변환은 하드웨어가 못 한다.
- **이 슬라이드의 기계**: p.3의 Pipe A/B, p.7의 "Slot 0/Slot 1", "same **packet**" → **in-order dual-issue**. 하드웨어는 묶여 들어온 두 명령어를 그대로 실행하고, 뭘 묶을지는 컴파일러가 정한다. "OoO가 없는 기계에서 컴파일러가 그 역할을 대신한다"로 보면 된다.
- p.21의 register renaming도 OoO 하드웨어의 물리 레지스터 매핑과 같은 아이디어를 컴파일러가 하는 버전.

#### 확인 문제

5단계 파이프라인(stall 없음)에서 명령어 10개 → 5 + 9 = **14 cycle**, IPC = 10/14 ≈ 0.71.

### 선수 2. Data hazard와 Load-use hazard

**직관**: 뒤 명령어가 앞 명령어의 결과를 써야 하는데, 그 결과가 아직 레지스터에 안 쓰였으면?

```
add r1, r2, r3     ; r1에 결과를 씀
sub r4, r1, r5     ; r1을 바로 읽음  → 문제
```
```
add r1, r2, r3
sub r4, r6, r5     ; r1을 안 읽음    → 문제없음
```

| | t0 | t1 | t2 | t3 | t4 | t5 |
|---|---|---|---|---|---|---|
| add r1 | IF | ID | EX | M | **WB** | |
| sub ..r1 | | IF | **ID** | EX | M | WB |

`sub`는 t2의 ID에서 `r1`을 읽는데 `add`는 t4의 WB에서야 쓴다 → 옛 값을 읽음 = **data hazard**.

- **해결 1: Stall** — `add`의 WB까지 기다리게 함. bubble 때문에 느려짐.
- **해결 2: Forwarding (bypassing)** — `add`의 결과는 t2의 EX 끝에 이미 계산돼 있다. 레지스터를 거치지 않고 다음 명령어의 EX 입력으로 바로 넘긴다 → stall 0.

| | t0 | t1 | t2 | t3 | t4 | t5 |
|---|---|---|---|---|---|---|
| add r1 | IF | ID | **EX** ─┐ | M | WB | |
| sub ..r1 | | IF | ID | └→ **EX** | M | WB |

**Load-use hazard**:
```
load r1, 0(r2)
add  r4, r1, r5
```

| | t0 | t1 | t2 | t3 | t4 | t5 | t6 |
|---|---|---|---|---|---|---|---|
| load r1 | IF | ID | EX | **M** ─┐ | WB | | |
| add ..r1 | | IF | ID | *stall* | └→ **EX** | M | WB |

- load의 EX는 주소 계산만 한다. 값은 **M 단계가 끝나야** 나온다.
- forwarding은 "이미 있는 값"을 빨리 전달하는 것이지 **아직 없는 값을 당겨올 수는 없다** → forwarding을 해도 **1 cycle stall** (p.7 "Still one cycle use latency").

**컴파일러가 할 수 있는 일**:
```
load r1, 0(r2)
sub  r7, r8, r9    ; r1과 무관한 명령어를 사이에 끼움
add  r4, r1, r5    ; 이제 stall 없음
```

- **Data hazard**: 뒤 명령어가 앞 명령어의 결과를 그 결과가 준비되기 전에 읽으려고 하는 상황.
- **Forwarding**: 계산된 결과를 레지스터 파일을 거치지 않고 다음 명령어의 실행 단계로 바로 전달하는 기법.
- **Load-use hazard**: load의 결과는 M 단계 끝에야 생기기 때문에, forwarding을 해도 바로 다음 명령어가 그 값을 쓰면 1 cycle stall이 생기는 hazard.

#### 확인 문제

```
1: load r1, 0(r2)
2: add  r3, r1, r4
3: load r5, 0(r6)
4: add  r7, r5, r8
5: sub  r9, r10, r11
```

- (a) 2번(r1), 4번(r5)에서 각각 1 cycle → stall 2번.
- (b) `1 3 2 4 5`로 바꾸면 load와 사용 사이에 하나씩 끼어서 stall 0. (`1 3 5 2 4`도 stall 0. 답이 여러 개일 때 고르는 기준이 p.31 priority.)

| 순서 | 명령어 | load와의 거리 |
|---|---|---|
| 1 | load r1 | |
| 3 | load r5 | |
| 2 | add ..r1 | load r1 다음 다음 → OK |
| 4 | add ..r5 | load r5 다음 다음 → OK |
| 5 | sub | 무관 |

### 선수 3. RAW / WAR / WAW

**직관**: 두 명령어의 순서를 바꿔도 결과가 같은지는 **같은 위치를 건드리는지, 누가 쓰고 누가 읽는지**를 보면 된다. 둘 다 읽기만 하면 괜찮다. 문제는 최소 하나가 쓰기일 때.

**RAW (Read After Write) = True dependence**
```
r1 = r4 + r5      ; r1 쓰기
r2 = r1 + 1       ; r1 읽기
```
순서를 바꾸면 `r2`가 옛 r1을 읽는다. 앞 결과 **값 자체가** 뒤로 흘러가는 관계라 어떤 방법으로도 없앨 수 없다. 기다리는 수밖에.

**WAR (Write After Read) = Anti dependence**
```
r2 = r1 + 1       ; r1 읽기
r1 = r3 - 2       ; r1 쓰기
```
순서를 바꾸면 `r2`가 새 r1을 읽어 버린다. 그런데 값이 흐르지 않고 **둘 다 `r1`이라는 이름을 쓴다**는 게 문제 → 이름만 바꾸면 사라진다.
```
r2 = r1 + 1
r1' = r3 - 2      ; 다른 레지스터에 씀 → 순서 자유
```

**WAW (Write After Write) = Output dependence**
```
r1 = r4 + r5
r1 = r3 - 2
```
순서를 바꾸면 마지막에 r1에 남는 값이 달라진다. 역시 이름 문제라 renaming으로 제거 가능.

| 종류 | 이름 | 값이 흐르나? | renaming으로 제거 |
|---|---|---|---|
| RAW | True dependence | O | 불가 |
| WAR | Anti dependence | X (이름만 겹침) | 가능 |
| WAW | Output dependence | X (이름만 겹침) | 가능 |

WAR/WAW는 레지스터 개수가 한정돼 **같은 이름을 재사용**해서 생긴 제약. 레지스터가 무한하면 안 생긴다 → **false dependence** (name dependence).

앞 문제에서 `2: add r3, r1, r4`와 `3: load r5, 0(r6)`는 쓰는 레지스터(r3/r5)와 읽는 레지스터(r1, r4/r6)가 하나도 안 겹쳐서 순서를 바꿔도 안전했다.

**Data dependence**: 두 명령어가 같은 위치에 접근하고 그중 최소 하나가 쓰기라서, 순서를 바꾸면 결과가 달라지는 관계. RAW(true), WAR(anti), WAW(output) 세 종류가 있고, true만 진짜 값의 흐름이고 나머지 둘은 이름 재사용에서 생긴 false dependence.

#### Q&A — 의존성 관계는 바로 다음 명령어끼리만 성립하는 거야?

아니다. 앞의 **어떤 명령어와 뒤의 어떤 명령어 사이에도** 성립한다. 사이에 몇 개가 끼어 있든 상관없다.

```
1: r1 = ...
2: (r1과 무관)
3: (r1과 무관)
4: ... = r1       ; 1 → 4 RAW
```

**예외**: 사이에서 같은 레지스터를 **다시 쓰는** 명령어가 있으면 달라진다.

```
1: r1 = 10
2: r1 = 20
3: r9 = r1        ; 이 r1은 20 → 3의 RAW 상대는 2번
```

1번이 쓴 10은 2번이 덮어써서 3번까지 오지 못한다. (8장 reaching definition: 1번의 정의는 2번에서 kill된다.)

#### 확인 문제

```
1: r1 = r2 + r3
2: r4 = r1 * 2
3: r1 = r5 - 1
4: r6 = r1 + r4
```

| 쌍 | 레지스터 | 종류 |
|---|---|---|
| 1 → 2 | r1 | RAW |
| 1 → 3 | r1 | WAW |
| 2 → 3 | r1 | WAR |
| 2 → 4 | r4 | RAW |
| 3 → 4 | r1 | RAW |

- 1 → 4는 RAW가 **아니다**. 4번이 읽는 r1은 3번이 쓴 값 (1번 값은 3번에서 덮어써짐).
- 3번이 쓰는 r1과 4번이 읽는 r1을 `r7`로 바꾸면 1→3 WAW, 2→3 WAR이 없어지고 3번은 1, 2번과 완전히 독립 → 맨 앞으로 끌어올릴 수도 있다 (p.21).

---

## 1. 개요 · Superscalar · ILP *(p.2~4)*

### Instruction Scheduling *(p.2)*

**Instruction Scheduling**: 프로그램의 결과는 바꾸지 않으면서, 의존성이 허락하는 범위 안에서 명령어 순서를 재배치해 하드웨어가 노는 시간을 줄이는 컴파일러 최적화.

- 순서를 바꾸면 성능을 올릴 기회가 있다 (load-use 문제에서 해봄)
- 기능(결과)은 바뀌면 안 된다
- 의존성 때문에 전부 다 옮길 수는 없다 (RAW/WAR/WAW)

### Superscalar CPU *(p.3)*

p.3 그림은 **2-way superscalar**: 파이프라인 한 줄을 두 줄로 늘린 기계.

```
PC → I-cache → Reg File Read → ALU (Pipe A) → D-cache → Reg File Write
                             → ALU (Pipe B)
```

| 표기 | 뜻 | 왜 필요하냐 |
|---|---|---|
| 2X fetch bandwidth | 한 cycle에 명령어 2개 가져옴 | 두 줄에 각각 넣으려고 |
| 2X read ports | 레지스터 읽기 포트 2배 | 두 명령어가 동시에 피연산자를 읽으려고 |
| 2X logic | ALU 2개 | 동시에 계산하려고 |
| 2X write ports | 레지스터 쓰기 포트 2배 | 두 결과를 동시에 쓰려고 |

latency: Load / Store / ALU 모두 1 cycle.

### ILP *(p.4)*

**ILP (Instruction-Level Parallelism)**: 명령어 시퀀스 안에서 동시에 실행할 수 있는 명령어가 얼마나 있는지를 나타내는 병렬성. cycle당 평균 실행 명령어 수로 측정.

```
code1:                       code2:
addi $r1, $r2, 1             addi $r1, $r2, 1
divi $r3, $r1, 17            divi $r3, $r9, 17
sub  $r4, $r0, $r3           sub  $r4, $r0, $r10
```

| | 의존 | 동시 실행 가능 | Max ILP |
|---|---|---|---|
| code1 | 1→2 RAW(r1), 2→3 RAW(r3) — 사슬 | 매 cycle 1개 | **1** |
| code2 | 없음 | 3개 한꺼번에 | **3** |

- **HW ILP**: 하드웨어가 최대 몇 개를 동시에 실행할 수 있는가 (2-way면 2).
- **Program ILP**: 프로그램이 동시에 실행될 수 있는 명령어를 얼마나 갖고 있는가.
- 실제 성능은 둘 중 **작은 쪽**에 묶인다. code1은 4-way에서 돌려도 매 cycle 1개. 컴파일러의 일은 Program ILP를 끌어올려 HW ILP를 다 써먹게 하는 것 (재배치, renaming, unrolling).

#### Q&A — code1에서 1번과 3번은 동시 실행되는 거 아니야?

1번과 3번 사이만 보면 직접 의존은 없다.

| | 쓰기 | 읽기 |
|---|---|---|
| 1: addi | r1 | r2 |
| 3: sub | r4 | r0, r3 |

그런데 3번이 읽는 `r3`는 2번이 만들고, 2번은 1번의 `r1`이 필요하다. **1 → 2 → 3 사슬로 간접 의존**이라 3번을 1번과 같은 cycle에 하려 해도 그 시점엔 `r3`가 없다.

| cycle | 실행 가능 |
|---|---|
| 0 | 1 (2는 r1 대기, 3은 r3 대기) |
| 1 | 2 |
| 2 | 3 |

동시 실행 가능 여부는 **두 명령어 사이에 의존 경로가 있는지**로 판단한다. 이걸 체계적으로 보는 게 DPG(p.29). 가장 긴 경로가 최소 실행 시간을 정한다 (code1은 3 cycle 밑으로 못 감).

#### 확인 문제

```
1: r1 = r2 + r3
2: r4 = r5 + r6
3: r7 = r1 + r4
4: r8 = r9 + 1
5: r10 = r7 + r8
```

- (a) 무한 폭: `{1, 2, 4} / {3} / {5}` → 3 cycle. (4번은 아무 의존 없음. 이 문제에서는 파이프라인 단계 말고 "명령어 하나 = 1 cycle 한 칸"으로 센다.)
- (b) 2-way: `{1, 2} / {3, 4} / {5}` → 똑같이 3 cycle. 가장 긴 경로 `1 → 3 → 5`가 3이라 아무리 넓어도 3 밑으로 못 가고, 4번은 이 경로에 없어서 미뤄도 손해 없음. 1번을 미뤘다면 4 cycle → **자원이 부족하면 긴 경로 위의 명령어부터** (p.31 priority의 핵심).

---

## 2. Pipeline + Superscalar, dual-issue hazards *(p.5~8)*

### Pipeline vs Superscalar *(p.5~6)*

p.6: 한 cycle에 명령어 N개가 같이 IF로 들어간다 (그림은 N = 3).

| | t0 | t1 | t2 | t3 | t4 | t5 | t6 |
|---|---|---|---|---|---|---|---|
| Inst0~2 | IF | ID | EX | M | WB | | |
| Inst3~5 | | IF | ID | EX | M | WB | |
| Inst6~8 | | | IF | ID | EX | M | WB |

| | Pipelining (p.5) | Superscalar + pipelined (p.6) |
|---|---|---|
| Operation latency | 1 | 1 baseline cycle |
| Peak IPC | 1 | **N** |
| HW ILP | 1 | **N** |

한 명령어 시간은 그대로, **한 번에 들어가는 개수**만 바뀐다.

### Dual-issue hazards *(p.7~8)*

같은 cycle에 두 명령어를 한 **packet**으로 내보내면 완전히 같은 시점에 각 단계를 지나서, 다음 cycle로 forwarding하는 것조차 안 되는 경우가 생긴다.

**EX data hazard** *(p.7)*
```
Slot 0  add  $t0, $s0, $s1
Slot 1  load $s2, 0($t0)
```
`add`가 `$t0`를 계산하는 바로 그 cycle에 `load`도 `$t0`로 주소를 계산해야 함 → **같은 packet 안에서는 ALU 결과를 load/store가 쓸 수 없다.**

**Load-use hazard** *(p.7)*
```
Slot 0  load $t0, 0($s0)
Slot 1  add  $t2, $t0, $s1     ; 1 cycle stall
```
dual-issue에서도 여전히 1 cycle use latency.

**WAW hazard** *(p.8)*
```
load $t0, 0($s0)
add  $t0, $t1, $s1
```
같은 packet이면 같은 cycle에 둘 다 `$t0`에 쓰려고 함 → **한 packet의 두 명령어는 같은 레지스터에 쓸 수 없다.** output dependence라 renaming으로 해결 가능.

넓은 기계일수록 한 packet에 같이 넣을 수 있는 조합의 조건이 까다로워지고, 그 조합을 컴파일러가 찾아줘야 한다.

#### Q&A — 1 cycle stall이 왜 명령어 2개를 버리는 거야? 파이프 하나만 쉬잖아

정확히는 명령어가 버려지는 게 아니라 **issue slot 두 칸이 비어서 지나간다**. 이 기계는 **in-order**라서 둘 다 쉰다.

```
1: load $t0, 0($s0)
2: add  $t2, $t0, $s1     ; 1 cycle 기다려야 함
3: sub  $t5, $t6, $t7     ; 의존 없음
4: or   $t8, $t9, $t1     ; 의존 없음
```

2번이 기다리는 동안 3번이 다른 파이프로 먼저 가면 그건 **3번이 2번을 추월**하는 것. OoO면 하드웨어가 해주지만 in-order는 프로그램 순서대로만 내보내서 3, 4번도 2번 뒤에서 기다린다.

| cycle | Slot 0 | Slot 1 |
|---|---|---|
| 0 | 1: load | (2는 같은 packet 불가) |
| 1 | *stall* | *stall* |
| 2 | 2: add | 3: sub |
| 3 | 4: or | |

single-issue에서 1 cycle stall = 1칸 손해, 2-way에서는 2칸 손해 → 넓은 기계일수록 stall이 비싸다.

컴파일러가 처음부터 순서를 바꿔 주면:
```
1: load $t0, 0($s0)
3: sub  $t5, $t6, $t7
4: or   $t8, $t9, $t1
2: add  $t2, $t0, $s1
```

| cycle | Slot 0 | Slot 1 |
|---|---|---|
| 0 | 1: load | 3: sub |
| 1 | 4: or | |
| 2 | 2: add | |

"쉬는 파이프에 다른 걸 넣자"는 생각이 맞는데, in-order 기계에서는 **그걸 컴파일러가 대신 해줘야 한다.**

#### Q&A — load-use랑 use-load(ALU→load)는 왜 분리했어? 둘 다 계산될 때까지 기다리면 되잖아

기다린다는 건 같고, **얼마나 기다려야 하냐**가 다르다.

| | 값이 만들어지는 시점 | 다음 packet에 두면? | 필요한 간격 |
|---|---|---|---|
| ALU → 사용 (EX data hazard) | **EX** 끝 | forwarding으로 받음 → stall 0 | 같은 packet만 아니면 됨 |
| load → 사용 (load-use hazard) | **M** 끝 (한 단계 늦음) | 아직 없음 → 1 cycle stall | 한 packet 더 띄워야 함 |

```
ALU → 사용:
cycle 0: add $t0 ...     (EX 끝에 $t0 완성)
cycle 1: lw  .., 0($t0)  (forwarding으로 받음, OK)

load → 사용:
cycle 0: lw  $t0 ...     (M 끝에 $t0 완성 = cycle 1 끝)
cycle 1: add .., $t0     (EX에서 필요한데 아직 없음 → stall)
```

컴파일러 규칙: ALU 결과는 "다음 packet부터", load 결과는 "다다음 packet부터". DPG에 연산마다 latency를 다르게 적는 이유(p.29)와 같다.

#### 확인 문제

| 쌍 | 같은 packet | 이유 |
|---|---|---|
| (a) `add $t0, $s0, $s1` / `sub $t1, $s2, $s3` | O | 겹치는 레지스터 없음 |
| (b) `add $t0, $s0, $s1` / `sw $s4, 0($t0)` | X | EX data hazard |
| (c) `lw $t0, 0($s0)` / `add $t0, $t1, $t2` | X | **WAW** (add는 $t0를 읽지 않고 쓰기만 함) |
| (d) `lw $t0, 0($s0)` / `lw $t1, 4($s0)` | O | `$s0`는 둘 다 읽기 (RAR) → 의존 아님 |

---

## 3. Scheduling Constraints: Resource *(p.9~14)*

### 제약은 두 종류 *(p.9)*

| 종류 | 출처 | 내용 |
|---|---|---|
| **Resource constraints** | 하드웨어 | 자원이 유한해서 한 cycle에 같이 쓸 수 있는 조합에 제한 |
| **Program constraints** | 프로그램 | 명령어 사이의 순서 관계: data dependence, control dependence |

Resource 쪽 세 가지:
1. **Fixed issue width**: 한 cycle에 내보낼 수 있는 명령어 수 고정 (4~8)
2. **Limited functional units per instruction type**: 종류별 실행 유닛 개수 고정
3. **Limited pipelining**: 어떤 유닛은 파이프라인이 안 돼서 앞 연산이 끝나야 다음을 받음 (division)

### Finite Issue Width *(p.11)*

N-way superscalar는 독립 명령어가 100개 있어도 **한 cycle에 N개까지만** 내보낸다. Issuing Rate = N, Superscalar Degree = N.

### Limited FUs per Inst. Type *(p.12)*

**Functional Unit (FU)**: 특정 종류의 연산을 실제로 수행하는 하드웨어 실행 유닛.

- 4-way, INT 2개, MEM 1개, FLOAT 1개
- 명령어 열 (모두 독립): `INT FLOAT MEM INT FLOAT INT FLOAT MEM INT FLOAT MEM FLOAT` (INT 4, MEM 3, FLOAT 5)
- issue width만 보면 12 / 4 = 3 cycle. 실제는:

| cycle | INT (2) | MEM (1) | FLOAT (1) |
|---|---|---|---|
| 0 | ■ ■ | ■ | ■ |
| 1 | ■ | ■ | ■ |
| 2 | | | ■ |
| 3 | ■ | ■ | ■ |
| 4 | | | ■ |

**5 cycle**. FLOAT 유닛이 하나라 FLOAT 5개에 최소 5 cycle → **가장 부족한 유닛이 병목**.

### Limited pipelining *(p.13)*

FLOAT가 **2 cycle이고 파이프라인 안 됨** → 하나 들어가면 2 cycle 동안 그 유닛 점유.

p.13 그림은 명령어 열을 **in-order로 issue**한 결과다. FLOAT가 막히면 뒤의 INT/MEM도 추월 못 해서 듬성듬성해진다.

명령어 열: `INT FLOAT MEM INT | FLOAT INT | FLOAT MEM INT | FLOAT MEM | FLOAT`

| cycle | 내보낸 것 | 멈춘 이유 |
|---|---|---|
| 0 | INT, FLOAT, MEM, INT | 4-way 꽉 참 |
| 1 | (없음) | 다음 FLOAT: 유닛 점유 → 뒤도 대기 |
| 2 | FLOAT, INT | 〃 |
| 3 | (없음) | 〃 |
| 4 | FLOAT, MEM, INT | 〃 |
| 5 | (없음) | 〃 |
| 6 | FLOAT, MEM | 〃 |
| 7 | (없음) | 〃 |
| 8 | FLOAT | 끝 |

컴파일러가 순서를 바꿔 주면:

| cycle | INT (2) | MEM (1) | FLOAT (1) |
|---|---|---|---|
| 0 | ■ ■ | ■ | ■ |
| 1 | ■ ■ | ■ | (점유) |
| 2 | | ■ | ■ |
| 3 | | | (점유) |
| 4 | | | ■ |
| 5 | | | (점유) |
| 6 | | | ■ |
| 7 | | | (점유) |
| 8 | | | ■ |

INT/MEM은 앞에 몰리지만 **총 9 cycle은 같다**. FLOAT 5개 × 2 cycle이 병목. 슬라이드의 요지는 "FU가 파이프라인 안 되면 그 유닛이 병목이 돼서 5 → 9 cycle로 늘어난다".

p.9의 "(division?)": 나눗셈 유닛은 실제로도 파이프라인이 안 되거나 부분적으로만 되는 경우가 많다.

**Resource constraint**: 하드웨어의 issue width, 종류별 FU 개수, FU의 파이프라인 여부 때문에 의존이 없는 명령어라도 같은 cycle에 실행할 수 없게 되는 제약. 실제 cycle 수는 "명령어 수 / issue width"가 아니라 가장 붐비는 FU에 맞춰 정해진다.

#### 확인 문제 (MUL 병목)

3-way, INT 1개, MEM 1개, MUL 1개. INT/MEM 1 cycle 파이프라인됨, **MUL 3 cycle 파이프라인 안 됨**. 독립 명령어 `MUL, INT, MUL, MEM, INT, INT`.

- (a) issue width만 보면 6 / 3 = **2 cycle**
- (b) 자원까지 고려하면 **6 cycle**:

| cycle | INT | MEM | MUL |
|---|---|---|---|
| 0 | INT | MEM | MUL① 시작 |
| 1 | INT | | MUL① (점유) |
| 2 | INT | | MUL① (점유) → 끝 |
| 3 | | | MUL② 시작 |
| 4 | | | MUL② (점유) |
| 5 | | | MUL② (점유) → 끝 |

- (c) 병목: **MUL**
- 7이 나왔던 이유: 적힌 순서대로 in-order로 내보냈기 때문. 의존이 없으면 순서는 그냥 목록일 뿐이고, **하드웨어가 in-order인 것과 컴파일러가 순서를 정하는 건 별개**다. 하드웨어는 받은 순서대로 실행만 하고, 순서를 짜서 주는 게 컴파일러의 일.
- 요령: **병목 유닛(MUL)을 제일 먼저, 쉬지 않게 채운다.** "제일 오래 걸리는 쪽부터"가 p.31 priority로 이어진다.

#### Q&A — MUL이 파이프라인 안 된다며? 그럼 다른 것도 멈추는 거 아니야?

"파이프라인이 안 된다"는 **MUL 유닛 하나에 대한 얘기**다. CPU 전체가 멈추는 게 아니다.

파이프라인 됨 (유닛 안이 3단계로 쪼개짐):

| cycle | MUL 유닛 |
|---|---|
| 0 | MUL① 시작 |
| 1 | MUL② 시작 (①은 2단계) |
| 2 | MUL③ 시작 (①은 3단계 → 끝) |

파이프라인 안 됨 (한 덩어리):

| cycle | MUL 유닛 |
|---|---|
| 0 | MUL① 시작 |
| 1 | (① 점유, ② 못 들어옴) |
| 2 | (① 점유) |
| 3 | MUL② 시작 |

INT, MEM 유닛은 **별개의 하드웨어**라 MUL 유닛이 바쁘든 말든 자기 일을 한다. 그래서 MUL①이 cycle 0~2를 점유하는 동안 INT가 cycle 1, 2에 들어갈 수 있다. p.13의 FLOAT도 같다.

---

## 4. Control Dependence와 Speculative code motion *(p.15~19)*

### 두 종류의 의존 *(p.15)*

```
Data Dependency          Control Dependency
z = z + 1  ┐ Parallel    z = z + 1  ┐ Parallel
x = y + 1  ┘ Group       x = y + 1  ┘ Group
w = x * 10               if (cc)
                             w = w + 1
```

- 왼쪽: `w = x * 10`은 `x = y + 1`과 RAW → 같은 그룹 불가 (data dependence).
- 오른쪽: `w = w + 1`은 레지스터가 안 겹치는데도 같은 그룹 불가. **`cc`가 참일 때만 실행**되니까.

**Control dependence**: 어떤 명령어의 실행 여부가 앞의 branch 결과에 따라 결정되는 관계.

### 왜 못 옮기냐 *(p.16)*

```
z = z + 1   ┐ Parallel Group
x = y + 1   ┘
if (a > t) then {
    b = a * a
}
c = a * d
```

| | 원래 코드 | 올린 코드 |
|---|---|---|
| `a > t` 참 | `b = a*a` 실행 | `b = a*a` 실행 (같음) |
| `a > t` 거짓 | `b`는 이전 값 그대로 | `b`가 a*a로 바뀌어 있음 |

거짓일 때 결과가 달라진다 → 기본적으로 branch 안의 명령어를 밖으로 꺼낼 수 없다.

### 해결 1: Speculative code motion *(p.17)*

branch 이후에 `b`를 아무도 안 쓴다면?

```
변환 전                      변환 후
d = d + 1   (Group)          d = d + 1   ┐ Group
                             b = a * a   ┘  ← 미리 계산
if (a > t) then {            if (a > t) then {
    b = a * a                    b = a * a
}                            }
c = a + d                    c = a + d     ← b를 안 씀
```

- 거짓일 때 `b`가 바뀌어 있지만 뒤에서 아무도 안 읽는다 (`b`가 branch 이후 **dead**) → 영향 없음.
- 참일 때는 이미 계산해 놨으니 이득.
- 그림의 변환 후 branch 안 `b = a * a`는 원래 자리를 보여주는 것. 실제로는 지워도 된다.

**Speculative code motion**: branch 결과를 알기 전에, branch 안의 명령어를 branch 앞으로 옮겨서 미리(추측해서) 실행하는 변환.

### 해결 2: Speculative code motion w/ correction *(p.18)*

branch 뒤에서 `b`를 쓰는 경우 (`c = a + b`, `b`가 live):

```
변환 전                      변환 후
d = d + 1   (Group)          d = d + 1    ┐ Group
                             b' = a * a   ┘  ← 다른 이름에 미리 계산
if (a > t) then {            if (a > t) then {
    b = a * a                    b = b'      ← 참일 때만 b에 반영
}                            }
c = a + b                    c = a + b
```

- 거짓이면 `b'`만 바뀌고 `b`는 그대로 → 결과 같음
- 참이면 곱셈은 끝났고 복사 한 번만 → 이득
- (슬라이드엔 branch 안에 `b = a * a`와 `b = b'`가 둘 다 있는데, 원래 명령어를 남겨서 보여준 것. 핵심은 `b = b'`.)
- renaming으로 WAR/WAW를 없앤 것과 같은 아이디어: "결과를 진짜 이름에 쓰는 시점"을 branch 안에 남겨 둔다.
- **store에는 못 쓴다.** 레지스터는 임시 이름을 만들 수 있지만 메모리에 쓰는 건 되돌릴 수 없다 (no speculative store).

### 정리 *(p.19)*

| branch 결과 | 효과 |
|---|---|
| 참 (taken) | 이미 계산돼 있음 → 이득 |
| 거짓 (not-taken) | 쓸데없는 계산이지만 어차피 놀던 slot → 손해 없음 |

→ **놀고 있는 자원(underutilized resources)**이 있을 때 하는 것. slot이 꽉 찼는데 억지로 넣으면 진짜 할 일을 밀어내서 손해.

정확성을 깨는 세 가지:
- **Liveness**: 옮긴 명령어가 쓰는 변수가 branch 이후 live면 값이 망가짐 → renaming으로 해결
- **Exception**: `if (y != 0) { x = a / y }`에서 나눗셈을 올리면 `y == 0`일 때 원래 없던 0으로 나누기 예외
- **Permanency**: store처럼 되돌릴 수 없는 효과는 추측 실행 불가

#### 확인 문제

```
(1) if (p != 0) { x = q * 3 ★ }   y = x + 1
(2) if (p != 0) { m = q * 3 ★ }   y = q + 1   (m은 이후 안 쓰임)
(3) if (p != 0) { arr[i] = q ★ }  y = q + 1   (store)
번외: if (p != 0) { x = q / p }
```

- (1) **B (renaming)**: `x`가 branch 뒤에서 live → `x' = q * 3`으로 올리고 branch 안에 `x = x'`.
- (2) **A (그냥 올림)**: `m`이 dead.
- (3) **C (불가), Permanency**. "뒤에서 안 쓰이니까 dead"는 레지스터에서만 통한다.
  - 메모리는 "이 코드 뒤"만 보는 게 아니다. 함수 리턴 후 호출한 쪽, 다른 스레드, 포인터 별칭이 읽을 수 있어서 컴파일러가 "아무도 안 본다"를 보장할 수 없다.
  - 보정할 방법이 없다. 레지스터는 `x'`에 먼저 쓰고 나중에 반영하면 되지만, 메모리 쓰기는 그 한 번이 곧 실제 반영.
- 번외: `p == 0`이면 원래 실행 안 됐을 나눗셈에서 0으로 나누기 예외 → **Exception**.

셋 다 "**추측이 틀렸을 때 흔적이 남느냐?**"에 대한 답이다.

| 문제 | 흔적 | 해결 |
|---|---|---|
| Liveness | 레지스터 값이 바뀌어 있음 | renaming |
| Exception | 원래 없던 예외 | 예외 날 수 있는 연산은 옮기지 않음 |
| Permanency | 메모리/외부 상태 변경 | 옮기지 않음 |

---

## 5. Data Dependence: renaming과 forward substitution *(p.20~22)*

### Data Dependence *(p.20)*

| 슬라이드 표기 | 이름 | 순서 |
|---|---|---|
| True dependence | RAW | write → read |
| Anti dependence | WAR | read → write |
| Output dependence | WAW | write → write |

```
r1 = r4 + r5
r2 = r1 + 1        ; True dependence → 못 옮김
```

이 섹션은 의존을 **코드를 고쳐서 없애거나 약하게 만드는** 두 방법.

### False dependence → Register renaming *(p.21)*

```
변환 전                       변환 후
r1 = r4 + r5   ┐ Group        r1 = r4 + r5   ┐
…              ┘              …              │ Group
r2 = r1 + 1                   r1' = r3 - 2   ┘
r1 = r3 - 2                   r2 = r1 + 1
                              r1 = r1'
```

`r1 = r3 - 2`를 위로 올리고 싶은데 막는 의존:

| 쌍 | 레지스터 | 종류 |
|---|---|---|
| `r2 = r1 + 1` → `r1 = r3 - 2` | r1 | **WAR** |
| `r1 = r4 + r5` → `r1 = r3 - 2` | r1 | **WAW** |

`r3 - 2` 계산 자체는 `r3`만 필요하다. 막는 건 전부 `r1`이라는 **이름**.
1. 결과를 새 이름 `r1'`에 넣어서 위로 올린다
2. 원래 자리에는 `r1 = r1'` 복사만 남긴다

→ 계산은 일찍 끝나고, `r1`에 반영되는 시점은 원래와 같다. 선수 문제에서 `r1`을 `r7`로 바꾼 것, `b' → b = b'`와 같은 패턴.

### True dependence → Forward substitution *(p.22)*

RAW는 값이 실제로 흐르니까 renaming으로 못 없앤다. 그런데 **그 값이 단순 복사라면** 우회할 수 있다.

```
변환 전            변환 후
…                  …
r2 = r1            r3 = r1 + 1    ← r2 대신 원본 r1을 직접 씀
…                  …
r3 = r2 + 1        r2 = r1
```

- 변환 전: `r3 = r2 + 1`은 `r2 = r1`을 기다려야 함 (RAW on r2).
- `r2`는 `r1`의 복사본이니 `r1`을 직접 쓰면 기다릴 필요 없음 → 위로 올릴 수 있음.
- 8장 dataflow의 **copy propagation**과 같은 변환. 거기선 복사 명령어를 없애려고, 여기선 의존 사슬을 끊으려고 쓴다.

- **Register renaming**: WAR/WAW처럼 이름이 겹쳐서 생긴 false dependence를 다른 레지스터 이름을 써서 없애는 변환.
- **Forward substitution**: 복사로 전달된 값을 원본으로 바꿔 써서 true dependence 사슬을 짧게 만드는 변환.

#### 확인 문제

```
1: r2 = r1 + 4
2: r5 = r2
3: r7 = r5 + r3
4: r5 = r8 * 2
5: r9 = r5 + r7
```

- (a) 4번을 막는 의존: 2→4 **WAW**(r5), 3→4 **WAR**(r5). 둘 다 false dependence.
- (b) renaming (계산식은 그대로 `r8 * 2` 유지):
  ```
  4': r5' = r8 * 2      ← 맨 위로
  1:  r2 = r1 + 4
  2:  r5 = r2
  3:  r7 = r5 + r3
  4:  r5 = r5'          ← 원래 자리
  5:  r9 = r5 + r7
  ```
- (c) forward substitution: 3번을 `r7 = r2 + r3`로 → 3번은 `r2`를 만드는 **1번**만 기다리면 됨. 2번과 같은 cycle에 실행 가능.

---

## 6. 로드맵 · Virtual CPU Model *(p.23~24)*

### 로드맵 *(p.23)*

| 범위 | 기법 | 이 강의 |
|---|---|---|
| Basic block 하나 안 | **List scheduling** (+ register allocation과의 상호작용) | p.25~40 |
| 여러 block에 걸쳐 | **Global scheduling** (cross-block code motion) | p.42~48 |
| 루프 반복 간 | **Software pipelining** | p.49~51에서 unrolling으로 맛보기 |

basic block 안에서는 첫 명령어가 실행되면 끝까지 다 실행되니 **control dependence가 없다** → data dependence와 resource만 보면 된다.

### Virtual CPU Model *(p.24)*

**Virtual CPU Model**: 모든 레지스터는 cycle의 **시작**에 읽히고, cycle의 **끝**에 쓰인다.

```
load r2 0(r1)
add  r1 r3, r4
```

`r1`에 대한 **WAR**. 같은 cycle에 넣으면:

| 시점 | 일어나는 일 |
|---|---|
| cycle 시작 | load가 `r1`을 읽음 → 옛 값 |
| cycle 진행 | 둘 다 계산 |
| cycle 끝 | add가 `r1`에 새 값을 씀 |

→ **WAR는 같은 cycle에 묶어도 안전**.

반대로 RAW는 같은 cycle 불가:
```
add  r1 r3, r4
load r2 0(r1)      ; 새 r1이 필요
```
같은 cycle이면 load가 시작에 읽는 `r1`은 아직 옛 값. 최소 다음 cycle 이후로.

| 의존 | 같은 cycle | 이유 |
|---|---|---|
| RAW (true) | 불가 | 읽는 쪽이 새 값을 못 봄 |
| WAR (anti) | **가능** | 읽기가 cycle 시작이라 자동으로 옛 값 |

이 차이가 DPG에서 true와 anti edge를 구분하는 이유(p.30)고, priority 공식에서 anti edge는 latency를 안 더하는 이유(p.32).

#### 확인 문제

- (a) `r3 = r1 + r2` / `r1 = r4 - 1` → **O**. WAR, 시작에 옛 r1을 읽고 끝에 덮어씀.
- (b) `r1 = r4 - 1` / `r3 = r1 + r2` → **X**. 원래는 `r3`가 새 r1을 써야 하는데 같은 cycle이면 옛 r1을 읽음 (RAW).
- 같은 두 명령어라도 **누가 먼저냐**에 따라 갈린다: 읽기 → 쓰기(WAR)는 OK, 쓰기 → 읽기(RAW)는 불가.

---

## 7. List Scheduling 개요 *(p.25~28)*

### 뭘 하는 알고리즘이냐 *(p.25)*

**List Scheduling**: basic block 안의 명령어를, 매 cycle마다 "지금 실행 가능한 명령어 목록"에서 우선순위가 높은 것부터 빈 자원에 채워 넣는 탐욕적(greedy) 스케줄링 기법.

- basic block 안에서만. control flow는 신경 안 씀.
- 보는 건 **data dependence**와 **hardware resource**.
- 최적 스케줄은 **NP-hard** → 최적 보장 대신 빠르고 대체로 좋은 greedy. 그래서 tie-break에 따라 결과가 달라진다 (p.34~35).

### Input / Output *(p.26)*

| | 내용 |
|---|---|
| Input 1 | **DPG**: 명령어 간 의존 관계 그래프 |
| Input 2 | **Machine parameters**: 자원 개수, 연산별 latency |
| Output | cycle별로 묶인 명령어 배치 |

지금까지 손으로 푼 문제들이 전부 이 형태.

### Ready list *(p.27)*

- Req #1. **피연산자가 다 준비됨** (의존하는 앞 명령어가 끝나서 값이 나와 있음)
- Req #2. **필요한 자원이 비어 있음**

```
매 cycle마다:
  1. ready list에서 명령어를 골라 빈 자원에 배치
  2. 끝난 명령어가 생기면, 기다리던 명령어를 ready list에 추가
  3. 다음 cycle로
```

예: `INT: i0, i4 / FLOAT: i1`이면 INT 2개, FLOAT 1개 기계에서 셋 다 이번 cycle에 넣으면 된다.

#### Q&A — 피연산자가 준비되면 ready list로 가고, 자원이 비어 있으면 그 cycle에 들어가는 거 아니야?

맞다. p.33 알고리즘 기준으로 두 조건은 확인 시점이 다르다.

| 조건 | 언제 확인 | 결과 |
|---|---|---|
| Req #1. 피연산자 준비 | 앞 명령어가 끝날 때 | 만족하면 **ready list에 들어감** |
| Req #2. 자원 비어 있음 | 매 cycle, ready list에서 고를 때 | 만족하면 **이번 cycle에 배치**, 아니면 ready list에 **남아 다음 cycle에 재시도** |

```
for op = (ready-list, priority 높은 순) {
    if (an FU exists for op to start at cycle) {   ← Req #2
        ...
    }
}
...
if (op finishes at time cycle) {
    기다리던 노드 중 피연산자가 다 준비된 것을 ready-list에 추가   ← Req #1
}
```

ready list = "의존은 다 풀렸고 자원만 있으면 지금 실행할 수 있는 명령어들". p.27의 두 조건은 "이번 cycle에 **실제로 실행되려면**" 필요한 조건. contention(p.28)은 Req #1은 만족했는데 Req #2 때문에 일부가 남는 상황.

### Key Challenge: contention *(p.28)*

```
Target List
INT: i0, i2, i4      ← INT 유닛 2개
FLOAT: i1, i3        ← FLOAT 유닛 1개
```

i0, i2, i4 중 하나, i1, i3 중 하나는 밀린다. **누구를 먼저 넣느냐**에 따라 전체 cycle 수가 달라진다 (ILP 문제에서 1번 vs 4번, MUL 문제에서 MUL 먼저). 그 규칙이 **priority**.

---

## 8. Data Precedence Graph (DPG) *(p.29~30)*

### DPG - 1 *(p.29)*

**DPG (Data Precedence Graph)**: 명령어를 노드로, 명령어 사이의 data dependence를 방향 있는 edge로 그린 그래프. "A → B" = B는 A가 끝난 뒤에야 시작할 수 있다.

Add 2 cycle, 나머지 1 cycle.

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

| 명령어 | 읽는 것 | 쓴 명령어 | edge |
|---|---|---|---|
| 1: f = a + x | a | 0 | 0 → 1 |
| 4: g = f + b | f, b | 1, 2 | 1 → 4, 2 → 4 |
| 7: h = f + c | f, c | 1, 3 | 1 → 7, 3 → 7 |
| 8: j = d + y | d | 5 | 5 → 8 |
| 10: j L1 | (점프) | | 4, 6, 7, 8, 9 → 10 |

10번(jump)은 블록의 마지막이라 다른 명령어가 전부 끝난 뒤에 나가야 한다 → 후속이 없는 노드들이 전부 10으로.

```
              0
              ↓
     2        1          3        5
      ↘     ↙   ↘      ↙         ↓
 9      4          7        6     8
  ↘     ↓          ↓       ↙    ↙
   ─────────────→ 10 ←─────────
```

- 빨강(2 cycle): 1, 4, 7, 8 / 파랑(1 cycle): 0, 2, 3, 5, 6, 9, 10
- 들어오는 화살표가 없는 노드(0, 2, 3, 5, 6, 9)는 **처음부터 ready** (p.33 "ready-list = root nodes in DPG")
- 가장 긴 경로 `0 → 1 → 4 → 10` = 1 + 2 + 2 + 1 = **6 cycle** → 자원이 무한해도 6 밑으로 못 감

### DPG - 2: edge의 두 종류 *(p.30)*

```
0: x = 1
1: y = x
2: x = 2
3: z = x
```

| edge | 레지스터 | 종류 | 그림 |
|---|---|---|---|
| 0 → 1 | x | RAW | **True Dep.** (빨간 실선) |
| 1 → 2 | x | WAR | **False Dep.** (파란 점선) |
| 2 → 3 | x | RAW | **True Dep.** |

**Q1. RAW와 WAR를 따로 취급해야 하나?** → 응. Virtual CPU Model 때문.
- True edge (A → B): B는 A가 **끝난 다음 cycle**부터. A의 latency만큼 기다림.
- Anti edge (A ⇢ B): B는 A와 **같은 cycle**에 시작해도 됨. A 앞으로만 안 가면 됨.

**Q2. WAW는?** → basic block 안에서는 **dead code elimination으로 사라져야** 한다.
```
r1 = a + b     ; 아무도 안 읽고 바로 덮어써짐 → dead
r1 = c + d
```
사이에 읽는 명령어가 있으면(p.30의 0, 1, 2처럼) WAW는 RAW + WAR 사슬로 이미 순서가 잡혀서 따로 그릴 필요가 없다.

- DPG의 노드 = 명령어 (latency 표시), edge = 의존
- **True edge**: 앞 명령어의 latency만큼 기다림
- **Anti edge**: 같은 cycle까지 허용
- WAW는 블록 안에서 DCE로 없어지거나 다른 edge에 포함됨

#### 확인 문제

MUL 3 cycle, 나머지 1 cycle. (`(MUL)` 표시 = 1번이 곱셈이라 3 cycle이라는 뜻)

```
0: r1 = load [r9]      (1)
1: r2 = r1 * 4         (3)
2: r3 = r5 + 1         (1)
3: r5 = r6 + r7        (1)
4: r4 = r2 + r3        (1)
5: r8 = r5 + 2         (1)
```

(a) edge:

| edge | 레지스터 | 종류 | 이유 |
|---|---|---|---|
| 0 → 1 | r1 | true | 1이 0이 load한 r1을 읽음 |
| 1 → 4 | r2 | true | 4가 곱셈 결과를 읽음 |
| 2 → 4 | r3 | true | 4가 2의 결과를 읽음 |
| 2 ⇢ 3 | r5 | **anti** | 2가 옛 r5를 읽은 뒤에 3이 덮어써야 함 |
| 3 → 5 | r5 | true | 5는 3이 만든 새 r5를 읽음 |

함정: 2번이 3번보다 위라 2가 읽는 r5는 3이 쓰기 **전** 값 → RAW가 아니라 WAR.

```
   0         2
   ↓       ↙  ⇣
   1      /    3
   ↓    ↙      ↓
   4           5
```

(b) root: **0, 2**. 3번은 anti edge가 들어와서 엄밀히는 root가 아니지만, 2번과 같은 cycle에 넣을 수 있다 (p.33 "anti-edge 대상을 ready list에 추가").

(c) 가장 긴 경로 `0 → 1 → 4` = 1 + 3 + 1 = **5 cycle**

| 경로 | 길이 |
|---|---|
| 0 → 1 → 4 | **5** |
| 2 → 4 | 2 |
| 2 ⇢ 3 → 5 | 0 + 1 + 1 = 2 |

---

## 9. Priority *(p.31~32)*

### True dependence만 있을 때 *(p.31)*

**Priority (latency-weighted depth)**: 그 명령어에서 시작해 DPG의 끝까지 가는 가장 긴 경로의 latency 합. "이 명령어가 늦어지면 전체가 얼마나 늦어지는가".

```
priority(x) = latency(x) + max( priority(y) )    (x → y 인 모든 y)
```

- 자기 시간 + 뒤에 딸린 것 중 가장 긴 것
- 끝(sink) 노드는 priority = 자기 latency
- **아래에서 위로** 계산

p.29 DPG:

| 노드 | latency | 후속 priority | priority |
|---|---|---|---|
| 10 | 1 | 없음 | **1** |
| 4 | 2 | 10 → 1 | **3** |
| 7 | 2 | 10 → 1 | **3** |
| 8 | 2 | 10 → 1 | **3** |
| 6 | 1 | 10 → 1 | **2** |
| 9 | 1 | 10 → 1 | **2** |
| 1 | 2 | 4 → 3, 7 → 3 | **5** |
| 2 | 1 | 4 → 3 | **4** |
| 3 | 1 | 7 → 3 | **4** |
| 5 | 1 | 8 → 3 | **4** |
| 0 | 1 | 1 → 5 | **6** |

0번의 priority 6 = 블록의 최소 cycle 수 6. contention이 생기면 **priority가 큰 것부터**.

### Anti dependence까지 고려 *(p.32)*

p.32 그림에 anti edge(노란 점선) **0 ⇢ 3, 3 ⇢ 5** 추가.

```
priority(x) = max( latency(x) + max( priority(y) ),     ← true edge (x → y)
                   max( priority(y') ) )               ← anti edge (x ⇢ y')
```

anti 쪽은 **latency를 안 더한다** (같은 cycle에 시작 가능 → x가 y'를 붙잡는 시간 0).

| 노드 | true 쪽 | anti 쪽 | priority |
|---|---|---|---|
| 5 | 1 + 3 = 4 | 없음 | **4** |
| 3 | 1 + 3 = 4 | 3 ⇢ 5 → 4 | **4** |
| 0 | 1 + 5 = 6 | 0 ⇢ 3 → 4 | **6** |

이 예제에선 안 바뀌지만, anti edge 뒤에 아주 긴 경로가 있으면 앞 노드의 priority가 그만큼 올라간다.

#### 확인 문제

앞 DPG(0~5)의 priority:

| 노드 | latency | true 쪽 | anti 쪽 | priority |
|---|---|---|---|---|
| 4 | 1 | 1 | | **1** |
| 5 | 1 | 1 | | **1** |
| 1 | 3 | 3 + 1 = 4 | | **4** |
| 3 | 1 | 1 + 1 = 2 | | **2** |
| 2 | 1 | 1 + 1 = 2 | p(3) = 2 | **2** |
| 0 | 1 | 1 + 4 = 5 | | **5** |

1-wide에서 cycle 0 ready `{0, 2}` → **0번** 먼저 (5 > 2). 곱셈 사슬을 바로 시작하고 2는 곱셈 도는 동안 끼워 넣는다. 2를 먼저 하면 사슬이 한 cycle 밀려 총 시간 +1.

---

## 10. List Scheduling Algorithm · Tie-breaking *(p.33~35)*

### 알고리즘 *(p.33)*

```
cycle = 0
ready-list = root nodes in DPG
inflight-list = {}                        // 지금 실행 중

while (ready-list or inflight-list not empty) {
    // ① 이번 cycle에 배치
    for op = (ready-list, priority 높은 순) {
        if (op를 이번 cycle에 시작할 FU가 있으면) {
            ready-list → inflight-list
            op를 이번 cycle에 배치
            if (op가 anti-edge를 가지면)
                anti-edge 대상 중 ready인 것을 ready-list에 추가   ← 같은 cycle에 들어갈 수 있음
        }
    }
    cycle = cycle + 1

    // ② 끝난 명령어 처리
    for op = (inflight-list)
        if (op가 이 cycle에 끝나면) {
            inflight-list에서 뺌
            기다리던 노드 중 피연산자가 다 준비된 것을 ready-list에 추가
        }
}
```

- **inflight-list**: latency > 1인 명령어 때문에 필요. 시작 cycle과 끝 cycle이 다르니 "실행 중" 상태를 따로 든다.
- **anti-edge 처리가 ① 안에**: anti 대상은 같은 cycle에 들어갈 수 있으니, 배치 직후 바로 ready list에 넣어 같은 for문에서 고를 기회를 준다.
- **true edge 대상은 ②에서**: 앞 명령어가 끝나야 ready.

### Tie-breaking: 낮은 번호 우선 *(p.34)*

p.32 DPG(anti 포함), **2-wide**, Add 2 cycle.

```
p(0)=6  p(1)=5  p(2)=4  p(3)=4  p(5)=4
p(4)=3  p(7)=3  p(8)=3  p(6)=2  p(9)=2  p(10)=1
```

| cycle | ready list | 고른 것 | 이유 |
|---|---|---|---|
| 0 | 0, 2, 3, 5, 6, 9 | **0, 2** | 0(6). 2, 3, 5 동률(4) → 2 |
| 1 | 1, 3, 5, 6, 9 | **1, 3** | 1(5). 3, 5 동률 → 3 |
| 2 | 5, 6, 9 | **5, 6** | 5(4). 6, 9 동률 → 6 |
| 3 | 4, 7, 8, 9 | **4, 7** | 1이 끝나서 4, 7 ready. 5가 끝나서 8 ready. 동률(3) → 4, 7 |
| 4 | 8, 9 | **8, 9** | |
| 5 | (없음) | — | 4, 7, 8 실행 중 (8은 cycle 4 시작 → 5 끝) |
| 6 | 10 | **10** | |

총 **7 cycle**. 자원 무한이면 6인데 2-wide라서 1 늘어난 걸까?

### 다른 tie-break *(p.35)*

cycle 1에서 3 대신 **5**를 고르면:

| cycle | ready list | 고른 것 |
|---|---|---|
| 0 | 0, 2, 3, 5, 6, 9 | 0, 2 |
| 1 | 1, 3, 5, 6, 9 | 1, **5** |
| 2 | 3, 6, 8, 9 | 3, **8** |
| 3 | 4, 6, 7, 9 | 4, 7 |
| 4 | 6, 9 | 6, 9 |
| 5 | 10 | 10 |

총 **6 cycle** → 2-wide로도 최적.

차이는 **8번**(2 cycle add). p.34는 5를 cycle 2에 해서 8이 cycle 4 시작 → 5 끝 → 10이 cycle 6. p.35는 5를 cycle 1에 해서 8이 일찍 끝난다.

3과 5는 priority가 같아 공식으로 구분이 안 되지만, 5 뒤의 8이 **다른 2 cycle 노드들(4, 7)과 같은 시점에 몰리지 않게** 미리 빼 두는 게 이득이었다. priority는 경로 길이만 보지 "나중에 자원이 붐빌지"는 안 본다 → greedy의 한계, NP-hard의 의미. 그래서 tie-break를 더 똑똑하게(후속 노드 수, latency) 하거나 여러 번 돌려본다 (p.40 RBF).

#### 확인 문제

앞 DPG(0~5)를 2-wide로 List Scheduling (MUL 3 cycle, tie는 낮은 번호):

| cycle | ready list | 배치 | 메모 |
|---|---|---|---|
| 0 | 0, 2 | **0, 2** | 2 배치 → anti 대상 3이 ready지만 slot 꽉 참 |
| 1 | 1, 3 | **1, 3** | 0이 끝나서 1 ready. 1은 cycle 1~3 |
| 2 | 5 | **5** | 3이 끝나서 5 ready |
| 3 | (없음) | — | 4는 곱셈 대기 |
| 4 | 4 | **4** | 1이 cycle 3 끝에 완료 |

**총 5 cycle** = 가장 긴 경로 → 최적. 곱셈 사슬을 cycle 0부터 시작했고, 2, 3, 5는 곱셈이 도는 동안 빈 slot에 들어갔다.

---

## 11. Backward Scheduling · Forward/Backward 예제 · RBF *(p.36~40)*

### 아이디어 *(p.36)*

**Backward Scheduling**: DPG의 edge 방향을 뒤집고, 블록의 **마지막 cycle부터 거꾸로** 채워 나가면서 각 명령어의 **끝나는 시점**을 정하는 List Scheduling.

forward는 "언제 **시작**할 수 있나"를 보며 위에서 아래로, backward는 "언제까지 **끝나야** 하나"를 보며 아래에서 위로.

```
Forward                     Backward (edge 뒤집음)
      0                           0
      ↓                           ↑
 2    1     3    5           2    1     3    5
  ↘ ↙  ↘  ↙      ↓           ↖ ↗  ↖  ↗      ↑
9  4    7    6   8         9  4    7    6   8
 ↘ ↓    ↓   ↙  ↙            ↖ ↑    ↑   ↗  ↗
     10                         10
```

### Backward List Scheduling 추적 *(p.37)*

뒤집힌 그래프에서 priority를 다시 구한다 (끝이 0, 2, 3, 5, 6, 9 쪽).

| 노드 | 뒤집힌 priority |
|---|---|
| 0, 2, 3, 5, 6, 9 | 1 |
| 1 | 2 + p'(0) = 3 |
| 8 | 2 + p'(5) = 3 |
| 4 | 2 + max(p'(1), p'(2)) = 5 |
| 7 | 2 + max(p'(1), p'(3)) = 5 |
| 10 | 1 + 5 = 6 |

2 cycle add는 뒤 명령어 시작 2 cycle 전에 시작해야 한다.

| cycle | ready list | 배치 | 이유 |
|---|---|---|---|
| 6 (마지막) | 10 | **10** | root |
| 5 | 6, 9 | **6, 9** | 4, 7, 8은 cycle 5 시작이면 10 전에 못 끝남 → 아직 ready 아님 |
| 4 | 4, 7, 8 | **4, 7** | p'(4) = p'(7) = 5 > p'(8) |
| 3 | 2, 3, 8 | **8, 2** | 8(3) 먼저. 2, 3 동률 → 2 |
| 2 | 1, 3, 5 | **1, 3** | 1(3) 먼저. 3, 5 동률 → 3 |
| 1 | 0, 5 | **0, 5** | |
| 0 | — | (빈 줄) | 지워짐 |

**6 cycle**. 같은 tie-break로 forward 7, backward 6. 하지만 항상 좋은 건 아니다: **"randomly good or bad"**. 위가 넓고 아래가 한 점으로 모이는 그래프에서는 backward가 끝부분을 먼저 빽빽하게 잡아 줘서 유리한 경우가 많다.

### 큰 예제: Forward vs Backward *(p.38~39)*

1 / 2 / 3 cycle FU가 **종류별 1개씩**, 전부 파이프라인됨.

```
   0    1    2    3    4             (1 cyc)
    ↘  ↙ ↘  ↙ ↘  ↙      ↓
     5    6    7    8    9           (2 cyc)
     ↓    ↓    ↓    ↓    ↓
10   11   12   13   14   15          (10: 2 cyc / 11~15: 3 cyc)
 ↘    ↘    ↘   ↙    ↙    ↙
              16                     (1 cyc)
```
(edge: 0→5, 1→5, 1→6, 2→6, 1→7, 3→7, 4→8, 5→11, 6→12, 7→13, 8→14, 9→15, 10~15→16)

**Forward** *(p.38)*

| cycle | 1 cyc | 2 cyc | 3 cyc |
|---|---|---|---|
| 0 | 0 | 9 | |
| 1 | 1 | 10 | |
| 2 | 2 | 5 | 15 |
| 3 | 3 | 6 | |
| 4 | 4 | 7 | 11 |
| 5 | | 8 | 12 |
| 6 | | | 13 |
| 7 | | | 14 |
| 8, 9 | | | (14 대기) |
| 10 | | | 16 |

위쪽은 1 cyc 유닛이 0~4를 한 줄로 처리해서 5~8이 늦게 시작하고, 아래쪽은 3 cyc 유닛 하나에 11~15가 몰려 줄을 선다. 14가 cycle 7 시작 → 9 끝 → 16은 cycle 10.

**Backward** *(p.39)*

| cycle | 1 cyc | 2 cyc | 3 cyc |
|---|---|---|---|
| 0 | 4 | | |
| 1 | 3 | 9 | |
| 2 | 1 | 8 | |
| 3 | 2 | 7 | 15 |
| 4 | 0 | 6 | 14 |
| 5 | | 5 | 13 |
| 6 | | | 12 |
| 7 | | | 11 |
| 8 | | 10 | |
| 9 | | | |
| 10 | | | 16 |

둘 다 11 cycle(0~10)이지만 **배치 순서가 완전히 다르다**. forward는 0부터 번호순, backward는 16에서 거꾸로 올라가서 4, 3, 1... 순. 같은 DPG라도 방향만 바꾸면 전혀 다른 스케줄이 나온다.

### RBF scheduling *(p.40)*

**RBF (Randomized Backward and Forward) scheduling**: 각 basic block을 forward와 backward로 M번씩 스케줄하되, 매번 tie를 랜덤하게 깨서 다른 결과를 만들고, 그중 가장 짧은 스케줄을 택하는 방법.

p.34 vs p.35(7 vs 6), forward vs backward(7 vs 6)처럼 갈리니까, NP-hard라 한 번에 최적을 못 찾는 대신 **싸게 여러 번 시도**한다. basic block은 보통 작아서 몇십 번 돌려도 부담이 크지 않다.

#### 확인 문제

- (a) cycle 5에 4, 7, 8이 없는 이유: 2 cycle add라서 10이 cycle 6에 시작하려면 cycle 4 이전에 시작해야 cycle 5 끝에 결과가 나온다. cycle 5에 시작하면 cycle 6 끝에야 끝남. 그래서 1 cycle짜리 6, 9만.
- (b) forward priority를 그대로 못 쓰는 이유: priority는 "끝까지 가는 가장 긴 경로"인데 edge가 뒤집히면 "끝"이 0, 2, 3, 5, 6, 9 쪽이 된다. forward에서 0은 6(최대)이지만 backward에서는 1(최소).
- (c) 랜덤 tie-break 이유: 어떤 선택이 좋을지 미리 알 수 없으니 랜덤하게 여러 번 시도해서 다양한 스케줄 중 가장 짧은 걸 고른다. 같은 규칙으로 깨면 M번 돌려도 같은 결과만 나온다.

---

## 12. Global Scheduling *(p.41~48)*

### 왜 블록 밖으로 나가야 하냐 *(p.42)*

2-wide, 완전 파이프라인, **LD 2 cycle**, 나머지 1 cycle.

```
B1:  lw r0 0(r5)    | nop
     nop            | nop          ← r0 load 기다림
     beqz r0, L     | nop
          ↙            ↘
B2:  lw r1 0(r6)    | nop          (r0 != 0 일 때)
     nop            | nop
     sw 0(r7), r1   | nop
          ↘            ↙
B3:  lw r2 0(r8)    | nop          (L, 항상 도착)
     nop            | nop
     add r2 r2 r2   | nop
     sw 0(r8) r2    | nop
```

블록 안에서만 하면 이게 최선 (블록마다 load → 사용 사슬). 두 번째 경로는 **전부 nop**. 블록 경계를 무시하면 B3의 `lw r2`는 B1의 `lw r0`와 무관 → 같은 cycle에 하면 된다.

### 기본 개념 *(p.43)*

**Control equivalence**: 두 명령어(블록) i1, i2에 대해 "i1이 실행되면 반드시 i2도 실행되고, i2가 실행되면 반드시 i1도 실행된다"가 성립하는 관계.

- B1과 B3: B1을 지나면 결국 B3에 오고, B3에 오려면 B1을 반드시 지남 → control equivalent
- B1과 B2: B2는 `r0 != 0`일 때만 → 아님
- 9장 용어: "B1이 B3를 **dominate**, B3가 B1을 **post-dominate**"

**Speculation**: 어떤 명령어를, 그 명령어가 control-dependent한 branch가 결정되기 **전에** 실행하는 것. 조건:
1. side-effect 없음 (store 같은 permanent 효과 X)
2. exception 없음
3. data dependence 위반 없음

| 옮기는 방향 | 종류 | 조건 |
|---|---|---|
| control-equivalent 블록에서 끌어올림 (B3 → B1) | **Non-speculative** | data dependence만 지키면 됨 |
| 그렇지 않은 블록에서 끌어올림 (B2 → B1) | **Speculative** | 위 세 조건까지 |

### Code motion 방향 *(p.44)*

목표: **실행 빈도를 고려해 확률적으로** 실행 시간 줄이기. 아래로(successor) 내리기 / 위로(predecessor) 올리기. 문제는 "어디로, 어떻게". 이 강의는 위로 올리는 쪽.

### Global Scheduling Basics *(p.45)*

1. **innermost loop부터**: 가장 많이 실행되는 블록에서 명령어를 빼내는 게 효과가 제일 크다.
2. upward code motion 대상:
    - **Non-speculative**: control-equivalent 블록
    - **Speculative**: dominating predecessor의 control-equivalent 블록 (B2처럼 B1이 dominate하지만 항상 실행되진 않는 블록)

### 알고리즘 *(p.46)*

```
Compute data dependences;
For each B in BB list in R (topological order, back edge 제외) {
    CandInsts = NonSpeculative(B) ∪ Speculative(B)의 ready 명령어
    For t slots until B의 명령어가 다 스케줄될 때까지 {
        For n in CandInsts (priority 순, non-speculative 우선) {
            if (n을 B로 옮겨도 OK && t에서 자원 충돌 없음) {
                // OK: exception, store는 speculative로 옮기지 않음
                // 나머지는 List Scheduling과 같음
                (B, t)에 배치
                자원 사용, 의존 갱신
            }
        }
    }
    Update CandInsts
}
```

List Scheduling과 거의 같고, 차이는 **후보를 자기 블록 밖에서도 가져온다**는 것과 같은 priority면 **non-speculative 우선**.

### 예제 추적 *(p.47~48)*

- Priority order: B1, B2, B3
- Control equivalence: {B1, B3}, {B2}
- NonSpeculative(B1) = {B1, B3}, Speculative(B1) = {B2}
- 처음 Candidates = {i1, i3, i5}

| B1 cycle | slot 0 | slot 1 | 설명 |
|---|---|---|---|
| 0 | i1 `lw r0 0(r5)` | ① i5 `lw r2 0(r8)` | i5는 B3(control equivalent)에서 non-speculative |
| 1 | ② i3 `lw r1 0(r6)` | nop | i2는 r0 대기, i6은 r2 대기. i3를 B2에서 **speculative**로 (load라 side-effect 없음) |
| 2 | i2 `beqz r0, L` | ③ i6 `add r2 r2 r2` | r0, r2 준비됨. i6은 non-speculative |

옮기지 않은 것:
- i4 `sw 0(r7), r1` (B2): store라 speculative 불가 (Permanency)
- i7 `sw 0(r8) r2` (B3): i6(cycle 2)에 의존하는데 B1은 cycle 2에 branch로 끝나서 자리 없음

```
B1:  lw r0 0(r5)   | lw r2 0(r8)
     lw r1 0(r6)   | nop
     beqz r0, L    | add r2 r2 r2
B2:  sw 0(r7), r1  | nop
B3:  sw 0(r8) r2   | nop
```

| 경로 | 전 | 후 |
|---|---|---|
| B1 → B3 | 3 + 4 = 7 | 3 + 1 = **4** |
| B1 → B2 → B3 | 3 + 3 + 4 = 10 | 3 + 1 + 1 = **5** |

B3로 바로 가면 `lw r1`은 헛수고지만 어차피 nop 자리 → "taken이면 이득, not-taken이면 손해 없음".

참고: load도 잘못된 주소면 예외(page fault)가 날 수 있다. 이 예제는 load를 안전하다고 봤지만, 실제 컴파일러는 주소 유효성이 보장될 때만 올리거나 예외를 미뤄 주는 non-faulting load를 쓴다.

#### 확인 문제

```
        B1
       ↙  ↘
     B2    B3
       ↘  ↙
        B4
```

- (a) B1과 control equivalent: **B4** (B1이 B4를 dominate, B4가 B1을 post-dominate). B2, B3는 아님.
- (b)
  1. B4의 `add r1, r2, r3` → **Non-speculative**
  2. B2의 `lw r4, 0(r5)` → **Speculative (가능)** (`r4`가 B3 쪽에서 live면 renaming 필요)
  3. B3의 `div r6, r7, r8` → **불가** (Exception)
  4. B2의 `sw 0(r9), r4` → **불가** (Permanency)

---

## 13. Unrolling과 Instruction Scheduling *(p.49~51)*

### 루프 하나만 스케줄하면 *(p.49)*

범용 파이프라인 2개 (Path0, Path1). **mem, alu: 2 cycle** / branch, copy(mv): 1 cycle.

```
Loop:
1: add   r0 r0 1
2: load  r1 0(r0)
3: add   r1 r1 1
4: store r1 0(r0)
5: bne   r1 0 Loop
```

| cycle | Path0 | Path1 | 이유 |
|---|---|---|---|
| 0 | | 1 | |
| 1 | | | r0 계산 중 |
| 2 | 2 | | |
| 3 | | | r1 load 중 |
| 4 | | 3 | |
| 5 | | | r1 계산 중 |
| 6 | 4 | 5 | 둘 다 r1만 필요 |

반복 하나에 **7 cycle**. 완전한 사슬이라 두 번째 파이프라인은 cycle 6에 한 번 쓰고 끝. List Scheduling을 아무리 잘해도 이 이상은 안 된다.

### 2번 펼치기 + renaming *(p.50)*

**Loop unrolling**: 루프 본문을 여러 번 복사해서 한 반복에서 원래의 여러 반복을 처리하게 만드는 변환.

```
1:  add   r0 r0 1
2:  load  r1 0(r0)
3:  add   r1 r1 1
4:  store r1 0(r0)
5:  beq   r1 0 Exit      ← 조건 반전
6:  add   r2 r0 1        ← 두 번째 몸체: r0 → r2
7:  load  r3 0(r2)       ←              r1 → r3
8:  add   r3 r3 1
9:  store r3 0(r2)
10: mv    r0 r2          ← 원래 이름으로 복구
11: mv    r1 r3
12: bne   r1 0 Loop
```

1. **branch 5번이 `beq ... Exit`로**: 첫 번째 몸체 뒤에서 "끝낼까?"로 물어서 끝나면 Exit, 아니면 두 번째 몸체로 내려감.
2. **두 번째 몸체 renaming**: 그대로 복사하면 두 번째 `add r0 r0 1`은 첫 번째 `store r1 0(r0)`가 `r0`를 읽은 뒤에야 덮어쓸 수 있다 (WAR). `r1`도 마찬가지 → 두 몸체가 다시 사슬로 묶임. `r2`, `r3`로 바꾸면 **진짜 의존**(6번이 1번의 `r0`를 읽는 것)만 남는다.
3. **끝에 `mv` 두 개**: 다음 반복의 1번은 `r0`, `r1`을 기대하니까 원래 이름으로 돌려놓음.

### 스케줄 결과 *(p.51)*

| cycle | Path0 | Path1 |
|---|---|---|
| 0 | 1: add r0 r0 1 | - |
| 1 | | |
| 2 | 2: load r1 0(r0) | **6: add r2 r0 1** |
| 3 | | |
| 4 | 3: add r1 r1 1 | **7: load r3 0(r2)** |
| 5 | | |
| 6 | 4: store r1 0(r0) | 5: beq r1 0 Exit |
| 7 | **8: add r3 r3 1** | **10: mv r0 r2** |
| 8 | | |
| 9 | **11: mv r1 r3** | **9: store r3 0(r2)** |
| 10 | **12: bne r1 0 Loop** | |

(굵은 게 두 번째 몸체)

- cycle 2: `r0` 준비. 2번과 6번 둘 다 `r0`만 필요 → 같이 시작.
- cycle 4: 3번(`r1`)과 7번(`r2`)이 독립적으로 진행.
- cycle 6: 첫 번째 몸체 마무리.
- cycle 7: 8번은 cycle 6에 `r3`가 준비됐지만 slot이 꽉 차서 밀림. 10번 `mv r0 r2`는 4번 store가 `r0`를 읽은 다음이어야 함 (WAR) → cycle 7 OK.
- cycle 9: 8번 결과로 11번, 9번.
- cycle 10: 11번 결과로 `bne`.

**두 반복에 11 cycle** (전: 14 cycle, 약 21% 빨라짐).

앞에서 배운 것들:
- **Renaming**으로 두 몸체 사이 false dependence 제거
- **6, 7번을 branch 5번 위로** → speculative code motion. add, load라 가능. 탈출하면 `r2`, `r3`는 dead.
- **9번 store는 branch 위로 못 감** → no speculative store. 실제로 cycle 9, branch 뒤.

루프 한 반복 안에서는 사슬이 강해 병렬성이 없지만, unrolling으로 **여러 반복을 한 블록에 모으면 서로 다른 반복의 명령어끼리는 독립적**이라 빈 slot을 채울 수 있다. 이걸 더 체계적으로 반복들을 파이프라인처럼 겹치게 하는 게 **software pipelining** (이 강의에선 여기까지).

---

## Self-study

1. 3-way superscalar, INT 유닛 1개, MEM 유닛 1개, MUL 유닛 1개. INT와 MEM은 1 cycle이고 파이프라인됨, MUL은 3 cycle이고 파이프라인 안 됨. 서로 의존 없는 명령어 `MUL, INT, MUL, MEM, INT, INT`.
    1. issue width만 보면 몇 cycle에 끝날 것 같아?
    2. 자원 제약까지 고려하면 마지막 연산이 끝나기까지 최소 몇 cycle? cycle별 표로.
    3. 병목은 어느 유닛?
2. 아래 세 경우에서 branch 안의 ★를 branch 앞 빈 slot으로 올리려고 해. (A) 그냥 올려도 됨 / (B) renaming으로 보정하면 올릴 수 있음 / (C) 올리면 안 됨 중 무엇이고 왜?
    ```
    (1) if (p != 0) { x = q * 3 ★ }   y = x + 1
    (2) if (p != 0) { m = q * 3 ★ }   y = q + 1   (m은 이후 안 쓰임)
    (3) if (p != 0) { arr[i] = q ★ }  y = q + 1   (store)
    ```
3. 아래 basic block의 DPG를 그려 봐. (MUL 3 cycle, 나머지 1 cycle)
    ```
    0: r1 = load [r9]
    1: r2 = r1 * 4        (MUL)
    2: r3 = r5 + 1
    3: r5 = r6 + r7
    4: r4 = r2 + r3
    5: r8 = r5 + 2
    ```
    1. edge를 전부 적고 각각 true인지 anti인지 표시해. (형식: `A → B (레지스터, true/anti)`)
    2. 처음부터 ready인 root 노드는?
    3. 자원이 무한할 때 가장 긴 경로와 그 길이(cycle 수)는?
4. 3번 DPG로 priority를 계산해 봐.
    1. 0~5번 각각의 priority (아래에서 위로)
    2. 1-wide 기계에서 cycle 0에 ready list가 `{0, 2}`일 때 누구를 먼저 넣어야 해?
5. 3번 DPG를 2-wide 기계에서 List Scheduling 해 봐. (MUL 3 cycle, 나머지 1 cycle, tie는 낮은 번호 우선) cycle별 ready list와 배치를 표로 쓰고 총 cycle 수를 구해.
6. (p.37 Backward 기준)
    1. 마지막 cycle(6)에 10을 놓은 직후, cycle 5의 ready list에 4, 7, 8이 없는 이유는?
    2. Backward scheduling에서 priority를 forward 때의 값 그대로 쓰면 안 되는 이유는?
    3. RBF에서 매번 tie를 랜덤하게 깨는 이유는?
7. 다이아몬드 CFG (B1 → B2 / B3 → B4).
    1. B1과 control equivalent인 블록은?
    2. B1에 빈 slot이 있어서 다른 블록의 명령어를 올리려고 해. 각각 non-speculative / speculative(가능) / 불가 중 무엇인지.
        1. B4의 `add r1, r2, r3` (의존 문제 없음)
        2. B2의 `lw r4, 0(r5)`
        3. B3의 `div r6, r7, r8`
        4. B2의 `sw 0(r9), r4`
8. (p.49~51 기준)
    1. 2번 펼친 코드에서 두 번째 몸체를 renaming 없이 `r0`, `r1` 그대로 복사했다면, 6번 `add r0 r0 1`이 cycle 2에 2번과 같이 시작할 수 없는 이유를 의존 종류로 설명해봐.
    2. 9번 `store r3 0(r2)`를 cycle 6 이전(5번 `beq` 위)으로 올릴 수 없는 이유는?
    3. 4번 펼치면(반복 4개를 한 블록에) 반복당 cycle이 더 줄어들 수 있을까? 줄어든다면 그 대가로 늘어나는 건 뭐야?
9. (종료 질문) 오늘 배운 걸 네 말로 정리해봐.
    1. Instruction scheduling을 제약하는 두 종류(resource / program)를 각각 예시 하나씩 들어 설명해봐.
    2. List scheduling이 ready list와 priority를 어떻게 쓰는지, 그리고 왜 tie-break나 forward/backward에 따라 결과가 달라지는지 설명해봐.
    3. Global scheduling에서 non-speculative와 speculative 이동의 차이, 그리고 speculative로 옮기면 안 되는 명령어를 설명해봐.
