# Project 1: Scanner (Lexical Analysis)

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

*2026 Fall, Hunjun Lee*

기준 자료: `materials/기말고사/project/Project Overview.pdf` p.1~33. 코드: `~/sandbox/compiler-project/1_scanner/` (skeleton을 C-Minus용으로 고친 것, 제공된 테스트 2개 통과). 프로젝트는 채점하지 않고 기말고사에 관련 문제가 출제된다 (2026-10-26 LMS 공지).

## 1. 프로젝트 전체 그림 *(p.2, p.8)*

- 목표: **C-Minus 컴파일러**를 C로 구현. 컴파일러 앞부분(front-end)만 하고 Code Generation은 하지 않는다.
- 출발점은 교재(Louden)의 **Tiny 컴파일러** skeleton. Tiny용 코드를 C-Minus용으로 고쳐 나간다.

| 단계 | 입력 → 출력 | 만드는 것 | 도구 |
|---|---|---|---|
| 1. Scanner | 소스 문자열 → 토큰 | `scan.c`(DFA 직접 구현), `cminus.l`(Flex) | Flex |
| 2. Parser | 토큰 → AST | `cminus.y` | Bison |
| 3. Semantic | AST → 의미 오류 | `symtab.c`, `analyze.c` | - |

- 각 단계는 앞 단계 결과를 그대로 쓴다. Parser는 Flex로 만든 Scanner를 쓰고, Semantic은 Parser가 만든 AST를 쓴다.
- 환경 설정 *(p.3~7)*: Docker 이미지(`flex`, `bison`, `gcc` 포함)를 만들고 컨테이너 안에서 `skeleton.tar.gz`를 풀어 작업한다.

## 2. 개념: Token과 Lexeme

- **Scanner**: 소스 코드 문자열을 읽어 토큰 단위로 끊고, 인식한 토큰을 반환(또는 출력)하는 단계 *(p.10)*
- **Token**: 문법이 다루는 단어의 종류. 예: `ID`, `NUM`, `IF`, `PLUS`
- **Lexeme**: 그 토큰으로 인식된 실제 문자열. 예: 토큰 `ID`의 lexeme `gcd`
- 코드에서 토큰은 `TokenType` 값(`currentToken`), lexeme은 `tokenString` 배열에 들어간다.

## 3. C-Minus 어휘 규칙 *(p.11~12)*

- **예약어 6개** (소문자): `int void if else while return`
- **기호 19개**: `+ - * / < <= > >= == != = ; , ( ) [ ] { }`
- **ID** = letter (letter | digit)\*  → 문자로 시작, 이후 문자·숫자
- **NUM** = digit digit\*
- **공백** (스페이스, 줄바꿈, 탭): 토큰을 구분하는 데만 쓰고 버린다
- **주석** `/* ... */`
  - `//` 한 줄 주석은 없다
  - 중첩 안 됨: `/* /* */`에서 가운데 `/*`는 그냥 무시되고, 첫 `*/`에서 주석이 끝난다

예약어도 생김새는 ID 규칙에 맞는다. 그래서 일단 ID로 읽은 뒤 예약어 표에서 찾아 바꾸는 방식(DFA 버전)이나, 예약어 규칙을 ID 규칙보다 먼저 쓰는 방식(Flex 버전)으로 구분한다.

## 4. 개념: DFA로 토큰 인식하기 *(p.20~24)*

- **DFA**: 상태와 입력 문자에 따라 다음 상태가 하나로 정해지는 오토마타. 시작 상태에서 문자를 하나씩 읽으며 이동하다가 토큰이 끝나는 지점(DONE)에 도달하면 토큰 하나를 인식한다.
- Scanner의 DFA는 **최장 일치(longest match)** 를 따른다. `<=`를 보면 `<`와 `=` 두 토큰이 아니라 `<=` 한 토큰이다.
- 그래서 **한 글자를 더 읽어 봐야(lookahead)** 토큰이 끝났는지 알 수 있는 경우가 있다. 더 읽은 글자가 이 토큰에 속하지 않으면 되돌려 놓는다.
  - `getNextChar()`: 다음 글자를 읽는다
  - `ungetNextChar()`: 방금 읽은 글자를 되돌린다 (예: `<` 다음에 `a`가 오면 `a`를 되돌리고 `LT` 확정)

### 4-1. C-Minus DFA 상태 *(p.22)*

슬라이드 힌트의 상태 `INEQ, INLT, INGT, INNE, INOVER, INCOMMENT, INCOMMENT_`에 Tiny의 `INNUM, INID`를 합친 것.

```mermaid
stateDiagram-v2
    [*] --> START
    START --> START: 공백
    START --> INNUM: digit
    INNUM --> INNUM: digit
    INNUM --> DONE: 그 외 (되돌림) NUM
    START --> INID: letter
    INID --> INID: letter, digit
    INID --> DONE: 그 외 (되돌림) ID/예약어
    START --> INLT: <
    INLT --> DONE: = 이면 LE
    INLT --> DONE: 그 외 (되돌림) LT
    START --> INEQ: =
    INEQ --> DONE: = 이면 EQ
    INEQ --> DONE: 그 외 (되돌림) ASSIGN
    START --> INNE: !
    INNE --> DONE: = 이면 NE / 그 외 ERROR
    START --> INOVER: /
    INOVER --> DONE: 그 외 (되돌림) OVER
    INOVER --> INCOMMENT: *
    INCOMMENT --> INCOMMENT: * 아닌 글자
    INCOMMENT --> INCOMMENT_: *
    INCOMMENT_ --> INCOMMENT_: *
    INCOMMENT_ --> INCOMMENT: * / 아닌 글자
    INCOMMENT_ --> START: /
    START --> DONE: + - * ( ) [ ] { } ; , 한 글자 토큰
```

- `>`는 `<`와 같은 모양(`INGT`)이라 그림에서 생략했다.
- 주석이 끝나면 토큰을 만들지 않고 **START로 돌아간다**. 주석은 공백처럼 버려진다.
- 주석 안에서 `*`를 본 상태(`INCOMMENT_`)가 따로 필요한 이유: `*/`의 `*`인지 그냥 `*`인지 다음 글자를 봐야 알기 때문. `**/`처럼 `*`가 연달아 오면 `INCOMMENT_`에 머문다.

### 4-2. 슬라이드 예시: Tiny의 `:=` *(p.24)*

- `START --:--> INASSIGN --=--> DONE`. `:` 다음에 `=`가 아니면 되돌리고 ERROR.
- Tiny의 대입 연산자 예시일 뿐이고, C-Minus의 대입은 `=`이다.

## 5. 개념: Lex / Flex *(p.26~32)*

- **Flex**: 정규식으로 토큰 패턴을 적으면, 그 패턴을 인식하는 스캐너 C 코드(`lex.yy.c`)를 자동으로 만들어 주는 도구. 보통 yacc(bison)와 같이 쓴다.
- 사용: `flex cminus.l` → `lex.yy.c` 생성 → `gcc lex.yy.c ... -lfl`
- 생성된 스캐너 함수는 **`yylex()`**: 호출할 때마다 토큰 하나를 인식하고, 그 규칙 action의 `return` 값을 반환한다.

### 5-1. 명세 파일의 3개 섹션 *(p.27~28, 32)*

```
Definition Section      %{ C 선언 %} , 정규식 이름 정의 (digit [0-9] 등)
%%
Rules Section           패턴   {action(C 코드)}
%%
User Function Section   lex.yy.c에 그대로 복사되는 함수들
```

- **Definition**: `%{ %}` 사이에 C 헤더·변수 선언. 복잡한 패턴에 이름을 붙인다 (`letter [a-zA-Z]`)
- **Rules**: 패턴과, 그 패턴이 맞았을 때 실행할 action. 패턴은 `"문자열"`이나 `{이름}`으로 쓴다
- **User function**: 사용자 함수. 프로젝트에서는 여기에 `getToken()`이 있다
- `yytext`: 방금 인식한 lexeme의 첫 글자를 가리키는 포인터 / `yyleng`: lexeme 길이 *(p.31)*

### 5-2. 여러 패턴이 맞을 때의 규칙

- **가장 긴 것**이 이긴다: `<=` 입력에는 `"<"`보다 `"<="`가 이긴다. `/*`도 `"/"`보다 길어서 주석 규칙이 이긴다.
- 길이가 같으면 **먼저 쓴 규칙**이 이긴다: `if` 입력은 `"if"`와 `{identifier}`가 같은 길이로 맞으므로, 예약어 규칙을 identifier보다 위에 써야 한다.
- 이론 배경은 중간고사 chapter-2 "Multiple Matches"(p.14)와 "Lex/Flex" 절.

### 5-3. 슬라이드 예제

`partial.l` *(p.29)*: 패턴 → action 대응

```
digit       [0-9]
letter      [a-zA-Z]
%%
if          {return "IF";}
{letter}+   {return "Identifier";}
{digit}+    {return "decimal";}
```

`count.l` *(p.30)*: 줄 수와 글자 수 세기

```c
%{
#include <stdio.h>
int num_lines = 0;
int num_chars = 0;
%}
%%
\n      {++num_lines; ++num_chars;}
.       {++num_chars;}
%%
main()
{
    yylex();   /* rules section 실행 */
    printf("%d, %d", num_chars, num_lines);
}
```

`complex.l` *(p.31)*: `a`, `an`, `the`는 관사로, 나머지 소문자 단어는 `???`로 출력

```c
%%
[ \t]   {/* skip whitespace */}
a   |
an  |
the     {printf("%s: is an article\n", yytext);}
[a-z]+  {printf("%s: ???\n", yytext);}
%%
```

- `a |`의 `|`는 "다음 규칙과 같은 action"이라는 뜻.

p.32의 코드(`identifier {letter}+`, `{ ... }` 주석 처리)는 skeleton의 **Tiny용** `cminus.l`이다. C-Minus는 ID에 숫자가 들어갈 수 있고 주석이 `/* */`이다.

## 6. 출력 형식 *(p.13~15)*

```
	4: reserved word: int
	4: ID, name= gcd
	4: (
	6: NUM, val= 0
	17: EOF
```

- 줄 맨 앞에 **탭**, 줄 번호, `: `, 토큰 문자열 순서. 탭과 스페이스를 섞으면 감점.
- 토큰 문자열: `reserved word: %s` / `ID, name= %s` / `NUM, val= %s` / 기호는 그대로 (`<=`, `==`, `=` ...)
- 주석과 공백은 출력되지 않는다. 마지막 줄 다음에 `EOF`.
- 실행: `./cminus_cimpl test.cm` (DFA 버전), `./cminus_lex test.cm` (Flex 버전). 두 결과가 같아야 한다.

## 7. 핵심 코드

### 7-1. 고치는 파일 *(p.16~19, 33)*

| 파일 | 할 일 | DFA 버전 | Flex 버전 |
|---|---|---|---|
| `globals.h` | `TokenType`을 C-Minus 토큰으로 교체 | O | O |
| `main.c` | `NO_PARSE`, `TraceScan`을 TRUE로 | O | O |
| `util.c` | `printToken()`을 C-Minus 토큰용으로 | O | O |
| `scan.c` | 예약어 표, `getToken()`의 DFA | O | 안 씀 |
| `cminus.l` | 토큰 규칙 | 안 씀 | O |

- Flex 버전에서 `scan.c`를 안 쓰는 이유: `getToken()`의 몸통(토큰 인식)을 Flex가 만든 `yylex()`가 대신하기 때문 *(p.33)*.
- 빌드: `make cminus_cimpl`, `make cminus_lex` *(p.19)*

### 7-2. `globals.h`: 토큰 정의 *(p.17)*

```c
#define MAXRESERVED 6

typedef enum
    /* book-keeping tokens */
   {ENDFILE,ERROR,
    /* reserved words (C-Minus: 6개) */
    IF,ELSE,WHILE,RETURN,INT,VOID,
    /* multicharacter tokens */
    ID,NUM,
    /* special symbols (C-Minus: 19개) */
    ASSIGN,EQ,NE,LT,LE,GT,GE,PLUS,MINUS,TIMES,OVER,
    LPAREN,RPAREN,LBRACE,RBRACE,LCURLY,RCURLY,SEMI,COMMA
   } TokenType;
```

- Tiny 토큰(`then, end, repeat, until, read, write`)은 지운다.
- 이름 주의: `[ ]`가 `LBRACE/RBRACE`, `{ }`가 `LCURLY/RCURLY` (슬라이드 p.17 표기). `=`는 `ASSIGN`, `==`는 `EQ`.

### 7-3. `main.c`: 스캐너만 돌리는 설정 *(p.16)*

```c
#define NO_PARSE TRUE      /* 파서 없이 스캐너만 */
...
int TraceScan = TRUE;      /* 토큰을 인식할 때마다 출력 */
...
#if NO_PARSE
  while (getToken()!=ENDFILE);   /* EOF까지 토큰을 계속 읽는다 */
#else
```

- `NO_PARSE` 같은 매크로가 어느 단계까지 컴파일할지 정하고, `Trace*` 변수가 무엇을 출력할지 정한다. 단계마다 이 값만 바꾼다 (2단계: `NO_ANALYZE`, `TraceParse` / 3단계: `NO_CODE`).

### 7-4. `scan.c`: 예약어 표 *(p.21)*

```c
static struct
    { char* str;
      TokenType tok;
    } reservedWords[MAXRESERVED]
   = {{"if",IF},{"else",ELSE},{"while",WHILE},
      {"return",RETURN},{"int",INT},{"void",VOID}};

static TokenType reservedLookup (char * s)
{ int i;
  for (i=0;i<MAXRESERVED;i++)
    if (!strcmp(s,reservedWords[i].str))
      return reservedWords[i].tok;
  return ID;
}
```

- DFA는 예약어를 따로 인식하지 않는다. ID로 다 읽은 뒤 `reservedLookup()`이 표에 있으면 예약어 토큰으로 바꾼다.

### 7-5. `scan.c`: `getToken()`의 뼈대 *(p.22~23)*

```c
TokenType getToken(void)
{  int tokenStringIndex = 0;   /* tokenString에 저장할 위치 */
   TokenType currentToken;     /* 반환할 토큰 */
   StateType state = START;    /* 항상 START에서 시작 */
   int save;                   /* 이 글자를 tokenString에 저장할지 */
   while (state != DONE)
   { int c = getNextChar();
     save = TRUE;
     switch (state)
     { case START: ...
       case INLT: ...
       ...
     }
     if ((save) && (tokenStringIndex <= MAXTOKENLEN))
       tokenString[tokenStringIndex++] = (char) c;
     if (state == DONE)
     { tokenString[tokenStringIndex] = '\0';
       if (currentToken == ID)
         currentToken = reservedLookup(tokenString);
     }
   }
   if (TraceScan) {
     fprintf(listing,"\t%d: ",lineno);
     printToken(currentToken,tokenString);
   }
   return currentToken;
}
```

- `while` 한 바퀴 = 글자 하나 읽고 상태 하나 이동.
- `switch (state)` 안의 각 `case`가 DFA의 상태 하나, 그 안의 `if`가 전이 화살표.
- `save`: lexeme에 넣을 글자인지. 공백, 되돌린 글자, 주석 글자는 `FALSE`.

### 7-6. `scan.c`: START 상태

```c
case START:
  if (isdigit(c))
    state = INNUM;
  else if (isalpha(c))
    state = INID;
  else if (c == '=')
    state = INEQ;
  else if (c == '<')
    state = INLT;
  else if (c == '>')
    state = INGT;
  else if (c == '!')
    state = INNE;
  else if (c == '/')
    state = INOVER;
  else if ((c == ' ') || (c == '\t') || (c == '\n'))
    save = FALSE;                 /* 공백: 버리고 START 유지 */
  else
  { state = DONE;                 /* 한 글자로 끝나는 토큰 */
    switch (c)
    { case EOF:
        save = FALSE;
        currentToken = ENDFILE;
        break;
      case '+':
        currentToken = PLUS;
        break;
      ...
      case '{':
        currentToken = LCURLY;
        break;
      ...
      default:
        currentToken = ERROR;
        break;
    }
  }
  break;
```

- 다음 글자를 봐야 하는 시작 글자(`= < > ! /`, 숫자, 문자)는 중간 상태로 가고, 나머지 기호는 바로 DONE.

### 7-7. `scan.c`: 두 글자 연산자 *(p.22 "Ex) `<` vs. `<=`")*

```c
case INLT:
  state = DONE;
  if (c == '=')
    currentToken = LE;
  else
  { ungetNextChar();   /* '='가 아니면 읽은 글자를 되돌린다 */
    save = FALSE;      /* 되돌린 글자는 lexeme에 넣지 않는다 */
    currentToken = LT;
  }
  break;
```

- `INEQ`(`=`/`==`), `INGT`(`>`/`>=`)도 같은 모양. `INNE`는 `!` 다음이 `=`가 아니면 `ERROR`.

추적 예시: 입력 `a<b`

| 읽은 글자 | 상태 변화 | save | tokenString | 결과 |
|---|---|---|---|---|
| `a` | START → INID | O | `a` | |
| `<` | INID → DONE (`<` 되돌림) | X | `a` | ID `a` |
| `<` | START → INLT | O | `<` | |
| `b` | INLT → DONE (`b` 되돌림) | X | `<` | LT |
| `b` | START → INID | O | `b` | |

### 7-8. `scan.c`: 나눗셈과 주석

```c
case INOVER:
  save = FALSE;
  if (c == '*')
  { state = INCOMMENT;     /* 주석 시작: 토큰을 만들지 않고 계속 */
    tokenStringIndex = 0;  /* 저장해 둔 '/'를 버림 */
  }
  else
  { ungetNextChar();
    state = DONE;
    currentToken = OVER;
  }
  break;
case INCOMMENT:
  save = FALSE;
  if (c == EOF)
  { state = DONE;
    currentToken = ENDFILE;
  }
  else if (c == '*') state = INCOMMENT_;
  break;
case INCOMMENT_:
  save = FALSE;
  if (c == EOF)
  { state = DONE;
    currentToken = ENDFILE;
  }
  else if (c == '/') state = START;      /* 주석 끝 */
  else if (c != '*') state = INCOMMENT;  /* '**'면 그대로 INCOMMENT_ */
  break;
```

- 주석이 끝나면 DONE이 아니라 **START**로 간다. `getToken()`이 끝나지 않고 다음 토큰을 계속 찾는다.

추적 예시: 입력 `/* a **/ x`

| 읽은 글자 | 상태 변화 |
|---|---|
| `/` | START → INOVER |
| `*` | INOVER → INCOMMENT |
| ` `, `a`, ` ` | INCOMMENT 유지 |
| `*` | INCOMMENT → INCOMMENT_ |
| `*` | INCOMMENT_ 유지 |
| `/` | INCOMMENT_ → START (주석 끝) |
| ` ` | START (공백 버림) |
| `x` | START → INID → ... → ID `x` |

### 7-9. `scan.c`: 숫자와 ID

```c
case INNUM:
  if (!isdigit(c))
  { ungetNextChar();
    save = FALSE;
    state = DONE;
    currentToken = NUM;
  }
  break;
case INID:
  if (!isalnum(c))  /* ID = letter (letter | digit)* */
  { ungetNextChar();
    save = FALSE;
    state = DONE;
    currentToken = ID;
  }
  break;
```

- Tiny는 `isalpha`(문자만)였고, C-Minus는 ID 안에 숫자가 들어가므로 `isalnum`으로 바꾼다.
- 숫자로 시작하는 `12ab`는 ID가 아니라 `NUM 12`, `ID ab` 두 토큰이 된다.

### 7-10. `util.c`: `printToken()` *(p.18)*

```c
void printToken( TokenType token, const char* tokenString )
{ switch (token)
  { case IF:
    case ELSE:
    case WHILE:
    case RETURN:
    case INT:
    case VOID:
      fprintf(listing,
         "reserved word: %s\n",tokenString);
      break;
    case ASSIGN: fprintf(listing,"=\n"); break;
    case EQ: fprintf(listing,"==\n"); break;
    case NE: fprintf(listing,"!=\n"); break;
    case LT: fprintf(listing,"<\n"); break;
    case LE: fprintf(listing,"<=\n"); break;
    ...
    case ENDFILE: fprintf(listing,"EOF\n"); break;
    case NUM:
      fprintf(listing,
          "NUM, val= %s\n",tokenString);
      break;
    case ID:
      fprintf(listing,
          "ID, name= %s\n",tokenString);
      break;
    case ERROR:
      fprintf(listing,
          "ERROR: %s\n",tokenString);
      break;
    ...
  }
}
```

- 줄 번호와 탭은 `getToken()`이 먼저 찍고(`"\t%d: "`), 토큰 문자열은 여기서 찍는다.
- 2단계에서 AST의 연산자를 출력할 때(`Op: <=`)도 이 함수를 쓴다.

### 7-11. `cminus.l`: Flex 버전 *(p.33)*

```
digit       [0-9]
number      {digit}+
letter      [a-zA-Z]
identifier  {letter}({letter}|{digit})*
newline     \n
whitespace  [ \t]+

%%

"if"            {return IF;}
"else"          {return ELSE;}
"while"         {return WHILE;}
"return"        {return RETURN;}
"int"           {return INT;}
"void"          {return VOID;}
"=="            {return EQ;}
"!="            {return NE;}
"<="            {return LE;}
">="            {return GE;}
"="             {return ASSIGN;}
"<"             {return LT;}
">"             {return GT;}
"+"             {return PLUS;}
...
";"             {return SEMI;}
","             {return COMMA;}
{number}        {return NUM;}
{identifier}    {return ID;}
{newline}       {lineno++;}
{whitespace}    {/* skip whitespace */}
"/*"            {
                    int c;
                    int prev = 0;
                    while (1) {
                        c = input();
                        if (c == EOF || c == 0) break;     /* 닫히지 않은 주석 */
                        if (c == '\n') lineno++;
                        if (prev == '*' && c == '/') break; /* 주석 끝 */
                        prev = c;
                    }
                }
.               {return ERROR;}
```

- Tiny에서 바꾼 것: 예약어·기호 규칙, `identifier`의 정의, 주석 규칙 (`"{"` → `"/*"`).
- 예약어 규칙이 `{identifier}`보다 **위에** 있어야 한다 (길이가 같으면 먼저 쓴 규칙이 이김).
- `"=="`과 `"="`의 순서는 상관없다. 입력이 `==`이면 더 긴 `"=="`이 이긴다.
- 주석은 정규식 하나로 쓰기 까다로워서, `/*`를 만나면 action 안에서 `input()`으로 한 글자씩 직접 읽으며 `*/`를 찾는다. DFA 버전의 INCOMMENT/INCOMMENT_와 같은 일을 `prev`(직전 글자) 변수로 한다.
- 줄바꿈 규칙에서 `lineno++`. 주석 안의 줄바꿈은 정규식을 거치지 않으므로 action에서 직접 센다.
- `return`이 없는 action(공백, 줄바꿈, 주석)은 토큰을 반환하지 않고 `yylex()`가 다음 패턴을 계속 찾는다.

### 7-12. `cminus.l`: `getToken()` (User Function Section)

```c
TokenType getToken(void)
{ static int firstTime = TRUE;
  TokenType currentToken;
  if (firstTime)
  { firstTime = FALSE;
    lineno++;          /* 첫 줄 번호를 1로 */
    yyin = source;     /* Flex가 읽을 파일 */
    yyout = listing;
  }
  currentToken = yylex();                    /* Flex가 만든 스캐너 호출 */
  strncpy(tokenString,yytext,MAXTOKENLEN);   /* lexeme 복사 */
  if (TraceScan) {
    fprintf(listing,"\t%d: ",lineno);
    printToken(currentToken,tokenString);
  }
  return currentToken;
}
```

- skeleton 그대로다. 나머지 코드(`main.c`, 2단계 파서)는 `getToken()`만 부르므로 DFA 버전이든 Flex 버전이든 똑같이 쓸 수 있다.
- 파일 끝에서 `yylex()`는 0을 반환하고, 0이 `ENDFILE`이다.
