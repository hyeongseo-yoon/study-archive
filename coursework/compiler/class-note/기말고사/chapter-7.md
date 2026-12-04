# Chapter 7: Code Generation - 2 — 수업노트

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

*수업일: 2026-12-02 / 대응 정리노트: `notes/기말고사/chapter-7.md`*

**목표**: `1 + (2 + 3)` 같은 식, if문, 재귀 함수를 MIPS 코드로 직접 변환할 수 있게 된다.

**전체 흐름**
```
식을 계산하려면 중간 결과를 어딘가 보관해야 한다
  → stack에 보관 (stack machine)
  → top은 register($a0)에 두자 (accumulator)
  → MIPS로 옮긴 규칙 = cgen (+, -, if, 함수 호출 템플릿)
  → push/pop마다 $sp를 움직이는 게 아깝다 → NT
  → 언어·기계 독립적으로 → IR, igen
```

## 0. 선수 개념

- **push**: stack이 낮은 주소로 자랄 때 4byte를 push하면 `SP = SP - 4`. pop해도 값은 그대로 남고 SP 위치만 바뀐다.
- **load**: 메모리의 값을 register로 읽어오는 것. **store**: register의 값을 메모리에 쓰는 것. 연산은 register끼리만 한다.
- `a = b + c` (전부 메모리): load `b`, load `c`, add, store `a`. 데이터 메모리 접근 **3번**, 명령어 4개. `a`는 읽을 필요가 없다.
- **return address**: `g`의 기계어는 메모리에 한 벌만 있다. 돌아갈 곳을 고정 주소로 박으면 여러 호출 지점 중 한 곳으로만 돌아간다. 그래서 호출할 때마다 호출하는 쪽이 남겨야 한다. (`g`가 다른 함수를 호출하는지와는 상관없다)
  ```c
  int g() { return 1; }

  int main() {
      int x = g();          // (A)
      int y = g();          // (B)
      return x + y;
  }
  ```
- **FP**: SP 위치는 계속 변하지만 FP는 함수 실행 중 고정이라 변수 접근 기준으로 쓴다.
- `1 + (2 + 3)`: `2 + 3`을 먼저 계산하고 `1`을 더한다.

## 1. 컴파일러 전체 구조에서의 위치, 복습 *(p.2~4)*

**Code Generation**: 분석이 끝난 프로그램을 실제 기계의 명령어(assembly)로 바꾸는 단계.

```
Source → [Front end: Lexical → Syntax → Semantic]
       → [Code Gen-1 / 분석 / Optimization]   machine independent
       → [Code Gen-2]                          machine dependent  ← 이번 챕터
       → Assembly
```

6장이 "데이터를 어디에 둘까"였다면, 7장은 **배치가 끝났다고 치고 식을 어떤 명령어로 바꿀까**.

`y = x + 7;`

| 챕터 | 질문 | 정하는 것 |
|---|---|---|
| 6장 | 데이터를 어디에 둘까 | `x`, `y`의 위치 (`fp` 기준 offset, global이면 static 영역의 고정 주소) |
| 7장 | 어떤 명령어로 바꿀까 | `x` load → push → `acc <- 7` → add → pop → `y`에 store |

**ISA**: 소프트웨어(컴파일러)가 볼 수 있는 CPU의 명세. *(p.3)*
- Compute units: 가능한 연산 종류 (add, sub …)
- Register file: 빠르고 작음
- Memory: 느리고 큼 (낮은 주소에 code, 높은 주소에 data)

**Storage Class Selection**: 각 데이터를 register와 memory 중 어디에 둘지 정하는 문제. *(p.4)*
- 표준 방식: global/static → memory, 지역변수 중 struct·array → memory, 나머지 → **virtual register** (실제 register 배정은 나중에)
- All-memory 방식: 전부 memory

## 2. Code Generation Challenge *(p.5)*

문제는 **식의 중간 결과를 어디에 둘 것인가**.

```c
z = x + y;                                   // 단순
(x + y) + z;                                 // x + y 결과를 잠깐 둘 곳이 필요
x = func(1+2, 3);                            // 인자 계산 결과는?
if ((x + z) == 3) return 3; else return func(3);
```

식은 얼마든지 깊게 중첩되니까, 어떤 식이 와도 통하는 **기계적인 규칙**이 있어야 한다.

## 3. Stack Machine *(p.6~9)*

**Stack machine**: 모든 연산이 stack top에서 operand를 꺼내 쓰고 결과를 다시 stack에 넣는 실행 모델.

명령 `r = F(a1, …, an)`의 실행 *(p.6, 모든 데이터가 stack에 있다고 가정)*
1. operand n개를 pop
2. F 수행
3. 결과 r을 push

`7 + 5` *(p.7)*
```
push 7      stack: 7
push 5      stack: 5, 7      (왼쪽이 top)
add         stack: 12
```

**AST → 추상 명령어**: AST를 post-order(왼쪽 → 오른쪽 → 자기 자신)로 방문하면서 숫자 노드는 `push n`, `+` 노드는 `add`를 만든다.

```
    +
   / \
  7   5
```

| 방문 순서 | AST 노드 | 코드 | stack (왼쪽이 top) |
|---|---|---|---|
| 1 | `7` | `push 7` | 7 |
| 2 | `5` | `push 5` | 5, 7 |
| 3 | `+` | `add` | 12 |

**특징** *(p.8)*
- `add`에 operand나 결과 위치를 안 적는다. **항상 stack top**이니까.
- `add r1, r2, r3`를 쓰는 register machine보다 프로그램이 compact하다.
- 대표 예: Java bytecode
- 메모리 접근이 5번 일어남(push 3 + pop 2)

**단점** *(p.9)*: stack은 메모리에 있어서 `add` 한 번에 **메모리 접근 3번**(read 2 + write 1)이 필요하다.

```
// 0x100: 7, 0x104: 5  →  0x100: 12 // add 부분을 어셈블리로 보면
load  $1, 0x100      // operand 7 pop (메모리 read)
load  $2, 0x104      // operand 5 pop (메모리 read)
add   $3, $1, $2     // 덧셈 (register끼리, 메모리 접근 없음)
store $3, 0x100      // 결과 12 push (메모리 write)
```

### 연습: `(4 + 6) + (1 + 2)`

```
push 4      stack: 4
push 6      stack: 6, 4
add         stack: 10
push 1      stack: 1, 10
push 2      stack: 2, 1, 10
add         stack: 3, 10
add         stack: 13
```
최대 3개. 중간 결과 `10`은 오른쪽 식을 계산하는 동안 **계속 어딘가에 보관돼야** 한다.

## 4. Accumulator *(p.10~13)*

**Accumulator**: 방금 계산한 식의 값을 항상 담아 두는 지정 register. (상수도 하나의 식: `acc <- 7`)
--> 스택 머신과 함께 사용했을 때 메모리 접근을 줄일 수 있음.

- 어떤 식이든 계산이 끝나면 결과는 acc에 있음
- 다음 식을 계산하면 덮어써지므로, 나중에 쓸 값은 stack에 push해 보관

stack의 top을 register에 올려두는 아이디어 *(p.10)*.

```
acc <- acc + top_of_stack      // 메모리 접근 1번 (3번 → 1번)
```

명령어 4개 *(p.11)*

| 명령 | 의미 |
|---|---|
| `acc <- i` | 정수 i를 acc에 대입 (i는 정수 하나) |
| `push acc` | acc 값을 stack에 push |
| `add` | stack top 값을 acc에 더함 (stack은 그대로) |
| `pop` | stack top 제거 |

`7 + 5`

| 코드 | acc | stack |
|---|---|---|
| `acc <- 7` | 7 | (비어 있음) |
| `push acc` | 7 | 7 |
| `acc <- 5` | 5 | 7 |
| `add` | 12 | 7 |
| `pop` | 12 | (비어 있음) |

**일반화** *(p.12)*: `op(e1, …, en)`
- 어떤 식이든 계산이 끝나면 **결과는 acc에** 있다
- e1부터 차례로 계산하면서 결과를 stack에 push해 보관한다 (마지막 en의 결과는 acc에 그대로 둬도 됨)
- op를 수행하고 보관했던 n-1개를 pop한다
- **식을 계산하기 전과 후의 stack은 똑같아야 한다**

### 연습: `3 + (7 + 5)` *(p.13)*

| 코드 | acc | stack |
|---|---|---|
| `acc <- 3` | 3 | 비어 있음 |
| `push acc` | 3 | 3 |
| `acc <- 7` | 7 | 3 |
| `push acc` | 7 | 7, 3 |
| `acc <- 5` | 5 | 7, 3 |
| `add` | 12 | 7, 3 |
| `pop` | 12 | 3 |
| `add` | 15 | 3 |
| `pop` | 15 | 비어 있음 |

- `7 + 5`도 하나의 `op(e1, e2)`라서 같은 규칙을 한 번 더 적용한다 (`acc <- 7 + 5`는 불가).
- 안쪽 식이 끝나면 `pop`까지 해서 stack을 `3`만 있던 상태로 돌려놓고, 그다음 바깥 `add`를 한다. `add`는 top을 읽기만 하고 지우지 않는다.

## 보충 (AST 관점)

`+` 하나가 하는 일: 왼쪽 계산 → `push acc` → 오른쪽 계산 → `add` → `pop`

`3 + (4 + 5)`

| 바깥 `+` | 안쪽 `+` | 코드 | acc | stack |
|---|---|---|---|---|
| 왼쪽 계산 | | `acc <- 3` | 3 | |
| push | | `push acc` | 3 | 3 |
| 오른쪽 계산 | 왼쪽 계산 | `acc <- 4` | 4 | 3 |
| 〃 | push | `push acc` | 4 | 4, 3 |
| 〃 | 오른쪽 계산 | `acc <- 5` | 5 | 4, 3 |
| 〃 | add | `add` | 9 | 4, 3 |
| 〃 | pop | `pop` | 9 | 3 |
| add | | `add` | 12 | 3 |
| pop | | `pop` | 12 | |

## 5. MIPS로 변환 *(p.14~17)*

**MIPS**: register끼리 연산하고 메모리는 load/store로만 접근하는 단순한 RISC 구조. 32bit register 32개. *(p.15)*

**ISA**는 프로세서가 실행할 수 있는 machine-level instruction, **Microarchitecture**는 프로세서가 ISA를 어떻게 지원하는지. *(p.15)*

**약속** *(p.14)*

| 역할 | register |
|---|---|
| accumulator | `$a0` |
| stack pointer | `$sp` |
| 연산용 임시 register | `$t1` |

- stack은 메모리에 있고 **낮은 주소 방향**으로 자란다.
- `$sp`는 **다음에 쓸 빈 칸**의 주소를 가리킨다.

**명령어** *(p.16)*

| 명령어 | 의미 |
|---|---|
| `lw $1 offset($2)` | 주소 `$2 + offset`의 word를 `$1`에 load |
| `sw $1 offset($2)` | `$1`의 word를 주소 `$2 + offset`에 store |
| `add $1 $2 $3` | `$1 = $2 + $3` |
| `addi $1 $2 imm` | `$1 = $2 + imm` |
| `li $1 imm` | `$1 = imm` |
| `mv $1 $2` | `$1 = $2` |

`7 + 5` 변환 *(p.17)*

```
acc <- 7      li   $a0 7
push acc      sw   $a0 0($sp)
              addi $sp $sp -4
acc <- 5      li   $a0 5
add           lw   $t1 4($sp)
              add  $a0 $a0 $t1
pop           addi $sp $sp 4
```

- `push` = 빈 칸에 쓰고(`sw`) `$sp`를 내림
- `add` = top을 `$t1`로 가져와서(`lw`) `$a0`에 더함
- `pop` = `$sp`만 올림. 값은 그대로 남는다.

push할 때 `0($sp)`에 썼는데 top을 `4($sp)`로 읽는 이유: push한 뒤 `$sp`가 한 칸 내려갔으니 방금 쓴 값은 `$sp`보다 **한 칸 위(주소 +4)** 에 있다.

```
주소 높음   | 7    |  <- 4($sp)  = stack top
주소 낮음   | 빈칸 |  <- $sp
```

## 6. cgen 일반화 *(p.18~19)*

**cgen(e)**: 식 `e`를 받아서 그 값을 계산하는 MIPS 코드를 만들어 내는 함수.
 ->문법이 **식의 형태**를 `e`로 정의하고, `cgen`은 그 형태에 맞는 **실제 식 하나를 AST 노드로** 받는다.

**cgen의 입력**: 소스 코드 글자가 아니라 parser가 만든 **AST의 노드**. `cgen(e1 + e2)`는 자식이 `e1`, `e2`인 `+` 노드를 받는다는 표기다.

`2 + 4 + 1` → `(2 + 4) + 1`

```
      +   <- cgen에 들어가는 root
     / \
    +   1
   / \
  2   4
```

- `cgen`의 재귀는 컴파일할 때 일어나고, 결과로는 명령어만 일렬로 남는다.

컴파일할 source 언어의 문법 *(p.18)*

```
decl_list → decl; decl_list | decl
type      → int | void
decl      → type id(args) {e}
args      → id, args | id
e         → int | id
          | if (e1 == e2) {e3} else {e4}
          | e1 + e2 | e1 - e2
          | id(e1, …, en)
```

**cgen이 만드는 코드가 지켜야 할 약속** *(p.19)*
1. `e`의 값을 **`$a0`에** 남긴다
2. **`$sp`와 stack 내용을 보존**한다

```
cgen(i) =
    li $a0 i
```

## 7. Add / Sub *(p.20~23)*

```
cgen(e1 + e2) =
    cgen(e1)            // $a0 = e1
    sw $a0 0($sp)       // e1 결과를 stack에 보관
    addi $sp $sp -4
    cgen(e2)            // $a0 = e2
    lw $t1 4($sp)       // e1 결과를 꺼냄
    add $a0 $t1 $a0
    addi $sp $sp 4      // pop
```

하위 식의 코드 **앞뒤에 정해진 명령어를 끼워 넣는 템플릿** *(p.22)*. `e1`, `e2`가 아무리 복잡해도 약속 두 개를 지키니까 그대로 조립된다. 그래서 **AST를 재귀적으로 내려가며** 코드를 만들 수 있다.

### cgen(e1 - e2) *(p.21)*

`sub $1 $2 $3` = `$1 = $2 - $3`

```
cgen(e1 - e2) =
    cgen(e1)            // $a0 = e1
    sw $a0 0($sp)       // e1 보관
    addi $sp $sp -4
    cgen(e2)            // $a0 = e2
    lw $t1 4($sp)       // $t1 = e1
    sub $a0 $t1 $a0     // $a0 = e1 - e2
    addi $sp $sp 4      // pop
```

**operand 순서**가 중요하다. `sub $a0 $a0 $t1`로 쓰면 `e2 - e1`이 된다.

### 잘못된 최적화 *(p.23)*

```
cgen(e1 + e2) =
    cgen(e1)
    mv $t1 $a0          // e1 결과를 $t1에 보관
    cgen(e2)
    add $a0 $t1 $a0
```

틀린 템플릿이다. `1 + (2 + 3)`:

| 코드 | `$a0` | `$t1` |
|---|---|---|
| `li $a0 1` | 1 | - |
| `mv $t1 $a0` (바깥 e1 보관) | 1 | 1 |
| `li $a0 2` | 2 | 1 |
| `mv $t1 $a0` (안쪽 e1 보관) | 2 | **2** |
| `li $a0 3` | 3 | 2 |
| `add $a0 $t1 $a0` (안쪽) | 5 | 2 |
| `add $a0 $t1 $a0` (바깥) | **7** | 2 |

정답은 6인데 7이 나온다. 안쪽 식이 `$t1`을 덮어써서 바깥 `e1`인 `1`이 사라졌다. 식이 중첩되면 **보관해야 할 중간 결과가 중첩 깊이만큼 쌓이는데** register는 하나뿐이다. stack은 push할 때마다 새 칸이 생겨서 안 겹친다.

## 8. Branch *(p.24)*

**Branch 코드 생성**: 조건을 계산한 뒤, 결과에 따라 then 코드나 else 코드 중 하나로 jump하게 만드는 템플릿.

| 명령어 | 의미 |
|---|---|
| `beq $1 $2 label` | `$1 == $2`면 label로 jump, 아니면 다음 줄로 |
| `b label` | 무조건 label로 jump |

```
cgen(if (e1 == e2) {e3} else {e4}) =
    cgen(e1)
    sw $a0 0($sp)           // e1 보관
    addi $sp $sp -4
    cgen(e2)                // $a0 = e2
    lw $t1 4($sp)           // $t1 = e1
    addi $sp $sp 4          // 비교 전에 pop
    beq $a0 $t1 true_branch
false_branch:
    cgen(e4)
    b end_if
true_branch:
    cgen(e3)
end_if:
```

- 앞부분은 `add`와 똑같이 `e1`을 보관하고 `e2`를 계산한다.
- `beq`가 실패하면 그냥 아래로 흐르니까 **else 코드(`e4`)가 먼저** 나온다.
- `e3`, `e4` 중 하나만 실행되고, 그 값이 `$a0`에 남는다.
- `b end_if`가 없으면 `e4` 실행 후 흘러내려가 **`e3`까지 실행**한다. `$a0`가 `e3` 값으로 덮여서 조건이 거짓인데도 then의 값이 나온다. label은 위치 표시일 뿐 흐름을 막지 않는다.

## 9. Function 코드 생성 *(p.25~31)*

**Calling sequence**: 함수 호출을 위해 caller와 callee가 나눠서 실행하는 정해진 명령어 순서. *(p.28)*

### AR 레이아웃 *(p.25~27)*

7장의 단순화 버전. 6장·11번의 일반형과는 push 순서와 AR 경계가 다름.

결과는 `$a0`로 돌려주니까 AR에 return value 칸은 없다. `f(x, y)`의 AR:

```
주소 높음    [ caller의 AR ]
             old $fp          caller가 push
             y                caller가 push
             x                caller가 push
   $fp ->    return address   callee가 저장
             (local / 임시 값)
   $sp ->    빈 칸
```

- 슬라이드: "함수 전후로 `$sp`가 같으니 **명시적 control link는 필요 없다**" *(p.26)*. 대신 caller의 `$fp`는 old `$fp` 칸에 저장해 둔다.
- return address는 필요하다. 현재 AR의 기준점으로 `$fp`를 쓴다.

### 호출 명령 *(p.28)*

| 명령어 | 의미 |
|---|---|
| `jal label` | label로 jump하고, **다음 명령어 주소를 `$ra`에 저장** |
| `jr $1` | `$1`에 든 주소로 jump |

### Caller *(p.29)*

```
sw $fp 0($sp)           // old $fp push
addi $sp $sp -4
cgen(en)                // 인자는 역순으로
sw $a0 0($sp)
addi $sp $sp -4
...
cgen(e1)
sw $a0 0($sp)
addi $sp $sp -4
jal f_entry             // 돌아올 주소 -> $ra
```

caller가 만드는 AR 크기는 (현재) `4*n + 4` byte.

### Callee *(p.30)*

```
f_entry:
    mv $fp $sp          // 새 frame 기준점
    sw $ra 0($sp)       // return address 저장
    addi $sp $sp -4
    cgen(e)             // 본문, 결과는 $a0
    lw $ra 4($sp)       // return address 복원
    addi $sp $sp z      // AR 통째로 제거
    lw $fp 0($sp)       // caller의 $fp 복원
    jr $ra
```

`z = 4*n + 8` (old `$fp` 4 + 인자 4n + return address 4)

### 변수 참조 *(p.31)*

`$sp`는 본문 실행 중에 계속 움직이니까 `$fp` 기준으로 읽는다.

```
lw $a0 4($fp)       // x
lw $a0 8($fp)       // y
```

인자를 역순으로 push한 덕분에 첫 번째 인자가 항상 `4($fp)`에 온다.

### `g(a, b, c)`의 경우

```
12($fp)    c
 8($fp)    b
 4($fp)    a
 0($fp)    return address
```

- n번째 인자는 `4*n($fp)`
- `z = old $fp 4 + 인자 12 + return address 4 = 20`
- `addi $sp $sp z`를 하고 나면 `$sp`가 **old `$fp`가 저장된 칸 자체**(호출 전에 빈 칸이던 자리)를 가리킨다. 그래서 `lw $fp 0($sp)`로 바로 읽는다.

## 10. 연습: sumto *(p.32, p.35)*

```c
int sumto(x) {
    if (x == 0) return 0;
    else return x + sumto(x-1);
}
```

```
sumto_entry:                    // [Callee 진입]
    mv $fp $sp
    sw $ra 0($sp)
    addi $sp $sp -4

    // [조건] x == 0
    lw $a0 4($fp)               // e1 = x
    sw $a0 0($sp)
    addi $sp $sp -4
    li $a0 0                    // e2 = 0
    lw $t1 4($sp)
    addi $sp $sp 4
    beq $a0 $t1 true1

false1:                         // [else] x + sumto(x-1)
    lw $a0 4($fp)               // + 의 e1 = x
    sw $a0 0($sp)
    addi $sp $sp -4

    sw $fp 0($sp)               // + 의 e2 = 호출: old $fp push
    addi $sp $sp -4
    lw $a0 4($fp)               // 인자 x-1 : x
    sw $a0 0($sp)
    addi $sp $sp -4
    li $a0 1                    //            1
    lw $t1 4($sp)
    sub $a0 $t1 $a0             //            x - 1
    addi $sp $sp 4
    sw $a0 0($sp)               // 인자 push
    addi $sp $sp -4
    jal sumto_entry             // 결과는 $a0

    lw $t1 4($sp)               // 보관해 둔 x
    add $a0 $t1 $a0             // x + sumto(x-1)
    addi $sp $sp 4
    b end_if1

true1:                          // [then]
    li $a0 0

end_if1:                        // [Callee 종료] 슬라이드는 "…"로 생략
    lw $ra 4($sp)
    addi $sp $sp 12             // z = 4*1 + 8
    lw $fp 0($sp)
    jr $ra
```

- `x`는 재귀 호출 **전에 stack에 보관**된다. 호출이 `$a0`와 `$t1`을 덮어써도 살아남는다. p.23의 `$t1` 문제와 같은 이유.
- 호출한 함수가 끝나면 `$sp`와 `$fp`가 호출 전으로 돌아오니까 바로 `4($sp)`에서 `x`를 꺼낼 수 있다.
- `+`, `if`, 호출 템플릿이 **그대로 중첩**된 것뿐이다.

## 11. 호출 규약 일반형 *(p.33~34)*

9번은 단순화한 버전이고, 이건 6장에서 본 **register까지 저장하는 일반형**.

| 시점 | 하는 일 |
|---|---|
| call 직전 (caller) | 인자 push → caller-saved register push → return address(현재 PC) push 후 jump |
| Prologue (callee) | 옛 FP(dynamic link) push → 옛 SP가 새 FP가 됨 → callee-saved register push → 지역변수 공간 |
| Epilogue (callee) | callee-saved 복원 → return value 저장 → SP 복원 → FP 복원 → return address로 jump |
| call 직후 (caller) | caller-saved 복원 → return value 사용 |

## 12. Temporary Variables와 NT *(p.36~40)*

**NT(e)**: 식 `e`를 계산할 때 동시에 필요한 임시 저장 칸의 최대 개수.

몇 칸이 필요한지 **컴파일할 때 미리 계산**할 수 있으면, AR에 그만큼 자리를 한 번에 잡아두고 push/pop을 없앨 수 있다.

**임시 변수로 풀어 쓰기** *(p.36)*: `return fib(x-1) + fib(x-2);`는 내부적으로 이런 모양이고, 슬라이드는 `temp1` 자리를 계속 재사용한다.

```c
int temp1 = x - 1;
int temp2 = fib(temp1);
    temp1 = x - 2;
    temp1 = fib(temp1);
    temp1 = temp1 + temp2;
return temp1;
```

*(p.37~38)*

| 식 | NT |
|---|---|
| 숫자, 변수 | 0 |
| `e1 + e2`, `e1 - e2` | `max(NT(e1), NT(e2) + 1)` |
| `if (e1 == e2) e3 else e4` | `max(NT(e1), NT(e2) + 1, NT(e3), NT(e4))` |
| `f(e1, …, en)` | `max(NT(e1), …, NT(en))` |

- `NT(e2) + 1`의 `+1`: `e2`를 계산하는 동안 **`e1` 결과를 들고 있어야 하는 칸**
- `max`인 이유: `e1` 계산이 끝나면 그 임시 칸들은 **재사용**할 수 있다
- 함수 호출에 `+1`이 없는 이유: 인자 값은 현재 AR이 아니라 **다음 함수의 AR**에 들어간다

예시: `fib` *(p.39~40)*
```c
int fib (x) {
    if (x == 1) return 0;
    else if (x == 2) return 1;
    else return fib(x-1) + fib(x-2);
}
```
```
NT(x - 1)      = max(0, 0+1) = 1
NT(fib(x - 1)) = 1
NT(fib(x - 2)) = 1
NT(전체 +)     = max(1, 1+1) = 2
```
조건 `x == 1`, `x == 2`는 각각 1이라 함수 전체 NT는 **2**.

## 13. NT를 이용한 코드 생성 *(p.41~43)*

`cgen(e, nt)`의 `nt`는 **다음에 쓸 수 있는 임시 칸의 위치**(`$fp` 기준 offset).

```
cgen(e1 + e2)               cgen(e1 + e2, nt)
    cgen(e1)                    cgen(e1, nt)
    sw $a0 0($sp)               sw $a0 nt($fp)
    addi $sp $sp -4
    cgen(e2)                    cgen(e2, nt + 4)
    lw $t1 4($sp)               lw $t1 nt($fp)
    add $a0 $t1 $a0             add $a0 $t1 $a0
    addi $sp $sp 4
```

- `addi $sp`가 사라지고 `$fp` 기준 **고정 위치**를 읽고 쓴다.
- `e1`은 `nt`부터 쓰고, 끝나면 그 결과를 `nt` 칸에 저장.
- `e2`는 `nt + 4`부터 쓴다. `nt` 칸(e1 결과)은 안 건드리고, 그 뒤의 칸은 `e1`이 쓰던 걸 재사용.
- 칸 위치 계산은 전부 **컴파일 타임**에 끝난다.
- 임시 영역은 **작고 고정 크기인 stack**처럼 사용된다. *(p.41)*
- 임시 영역 재사용 *(p.43, NT = 5)*: `e1`이 `nt`부터 칸을 쓰고 → 결과만 `nt` 칸에 남기고 → `e2`가 그다음 칸부터 덮어쓴다. 그래서 5칸으로 충분.
- (슬라이드에 없는 보충) 슬라이드는 offset을 `nt + 4`로 단순하게 표기한다. 실제 배치에서는 stack이 낮은 주소로 자라니 부호와 시작 위치를 AR 레이아웃에 맞춰야 한다.

## 14. IR *(p.44~45)*

**IR(Intermediate Representation)**: 컴파일러가 소스 언어와 타깃 기계 사이에 두는 내부 표현.

언어마다, 기계마다 최적화기를 따로 만들지 않으려는 것.

```
   C        Fortran       Go
   │           │           │
[C front]  [F front]  [Go front]   ← Front end(결과값 AST)
   └───────────┼───────────┘
               ▼
              IR
               ▼
          [Optimizer]              ← 공용
               ▼
              IR
   ┌───────────┼───────────┐
[ARM back] [x86 back] [RV back]    ← Back end
   │           │           │
   ▼           ▼           ▼
  ARM        Intel      RISC-V
```

언어 독립적·기계 독립적 최적화가 가능해진다. 슬라이드의 실제 예시:
- **ONNX**: Caffe2, PyTorch, TensorFlow, Keras, mxnet, Microsoft CNTK 등의 모델을 공통 형식으로 export/load (상호 운용)
- **TVM**: 여러 프레임워크 → 고수준 IR → LLVM/CUDA/Metal(CPU, GPU, 모바일)이나 VTA(Edge/Cloud FPGA, ASIC). AutoTVM이 실제 장치들을 대상으로 최적화 루프를 돌림

## 15. High-Level Assembly *(p.46~47)*

수업이 IR 예시로 쓰는 형태.
- register 이름을 쓰는데 **개수 무제한**
- assembly처럼 **명시적 jump와 label**
- 일부 opcode는 고수준 (`push` 하나가 실제로는 여러 명령)

**Three-address code**: 명령 하나에 결과 1개와 operand 최대 2개만 쓰는 형식.
```
x := y op z          x := op y
(y, z는 register 또는 상수)

k = x + (y * z)  →   t := y * z
                     k := x + t
```

## 16. igen *(p.48)*

**igen(e, t)**: `e`의 값을 register `t`에 계산하는 IR 코드를 만드는 함수.

```
igen(e1 + e2, t) =
    igen(e1, t1)        // t1, t2는 새 register
    igen(e2, t2)
    t := t1 + t2
```

register가 무제한이라 매번 새 걸 쓰면 되고 p.23의 덮어쓰기 문제가 안 생긴다. 실제 register 배정은 뒤의 **Register Allocation**에서 한다.

## 종합: `1 + (2 + 3)`

| stack 방식 (cgen) | NT 방식 (NT = 2) | IR (igen) |
|---|---|---|
| `li $a0 1` | `li $a0 1` | `t1 := 1` |
| push `$a0` | `sw $a0 nt($fp)` | |
| `li $a0 2` | `li $a0 2` | `t2 := 2` |
| push `$a0` | `sw $a0 nt+4($fp)` | |
| `li $a0 3` | `li $a0 3` | `t3 := 3` |
| `lw $t1`, `add`, pop | `lw $t1 nt+4($fp)`, `add` | `t4 := t2 + t3` |
| `lw $t1`, `add`, pop | `lw $t1 nt($fp)`, `add` | `t := t1 + t4` |

세 방식 다 같은 문제를 푼다. **중간 결과 `1`을 어디에 두느냐**만 다르다: 움직이는 stack, 미리 정한 고정 칸, 무한한 register.

**`e1` 결과를 `$t1`에 두면 안 되는 이유**: `e2`가 중첩 식이면 그 안에서 `$t1`을 다시 써서 바깥 `e1` 결과를 덮어쓴다.

## Self-study

1. `sub $1 $2 $3` (`$1 = $2 - $3`) 명령을 새로 쓸 수 있어. `cgen(e1 - e2)`를 직접 작성해봐.
2. 아래 템플릿은 `1 + (2 + 3)`에서 결과가 얼마로 나오고, 어느 줄에서 문제가 생겨?
   ```
   cgen(e1 + e2) =
       cgen(e1)
       mv $t1 $a0
       cgen(e2)
       add $a0 $t1 $a0
   ```
3. Branch 템플릿에서 `false_branch` 끝의 `b end_if`를 지우면 어떻게 돼?
4. `g(a, b, c)`라면 `c`를 읽는 offset과 `z` 값은 각각 얼마야?
5. `sumto`의 함수 진입부(`sumto_entry:`)부터 `if (x == 0)`의 분기 명령까지 써봐.
   ```c
   int sumto(x) {
       if (x == 0) return 0;
       else return x + sumto(x-1);
   }
   ```
