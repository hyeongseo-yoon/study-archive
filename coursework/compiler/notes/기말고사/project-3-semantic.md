# Project 3: Semantic Analysis

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

*2026 Fall, Hunjun Lee*

기준 자료: `materials/기말고사/project/Project Overview.pdf` p.71~106, `3_Semantic_Makefile_Testcase.zip`의 `error_messages.c`·`result_*.txt`. 코드: `~/sandbox/compiler-project/3_semantic/` (제공된 테스트 4개의 에러 출력 일치, 슬라이드 p.78~89 예제 14개 중 13개 일치, 나머지 1개는 §6 참고).

## 1. 프로젝트 목표 *(p.72)*

- **symbol table**과 **type checker**로 의미 오류(semantic error)를 찾는다.
- 1·2단계의 Lex, Yacc에서 시작한다. 필요하면 AST 구조를 바꿔도 된다.
- AST를 **두 번** 순회한다.
  - 1차: symbol table을 만들며 **scope 분석** (미선언, 재정의)
  - 2차: symbol table을 이용해 **타입 검사**

## 2. 개념: Scope와 Symbol Table

- **Scope**: 선언된 이름이 유효한 프로그램 영역. C-Minus는 C처럼 블록(`{ }`) 단위로 중첩된다.
- **Symbol table**: 선언된 이름(심볼)마다 종류, 타입, 위치, 등장한 줄 등을 기록한 표. 이름이 쓰일 때 어떤 선언을 가리키는지 찾는 데 쓴다.
- 이론 배경: 중간고사 chapter-5 §4 (Scope Analysis, Symbol Table).

### 2-1. Symbol table 항목 *(p.90~92)*

| 항목 | 뜻 |
|---|---|
| Name | 심볼 이름. 심볼을 찾을 때 쓰는 키 |
| Type | 심볼의 타입 (함수는 반환 타입) |
| Location | 그 scope 안에서 변수 메모리 위치를 매기는 카운터. 한 scope 안에서는 겹치지 않는다 |
| Scope | 심볼이 정의된 scope |
| Line Numbers | 심볼이 **정의되고 사용된** 줄 전부 |

Tiny의 symbol table 예시 *(p.90)*: scope가 없어서 이름, location, 줄 번호만 있다.

```
Variable Name  Location   Line Numbers
x              0          5  6  9  10  10  11
fact           1          7  9  9  12
```

### 2-2. 예시 해석 *(p.91, p.98, `result_1.txt`)*

```
 1: /* A program to perform Euclid's
 2:    Algorithm to computer gcd */
 3:
 4: int gcd (int u, int v)
 5: {
 6:     if (v == 0) return u;
 7:     else return gcd(v,u-u/v*v);
 8:     /* u-u/v*v == u mod v */
 9: }
10:
11: void main(void)
12: {
13:     int x; int y;
14:     x = input(); y = input();
15:     output(gcd(x,y));
16: }
```

```
 Symbol Name   Symbol Kind   Symbol Type    Scope Name   Location  Line Numbers
main           Function     void           global        3          11
input          Function     int            global        0           0   14   14
output         Function     void           global        1           0   15
gcd            Function     int            global        2           4    7   15
value          Variable     int            output        0           0
u              Variable     int            gcd           0           4    6    7    7
v              Variable     int            gcd           1           4    6    7    7    7
x              Variable     int            main          0          13   14   15
y              Variable     int            main          1          13   14   15
```

- 내장 함수 `input`, `output`이 0번 줄에 먼저 들어가서 global의 location 0, 1을 차지한다. 그다음 소스 순서대로 `gcd` 2, `main` 3.
- 함수 안의 변수는 그 함수 이름의 scope에 들어가고 location이 0부터 다시 시작한다 (`u` 0, `v` 1 / `x` 0, `y` 1).
- `output`의 파라미터 `value`도 `output` scope에 있다.
- Line Numbers는 같은 줄에 두 번 나오면 두 번 적는다. `input`은 14번 줄에서 두 번 호출 → `0 14 14`. `v`는 7번 줄에 세 번 → `4 6 7 7 7`.
- p.91의 표는 `input`/`output`의 location이 반대(Output 0, Input 1)다. 정답 출력(`result_1.txt`)과 p.98은 위 표와 같다.

p.92: 위 프로그램에 두 줄을 더한 경우 (10줄 `int gcd (int x) { return x; }`, 17줄 `z = input();`)

- 10줄의 `gcd`는 global에 이미 있으므로 **재정의**. 이미 기록된 줄은 선언(4)과 재귀 호출(7).
- 17줄의 `z`는 어느 scope에도 없으므로 **미선언**.

```
Error: Symbol "gcd" is redefined at line 10 (already defined at line 4 7)
Error: undeclared variable "z" is used at line 17
Error: invalid assignment at line 17
```

- 출력은 내 코드 결과. 슬라이드는 표에 화살표만 있고 출력은 없다. 세 번째 줄은 `z`가 `undetermined`라서 `int`를 대입할 수 없기 때문.

### 2-3. Symbol table 구조 *(p.96, p.102)*

- Tiny: 해시 테이블 하나 (`BucketListRec` 리스트, 각 항목에 줄 번호 리스트 `LineListRec`). `st_insert()`로 넣고 `st_lookup()`으로 이름을 찾아 location을 받는다. scope가 하나뿐.
- C-Minus: **scope와 타입 정보가 필요하다**. scope마다 해시 테이블을 하나씩 두고, 각 scope가 **부모 scope**를 가리킨다.

```
Scope List: Scope0(global) → Scope2 → Scope3 → ...
               ↑ parent      ↑ parent
각 Scope: 이름으로 해시한 bucket 배열, bucket마다 심볼 리스트
```

- 새 scope가 생기는 곳: **함수 선언**(global의 자식), **복합문**(바깥 scope의 자식).
- 구현 방식은 자유 *(p.96, p.106)*. 심볼 테이블은 의미 분석을 위한 중간 과정일 뿐이다.

### 2-4. Symbol table의 다섯 연산 *(p.103)*

| 연산 | 뜻 | 내 코드 |
|---|---|---|
| Insert scope | 새 중첩 scope 시작 | `sc_push()` |
| Exit scope | 현재 scope에서 나옴 | `sc_pop()` |
| Find symbol(x) | 현재 scope부터 바깥으로 x를 찾음 | `st_lookup()` |
| Add symbol(x) | 현재 scope에 x 추가 | `st_insert()` |
| Check scope(x) | x가 현재 scope에 이미 있는지 (선택) | `st_lookup_top()` |

- **사용**을 처리할 때는 Find (바깥 scope의 선언도 보인다). **선언**을 처리할 때는 Check scope (같은 scope에만 있으면 재정의, 바깥에 같은 이름이 있는 건 가리기(shadowing)라 괜찮다).
- symbol table은 AST를 만든 뒤, 의미 분석 전에 만든다.

## 3. Scope 규칙 *(p.73~74, p.106)*

- scope 규칙은 C와 같다. 단, C-Minus에는 **분리 선언(프로토타입)이 없다**.
  - C-Minus: 함수는 **쓰기 전에 선언(정의)** 되어 있어야 한다
  - Python: 선언 전에 써도 된다
  - C: `int foo(int x, int y);`처럼 몸체 없는 선언을 먼저 할 수 있다
- 변수는 각 복합문의 scope를 따른다.
- **내장 함수** 두 개가 기본으로 정의되어 있고, **0번 줄에 선언**된 것으로 본다. 어디서든 쓸 수 있다.
  - `int input(void)`: 사용자에게서 정수를 받아 반환
  - `void output(int value)`: 인자를 출력

## 4. 타입 규칙 *(p.75~76, p.89)*

| 검사 | 규칙 | 에러 |
|---|---|---|
| 변수 선언 | void 변수는 선언할 수 없다 | void-type variable |
| 산술·비교 연산 | 양쪽 모두 `int`일 때만. 결과는 `int` (`int < int : int`) | invalid operation |
| 대입 | 형 변환 없음, 양쪽 타입이 같아야 함. `int[]`에 `int[]` 대입은 허용 (크기 무관) | invalid assignment |
| if / while 조건 | `int`만 | invalid condition |
| 함수 호출 | 인자와 파라미터의 **개수와 타입**이 같아야 함 | invalid function call |
| return | 함수의 반환 타입과 맞아야 함 | invalid return |
| 배열 인덱싱 | 인덱스는 `int`만 / `int[]` 변수만 인덱싱 가능 | invalid array indexing |

- 허용 안 되는 연산 예: `int[] + int[]`, `int[] + int`, `void + void`
- **잘못된 연산의 결과는 `undetermined` 타입**이다 *(p.89)*. 그래서 `z = x + y;`에서 `x + y`가 잘못되면 대입도 에러가 난다.

### 4-1. 미선언 변수와 함수 *(p.81~84)*

- **미선언 변수**: 처음 쓰인 곳에서 에러를 내고, 그 자리에서 **타입이 `undetermined`인 변수로 암묵 선언**한 것으로 본다. 이후 같은 이름을 써도 미선언 에러는 다시 나지 않는다.
- `undetermined`는 타입 검사에서 에러를 만든다 (조건, 덧셈, 비교 ...).
- **미선언 함수**: 처음 호출한 곳에서 에러를 내고, **반환 타입과 파라미터 타입이 모두 `undetermined`인 함수로 암묵 선언**한다. 파라미터가 `undetermined`라서 이 함수의 호출은 항상 invalid function call이 된다.

```
1 int main (void)
2 {
3     int y;
4     x + y;            <- x 미선언: 여기서 암묵 선언
5     x + y;            <- x는 이제 있음 (undetermined)
6
7     return 0;
8 }
```

```
Error: undeclared variable "x" is used at line 4
Error: invalid operation at line 4
Error: invalid operation at line 5
```

```
// Symbol table
symbol kind   type          line no
y      var    int           3 4 5
x      var    undetermined  4 5
```

### 4-2. Type checker가 트리를 따라 타입을 정하는 방식 *(p.93~94)*

이항 연산자를 만나면 1) 왼쪽이 int인지, 2) 오른쪽이 int인지 확인하고, 3) 둘 다 맞으면 결과 타입을 int로 정한다. 잎(변수)의 타입은 symbol table에서 가져온다.

p.93: `u-u/v*v` (7줄)

```
          - : int
         /     \
     u: int    * : int
              /     \
          / : int    v: int
         /     \
     u: int   v: int
```

- 아래부터 올라가며 정해진다: `u/v` → int, `(u/v)*v` → int, `u - ...` → int. 에러 없음.

p.94: `u/v*output()`로 바꾸면

```
          * : undetermined
         /       \
     / : int    output() : void
     /    \
 u: int  v: int
```

- `output`은 void 함수라 호출 결과가 void → `*`의 오른쪽이 int가 아님 → invalid operation, 결과 `undetermined`.
- 슬라이드는 이 부분만 보여준다. 전체를 돌리면 에러가 더 나온다 (내 코드 출력):

```
Error: Invalid function call at line 7 (name : "output")
Error: invalid operation at line 7
Error: Invalid function call at line 7 (name : "gcd")
```

- `output()`은 인자 1개(int)가 필요한데 0개 → invalid call. `gcd(v, undetermined)`는 두 번째 인자 타입이 int가 아님 → invalid call. 후위 순회라 안쪽(`output()`)부터 검사되어 이 순서로 나온다.

## 5. 줄 번호 규칙 *(p.85~88)*

| 대상 | 기준 | 예 |
|---|---|---|
| 함수·변수 선언 | **identifier의 줄** | `int` (3줄) / `y;` (4줄) → 4 |
| 식 (대입 포함) | **시작하는 줄** | `x +` (6줄) / `y` / `+` / `5;` (9줄) → 6 |
| 문장 (if, while, return) | **끝나는 줄** | `if(x +` (6줄) / `y)` / `{}` (8줄) → 8 |

p.88 예제: 식과 조건이 서로 다른 줄로 보고된다.

```
 6     if(x +
 7         y)
 8     {}
```

```
Error: invalid operation at line 6      <- 식 x + y: 시작 줄
Error: invalid condition at line 8      <- if 문: 끝 줄
```

- 이 값은 2단계 파서가 노드를 만들 때 `lineno`에 넣어 둔다 (2단계 노트 §9-12).

## 6. 에러 메시지 *(p.77, `error_messages.c`)*

```
Error: undeclared function "%s" is called at line %d
Error: undeclared variable "%s" is used at line %d
Error: The void-type variable is declared at line %d (name : "%s")
Error: Invalid array indexing at line %d (name : "%s"). indices should be integer
Error: Invalid array indexing at line %d (name : "%s"). indexing can only allowed for int[] variables
Error: Invalid function call at line %d (name : "%s")
Error: Invalid return at line %d
Error: invalid assignment at line %d
Error: invalid operation at line %d
Error: invalid condition at line %d
Error: Symbol "%s" is redefined at line %d (already defined at line ...)
```

- 재정의 에러는 그 심볼의 **이미 기록된 줄 번호를 전부** 출력한다 (중복 포함).
- 대소문자, `indices`/`indicies` 표기가 슬라이드, `error_messages.c`, 정답 출력마다 조금씩 다르다. 위는 정답 출력(`result_4.txt`)과 `error_messages.c`를 따른 것.

### 6-1. 슬라이드 예제와 결과 *(p.78~89)*

| 쪽 | 코드 핵심 | 에러 |
|---|---|---|
| p.78 | `int x; int y[3]; x + y;` (6줄) | invalid operation at line 6 |
| p.78 | `void x;` (3줄) | The void-type variable is declared at line 3 (name : "x") |
| p.79 | `int x(int y)`를 `x(a, b, c)`로 호출 (12줄) | Invalid function call at line 12 (name : "x") |
| p.79 | `return x;` (3줄), x 미선언 | undeclared variable "x" is used at line 3 / Invalid return at line 3 |
| p.80 | `int x[5]; x[output(5)] = 3 + 5;` (4줄) | Invalid array indexing at line 4 (name : "x"). indices should be integer |
| p.81 | `x;` (3줄) `x;` (4줄) | undeclared variable "x" is used at line 3 |
| p.82 | `int y; x;` (4줄) `x + y;` (5줄) | undeclared variable "x" ... line 4 / invalid operation at line 5 |
| p.84 | `x(1, 2);` (3줄) `if(x()){}` (5줄) | undeclared function "x" is called at line 3 / Invalid function call at line 3 / Invalid function call at line 5 / invalid condition at line 5 |
| p.85 | `int y` 선언 세 번 (4, 5, 7줄) | redefined at line 5 (already defined at line 4) / redefined at line 7 (already defined at line 4 5) |
| p.87 | `int y[5]; y + y + y;` (6~8줄) | invalid operation at line 6 (두 번) |
| p.89 | `int x; int y[5]; int z; z = x + y;` (7줄) | invalid operation at line 7 / invalid assignment at line 7 |

- p.80: `output(5)`는 void를 반환하므로 인덱스가 int가 아니다. 인덱싱 에러가 나도 `x[...]`의 타입은 `int`로 보므로 대입 에러는 나지 않는다.
- p.79 위: 인자 개수가 틀려도 호출 식의 타입은 함수의 반환 타입(`int`)이므로 return 에러는 나지 않는다.
- p.87: `(y + y) + y`. 안쪽 `y + y`가 에러 → `undetermined`, 바깥도 `undetermined + int[]`라 에러. 둘 다 식의 시작 줄인 6.
- p.86(`int x; int y[5]; x + y + 5;`)은 슬라이드에 에러가 **1개**(line 6)만 나온다. 그런데 p.82·p.87의 규칙대로면 바깥 덧셈(`undetermined + int`)도 에러라서 2개가 되어야 한다. 내 코드는 2개를 출력한다. 슬라이드끼리 맞지 않는 부분.

## 7. 핵심 코드

### 7-1. 고치는 파일 *(p.95, p.100~105)*

| 파일 | 할 일 |
|---|---|
| `main.c` | 의미 오류만 출력: `NO_ANALYZE` FALSE, `NO_CODE` TRUE, `TraceParse` FALSE (`TraceAnalyze`는 심볼 테이블 디버깅 출력용) |
| `symtab.h`, `symtab.c` | scope를 고려하도록 `st_insert`, `st_lookup` 수정 |
| `analyze.c` | `buildSymtab`(1차), `typeCheck`(2차)의 전처리·후처리 함수 수정, 내장 함수 삽입, 에러 메시지 |
| `globals.h`, `util.c`, `cminus.y` | 필요하면 AST 수정 |

- 빌드: `make` → `cminus_semantic`

심볼 테이블 출력 *(p.97~99)*:

- `main.c`에서 `TraceAnalyze = TRUE`로 빌드하면 출력 함수를 쓸 수 있다. 출력 함수 코드는 **꼭 구현하지 않아도 된다**. 내 코드도 구현하지 않았다.
- 기본 출력은 §2-2의 `< Symbol Table >` 형식 (p.98).
- 디버깅용으로 추가 출력을 만들어도 된다 (p.99): `< Functions >`(함수별 반환 타입, 파라미터 이름·타입), `< Global Symbols >`(global scope의 심볼), `< Scopes >`(scope 이름, 중첩 깊이(Nested Level), 그 안의 심볼). 정답 출력 `result_*.txt`에 이 형식이 다 들어 있다.

skeleton의 원래 `buildSymtab` *(p.104)*:

```c
void buildSymtab(TreeNode * syntaxTree)
{ traverse(syntaxTree,insertNode,nullProc);
  if (TraceAnalyze)
  { fprintf(listing,"\nSymbol table:\n\n");
    printSymTab(listing);
  }
}
```

- Tiny는 scope가 없어서 나올 때 할 일이 없다 (`nullProc`: 아무것도 안 하는 함수). C-Minus는 나올 때 scope를 닫아야 하므로 postProc 자리에 `afterInsertNode`를 넣는다.

### 7-2. `symtab.h`: 자료구조

```c
typedef enum {VarSym, FunSym} SymKind;

/* 심볼이 등장한 줄 번호 리스트 (Tiny와 같음) */
typedef struct LineListRec
    { int lineno;
      struct LineListRec * next;
    } * LineList;

/* 심볼 하나 (Tiny의 BucketListRec에 kind, type, decl 추가) */
typedef struct BucketListRec
    { char * name;
      SymKind kind;     /* 변수 / 함수 */
      ExpType type;     /* 변수: 선언 타입, 함수: 반환 타입 */
      TreeNode * decl;  /* 함수: 선언 노드 (파라미터 확인용), 암묵 선언이면 NULL */
      LineList lines;
      int memloc;       /* memory location: scope 안에서 0부터 차례로 */
      struct BucketListRec * next;
    } * BucketList;

/* scope 하나 = 해시 테이블 하나 + 부모 scope 포인터 */
typedef struct ScopeListRec
    { char * name;      /* global 또는 함수 이름 */
      int nestedLevel;
      int location;     /* 다음에 줄 memloc */
      BucketList hashTable[SIZE];
      struct ScopeListRec * parent;
    } * Scope;
```

- `BucketListRec` 하나가 symbol table의 한 줄이다. 같은 해시 값을 가진 심볼끼리 `next`로 이어진다 (chained hash table).
- 함수 심볼은 **선언 노드(`decl`)** 를 가리킨다. 호출을 검사할 때 이 노드의 `child[0]`(파라미터 리스트)과 인자를 비교한다.
- `location`이 scope마다 있어서 scope가 바뀌면 memloc이 0부터 다시 시작한다.

### 7-3. `symtab.c`: scope 스택과 찾기

```c
static Scope currentScope = NULL;

void sc_push(char * name)
{
    Scope s = (Scope) calloc(1, sizeof(struct ScopeListRec));
    s->name = name;
    s->parent = currentScope;
    s->nestedLevel = (currentScope == NULL) ? 0 : currentScope->nestedLevel + 1;
    s->location = 0;
    currentScope = s;
}

void sc_pop(void)
{
    /* 테이블은 지우지 않고 현재 위치만 부모로 옮긴다 */
    currentScope = currentScope->parent;
}

BucketList st_lookup(char * name)
{
    Scope s = currentScope;
    while (s != NULL) {
        BucketList l = lookupIn(s, name);
        if (l != NULL) return l;
        s = s->parent;   /* 없으면 바깥 scope로 */
    }
    return NULL;
}

BucketList st_lookup_top(char * name)
{
    return lookupIn(currentScope, name);   /* 현재 scope에서만 */
}

BucketList st_insert(char * name, SymKind kind, ExpType type,
                     TreeNode * decl, int lineno)
{
    int h = hash(name);
    BucketList l = (BucketList) malloc(sizeof(struct BucketListRec));
    l->name = name;
    l->kind = kind;
    l->type = type;
    l->decl = decl;
    l->lines = NULL;
    l->memloc = currentScope->location++;
    l->next = currentScope->hashTable[h];   /* 버킷 리스트 맨 앞에 붙인다 */
    currentScope->hashTable[h] = l;
    st_add_lineno(l, lineno);
    return l;
}
```

- `lookupIn(s, name)`은 scope `s`의 해시 테이블 한 칸만 훑는다 (Tiny의 `st_lookup`과 같은 코드).
- `st_lookup`은 안쪽 scope부터 바깥으로 올라가며 찾으므로 **가장 가까운 선언**이 나온다.
- `st_add_lineno`는 줄 번호 리스트 끝에 줄을 하나 붙인다. 선언할 때 한 번, 사용할 때마다 한 번.

### 7-4. `analyze.c`: 순회 함수 *(skeleton 그대로)*

```c
static void traverse( TreeNode * t,
               void (* preProc) (TreeNode *),
               void (* postProc) (TreeNode *) )
{ if (t != NULL)
  { preProc(t);                              /* 자식보다 먼저 */
    { int i;
      for (i=0; i < MAXCHILDREN; i++)
        traverse(t->child[i],preProc,postProc);
    }
    postProc(t);                             /* 자식 다 본 뒤 */
    traverse(t->sibling,preProc,postProc);
  }
}
```

- 한 번 순회하면서 노드마다 **들어갈 때**(preProc, 전위)와 **나올 때**(postProc, 후위) 함수를 부른다 *(p.104~105: 전처리·후처리 함수를 둘 다 고친다)*.
- 1차: 들어갈 때 선언 등록, scope 열기 / 나올 때 scope 닫기
- 2차: 들어갈 때 현재 함수 기억 / 나올 때 타입 검사. 타입은 **자식 타입이 정해진 뒤에야** 알 수 있으므로 후위.

### 7-5. 1차 순회: `buildSymtab`

```c
void buildSymtab(TreeNode * syntaxTree)
{
    sc_push("global");
    insertBuiltins();                 /* input, output 먼저 */
    traverse(syntaxTree, insertNode, afterInsertNode);
}
```

scope를 열고 닫는 기준:

```c
static char * funcName = "global";  /* 지금 들어가 있는 함수 이름 (scope 이름으로 씀) */
static TreeNode * funcBody = NULL;  /* 그 함수의 본문 { } 노드 */

/* 이 노드에 들어갈 때 새 scope를 여는가?
 * 함수 선언: 연다 (파라미터와 본문 지역 변수가 들어갈 함수 scope)
 * { }: 연다. 단 함수 본문 { }는 열지 않는다 (함수 scope를 그대로 씀) */
static int opensNewScope(TreeNode * t)
{
    if (t->nodekind == DeclK && t->kind.decl == FunDeclK)
        return TRUE;
    if (t->nodekind == StmtK && t->kind.stmt == CompK && t != funcBody)
        return TRUE;
    return FALSE;
}
```

- 함수 본문 `{ }`에서 새 scope를 열지 않는 이유: 파라미터와 본문의 지역 변수가 **같은 scope**에 있어야 한다 (`result_1.txt`에서 `u, v`와 `x, y`가 각각 같은 nested level). 그래서 `int f(int a) { int a; }`는 재정의 에러다. 본문 안의 다른 `{ }`는 새 scope라서 거기서 `int a;`를 또 선언하는 건 괜찮다 (바깥 `a`를 가림).
- 들어갈 때와 나올 때 **같은 함수로** 판단하므로, 연 scope만 정확히 닫힌다.

선언 등록과 이름 찾기 도우미:

```c
/* 선언 하나를 현재 scope에 넣는다 (같은 scope에 이미 있으면 재정의 에러) */
static void declare(TreeNode * t, SymKind kind)
{
    BucketList l = st_lookup_top(t->attr.name);
    if (l != NULL)
        redefinedError(l, t);   /* 기존 줄들 출력 후 이 줄을 추가 */
    else
        st_insert(t->attr.name, kind, t->type,
                  (kind == FunSym) ? t : NULL, t->lineno);
}

/* 사용된 이름을 찾는다. 없으면 에러를 내고 undetermined로 암묵 선언한다
 * (암묵 선언 뒤에는 같은 이름을 다시 써도 미선언 에러가 나지 않는다) */
static BucketList lookupOrImplicit(TreeNode * t, SymKind kind)
{
    BucketList l = st_lookup(t->attr.name);
    if (l != NULL) {
        st_add_lineno(l, t->lineno);
        return l;
    }
    if (kind == VarSym)
        fprintf(listing, "Error: undeclared variable \"%s\" is used at line %d\n",
                t->attr.name, t->lineno);
    else
        fprintf(listing, "Error: undeclared function \"%s\" is called at line %d\n",
                t->attr.name, t->lineno);
    Error = TRUE;
    return st_insert(t->attr.name, kind, Undetermined, NULL, t->lineno);
}
```

- 선언은 **현재 scope에서만** 확인하고(`st_lookup_top`), 사용은 **바깥 scope까지** 찾는다(`st_lookup`).
- 암묵 선언 함수는 `decl`이 NULL이다. 파라미터 정보가 없다는 뜻이고, 2차 순회에서 이 함수의 호출은 항상 invalid function call이 된다.

들어갈 때 (preorder):

```c
static void insertNode(TreeNode * t)
{
    if (t->nodekind == DeclK) {
        switch (t->kind.decl) {
        case FunDeclK:
            declare(t, FunSym);          /* 함수 이름은 바깥(global) scope에 */
            funcName = t->attr.name;
            funcBody = t->child[1];
            break;
        case ParamK:                     /* 이름 있는 파라미터는 변수 선언과 같다 */
            if (t->attr.name == NULL)    /* Void Parameter */
                break;
            /* fall through */
        case VarDeclK:
            if (t->type == Void || t->type == VoidArray) {
                fprintf(listing, "Error: The void-type variable is declared at line %d (name : \"%s\")\n",
                        t->lineno, t->attr.name);
                Error = TRUE;
            }
            declare(t, VarSym);
            break;
        }
    }
    else if (t->nodekind == ExpK) {
        /* 2차 순회에는 scope가 없으므로, 찾은 심볼을 노드에 적어 둔다 */
        if (t->kind.exp == IdK)
            t->sym = lookupOrImplicit(t, VarSym);
        else if (t->kind.exp == CallK)
            t->sym = lookupOrImplicit(t, FunSym);
    }

    if (opensNewScope(t))
        sc_push(funcName);
}
```

- 함수 이름은 scope를 열기 **전에** 등록한다(맨 아래 `sc_push`보다 먼저). 그래야 global scope에 들어가고, 재귀 호출(`gcd` 안에서 `gcd`)도 찾을 수 있다.
- void 변수도 에러를 낸 뒤 등록은 한다. 등록하지 않으면 뒤에서 쓸 때 미선언 에러까지 나기 때문.
- **2차 순회에서는 scope 정보가 없다** (scope를 다 닫았으므로). 그래서 1차에서 찾은 심볼을 노드의 `sym`에 적어 둔다. 2차는 `t->sym`만 보면 된다.

나올 때 (postorder):

```c
static void afterInsertNode(TreeNode * t)
{
    if (opensNewScope(t))
        sc_pop();
}
```

내장 함수 *(p.104 "Make sure to insert built-in functions")*:

```c
static void insertBuiltins(void)
{
    TreeNode * inputFunc = newDeclNode(FunDeclK);
    TreeNode * outputFunc = newDeclNode(FunDeclK);
    TreeNode * voidParam = newDeclNode(ParamK);
    TreeNode * valueParam = newDeclNode(ParamK);

    inputFunc->attr.name = "input";
    inputFunc->type = Integer;
    inputFunc->lineno = 0;
    voidParam->type = Void;              /* name == NULL: Void Parameter */
    voidParam->lineno = 0;
    inputFunc->child[0] = voidParam;

    outputFunc->attr.name = "output";
    outputFunc->type = Void;
    outputFunc->lineno = 0;
    valueParam->attr.name = "value";
    valueParam->type = Integer;
    valueParam->lineno = 0;
    outputFunc->child[0] = valueParam;

    inputFunc->sibling = outputFunc;
    traverse(inputFunc, insertNode, afterInsertNode);
}
```

- `int input(void)`, `void output(int value)`를 **0번 줄에 선언된 진짜 함수 노드**로 만들고, 사용자 코드와 똑같이 순회한다. 그래서 호출 검사도 사용자 함수와 같은 코드로 된다.

### 7-6. 2차 순회: `typeCheck`

```c
static ExpType returnType = Void;  /* 지금 검사 중인 함수의 반환 타입 */

static void beforeCheckNode(TreeNode * t)
{
    if (t->nodekind == DeclK && t->kind.decl == FunDeclK)
        returnType = t->type;
}

void typeCheck(TreeNode * syntaxTree)
{
    traverse(syntaxTree, beforeCheckNode, checkNode);
}
```

- return 문은 함수 안쪽 깊이 있어서, 함수에 **들어갈 때** 반환 타입을 기억해 둔다.

식 검사 (후위라서 자식 타입은 이미 정해져 있다):

```c
static void checkNode(TreeNode * t)
{
    if (t->nodekind == ExpK) {
        switch (t->kind.exp) {
        case OpK:      /* int op int 만 허용, 결과는 int */
            if (t->child[0]->type == Integer && t->child[1]->type == Integer)
                t->type = Integer;
            else {
                error("invalid operation", t->lineno);
                t->type = Undetermined;
            }
            break;
        case ConstK:
            t->type = Integer;
            break;
        case IdK:
            /* 변수의 선언 타입 (함수 이름을 변수처럼 쓰면 undetermined) */
            t->type = (t->sym->kind == VarSym) ? t->sym->type : Undetermined;
            /* 인덱스가 있으면 int[]의 원소 = int */
            if (t->child[0] == NULL || t->type == Undetermined)
                break;
            if (t->type != IntegerArray) {
                /* ... indexing can only allowed for int[] variables */
                t->type = Undetermined;
            }
            else {
                if (t->child[0]->type != Integer) {
                    /* ... indices should be integer */
                }
                t->type = Integer;
            }
            break;
        case CallK:
            /* 호출 식의 타입 = 함수의 반환 타입 (변수를 호출하면 undetermined) */
            t->type = (t->sym->kind == FunSym) ? t->sym->type : Undetermined;
            if (!argsMatch(t)) {
                /* Invalid function call */
            }
            break;
        case AssignK:  /* 형 변환 없음: 양쪽 타입이 같아야 함 (int[] = int[] 허용) */
            if (t->child[0]->type == t->child[1]->type &&
                (t->child[0]->type == Integer || t->child[0]->type == IntegerArray))
                t->type = t->child[0]->type;
            else {
                error("invalid assignment", t->lineno);
                t->type = Undetermined;
            }
            break;
        }
    }
    ...
```

- 연산 노드의 타입은 자식 타입으로 정해지고, 그 결과가 다시 부모의 판단 재료가 된다. 에러가 나면 `Undetermined`를 위로 올려 보낸다.
- 인덱스 없이 쓴 배열 `x`는 타입이 `int[]` 그대로다. 그래서 `x + 1`은 invalid operation, `f(x)`에서 파라미터가 `int[]`면 통과.

문장 검사:

```c
    else if (t->nodekind == StmtK) {
        switch (t->kind.stmt) {
        case IfK:
        case WhileK:   /* 조건은 int만 */
            if (t->child[0]->type != Integer)
                error("invalid condition", t->lineno);
            break;
        case ReturnK:
            if (returnType == Void) {
                if (t->child[0] != NULL)
                    error("Invalid return", t->lineno);
            }
            else if (t->child[0] == NULL || t->child[0]->type != Integer)
                error("Invalid return", t->lineno);
            break;
        ...
```

- void 함수는 값 없는 `return;`만, int 함수는 `int` 값을 돌려주는 return만 허용.

호출 검사:

```c
static int argsMatch(TreeNode * call)
{
    TreeNode * p;
    TreeNode * a = call->child[0];
    if (call->sym->kind != FunSym)       /* 변수를 함수처럼 호출 */
        return FALSE;
    if (call->sym->decl == NULL)         /* 암묵 선언 함수: 파라미터 undetermined */
        return FALSE;
    p = call->sym->decl->child[0];       /* 함수 선언 노드의 파라미터 리스트 */
    if (p != NULL && p->attr.name == NULL)
        p = NULL;                        /* (void) = 파라미터 0개 */
    while (p != NULL && a != NULL) {
        if (p->type != a->type) return FALSE;
        p = p->sibling;
        a = a->sibling;
    }
    return (p == NULL && a == NULL);     /* 둘 다 동시에 끝나야 개수가 같다 */
}
```

- 파라미터 리스트와 인자 리스트를 `sibling`으로 나란히 걸으며 타입을 비교한다.

### 7-7. 추적: p.84 예제

```
1 int main (void)
2 {
3     x(1, 2);
4
5     if(x()){}
6
7     return 0;
8 }
```

1차 순회 (선언과 사용):

| 노드 | 처리 | 출력 |
|---|---|---|
| (내장) input, output | global에 등록 | |
| FunDecl `main` (1줄) | global에 등록, main scope 열기 | |
| Call `x` (3줄) | 찾기 실패 → 에러, 암묵 함수 등록 (decl NULL, undetermined). 노드의 `sym`에 이 심볼 | undeclared function "x" is called at line 3 |
| Const 1, 2 | - | |
| Call `x` (5줄) | 찾음 → 줄 추가, 노드의 `sym`에 같은 심볼 | |
| 나머지 | - | |

2차 순회 (후위 순서로 검사):

| 노드 | 검사 | 출력 |
|---|---|---|
| Call `x` (3줄) | 타입 = 반환 타입 undetermined, `sym->decl` NULL → 불일치 | Invalid function call at line 3 (name : "x") |
| Call `x` (5줄) | 같음 | Invalid function call at line 5 (name : "x") |
| If (5줄) | 조건 타입 undetermined ≠ int | invalid condition at line 5 |
| Return (7줄) | main은 int, 0은 int → 통과 | |

- 1차 에러가 모두 먼저 출력되고, 2차 에러가 그다음에 나온다. 슬라이드 출력 순서와 같다.
- if 노드는 자식(조건 `x()`)보다 나중에 검사되므로, 호출 에러가 조건 에러보다 먼저 나온다.

### 7-8. 슬라이드에 규정이 없어서 이 코드가 정한 것

- `int` 변수를 인덱싱하면(`int x; x[0]`) 에러 뒤 타입을 `undetermined`로 둔다.
- 미선언 함수는 **호출한 곳의 scope**에 암묵 선언한다 (다른 함수에서 다시 호출하면 다시 미선언 에러).
- 변수를 함수처럼 호출하면 미선언 에러 없이 invalid function call, 함수 이름을 변수처럼 쓰면 에러 없이 `undetermined`.
- 슬라이드 p.86과 다르게 `undetermined`가 한쪽만 섞인 연산도 매번 invalid operation으로 낸다 (§6-1).
