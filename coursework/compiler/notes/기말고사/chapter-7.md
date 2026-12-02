# Chapter 7: Code Generation - 2

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

*2026 Fall, Hunjun Lee*

슬라이드 우측 하단 쪽번호가 PDF 페이지 순서와 같다. 이 강의는 데이터 배치가 끝났다고 가정하고, **식(expression)을 실제 코드로 생성하는 방법**을 다룬다 — Stack Machine 모델, accumulator 최적화, MIPS로의 변환, `cgen` 템플릿(덧셈/뺄셈/분기/함수), 임시 변수 개수 NT, 그리고 IR(Intermediate Representation).

## 1. 컴파일러 전체 구조에서의 위치 *(p.2)*

- Source Code → **Front end**(Lexical Analysis(Scanner) → Syntax Analysis(Parser) → Semantic Analysis) → Code Generation-1 / Control·DataFlow Analysis / Optimization (**Machine Independent**) → **Code Generation-2** (**Machine Dependent**, back end) → Assembly Code
- 전 과정에서 **Context & Symbol Table & CFG**와 상호작용

## 2. 복습: ISA와 Storage Class Selection *(p.3~4)*

- **ISA: 컴파일러가 아는 것** *(p.3)*: "소프트웨어 관점"에서 CPU = **compute units + register file + memory**
  - Compute Units: 어떤 종류의 연산이 가능한가 (Add / Sub …)
  - Register File: 빠른 접근, 제한된 용량 (Load / Store 대상)
  - Memory: 느린 접근, 큰 용량. Low Addr 쪽에 Code(Instructions), High Addr 쪽에 Data
- **Storage Class Selection Problem** *(p.4)*: 데이터를 어디에 둘지(register file vs. memory) 결정
  - Standard approach
    - Globals / Statics → memory
    - Locals: Composite types(struct, array 등) → memory / 나머지 → **Virtual register** (이후 강의에서 mapping)
  - All memory approach: 모든 변수를 memory에 둔다

## 3. Code Generation Challenge *(p.5)*

- 식의 값을 **어디에 저장할 것인가**가 문제

```c
int x;
int y;
x = 3; y = 2;
z = x + y;
```

- 더 복잡한 예

```c
(x + y) + z;
x = func(1+2, 3);
if ((x + z) == 3) { return 3; } else { return func(3); }
```

## 4. Stack Machine *(p.6~9)*

### 4-1. 기본 모델 *(p.6)*

- 질문: stack에 대한 데이터 배치가 끝난 뒤, 식에 대한 코드를 어떻게 생성할까?
  - 가정: 런타임에 **모든 데이터는 stack에 저장**된다
- 명령어 형태 `r = F(a1, …, an)`
  1. stack에서 operand n개를 pop
  2. operand로 연산 F 수행
  3. 결과 r을 stack에 push

### 4-2. 예시: 7 + 5 *(p.7)*

- 명령어 2개: `push i`(정수 i를 stack에 push), `add`(정수 두 개를 더함)

```
push 7      stack: 7
push 5      stack: 5, 7
add         stack: 12
```

### 4-3. 특징 *(p.8)*

- operand와 결과의 위치를 명시하지 않는다 — 항상 **stack의 top**에 있음
- register machine에 비해 **프로그램이 compact**하다
  - `add r1, r2, r3` 대신 `add`
  - 대표적 사용 예: **Java bytecode**

### 4-4. 단점: 메모리 접근 *(p.9)*

- 순수 stack machine에서 `add` 하나에 **메모리 연산 3번** 필요 (read 2번 + write 1번) → 느리다

```
// 0x100: 7, 0x104: 5  →  0x100: 12
load  $1, 0x100
load  $2, 0x104
add   $3, $1, $2
store $3, 0x100
```

## 5. Register File 활용: Accumulator *(p.10~13)*

### 5-1. 아이디어 *(p.10)*

- stack의 **top을 register에 유지**한다 (register가 더 빠름)
- `add`가 데이터를 **accumulate**하게 만든다 → `add`에 **메모리 접근 1번**만 필요

```
acc <- acc + top_of_stack
```

### 5-2. 예시: 7 + 5 *(p.11)*

- 명령어 4개
  - `acc <- i`: 정수 i를 acc register에 대입
  - `push acc`: acc 값을 stack에 push
  - `pop`: stack top을 pop
  - `add`: stack top의 데이터를 acc에 누적

| Step | Code | Acc | Stack |
|---|---|---|---|
| #1 | `acc <- 7` | 7 | (empty) |
| #2 | `push acc`, `acc <- 5` | 5 | 7 |
| #3 | `add`, `pop` | 12 | (empty) |

### 5-3. 일반화 *(p.12)*

- `op(e1, e2, … en)`, e1~en은 식
  - 식을 계산한 결과는 **항상 accumulator에** 있다
  - 각 ei에 대해 ei를 계산하고 결과를 stack에 push
  - "op" 계산을 위해 stack에서 n-1개 값을 pop
  - **`op(e1, … en)` 실행 전후로 stack 상태가 같아야 한다**

### 5-4. Complex Example: 3 + (7 + 5) *(p.13)*

- e1: `3`, e2: `(7 + 5)`

| | Code | Acc | Stack |
|---|---|---|---|
| e1 | `acc <- 3` | 3 | `<init>` |
| | `push acc` | 3 | `3,<init>` |
| e2 | `acc <- 7` | 7 | `3,<init>` |
| e2 | `push acc` | 7 | `7,3,<init>` |
| e2 | `acc <- 5` | 5 | `7,3,<init>` |
| e2 | `add` | 12 | `7,3,<init>` |
| e2 | `pop` | 12 | `3,<init>` |
| | `add` | 15 | `3,<init>` |
| | `pop` | 15 | `<init>` |

## 6. MIPS로 Stack Machine 코드 생성 *(p.14~17)*

### 6-1. 전제 *(p.14)*

- stack은 메모리에 있고 **낮은 주소 방향으로 자란다**
- 특수 register 2개
  - accumulator → **`$a0`**
  - stack의 **다음 빈 위치** 주소 → **`$sp`**
    - stack top 데이터는 **`$sp + 4`** 로 접근

### 6-2. MIPS Architecture *(p.15)*

- 매우 단순한 RISC
  - 대부분 연산은 register를 operand·결과로 사용
  - 메모리 값은 load / store로 사용
  - 32개 register (각 32bit)
    - 이 예제에서는 `$sp`(stack), `$a0`(accumulator), `$t1`(연산용 임시 register) 사용
- **ISA**: 프로세서가 실행할 수 있는 machine-level instruction / **Microarchitecture**: 프로세서가 ISA를 어떻게 지원하는지

### 6-3. Example MIPS ISA *(p.16)*

| 명령어 | 의미 |
|---|---|
| `lw $1 offset($2)` | 주소 ($2 + offset)의 32bit word를 $1에 load |
| `add $1 $2 $3` | $1 = $2 + $3 |
| `sw $1 offset($2)` | $1의 32bit word를 주소 ($2 + offset)에 store |
| `addi $1 $2 imm` | $1 = $2 + imm |
| `li $1 imm` | $1 = imm |
| `mv $1 $2` | $1 = $2 |

### 6-4. 7 + 5를 MIPS로 변환 *(p.17)*

```
acc <- 7    li   $a0 7
push acc    sw   $a0 0($sp)
            addi $sp $sp -4
acc <- 5    li   $a0 5
add         lw   $t1 4($sp)
            add  $a0 $a0 $t1
pop         addi $sp $sp 4
```

## 7. Code Generation 일반화: cgen *(p.18~19)*

### 7-1. 대상 언어 *(p.18)*

- 정수와 정수 연산만 있는 언어의 CFG

```
decl_list ➔ decl; decl_list | decl
type      ➔ int | void
decl      ➔ type id(args) {e}
args      ➔ id, args | id
e         ➔ int | id
            | if (e1 == e2) {e3} else {e4}
            | e1 + e2 | e1 – e2
            | id(e1, e2, …, en)
```

### 7-2. cgen 규칙 *(p.19)*

- 각 식 e에 대해 생성되는 MIPS 코드는
  - e의 값을 **`$a0`에 계산**하고
  - **`$sp`와 stack 내용을 보존**한다
- **`cgen(e)`**: 식 e에 대한 코드를 생성하는 함수
- 상수: 값을 복사

```
cgen(i) = li $a0 i
```

## 8. Add / Sub 코드 생성 *(p.20~23)*

### 8-1. cgen(e1 + e2) *(p.20)*

```
cgen(e1 + e2) =
    cgen(e1)          // e1 code gen
    sw $a0 0($sp)     // Store Acc to the Stack
    addi $sp $sp -4
    cgen(e2)          // e2 code gen
    lw $t1 4($sp)     // load the e1 result to temp
    add $a0 $t1 $a0   // add
    addi $sp $sp 4    // pop the stack
```

### 8-2. Class Exercise: cgen(e1 – e2) *(p.21)*

- 새 ISA `sub $1 $2 $3` 사용 가능

```
cgen(e1 - e2) =
    cgen(e1)          // e1 code gen
    sw $a0 0($sp)     // Store Acc to the Stack
    addi $sp $sp -4
    cgen(e2)          // e2 code gen
    lw $t1 4($sp)     // load the e1 result to temp
    sub $a0 $t1 $a0   // sub
    addi $sp $sp 4    // pop the stack
```

### 8-3. 템플릿 구조와 재귀성 *(p.22)*

- 연산의 코드 생성 = 하위 식 코드 생성 **전/후에 "미리 정해진" 명령어를 끼운 템플릿**

```
cgen(e1 + e2) =
    cgen(e1)
    // Do Sth After cgen(e1)
    cgen(e2)
    // Do Sth After cgen(e2)
```

- Stack machine 코드 생성은 **재귀적** — (최소한 식에 대해서는) **AST의 recursive descent**로 작성 가능

### 8-4. Optimizing Code Generation? *(p.23)*

- stack 대신 register `$t1`에 operand를 임시 저장하면?

```
cgen(e1 + e2) =
    cgen(e1)
    mv $t1 $a0
    cgen(e2)
    add $a0 $t1 $a0
```

- **Is this correct? Consider 1 + (2 + 3)**
  - (슬라이드엔 답이 없음) 틀리다: `cgen(2 + 3)` 내부에서도 `mv $t1 $a0`로 `$t1`을 2로 덮어써서 바깥 e1 값(1)이 사라진다 → 마지막 add가 1 + 5 = 6이 아니라 2 + 5 = 7을 계산. 중첩된 식마다 저장 공간이 따로 필요하므로 register 하나로는 안 됨

## 9. Branch 코드 생성 *(p.24)*

- 추가 MIPS 명령어
  - `beq $1 $2 label`: $1 == $2면 label로 branch
  - `b label`: label로 무조건 jump

```
cgen(if (e1 == e2) {e3} else {e4}) =
    cgen(e1)
    sw $a0 0($sp)
    addi $sp $sp -4
    cgen(e2)
    lw $t1 4($sp)       // e1 to $t1
    addi $sp $sp 4
    beq $a0 $t1 true_branch
false_branch:
    cgen(e4)
    b end_if
    …
true_branch:
    cgen(e3)
end_if:
    …
```

## 10. Function 코드 생성 *(p.25~31)*

### 10-1. 단순한 AR 레이아웃 *(p.25)*

- 함수 호출/정의의 코드 생성은 **AR 레이아웃에 의존**
- 아주 단순한 AR 포맷
  - 결과는 항상 accumulator에 → AR에 결과를 저장할 필요 없음 (register 사용)
  - AR은 parameter를 가진다: `f(x1, …, xn)`이면 x1~xn을 stack에 push

### 10-2. AR에 필요한 것 *(p.26)*

- stack machine은 함수 호출 **전후로 `$sp`가 같음을 보장** → AR에 명시적 **control link가 필요 없다**
- AR에 **return address는 필요**
- 현재 activation을 가리키는 포인터가 유용 → register **`$fp`(frame pointer)** 에 둔다

### 10-3. f(x, y)의 AR *(p.27)*

```
       Caller AR
       ─────────────
       old $fp        ┐
       y              │
       x              │ AR for f
$fp →  Return Addr    │
       Local Variables┘
$sp →
```

### 10-4. 함수 호출용 ISA *(p.28)*

- **calling sequence**: 함수 호출을 준비하는 (caller와 callee 양쪽의) 명령어들
- `jal label`: label로 jump하고 **다음 주소를 `$ra`에 저장**
  - 어떤 아키텍처는 "call" 명령어가 return address를 stack에 저장
- `jr $1`: register $1에 든 주소로 jump

### 10-5. Caller 측 *(p.29)*

- frame pointer를 stack에 저장
- 실제 parameter를 **역순으로** 저장
- return address를 `$ra`에 저장 (`jal`)
- AR 크기는 (현재) **4*n + 4 bytes**

```
// caller side
cgen(f(e1, …, en) {e}) =
    sw $fp 0($sp)
    addi $sp $sp -4
    cgen(en)
    sw $a0 0($sp)
    addi $sp $sp -4
    cgen(en-1)
    …
    cgen(e1)
    sw $a0 0($sp)
    addi $sp $sp -4
    jal f_entry
```

### 10-6. Callee 측 *(p.30)*

- frame pointer가 frame의 top을 가리키게 함 (`mv $fp $sp`)
- callee가 return address 저장
- `cgen(e)` 후 return address와 frame pointer를 load
- stack pointer를 **z(AR 전체 크기)** 만큼 증가
  - **z = 4*n + 4 bytes (caller) + 4 bytes (callee)**

```
// callee side
cgen(f(e1, …, en) {e}) =
f_entry:
    mv $fp $sp
    sw $ra 0($sp)
    addi $sp $sp -4
    cgen(e)
    lw $ra 4($sp)
    addi $sp $sp z
    lw $fp 0($sp)
    jr $ra
```

### 10-7. Referencing Variables *(p.31)*

- `$sp`는 명령어 실행에 따라 동적으로 변함 → `$sp`로 parameter를 참조하기 어렵다
- 그래서 **`$fp`로 indexing**하는 게 합리적
  - `lw $x 4($fp)`
  - `lw $y 8($fp)`
- (그림: f(x, y)의 AR — Caller AR / old $fp / y / x / $fp → Return Addr / Local Variables, `$sp`는 Local Variables 아래에서 움직임)

## 11. Class Exercise: sumto 함수 *(p.32, p.35)*

- callee 측만 고려해서 코드 생성 *(p.32)*

```c
cgen(int sumto(x) {
      if (x==0) return 0;
      else return x + sumto(x-1);})
```

- 정답 *(p.35)*

```
sumto_entry:
    mv $fp $sp
    sw $ra 0($sp)
    addi $sp $sp -4
    // subexp if(x == 0)
    lw $a0 4($fp)
    sw $a0 0($sp)
    addi $sp $sp -4 // recall 7+5
    li $a0 0
    lw $t1 4($sp)
    addi $sp $sp 4
    beq $a0 $t1 true1
false1: // x + sum(x-1)
    // subexp x
    lw $a0 4($fp)
    sw $a0 0($sp)
    addi $sp $sp -4
    // cgen(sum(x-1))
    sw $fp 0($sp)
    addi $sp $sp -4
    // cgen(x-1)
    lw $a0 4($fp)
    sw $a0 0($sp)
    addi $sp $sp -4
    li $a0 1
    lw $t1 4($sp)
    sub $a0 $t1 $a0
    addi $sp $sp 4
    sw $a0 0($sp)
    addi $sp $sp -4
    jal sumto_entry
    lw $t1 4($sp)
    add $a0 $t1 $a0
    addi $sp $sp 4
    b end_if1
true1:
    li $a0 0
end_if1: …
```

## 12. 일반적인 호출 규약: Push / Pop *(p.33~34)*

- stack 레이아웃 (위 → 아래): Params / Reg1 / Reg2 / Return Addr / Prev FP / Reg3 / Reg4 / Local Variables
- **Pushing Values on the Stack** *(p.33)*
  - **Code before call instruction**
    - 각 실제 parameter push
    - **caller-saved registers** push
    - return address(현재 PC) push 후 callee 코드로 jump
  - **Prologue** = 함수 진입 시 코드
    - dynamic link(즉 FP) push
    - **옛 stack pointer가 새 frame pointer**가 됨
    - **callee-saved registers** push
    - local variables push
- **Popping Values on the Stack** *(p.34)*
  - **Epilogue** = return 명령어에서의 코드
    - callee-saved registers pop(복원)
    - return value를 적절한 위치에 저장
    - 옛 stack pointer 복원 (callee frame pop)
    - 옛 frame pointer pop
    - return address pop 후 그 주소로 jump
  - **Code after call**
    - caller-saved registers pop(복원)
    - return value 사용

## 13. Temporary Variables *(p.36~40)*

### 13-1. 개념 *(p.36)*

- AR에 저장해야 하는 중간(intermediate) 변수가 많다
  - 컴파일러는 이 변수들의 stack 내 **고정 위치를 정적으로 할당**해야 한다
- 왼쪽 원본 코드가 오른쪽처럼 임시 변수를 쓰는 형태로 풀린다 (슬라이드 그대로 — temp1 자리를 재사용)

```c
int fib (x) {
    if (x == 1) {return 0;}
    else if (x == 2) {return 1;}
    else {return fib(x-1) + fib(x-2);}
}
```

```c
int fib (x) {
    if (x == 1) {return 0;}
    else if (x == 2) {return 1;}
    else {
        int temp1 = x – 1;
        int temp2 = fib(temp1);
        int temp1 = x – 2;
        int temp1 = fib(temp1);
        int temp1 = temp1 + temp2;
        return temp1;}
}
```

### 13-2. NT 함수 *(p.37~38)*

- **NT(e)**: 식 e를 계산할 때 필요한 임시 변수 개수 *(p.37)*
  - 템플릿을 정적으로 할당하기 위해 임시 변수의 **최대 개수**를 계산
- `NT(e1 + e2) = max(NT(e1), NT(e2) + 1)`
  - e1의 임시 변수 공간을 e2의 임시 변수가 **재사용**한다 (+1은 e2 계산 동안 보관하는 e1 결과)
- 대표 규칙 *(p.38)*
  - `NT(e1 + e2) = max(NT(e1), NT(e2) + 1)`
  - `NT(e1 - e2) = max(NT(e1), NT(e2) + 1)`
  - `NT(if (e1 == e2) {e3} else {e4}) = max(NT(e1), NT(e2) + 1, NT(e3), NT(e4))`
  - `NT(func(e1, …, en)) = max(NT(e1), …, NT(en))`
    - e1~en의 결과는 현재 AR이 아니라 **다음 AR**(호출되는 함수의 AR)에 저장되기 때문
  - `NT(NUM) = 0`
  - `NT(id) = 0`

### 13-3. Class Exercise: fib의 NT *(p.39~40)*

```c
int fib (x) {
    if (x == 1) return 0;
    else if (x == 2) return 1;
    else return fib( x – 1 ) + fib( x – 2 );
}
```

- 정답 *(p.40)* — 각 부분식 위에 NT 표기
  - `x == 1` → 1 (`x`: 0, `1`: 0), `return 0` → 0
  - `x == 2` → 1 (`x`: 0, `2`: 0), `return 1` → 0
  - `x – 1` → 1 (`x`: 0, `1`: 0), `fib(x – 1)` → 1
  - `x – 2` → 1 (`x`: 0, `2`: 0), `fib(x – 2)` → 1
  - `fib(x – 1) + fib(x – 2)` → max(1, 1 + 1) = **2**
  - 따라서 함수 전체 NT = **2**

## 14. NT를 이용한 코드 생성 *(p.41~43)*

### 14-1. cgen(e, nt) *(p.41)*

- 코드 생성 시 각 지점에서 사용 중인 임시 변수 수를 활용
- cgen에 인자 추가: **`cgen(e, nt)`** — e는 대상 식, nt는 **다음 사용 가능한 임시 영역의 위치**
- 임시 영역은 **작고 고정 크기인 stack**처럼 사용됨
  - 임시 변수를 위한 stack pointer 증감 계산이 전부 **컴파일 타임**에 이뤄진다 (런타임 아님)

### 14-2. 비교 *(p.42)*

```
cgen(e1 + e2) =              cgen(e1 + e2, nt) =
    cgen(e1)                     cgen(e1, nt)
    sw $a0 0($sp)                sw $a0 nt($fp)
    addi $sp $sp -4              cgen(e2, nt + 4)
    cgen(e2)                     lw $t1 nt($fp)
    lw $t1 4($sp)                add $a0 $t1 $a0
    add $a0 $t1 $a0
    addi $sp $sp 4
```

- `$sp` 조작(`addi`)이 사라지고 `$fp` 기준 고정 offset으로 접근

### 14-3. 동작 그림 (NT(e1 + e2) == 5 가정) *(p.43)*

```
cgen(e1 + e2, nt) =
  ① cgen(e1, nt)
  ② sw $a0 nt($fp)
  ③ cgen(e2, nt + 4)
     lw $t1 nt($fp)
     add $a0 $t1 $a0
```

| 위치 | ① cgen(e1, nt) 후 | ② sw 후 | ③ cgen(e2, nt+4) 중 |
|---|---|---|---|
| | Local Variables | Local Variables | Local Variables |
| nt | t1 (e1) | **e1 result** | e1 result |
| nt+1 | t2 (e1) | t2 (e1) | t1 (e2) |
| | t3 (e1) | t3 (e1) | t2 (e2) |
| | (미사용) | (미사용) | t3 (e2) |
| | (미사용) | (미사용) | t4 (e2) |

- ① e1은 nt부터 임시 영역 사용 → ② e1 결과를 nt 자리에 저장(e1의 임시 변수 자리 덮어씀) → ③ e2는 nt+1부터 임시 영역 사용(e1이 쓰던 자리 재사용). 전체 5칸이면 충분 (sp는 임시 영역 끝에 고정)

## 15. Intermediate Representation (IR) *(p.44~45)*

- **IR**: 컴파일러의 내부 표현 *(p.44)*
  - **언어 독립적·기계 독립적 최적화**를 가능하게 함
  - IR 없이: 언어(C, Fortran, Go)마다 Frontend + Optimizer를 따로 두고 각 타깃(ARM, Intel, RISCV)으로 연결
  - IR 사용: 각 언어 Frontend → **공통 IR** → **하나의 Optimizer** → 각 타깃(ARM, Intel, RISCV)
- 실제 예시 *(p.45)*
  - **ONNX**: Caffe2, PyTorch, TensorFlow, Keras, mxnet, Microsoft CNTK 등이 `export to onnx` → ONNX → ONNX Runtime 및 각 프레임워크로 `load from onnx` (Interoperability)
  - **TVM 스택**: 여러 프레임워크 → High-Level Differentiable IR → Tensor Expression and Optimization Search Space → LLVM/CUDA/Metal(CPU, GPU, 모바일 등) 또는 VTA(Edge FPGA, Cloud FPGA, ASIC). 옆에서 **AutoTVM**이 Device Fleet와 함께 최적화 루프를 돈다

## 16. High-Level Assembly *(p.46~47)*

- 이 수업에서는 high-level assembly를 IR 예시로 사용 *(p.46)*
  - register 이름을 쓰지만 **개수는 무제한**
  - assembly처럼 제어 구조 사용: **명시적 jump와 label**
  - opcode를 쓰지만 일부는 더 고수준 (예: Push는 여러 assembly 명령어로 번역됨)
- 각 명령어는 **three-address code** *(p.47)*
  - `x := y op z` (binary op)
  - `x := op y` (unary op)
  - y, z는 register 또는 상수
- 복잡한 연산은 여러 단순 연산으로 분해: `k = x + (y * z)` →

```
t := y * z
k := x + t
```

## 17. IR의 코드 생성: igen *(p.48)*

- **`igen(e, t)`**: e의 값을 register t에 계산하는 코드 (stack machine의 cgen과 같은 개념)

```
igen(e1 + e2, t) =
    // t1 and t2 are fresh reg
    igen(e1, t1)
    igen(e2, t2)
    t := t1 + t2
```

- register가 무제한이라 **간단하다**

---

## 핵심 요약

- **Stack machine**은 operand와 결과를 항상 stack top에 두는 단순한 코드 생성 모델이고, top을 **accumulator** register에 유지하면 메모리 접근을 줄일 수 있다
- MIPS 구현에서 accumulator는 `$a0`, stack은 `$sp`(낮은 주소로 성장, top은 `4($sp)`)이며, **`cgen(e)`** 는 e의 값을 `$a0`에 계산하고 `$sp`·stack을 보존하는 재귀적 템플릿이다
- 함수 호출: caller가 old `$fp`와 인자(역순)를 push하고 `jal`, callee가 `$fp ← $sp`, `$ra` 저장 → 본문 → `$ra` 복원, `$sp += z(=4n+8)`, `$fp` 복원, `jr $ra`. 변수는 `$fp` 기준 offset으로 참조
- **NT(e)** 로 필요한 임시 변수 최대 개수를 계산해 AR에 정적으로 할당하면, `cgen(e, nt)`로 `$sp` 조작 없이 `nt($fp)` 고정 위치를 쓸 수 있다
- **IR**은 언어·기계 독립 최적화를 위한 내부 표현이며, 수업에서는 무제한 register의 three-address code(high-level assembly)와 `igen(e, t)`를 사용한다

---

## 수업에서 다룬 섹션 (2026-12-02)

1. 컴파일러 전체 구조에서의 위치, ISA·Storage Class Selection 복습
2. Code Generation Challenge
3. Stack Machine
4. Accumulator
5. MIPS로 Stack Machine 코드 생성
6. cgen 일반화
7. Add / Sub 코드 생성 (잘못된 최적화 포함)
8. Branch 코드 생성
9. Function 코드 생성 (AR, Caller, Callee, 변수 참조)
10. Class Exercise: sumto
11. 일반적인 호출 규약: Push / Pop
12. Temporary Variables와 NT
13. NT를 이용한 코드 생성
14. IR
15. High-Level Assembly
16. igen
