---
created: 2026-08-07
tags:
  - review
---

# x86-64 어셈블리 읽기 (AT&T 문법)

관련 노트: [[02.Area/archive/CS/system-hacking/pwnable/pwnable-intro]] · [[02.Area/archive/CS/system-hacking/buffer-overflow]]

Bomb Lab 리버싱에 필요한 x86-64 어셈블리 독해 기초. gdb `disas`로 뽑은 코드를 C로 역매핑하는 데 필요한 최소 지식.

## 1. 레지스터 개요

### 크기별 이름

물리적으로 64비트 레지스터 하나를 하위 크기별로 다른 이름으로 부름 (`int`=4바이트면 컴파일러가 32비트 이름을 씀).

| 64비트       | 32비트         | 16비트         | 8비트          |
| ---------- | ------------ | ------------ | ------------ |
| `rax`      | `eax`        | `ax`         | `al`         |
| `rdi`      | `edi`        | `di`         | `dil`        |
| `rsi`      | `esi`        | `si`         | `sil`        |
| `rdx`      | `edx`        | `dx`         | `dl`         |
| `rbp`      | `ebp`        | `bp`         | `bpl`        |
| `rsp`      | `esp`        | `sp`         | `spl`        |
| `r8`~`r15` | `r8d`~`r15d` | `r8w`~`r15w` | `r8b`~`r15b` |

- 이름 유래: 16비트 `ax` → 32비트로 확장되며 "extended ax" = `eax` → 64비트로 재확장되며 `rax`.
- **32비트 레지스터를 통해 값을 쓰면 상위 32비트가 자동으로 0으로 채워짐**(zero-extend). `mov %edi, ...`처럼 32비트만 다뤄도 `int` 하나를 안전하게 통째로 옮긴 게 됨.


## 2. 함수 호출 규약 (x86-64 System V ABI)

### 정의
함수 호출 시 인자를 어디에 어떤 순서로 넘기고, 반환값은 어디 담고, 어떤 레지스터를 누가 지켜야 하는지에 대한 약속.

### 호출 흐름 개요 (추상 과정 ↔ x86-64)

쌓이는 순서: `(Params → caller-saved → Return Addr) → (Prev FP → callee-saved → Locals) / 호출 전 -> 프롤로그`

해제되는 순서: `(Locals → callee-saved → Prev FP → Return Addr) → (caller-saved → Params) 에필로그 -> 호출 후` (push의 역순)

아래 단계는 쌓이는 데이터 단위가 아니라 **동작 단위**로 세분화한 것이다 (예: `fp = sp`는 스택에 쌓이는 건 없지만 별도 단계).

**Push (호출 시)**

| 단계 | 누가 | 추상 과정 | x86-64 |
|---|---|---|---|
| 1 | caller | parameters push | 1~6번째는 `rdi, rsi, rdx, rcx, r8, r9`에 세팅, 7번째부터 `push` |
| 2 | caller | caller-saved registers push | `push` (호출 후에도 필요한 것만) |
| 3 | caller | return address push 후 callee로 jump | `call foo` |
| 4 | callee | dynamic link(= 현재 FP) push → Prev FP | `push %rbp` |
| 5 | callee | old SP가 new FP가 된다 (`fp = sp`) | `mov %rsp, %rbp` |
| 6 | callee | callee-saved registers push | `push %rbx` 등 (쓰는 것만) |
| 7 | callee | local variables 공간 확보 | `sub $N, %rsp` |

**Pop (복귀 시)**

| 단계 | 누가 | 추상 과정 | x86-64 |
|---|---|---|---|
| 1 | callee | callee-saved registers 복원 | `mov -0x8(%rbp), %rbx` (또는 `pop %rbx`) |
| 2 | callee | return value store | `mov ..., %rax` |
| 3 | callee | old SP 복원 (locals 버림) | `mov %rbp, %rsp` (`leave`의 앞부분) |
| 4 | callee | old FP pop | `pop %rbp` (`leave`의 뒷부분) |
| 5 | callee | return address pop 후 jump | `ret` |
| 6 | caller | caller-saved registers pop | `pop` (push의 역순) |
| 7 | caller | return value 사용 | `rax` 읽기 (스택 인자가 있었으면 `add $N, %rsp`로 정리) |

x86-64 실제 순서(rbp 방식): `rax` 설정 → callee-saved 복원 → `leave` → `ret` → (caller) 스택 인자 정리 → caller-saved `pop`.

- x86-64는 스택이 낮은 주소로 자라므로 위 순서대로 쌓이면 나중에 push된 것이 낮은 주소에 있다.
- 인자 6개까지는 레지스터로 가서 1단계의 Params 칸이 스택에 생기지 않는다.
- 1번과 3번은 `leave`/`pop` 전에 `rsp`가 어디에 있느냐에 따라 `pop`이냐 `rbp` 기준 `mov`냐가 갈린다 (6-2 참고).

### 인자 전달
앞에서부터 6개 정수/포인터 인자는 레지스터로:
```
rdi, rsi, rdx, rcx, r8, r9
```
7번째부터는 스택. 반환값은 `rax`.

### 레지스터에 저장하는 이유
레지스터가 메모리보다 접근이 빨라서, 인자 개수가 적은 대부분의 경우 스택 접근 자체를 생략할 수 있음.

### 스택 프레임
- `rsp`(stack pointer): 스택의 현재 맨 위
- `rbp`(base pointer): 현재 함수 프레임의 고정 기준점 — 지역변수를 `rbp` 기준 오프셋(`-0x14(%rbp)`)으로 찾음

**Prologue/epilogue 패턴**:
```asm
# ===== [CALLER] 호출 전 =====
                   # 인자 세팅, 필요한 caller-saved 저장
call   foo         # return addr push 후 foo로 jump

# ===== [CALLEE] PROLOGUE =====
push   %rbp        # 이전 함수의 rbp 저장
mov    %rsp, %rbp  # 새 프레임 시작점 고정
sub    $0x20, %rsp # 지역변수 공간 확보(sp를 0x20만큼 내려서 공간확보)

# ----- [CALLEE] 본문 -----
...

# ===== [CALLEE] EPILOGUE =====
leave              # mov %rbp,%rsp; pop %rbp 를 실행
ret                # 저장된 리턴 주소로 복귀

# ===== [CALLER] 호출 후 =====
                   # 스택 인자 정리, caller-saved 복원, rax(반환값) 사용
```

### Caller-saved vs Callee-saved

호출 전후로 레지스터 값이 깨지지 않아야 할때, "누가 보존 책임을 지는지" 나눠놓은 규칙.

- **Caller-saved** (`rax`, `rcx`, `rdx`, `rsi`, `rdi`, `r8`~`r11`): callee가 마음대로 덮어써도 됨. caller가 호출 후에도 값이 필요하면 caller가 알아서 호출 전에 저장.
- **Callee-saved** (`rbx`, `rbp`, `r12`~`r15`): callee가 이 레지스터를 쓰려면 원래 값을 저장했다가 리턴 전 반드시 복원. caller 입장에선 호출 전후로 값이 안 바뀐 것처럼 보여야 함.

### 레지스터 역할별 정리

| 레지스터 | 역할 | Caller/Callee-saved | 비고 |
|---|---|---|---|
| `rdi` | 1번째 인자 | caller-saved | |
| `rsi` | 2번째 인자 | caller-saved | |
| `rdx` | 3번째 인자 | caller-saved | 곱셈/나눗셈에서 상위비트 결과도 여기 담김 (`mul`, `div`) |
| `rcx` | 4번째 인자 | caller-saved | 전통적으로 반복문 카운터(`loop` 명령어가 자동 사용) |
| `r8` | 5번째 인자 | caller-saved | |
| `r9` | 6번째 인자 | caller-saved | |
| `rax` | 리턴값 | caller-saved | 곱셈/나눗셈 결과 하위비트도 여기 담김. 계산용 accumulator로도 자주 씀 |
| `rsp` | 스택 포인터 | (별도 취급) | push/pop/call/ret이 암묵적으로 관리, 항상 원상복구돼야 함 |
| `rbp` | 프레임(베이스) 포인터 | callee-saved | 지역변수 접근 기준점 |
| `rbx` | 범용 | callee-saved | 특별한 배정 역할 없음 |
| `r12`~`r15` | 범용 | callee-saved | 특별한 배정 역할 없음 |
| `r10`, `r11` | 범용(scratch) | caller-saved | 특별한 배정 역할 없음. 굳이 안 외워도 됨 |

**암기 팁**

- 인자 순서(`rdi, rsi, rdx, rcx, r8, r9`): "Diane's Silk Dress Cost $89" → di-si-dx-cx-8-9. 한글로는 "디-시-디-씨-팔-구" 리듬으로.
- Caller/Callee 구분: **이름에 `b`가 들어가거나(`rbx`, `rbp`) 숫자가 `12` 이상이면(`r12`~`r15`) → callee-saved(보존됨).** 나머지 전부(`rax`,`rcx`,`rdx`,`rsi`,`rdi`,`r8`~`r11`)는 caller-saved(날아감).

syscall 직접 호출 시엔 4번째 인자가 `rcx` 대신 `r10`으로 바뀜(syscall 명령어 자체가 `rcx`를 clobber하기 때문) — `syscall` 명령어 보일 때 챙기면 됨.

이유: 모든 레지스터를 매번 저장하면 비효율적이라, 자주 값이 오가는 레지스터는 caller가, 함수 내부에서 오래 들고 있을 값은 callee가 책임지는 분업 구조.

### 정리: 레지스터 중 함수 호출되면 거의 항상 쓰이는 그룹과 잘 안 쓰이는 그룹이 있음. 항상 쓰이는 그룹은 어차피 날아간다고 전제하고 이 그룹 중에서 날아가면 안 되는 값만 caller가 저장하는 게 caller-saved. 잘 안 쓰이는 그룹은 매번 caller가 방어적으로 저장하면 비효율적이니, 실제로 쓰는 callee가 책임지고 저장하는 게 callee-saved.


실전에서 보이는 패턴 — 함수 맨 앞/뒤에 짝을 이루는 `push`/`pop`:
```asm
push   %rbx        # 함수 시작하며 rbx 원래값 저장
push   %r12
...
pop    %r12        # 리턴 전에 복원
pop    %rbx
ret
```

## 3. AT&T 문법 기본 규칙

- **방향**: `연산 src, dst` — Intel과 반대로 왼쪽이 출발지. `mov %rax, %rbx` → `rbx = rax`
- **레지스터**: `%` 접두사 / **즉시값**: `$` 접두사 / **메모리**: `disp(base,index,scale)` → 주소 = `base + index*scale + disp`
- **크기 접미사**: `b`(1B) `w`(2B) `l`(4B) `q`(8B) — `movl`, `movq` 등

### 핵심 명령어

| 명령어 | 하는 일 |
|---|---|
| `mov` | 값을 그대로 복사 (`dst = src`) |
| `lea` | 메모리 접근 없이 주소 계산값 자체를 저장 (`dst = &(식)`) — 산술 연산 대체로도 자주 쓰임 |
| `cmp` | 두 값을 빼서 결과는 버리고 플래그만 세팅 |
| `test` | 두 값을 AND해서 플래그만 세팅 (`test %rax,%rax`로 rax의 0/음수 여부 체크하는 관용구) |

`cmp`/`test`는 그 자체론 아무것도 안 바꾸고, 바로 다음에 오는 `jX`가 세팅된 플래그를 보고 분기함.

## 4. 조건 분기 읽기

`cmp %rax, %rbx`는 `rbx - rax`를 계산해 플래그만 세팅. 이후 `jX`가 어떤 플래그 조합을 보느냐로 분기 조건이 갈림.

| 기호          | 뜻                         | C 비교연산자 | 예시                                                       |
| ----------- | ------------------------- | ------- | -------------------------------------------------------- |
| `je`/`jz`   | equal / zero              | `==`    | `cmp $0x5,%eax; je L` → `if (eax == 5) goto L;`          |
| `jne`/`jnz` | not equal                 | `!=`    | `cmp $0x0,%eax; jne L` → `if (eax != 0) goto L;`         |
| `jg`        | greater (**signed**)      | `>`     | `cmp $0x64,%eax; jg L` → `if (eax > 100) goto L;`        |
| `jge`       | greater or equal (signed) | `>=`    | `cmp $0xa,%eax; jge L` → `if (eax >= 10) goto L;`        |
| `jl`        | less (signed)             | `<`     | `cmp $0x0,%eax; jl L` → `if (eax < 0) goto L;`           |
| `jle`       | less or equal (signed)    | `<=`    | `cmp $0x64,%eax; jle L` → `if (eax <= 100) goto L;`      |
| `ja`        | above (**unsigned**)      | `>`     | `cmp $0x9,%eax; ja L` → `if ((unsigned)eax > 9) goto L;` |
| `jb`        | below (unsigned)          | `<`     | `cmp $0x9,%eax; jb L` → `if ((unsigned)eax < 9) goto L;` |

- `je`/`jz`, `jne`/`jnz`는 완전히 동일한 명령어(같은 opcode) — 문맥에 따라 다르게 읽을 뿐. `cmp` 뒤엔 equal로, `test` 뒤엔 zero로 읽는 게 자연스러움.
- `jg/jl` 계열과 `ja/jb` 계열이 나뉜 이유: 같은 비트 패턴도 부호있는 수(`int`)와 부호없는 수(`unsigned`)는 "크다/작다" 판단이 다를 수 있어서. Bomb Lab에서 `ja`/`jb`가 나오면 unsigned 취급 힌트.

## 5. 예제 — 어셈블리 → C 재구성

```asm
mov    %edi,-0x14(%rbp)
mov    -0x14(%rbp),%edx
mov    %edx,%eax
add    %eax,%eax
add    %edx,%eax
add    $0x7,%eax
mov    %eax,-0x4(%rbp)
cmpl   $0x64,-0x4(%rbp)
jle    .L1
mov    $0x1,%eax
jmp    .L2
.L1:
mov    $0x0,%eax
.L2:
```

- `edi`(1번째 인자) → 지역변수(`x`)로 저장
- `eax = edx; eax += eax; eax += edx; eax += 7` → `eax = x*3 + 7` (2배 만들고 자기자신 한 번 더 더해서 3배)
- `cmpl $0x64, ...` → `0x64` = 100
- `jle .L1` → 100 **이하**면(등호 포함) `.L1`로 점프해서 0 리턴, 아니면 1 리턴

→ C로: `return (x*3 + 7 > 100) ? 1 : 0;`

## 6. 함수 프레임: Prologue / Epilogue 상세 (x86-64 System V)

### 6-0. 전제 규칙

- 스택은 **낮은 주소 방향**으로 자란다.
- `rsp`는 **마지막으로 push된 데이터**를 가리킨다.

| 명령어 | 동작 |
|---|---|
| `push x` | `rsp -= 8`; `[rsp] = x` |
| `pop x` | `x = [rsp]`; `rsp += 8` |
| `call f` | 다음 명령 주소를 push; `f`로 jump |
| `ret` | `[rsp]`를 `rip`에 pop |
| `leave` | `mov %rbp, %rsp`; `pop %rbp` |

- `call` 직전 `rsp`는 16의 배수여야 한다. 함수 진입 직후는 `rsp % 16 == 8`이고, `push %rbp` 후 16의 배수가 된다.

### 6-1. 기본형 (레지스터 보존 없음)

```asm
# caller
call   foo              # return addr push 후 foo로 jump

# foo: prologue
push   %rbp             # 이전 rbp 저장
mov    %rsp, %rbp       # rbp = 새 프레임 기준점
sub    $0x20, %rsp      # 지역변수 공간 0x20 확보
...
# foo: epilogue
leave                   # rsp = rbp; pop rbp
ret                     # return addr를 rip로 pop
```

호출 직전 `rsp = 0x...100`이라고 가정하고 추적한다.

| 시점 | rsp | rbp | 스택 변화 |
|---|---|---|---|
| call 직전 | 0x100 | caller의 rbp | |
| call 직후 | 0xf8 | 그대로 | `[0xf8]` = return addr |
| push %rbp | 0xf0 | 그대로 | `[0xf0]` = caller의 rbp |
| mov %rsp,%rbp | 0xf0 | 0xf0 | |
| sub $0x20,%rsp | 0xd0 | 0xf0 | 지역변수 영역 0xd0~0xef |
| leave: mov %rbp,%rsp | 0xf0 | 0xf0 | 지역변수 버림 |
| leave: pop %rbp | 0xf8 | caller의 rbp | rbp 복원 |
| ret | 0x100 | 그대로 | rip = return addr |

프레임 모양 (위가 높은 주소):

```
0x100  ── caller 영역
0x0f8  return addr        = 8(%rbp)
0x0f0  저장된 rbp         ← rbp
0x0ec  지역변수           = -0x4(%rbp)
  ...
0x0d0  (공간 끝)           ← rsp
```

- 지역변수는 rbp 기준 음수 오프셋(`-0x4(%rbp)`)으로 접근한다. `rsp`는 push/call로 변해도 `rbp`는 고정이다.
- leaf 함수(다른 함수를 안 부르는 함수)는 `rsp` 아래 128바이트(red zone)를 `sub` 없이 써도 된다. `-O0`의 작은 함수에 `sub`가 없는 이유다.

### 6-2. caller-saved / callee-saved 포함

**인자와 반환값**
- 인자 1~6번은 `rdi, rsi, rdx, rcx, r8, r9`, 7번째부터는 스택이고, 반환값은 `rax`다.
- 스택 인자는 caller가 오른쪽부터 push한다. 그래서 callee에서 7번째 인자가 `16(%rbp)`에 오고(8번째는 `24(%rbp)`), 호출 후 caller가 `add $N, %rsp`로 정리한다.

**[caller] 호출 전후**

```asm
push   %r10             # caller-saved 중 호출 후에도 필요한 것만 저장
push   %r11             # (push 개수가 홀수면 16바이트 정렬 맞추려고 sub $8,%rsp 추가)
mov    $1, %edi         # 인자 (1~6번은 레지스터)
call   foo
pop    %r11             # push의 역순으로 복원
pop    %r10
# rax = 반환값 사용
```

- 호출 후에도 필요한 caller-saved 값만 저장한다. 안 쓸 값은 저장하지 않는다.
- 복원은 **push의 역순**이다.

**[callee] 프레임 포인터 방식 (gcc -O0 스타일)**

```asm
push   %rbp
mov    %rsp, %rbp
push   %rbx             # callee-saved 저장 → -0x8(%rbp)
push   %r12             #                    → -0x10(%rbp)
sub    $0x20, %rsp      # 지역변수
...
mov    -0x10(%rbp), %r12   # rbp 기준 오프셋으로 복원
mov    -0x8(%rbp), %rbx
leave                   # rsp = rbp; pop rbp
ret
```

- callee-saved는 **쓰는 것만** 저장한다 (`rbx`, `rbp`, `r12`~`r15`).
- callee-saved 저장 영역이 rbp 바로 아래에 있고 그 아래가 지역변수다.
- 복원은 `rbp` 기준 오프셋 load다. `leave`가 `rsp`를 한 번에 되돌리므로 locals를 pop할 필요가 없다.

**[callee] 프레임 포인터 없는 방식 (최적화 코드)**

```asm
push   %rbx
push   %r12
sub    $0x20, %rsp      # 지역변수
...
add    $0x20, %rsp      # 지역변수 먼저 버림
pop    %r12             # 저장의 역순으로 pop
pop    %rbx
ret
```

- 이 방식은 `rsp`로만 접근하므로 `pop` 전에 반드시 지역변수부터 버려야 한다. `rsp`가 callee-saved 저장 위치에 와야 `pop`이 맞는 값을 꺼낸다.

**push/pop 소유 정리**

| 항목 | 누가 push | 누가 pop |
|---|---|---|
| 스택 인자 | caller | caller (`add $N,%rsp`) |
| caller-saved (필요한 것) | caller | caller |
| return addr | `call` | `ret` |
| 저장된 rbp | callee | callee (`leave`/`pop`) |
| callee-saved (쓰는 것) | callee | callee |
| 지역변수 공간 | callee (`sub`) | callee (`leave`/`add`) |

### 6-3. 통합 예제 (7개 인자 호출, caller-saved + callee-saved + 지역변수)

```asm
# ===== [CALLER] 호출 전 =====
push   %r10                 # caller-saved 저장 (호출 후에도 필요한 값)
push   $7                   # 7번째 인자 (스택)
mov    $1, %edi             # 1~6번째 인자 (레지스터)
mov    $2, %esi
mov    $3, %edx
mov    $4, %ecx
mov    $5, %r8d
mov    $6, %r9d
call   foo                  # return addr push + jump

# ===== [CALLER] 호출 후 =====
add    $8, %rsp             # 스택 인자 정리
pop    %r10                 # caller-saved 복원
                            # rax = 반환값 사용

foo:
# ===== [CALLEE] PROLOGUE =====
push   %rbp                 # 이전 rbp 저장
mov    %rsp, %rbp           # rbp = 새 프레임 기준점
push   %rbx                 # callee-saved 저장 → -0x8(%rbp)
sub    $0x18, %rsp          # 지역변수 공간 (rsp 16바이트 정렬 유지)

# ----- 본문 -----
mov    %edi, -0xc(%rbp)     # 1번째 인자를 지역변수에 저장
mov    0x10(%rbp), %ebx     # 7번째 인자(스택) 읽기, rbx 사용
add    -0xc(%rbp), %ebx
mov    %ebx, %eax           # 반환값 = rax

# ===== [CALLEE] EPILOGUE =====
mov    -0x8(%rbp), %rbx     # callee-saved 복원 (rbp 기준 오프셋)
leave                       # rsp = rbp; pop rbp
ret                         # return addr pop + jump
```

foo 실행 중 프레임 (위가 높은 주소):

```
  [ r10 (caller가 저장) ]
  [ 7번째 인자 = 7      ]   16(%rbp)
  [ return addr         ]    8(%rbp)
  [ 저장된 rbp          ]    (%rbp)    ← rbp
  [ 저장된 rbx          ]   -8(%rbp)
  [ 지역변수            ]  -0xc(%rbp) ...
                                        ← rsp
```

실행 순서: caller push → `call` → PROLOGUE → 본문 → EPILOGUE(`leave`, `ret`) → caller 정리(`add`, `pop`). pop은 항상 push의 역순이다.
