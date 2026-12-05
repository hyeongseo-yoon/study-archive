# Project 2: Parser (Syntax Analysis)

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

*2026 Fall, Hunjun Lee*

기준 자료: `materials/기말고사/project/Project Overview.pdf` p.34~70. 코드: `~/sandbox/compiler-project/2_parser/` (제공된 테스트 2개, 슬라이드 p.37·p.69 예제와 출력 일치, conflict 0개).

## 1. 프로젝트 목표 *(p.35)*

- Bison으로 C-Minus 파서를 만든다. 파서는 토큰을 C-Minus 문법으로 파싱해서 **AST**를 만들고 출력한다.
- 스캐너는 1단계의 **Flex 버전**을 그대로 쓴다.
- Bison은 CFG를 입력받아 **LALR(1) 파서**를 만든다. 문법이 모호하면 **conflict**가 난다.
- `cminus.y` 등 → `cminus_parser`

## 2. 개념: 문법(CFG) *(p.36)*

- **CFG**: 생성 규칙(production)의 모음. `A → α`는 "A는 α로 바꿔 쓸 수 있다"는 뜻.
- **Terminal**: 토큰 (`ID`, `NUM`, `if`, `+` ...). 더 쪼개지지 않는 단어.
- **Non-terminal**: 규칙으로 정의되는 이름 (`expression`, `statement` ...).
- 이론 배경: 중간고사 chapter-3 §2 (CFG).

### 2-1. C-Minus 문법 29개 규칙 *(p.36)*

```
1.  program → declaration-list
2.  declaration-list → declaration-list declaration | declaration
3.  declaration → var-declaration | fun-declaration
4.  var-declaration → type-specifier ID ; | type-specifier ID [ NUM ] ;
5.  type-specifier → int | void
6.  fun-declaration → type-specifier ID ( params ) compound-stmt
7.  params → param-list | void
8.  param-list → param-list , param | param
9.  param → type-specifier ID | type-specifier ID [ ]
10. compound-stmt → { local-declarations statement-list }
11. local-declarations → local-declarations var-declaration | empty
12. statement-list → statement-list statement | empty
13. statement → expression-stmt | compound-stmt | selection-stmt | iteration-stmt | return-stmt
14. expression-stmt → expression ; | ;
15. selection-stmt → if ( expression ) statement | if ( expression ) statement else statement
16. iteration-stmt → while ( expression ) statement
17. return-stmt → return ; | return expression ;
18. expression → var = expression | simple-expression
19. var → ID | ID [ expression ]
20. simple-expression → additive-expression relop additive-expression | additive-expression
21. relop → <= | < | > | >= | == | !=
22. additive-expression → additive-expression addop term | term
23. addop → + | -
24. term → term mulop factor | factor
25. mulop → * | /
26. factor → ( expression ) | var | call | NUM
27. call → ID ( args )
28. args → arg-list | empty
29. arg-list → arg-list , expression | expression
```

읽는 요령:

- **리스트**는 `X-list → X-list X | X` 꼴의 왼쪽 재귀 (2, 8, 11, 12, 29).
- **지역 변수 선언은 블록 맨 앞에만** 올 수 있다 (10: 선언들 다음에 문장들).
- **대입은 식(expression)이다** (18). `a = b = 3`처럼 오른쪽으로 이어진다.
- **연산자 우선순위가 문법 층으로 들어 있다**: `simple-expression`(비교) → `additive-expression`(+ -) → `term`(* /) → `factor`. 아래층일수록 먼저 묶인다 (§4 참고).
- 비교 연산은 한 번만 쓸 수 있다 (20): `a < b < c`는 문법 오류.
- **15번 규칙이 모호하다** (dangling else, §5).

## 3. 개념: Bottom-up 파싱과 conflict *(p.50~51)*

- **Shift-reduce 파싱**: 토큰을 스택에 쌓다가(shift), 스택 위쪽이 어떤 규칙의 오른쪽과 맞으면 그 부분을 왼쪽 non-terminal로 바꾼다(reduce). 마지막에 시작 기호 하나만 남으면 성공.
- **LALR(1)**: 다음 토큰 하나(**lookahead**)를 보고 shift할지 reduce할지 정하는 표를 쓰는 방식. Bison이 이 표를 만든다.
- **Conflict**: 표의 한 칸에 할 일이 두 개 이상 들어가는 것. 문법이 모호하거나 lookahead 하나로 정할 수 없을 때 생긴다.
  - **Shift/Reduce**: shift도 되고 reduce도 된다
  - **Reduce/Reduce**: 두 규칙으로 reduce가 된다
- 프로젝트 규칙: **경고(warning)라도 conflict를 전부 없애야 한다**. conflict 하나당 감점 *(p.66)*.
- 이론 배경: 중간고사 chapter-4 (LR(0), SLR, LR(1), LALR(1)).

## 4. 개념: 우선순위와 결합성 *(p.53, 55)*

`1 + 2 * 3`이 `(1+2)*3`이 아니라 `1+(2*3)`으로, `1 - 2 - 3`이 `(1-2)-3`으로 묶이게 하는 방법은 두 가지.

**방법 1. 문법을 층으로 나눈다** (C-Minus 문법 20~26번이 이 방식)

```
additive-expression → additive-expression addop term | term
term → term mulop factor | factor
```

- `*`는 아래층(`term`)에 있어서 먼저 묶인다 → 우선순위가 높다.
- 왼쪽 재귀(`additive-expression addop term`)라서 왼쪽부터 묶인다 → 왼쪽 결합.
- 이 문법은 모호하지 않아서 우선순위 선언이 필요 없다.

**방법 2. 모호한 문법 + Bison 선언**

```
%left PLUS MINUS
%left TIMES OVER
%%
exp : exp PLUS exp
    | exp TIMES exp
    | NUM
    ;
```

- `exp PLUS exp`는 모호하지만, 선언으로 conflict를 해결한다.
- **선언 순서가 우선순위**: 아래에 쓴 줄일수록 우선순위가 높다 (`TIMES`가 `PLUS`보다 높음).
- `%left`: 왼쪽 결합 / `%right`: 오른쪽 결합 / `%nonassoc`: 결합 불가 (`a < b < c`를 오류로) / `%token`: 우선순위 없는 토큰
- 해결 원리: conflict 지점에서 **규칙의 우선순위**(규칙의 마지막 terminal의 우선순위)와 **lookahead 토큰의 우선순위**를 비교한다. lookahead가 높으면 shift, 규칙이 높으면 reduce, 같으면 결합성으로 (`%left`면 reduce, `%right`면 shift).

**`%prec`**: 규칙의 우선순위를 다른 토큰의 것으로 지정한다 *(p.55)*.

```
%left '+' '-'
%left UMINUS
%%
exp : NUM               {$$ = $1;}
    | exp '+' exp       {$$ = $1 + $3;}
    | exp '-' exp       {$$ = $1 - $3;}
    | '-' exp %prec UMINUS  {$$ = -$2;}
    ;
```

- 단항 `-`는 이항 `-`와 같은 토큰이지만, `%prec UMINUS`로 이 규칙만 우선순위를 가장 높게 만든다. `UMINUS`는 실제 토큰이 아니라 우선순위 이름표.

## 5. 개념: Dangling else *(p.37~38)*

`if (a < 0) if (a > 3) a = 3; else a = 4;`의 `else`가 어느 `if`에 붙는지 문법(15번)만으로는 정해지지 않는다.

- (1) 바깥 if에 붙음: `if (a<0) { if (a>3) a=3; } else a=4;`
- (2) 안쪽 if에 붙음: `if (a<0) { if (a>3) a=3; else a=4; }`
- **규칙: else는 가장 가까운 if에 붙인다** → (2)

파서 입장에서는, `if ( expression ) statement`까지 스택에 있고 lookahead가 `else`일 때:

- reduce: 안쪽 if를 else 없는 if로 끝낸다 → else가 바깥 if에 붙음 (1)
- shift: else를 안쪽 if로 가져간다 → (2)

이것이 shift/reduce conflict이고, **shift를 고르면** 가장 가까운 if에 붙는다. Bison은 아무 선언이 없으면 기본으로 shift를 고르지만 경고가 남으므로, 선언으로 conflict 자체를 없애야 한다 (§9-6).

p.37 예제의 AST (내 파서 출력):

```
If Statement:
  Op: <
    Variable: name = a
    Const: 0
  If-Else Statement:
    Op: >
      Variable: name = a
      Const: 3
    Assign:
      Variable: name = a
      Const: 3
    Assign:
      Variable: name = a
      Const: 4
```

## 6. 개념: AST *(p.39~41, 56~58)*

- **AST**: 파싱 결과에서 괄호, 세미콜론, 중간 non-terminal 같은 문법용 정보를 빼고 의미 있는 구조만 남긴 트리. 다음 단계(semantic)가 이 트리를 순회한다.
- 출력은 AST를 **DFS(전위 순회)** 하면서 깊이만큼 들여쓴다 *(p.39)*.
- 노드를 `TreeNode` 구조체 하나로 표현한다. 자식은 `child[0..2]`, 같은 리스트의 다음 원소(형제)는 `sibling`.

```
Function(gcd) ── sibling ──> Function(main)
 ├ child[0]: Param(u) ── sibling ──> Param(v)
 └ child[1]: Compound
```

- 슬라이드 p.41은 객체지향식으로 보여준다: `class Function extends expr { expr params, cstmt; string name; Type type; }`. 함수 노드가 파라미터 서브트리(`params`), 본문 서브트리(`cstmt`), 이름, 타입을 가진다. C에서는 이것을 `TreeNode`의 `child[0]`, `child[1]`, `attr.name`, `type`으로 표현한다.

### 6-1. LR 파싱에서 AST 만들기 *(p.56~57)*

- 스택에 토큰/non-terminal과 함께 **그 부분의 서브트리 포인터**를 같이 쌓는다.
- 규칙 `X → α`로 **reduce할 때 X의 노드를 만든다**. α 부분의 서브트리들을 스택에서 꺼내 자식으로 붙이고, 새 노드를 다시 스택에 넣는다.

```
// S → E + S 로 reduce할 때
$3 = pop_stack();    // S의 서브트리
$2 = pop_stack();    // '+' (NULL)
$1 = pop_stack();    // E의 서브트리
$$ = new S($1, $3);
push_stack($$);
```

- 그래서 트리는 **아래(잎)부터 위로** 만들어진다. 노드를 만드는 순서 = reduce 순서.

## 7. 개념: Bison 명세 파일 *(p.50~55)*

```
Declaration Section     %{ C 선언 %} , %token, %left ... 선언
%%
Rules Section           규칙과 action
%%
User Function Section   yyerror, yylex, parse 등
```

- **Yacc**: Yet Another Compiler Compiler. **Bison**: GNU의 파서 생성기 (Yacc와 호환). 입력은 우선순위·결합성 선언이 붙은 LALR(1) 문법, 출력은 LALR(1) 파서 프로그램 *(p.50)*.
- `bison` (`yacc -d -v cminus.y`) → `y.tab.c`(파서, 메인 함수는 `yyparse()`), `y.tab.h`(토큰 번호 정의, `-d`), `y.output`(상태와 conflict 설명, `-v`) *(p.52, 59)*
- 옵션 *(p.59)*: `-d` 정의 파일(`y.tab.h`) / `-o 파일` 출력 파일 이름 (기본 `y.tab.c`) / `-t` 디버깅 지원 추가 / `-v` 설명 파일(`y.output`)
- `yyparse()`는 토큰이 필요할 때마다 `yylex()`를 부른다. 프로젝트에서는 `yylex()`가 `getToken()`을 부른다 *(p.51)*.
- **Rules Section** *(p.54~55)*
  - 선언하지 않은 이름은 전부 non-terminal
  - `non-terminal : 첫 번째 RHS | 두 번째 RHS ... ;`
  - ε 규칙은 비워 둔다 (`args : arg_list | /* empty */ ;`)
  - RHS 뒤 `{ }` 안이 action. **reduce할 때 실행**된다 *(p.58)*.
  - `$$`: 왼쪽 non-terminal의 값 / `$n`: 오른쪽 n번째 기호의 값
- **YYSTYPE**: `$$`, `$1`의 타입. 프로젝트에서는 `TreeNode *`.

### 7-1. `tiny.y` 예시 *(p.58)*

```
if_stmt : IF exp THEN stmt_seq END
            { $$ = newStmtNode(IfK);
              $$->child[0] = $2;
              $$->child[1] = $4;
            }
        | IF exp THEN stmt_seq ELSE stmt_seq END
            { $$ = newStmtNode(IfK);
              $$->child[0] = $2;
              $$->child[1] = $4;
              $$->child[2] = $6;
            }
        ;
```

- `$1`=IF, `$2`=exp, `$3`=THEN, `$4`=stmt_seq ... 토큰도 번호를 차지한다.
- `$$`(새 if 노드)의 자식으로 조건(`$2`), then 부분(`$4`), else 부분(`$6`)을 붙인다.

## 8. AST 출력 형식 *(p.39~49)*

| 노드 | 출력 | 자식 |
|---|---|---|
| 변수 선언 | `Variable Declaration: name = %s, type = %s` | 배열이면 크기 `Const` |
| 함수 선언 | `Function Declaration: name = %s, return type = %s` | 파라미터들, Compound |
| 파라미터 | `Parameter: name = %s, type = %s` / `Void Parameter` | - |
| 복합문 | `Compound Statement:` | 지역 선언들, 문장들 |
| if | `If Statement:` / `If-Else Statement:` | 조건, then, (else) |
| while | `While Statement:` | 조건, 몸체 |
| return | `Return Statement:` / `Non-value Return Statement` | (반환식) |
| 대입 | `Assign:` | 변수, 식 |
| 이항 연산 | `Op: %s` (`+`, `<=` ...) | 왼쪽, 오른쪽 |
| 상수 | `Const: %d` | - |
| 변수 사용 | `Variable: name = %s` | 배열이면 인덱스 식 |
| 호출 | `Call: function name = %s` | 인자들 |

- 타입 표기: `int`, `void`, `int[]`, `void[]` *(p.40)*
- 들여쓰기는 자식으로 내려갈 때마다 2칸. 슬라이드 예시 중 p.46의 `Variable Declaration: name = x, return type = int`는 오타로 보인다 (정답 출력과 p.40 형식은 `type =`).

전체 예시 *(p.39, p.65)*: gcd 프로그램 (소스는 3단계 노트 §2-2에 줄 번호와 함께 있음)

```
Syntax tree:
  Function Declaration: name = gcd, return type = int
    Parameter: name = u, type = int
    Parameter: name = v, type = int
    Compound Statement:
      If-Else Statement:
        Op: ==
          Variable: name = v
          Const: 0
        Return Statement:
          Variable: name = u
        Return Statement:
          Call: function name = gcd
            Variable: name = v
            Op: -
              Variable: name = u
              Op: *
                Op: /
                  Variable: name = u
                  Variable: name = v
                Variable: name = v
  Function Declaration: name = main, return type = void
    Void Parameter
    Compound Statement:
      Variable Declaration: name = x, type = int
      Variable Declaration: name = y, type = int
      Assign:
        Variable: name = x
        Call: function name = input
      Assign:
        Variable: name = y
        Call: function name = input
      Call: function name = output
        Call: function name = gcd
          Variable: name = x
          Variable: name = y
```

- `u-u/v*v`는 `u - ((u/v)*v)`로 묶인다. `/`와 `*`는 같은 층(`term`)이고 왼쪽 결합이라 `u/v`가 먼저.
- 주석은 스캐너에서 이미 사라져서 트리에 없다.

작은 예시 *(p.49)*: `int temp; temp = 3 + 5; func(temp);`

```
Variable Declaration: name = temp, type = int
Assign:
  Variable: name = temp
  Op: +
    Const: 3
    Const: 5
Call: function name = func
  Variable: name = temp
```

## 9. 핵심 코드

### 9-1. 고치는 파일 *(p.60~64)*

| 파일 | 할 일 |
|---|---|
| `main.c` | `NO_ANALYZE` TRUE, `TraceParse` TRUE (트리만 출력) |
| `globals.h` | `yacc/globals.h`로 덮어쓰고 "Syntax tree for parsing" 부분을 C-Minus용으로 |
| `util.c` | `printTree()`, 노드 생성 함수 |
| `cminus.y` | `yacc/tiny.y`를 복사해서 토큰 선언, 문법, action 작성 |
| `cminus.l` | 1단계 그대로 |

- `yacc/globals.h`는 토큰 enum 대신 Bison이 만든 `y.tab.h`를 include하고 `typedef int TokenType;`을 쓴다. 토큰 번호를 Bison이 정하기 때문.
- 빌드: `make cminus_parser` *(p.70)*

### 9-2. `globals.h`: 노드 종류와 `TreeNode` *(p.61~62)*

```c
typedef enum {DeclK,StmtK,ExpK} NodeKind;
typedef enum {VarDeclK,FunDeclK,ParamK} DeclKind;
typedef enum {CompK,IfK,WhileK,ReturnK} StmtKind;
typedef enum {AssignK,OpK,ConstK,IdK,CallK} ExpKind;

typedef enum {Void,Integer,VoidArray,IntegerArray,Undetermined} ExpType;

#define MAXCHILDREN 3

typedef struct treeNode
   { struct treeNode * child[MAXCHILDREN];
     struct treeNode * sibling;
     int lineno;
     NodeKind nodekind;
     union { DeclKind decl; StmtKind stmt; ExpKind exp;} kind;
     union { TokenType op;
             int val;
             char * name; } attr;
     ExpType type; /* 선언 노드: 선언된 타입 / 식 노드: 타입 검사 결과 (3단계) */
     struct BucketListRec * sym; /* IdK, CallK: 이 이름이 가리키는 심볼 (3단계 1차 순회에서 채움) */
   } TreeNode;
```

- Tiny의 `NodeKind`(Stmt, Exp 둘), `StmtKind`(If, Repeat, Assign, Read, Write)를 C-Minus 구조에 맞게 바꾼 것. 슬라이드는 이 부분을 자유롭게 바꿔도 된다고 한다.
- `nodekind` + `kind`: 노드가 무엇인지 (예: `ExpK` + `OpK` = 이항 연산)
- `attr`: 노드마다 하나만 쓰는 정보라 union. 연산 노드는 `op`, 상수는 `val`, 이름 있는 노드는 `name`.
- `type`: 선언 노드는 선언된 타입, 식 노드는 3단계에서 타입 검사 결과.
- `sym`: 2단계에서는 쓰지 않는다. 3단계에서 변수 사용·함수 호출 노드가 symbol table의 어느 심볼을 가리키는지 적어 둔다.
- if와 if-else는 같은 `IfK`이고 `child[2]`(else)가 있는지로 구분한다. return도 `child[0]`이 있는지로 구분.
- Void Parameter는 `name`이 NULL인 `ParamK` 노드.

### 9-3. `util.c`: 노드 생성과 `printTree()` *(p.63)*

```c
static TreeNode * newNode(NodeKind nodekind)
{
    TreeNode * t = (TreeNode *) malloc(sizeof(TreeNode));
    ...
    for (i = 0; i < MAXCHILDREN; i++) t->child[i] = NULL;
    t->sibling = NULL;
    t->nodekind = nodekind;
    t->lineno = lineno;   /* 기본값: 노드를 만드는 순간(reduce 시점)의 줄 */
    t->attr.name = NULL;
    t->type = Void;
    t->sym = NULL;
    return t;
}

TreeNode * newExpNode(ExpKind kind)
{
    TreeNode * t = newNode(ExpK);
    if (t != NULL) t->kind.exp = kind;
    return t;
}
/* newDeclNode, newStmtNode도 같은 모양 */

TreeNode * newTypeNode(ExpType type)   /* type_specifier용: 타입만 담는 노드 */
{
    TreeNode * t = newNode(DeclK);
    if (t != NULL) t->type = type;
    return t;
}
```

```c
void printTree( TreeNode * tree )
{
    int i;
    INDENT;                               /* 들여쓰기 +2 */
    while (tree != NULL) {                /* 형제들을 차례로 */
        printSpaces();
        if (tree->nodekind == DeclK) {
            switch (tree->kind.decl) {
                case VarDeclK:
                    fprintf(listing, "Variable Declaration: name = %s, type = %s\n",
                            tree->attr.name, typeName(tree->type));
                    break;
                ...
            }
        }
        else if (tree->nodekind == StmtK) {
            switch (tree->kind.stmt) {
                case IfK:
                    if (tree->child[2] == NULL)
                        fprintf(listing, "If Statement:\n");
                    else
                        fprintf(listing, "If-Else Statement:\n");
                    break;
                ...
            }
        }
        else if (tree->nodekind == ExpK) {
            switch (tree->kind.exp) {
                case OpK:
                    fprintf(listing, "Op: ");
                    printToken(tree->attr.op, "\0");   /* 1단계 함수 재사용 */
                    break;
                ...
            }
        }
        for (i = 0; i < MAXCHILDREN; i++)
            printTree(tree->child[i]);    /* 자식: 재귀 (한 단계 더 들여씀) */
        tree = tree->sibling;             /* 형제: 같은 깊이 */
    }
    UNINDENT;                             /* 들여쓰기 -2 */
}
```

- 자식은 재귀 호출로, 형제는 `while`로 돈다. 그래서 자식은 한 단계 더 들여쓰고 형제는 같은 깊이에 나온다.
- `INDENT`/`UNINDENT` 매크로가 들여쓰기를 자동으로 맞춘다.

### 9-4. `cminus.y`: 선언부

```
%{
#define YYPARSER
#include "globals.h"
#include "util.h"
#include "scan.h"
#include "parse.h"

#define YYSTYPE TreeNode *
static TreeNode * savedTree;   /* 완성된 AST를 parse()가 반환 */
static int yylex(void);
...
%}

%token IF ELSE WHILE RETURN INT VOID
%token ID NUM
%token ASSIGN EQ NE LT LE GT GE PLUS MINUS TIMES OVER
%token LPAREN RPAREN LBRACE RBRACE LCURLY RCURLY SEMI COMMA
%token ERROR

%nonassoc LOWER_THAN_ELSE
%nonassoc ELSE
```

- `%token`으로 선언한 이름이 `y.tab.h`에 번호로 들어가고, 1단계 `cminus.l`의 `return IF;` 등이 이 번호를 쓴다.
- 식의 우선순위는 문법 층으로 해결했으므로 `%left`가 필요 없다. 선언은 dangling else용 두 줄뿐.

### 9-5. 리스트 만들기 *(p.67 "see stmt_seq in tiny.y")*

```c
static TreeNode * append(TreeNode * list, TreeNode * node)
{
    TreeNode * t = list;
    if (t == NULL) return node;
    while (t->sibling != NULL)
        t = t->sibling;
    t->sibling = node;       /* 리스트 끝에 sibling으로 붙인다 */
    return list;
}
```

```
declaration_list    : declaration_list declaration
                        { $$ = append($1, $2); }
                    | declaration
                        { $$ = $1; }
                    ;
local_declarations  : local_declarations var_declaration
                        { $$ = append($1, $2); }
                    | /* empty */ { $$ = NULL; }
                    ;
```

- 리스트는 첫 원소 노드 하나로 대표하고, 나머지는 `sibling`으로 이어진다. tiny.y의 `stmt_seq` action과 같은 일을 함수로 뺀 것.
- 빈 리스트는 NULL. `append(NULL, x)`는 `x`.

### 9-6. dangling else 해결 (15번 규칙)

```
selection_stmt      : IF LPAREN expression RPAREN statement %prec LOWER_THAN_ELSE
                        { $$ = newStmtNode(IfK);
                          $$->child[0] = $3;
                          $$->child[1] = $5;
                          if ($5 != NULL) $$->lineno = $5->lineno;
                        }
                    | IF LPAREN expression RPAREN statement ELSE statement
                        { $$ = newStmtNode(IfK);
                          $$->child[0] = $3;
                          $$->child[1] = $5;
                          $$->child[2] = $7;
                          if ($7 != NULL) $$->lineno = $7->lineno;
                        }
                    ;
```

- conflict 지점: 스택에 `IF ( expression ) statement`, lookahead `ELSE`.
- 첫 규칙에 `%prec LOWER_THAN_ELSE`를 붙여 규칙 우선순위를 `LOWER_THAN_ELSE`로 만든다. `ELSE`가 선언에서 더 아래 줄이라 우선순위가 더 높다 → lookahead가 이김 → **shift** → else가 가까운 if에 붙는다.
- `%prec`를 빼면 실제로 conflict가 하나 생긴다 (`bison -v`의 `y.output`):

```
State 99 conflicts: 1 shift/reduce

State 99

   31 selection_stmt: IF LPAREN expression RPAREN statement •
   32               | IF LPAREN expression RPAREN statement • ELSE statement

    ELSE  shift, and go to state 102

    ELSE      [reduce using rule 31 (selection_stmt)]
    $default  reduce using rule 31 (selection_stmt)
```

- `•`은 지금 위치. 31번으로는 reduce할 수 있고 32번으로는 `ELSE`를 shift할 수 있어서 충돌한다. 대괄호 안이 버려진 쪽(reduce).
- `%prec`를 안 쓰고 `%nonassoc ELSE`만 쓰면 해결이 안 된다. 31번 규칙의 마지막 terminal은 `RPAREN`인데 우선순위가 없어서 비교할 수 없기 때문.

### 9-7. ID와 NUM을 중간 non-terminal로 감싸기 *(p.67)*

```
identifier          : ID
                        { $$ = newExpNode(IdK);
                          $$->attr.name = copyString(tokenString);
                        }
                    ;
number              : NUM
                        { $$ = newExpNode(ConstK);
                          $$->attr.val = atoi(tokenString);
                        }
                    ;
```

- `tokenString`은 스캐너가 **가장 최근에 읽은** 토큰의 lexeme이다. 파서가 lookahead를 읽으면 그 토큰으로 덮어쓰인다.
- 예: `var : ID | ID LBRACE expression RBRACE`처럼 쓰면, ID 다음에 `[`가 오는지 봐야 하므로 lookahead를 읽은 뒤에 reduce한다. 그때 `tokenString`에는 ID 이름이 아니라 `[`나 `;`가 들어 있다.
- `identifier : ID`처럼 감싸면, ID를 shift한 직후의 상태에서 할 일이 이 reduce 하나뿐이라 Bison이 **lookahead를 읽지 않고 바로 reduce**한다. 그때는 `tokenString`이 아직 그 ID의 이름이다.
- `tokenString`을 직접 저장하지 말고 `copyString()`으로 복사한다. 다음 토큰에서 덮어쓰이기 때문.
- tiny.y의 `assign_stmt : ID { savedName = ... } ASSIGN exp`처럼 규칙 중간에 넣는 action(intra-rule action)은 권장하지 않는다 *(p.67)*.

### 9-8. 선언 *(p.68)*

```
var_declaration     : type_specifier identifier SEMI
                        { $$ = newDeclNode(VarDeclK);
                          $$->attr.name = $2->attr.name;
                          $$->type = $1->type;
                          $$->lineno = $2->lineno;   /* 선언: identifier의 줄 */
                        }
                    | type_specifier identifier LBRACE number RBRACE SEMI
                        { $$ = newDeclNode(VarDeclK);
                          $$->attr.name = $2->attr.name;
                          $$->type = arrayOf($1->type);   /* int -> int[] */
                          $$->lineno = $2->lineno;
                          $$->child[0] = $4;         /* 배열 크기 */
                        }
                    ;
/* 타입만 담아 위 규칙에 넘기는 임시 노드 (트리에는 붙지 않는다) */
type_specifier      : INT  { $$ = newTypeNode(Integer); }
                    | VOID { $$ = newTypeNode(Void); }
                    ;
fun_declaration     : type_specifier identifier LPAREN params RPAREN compound_stmt
                        { $$ = newDeclNode(FunDeclK);
                          $$->attr.name = $2->attr.name;
                          $$->type = $1->type;       /* 반환 타입 */
                          $$->lineno = $2->lineno;
                          $$->child[0] = $4;         /* 파라미터 */
                          $$->child[1] = $6;         /* 본문 */
                        }
                    ;
params              : param_list { $$ = $1; }
                    | VOID
                        { $$ = newDeclNode(ParamK);  /* name == NULL: Void Parameter */
                          $$->type = Void;
                        }
                    ;
```

- `type_specifier`와 `identifier`는 정보만 넘기는 임시 노드. 선언 노드가 거기서 이름과 타입을 가져간다.
- `int f(void)`의 `void`와 `void x;`의 `void`는 같은 토큰이다. `void` 다음에 `)`가 오면 `params → VOID`, ID가 오면 `type_specifier → VOID`로 reduce하므로 lookahead로 구분되고 conflict가 없다.
- p.66의 "잠재적 오류" 세 가지가 여기서 갈린다: else 없는 if / void 파라미터 / 값 없는 return.

### 9-9. 문장

```
compound_stmt       : LCURLY local_declarations statement_list RCURLY
                        { $$ = newStmtNode(CompK);   /* lineno: '}'의 줄 */
                          $$->child[0] = $2;
                          $$->child[1] = $3;
                        }
                    ;
expression_stmt     : expression SEMI { $$ = $1; }
                    | SEMI            { $$ = NULL; }
                    ;
iteration_stmt      : WHILE LPAREN expression RPAREN statement
                        { $$ = newStmtNode(WhileK);
                          $$->child[0] = $3;
                          $$->child[1] = $5;
                          if ($5 != NULL) $$->lineno = $5->lineno;
                        }
                    ;
return_stmt         : RETURN SEMI
                        { $$ = newStmtNode(ReturnK); }
                    | RETURN expression SEMI
                        { $$ = newStmtNode(ReturnK);
                          $$->child[0] = $2;
                        }
                    ;
```

- 식 문장은 식 노드를 그대로 쓴다 (따로 "문장" 노드를 만들지 않음). 빈 문장 `;`은 NULL.

### 9-10. 식

이항 연산 노드는 도우미 함수 하나로 만든다.

```c
/* 이항 연산 노드: lhs op rhs (식이므로 줄 번호는 시작하는 줄 = lhs의 줄) */
static TreeNode * newOpNode(TokenType op, TreeNode * lhs, TreeNode * rhs)
{
    TreeNode * t = newExpNode(OpK);
    t->attr.op = op;
    t->child[0] = lhs;
    t->child[1] = rhs;
    t->lineno = lhs->lineno;
    return t;
}
```

```
/* 18 */
expression          : var ASSIGN expression
                        { $$ = newExpNode(AssignK);
                          $$->child[0] = $1;
                          $$->child[1] = $3;
                          $$->lineno = $1->lineno;   /* 식: 시작하는 줄 */
                        }
                    | simple_expression { $$ = $1; }
                    ;
/* 19 */
var                 : identifier { $$ = $1; }
                    | identifier LBRACE expression RBRACE
                        { $$ = $1;
                          $$->child[0] = $3;         /* 인덱스 */
                        }
                    ;
/* 20, 21: relop을 펼쳐서 연산자마다 규칙 하나 */
simple_expression   : additive_expression LE additive_expression { $$ = newOpNode(LE, $1, $3); }
                    | additive_expression LT additive_expression { $$ = newOpNode(LT, $1, $3); }
                    | additive_expression GT additive_expression { $$ = newOpNode(GT, $1, $3); }
                    | additive_expression GE additive_expression { $$ = newOpNode(GE, $1, $3); }
                    | additive_expression EQ additive_expression { $$ = newOpNode(EQ, $1, $3); }
                    | additive_expression NE additive_expression { $$ = newOpNode(NE, $1, $3); }
                    | additive_expression { $$ = $1; }
                    ;
/* 22, 23: addop을 펼침 */
additive_expression : additive_expression PLUS term  { $$ = newOpNode(PLUS, $1, $3); }
                    | additive_expression MINUS term { $$ = newOpNode(MINUS, $1, $3); }
                    | term { $$ = $1; }
                    ;
/* 24, 25: mulop을 펼침 */
term                : term TIMES factor { $$ = newOpNode(TIMES, $1, $3); }
                    | term OVER factor  { $$ = newOpNode(OVER, $1, $3); }
                    | factor { $$ = $1; }
                    ;
/* 26 */
factor              : LPAREN expression RPAREN { $$ = $2; }
                    | var    { $$ = $1; }
                    | call   { $$ = $1; }
                    | number { $$ = $1; }
                    ;
/* 27 */
call                : identifier LPAREN args RPAREN
                        { $$ = newExpNode(CallK);
                          $$->attr.name = $1->attr.name;
                          $$->lineno = $1->lineno;
                          $$->child[0] = $3;         /* 인자 */
                        }
                    ;
```

- 슬라이드 문법의 `relop`(21), `addop`(23), `mulop`(25)은 별도 non-terminal로 두지 않고 연산자 토큰을 규칙에 직접 썼다. 받아들이는 프로그램은 같고, 어떤 연산자인지가 규칙에 바로 보여서 action이 한 줄로 끝난다.
- `additive_expression PLUS term`에서 `$1`이 왼쪽, `$2`가 `PLUS` 토큰, `$3`이 오른쪽. 그래서 `newOpNode(PLUS, $1, $3)`.
- 괄호는 AST에 남지 않는다 (`$$ = $2`). 묶는 구조가 트리 모양으로 이미 표현되기 때문.
- 변수 사용은 `identifier`가 만든 `IdK` 노드를 그대로 쓰고, 인덱스가 있으면 자식으로 붙인다. 호출은 `CallK` 노드를 새로 만들어 이름과 줄을 옮긴다.

### 9-11. 추적: `a + b * c`의 AST가 만들어지는 순서

| 순서 | reduce | 만들어지는 노드 |
|---|---|---|
| 1 | identifier → ID (a) | `Variable a` |
| 2 | var → identifier, factor → var, term → factor, additive_expression → term | (같은 노드가 위로 전달) |
| 3 | (`+` shift) | |
| 4 | identifier → ID (b) ... term → factor | `Variable b` |
| 5 | (`*` shift) | |
| 6 | identifier → ID (c) ... factor → var | `Variable c` |
| 7 | term → term TIMES factor | `Op *` (자식 b, c) |
| 8 | additive_expression → additive_expression PLUS term | `Op +` (자식 a, `*`) |

```
Op: +
  Variable: name = a
  Op: *
    Variable: name = b
    Variable: name = c
```

- 4단계 뒤 lookahead가 `*`라서 `term`을 `additive_expression`으로 올리지 않고 `*`를 shift한다. 그래서 `*`가 먼저 묶인다.
- 연산자 노드는 양쪽 피연산자가 다 준비된 뒤(7, 8단계)에 만들어진다.

### 9-12. 줄 번호 *(p.68)*

| 노드 | 줄 번호 | 코드 |
|---|---|---|
| 변수·함수·파라미터 선언 | **identifier의 줄** | `$$->lineno = $2->lineno;` |
| 식 (대입, 이항 연산) | **시작하는 줄** = 왼쪽 피연산자의 줄 | `$$->lineno = $1->lineno;` |
| if, while | **끝나는 줄** = 마지막 문장의 줄 | `$$->lineno = $5->lineno;` |
| compound, return 등 나머지 | reduce 시점의 `lineno` = 마지막 기호의 줄 | 기본값 |

- 3단계 에러 메시지의 줄 번호가 이 값이라 중요하다 (3단계 노트 §5).
- `newNode()`의 기본값 `lineno`는 reduce 순간에 스캐너가 마지막으로 읽은 토큰의 줄이다. `}`나 `;`로 끝나는 규칙은 lookahead 없이 reduce되므로 그 기호의 줄이 된다.
- if/while은 else가 오는지 보려고 lookahead를 읽은 뒤 reduce하므로 기본값을 쓰면 다음 토큰의 줄이 된다. 그래서 마지막 문장의 줄을 직접 넣는다.

### 9-13. 의미 오류는 파서가 신경 쓰지 않는다 *(p.69)*

```
int main ( void a[] )
{
    void b;
    int c;
    d[1] = b + c;
}
```

void 변수, 초기화 안 된 변수, 선언 안 된 `d`가 있어도 문법만 맞으면 그대로 파싱된다. 이런 오류는 3단계에서 찾는다.

```
Function Declaration: name = main, return type = int
  Parameter: name = a, type = void[]
  Compound Statement:
    Variable Declaration: name = b, type = void
    Variable Declaration: name = c, type = int
    Assign:
      Variable: name = d
        Const: 1
      Op: +
        Variable: name = b
        Variable: name = c
```
