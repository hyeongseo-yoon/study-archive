# Chapter 11: Software Security (수업노트)

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

슬라이드 번호는 PDF 페이지 기준(`p.N`).

## 1. 소프트웨어 관련 보안 공격들 *(p.2~3)*

| 분류 | 예 |
|---|---|
| Buffer overflow | Stack smashing, heap overflow, function pointer overflow |
| **Control Flow Integrity** 위반 | Return-into-libc, **GOT attack**, ROP, **format-string attack** |
| (Web, network) | XSS, CSRF, SQLi, Heartbleed, Log4j |
| (HW-SW) | 멜트다운, 스펙터(CPU), **rowhammer**(DRAM), side-channel attack |

## 2. 소프트웨어를 안전하게 만드는 방법 *(p.4~5)*

| 단계 | 방법 |
|---|---|
| 전체 설계 | **Security engineering** |
| 개발 | 고수준 언어, Secure coding, **Formal checking**(formal verification, model checking), **Static analysis**, **Dynamic analysis**(regression, fuzz, concolic testing) |
| 컴파일러 | `gcc -Wall -Wextra`, `clang -Weverything`, Stack-shield, StackGuard |
| 런타임 | StackGuard, DEP, ASLR |

## 3. Security Engineering / 안전한 언어 / Secure Coding *(p.6~8)*

**Security engineering (보안공학)**: IT 시스템에 보안 기술을 적용하는 체계적 프로세스·방법론을 연구하는 학문. 안전성·경제성·현실성을 고려해 설계·구현·시험·개선 방법론을 수립.

**Type-safe language**: ML, OCaml, Erlang, Rust, Haskell 등. (C, C++, 어셈블리는 취약)
- 단점: 느림, 임베디드에 쓰기 어려움, 기존 코드 변환 필요, 라이브러리 부족, 숙련 프로그래머 부족

**Secure coding**: 사이버 공격의 원인인 보안 취약점을 제거해 안전한 SW를 개발하는 기법 (취약 API 금지, 에러처리 구체화, NULL 체크, 버퍼 크기 체크).

## 4. Formal Checking *(p.9~17)*

**Formal specification**: 프로그램이 가져야 할 목표·성질을 명세.

**Formal verification**: 프로그램이 spec을 만족함을 **수리·논리적으로 증명**.
- 예: **Coq** (간단한 코드 검증에 적합, quick-sort 검증)
- 단점: 복잡한 프로그램은 거의 불가능, 증명 가능한 spec은 너무 단순해서 쓸모없는 경우가 많음

**Model checking**: 타겟 시스템이 **시간 논리(CTL)** 로 표현된 요구조건을 충족하는지 **기계적으로** 검사. 요구조건은 수동 작성, 문제가 있으면 **반례(counter-example)** 를 보여줌. *(p.10)*
- **CEGAR** (Counter-Example Guided Abstraction Refinement): 반례를 이용해 모델의 추상화→구체화를 **자동으로** 반복
- **Microsoft SLAM**: C 언어에 대한 CEGAR 완전 자동화
- 기타 도구: Java Pathfinder, SPIN

### Symbolic Execution *(p.11~14)*

**Symbolic execution**: 프로그램 입력을 **심볼값**으로 두고, 분기 조건을 **constraint 식**으로 만들어, 그 식을 풀어서 각 경로에 도달하는 입력을 찾는 기법.

예 *(p.12)*:
```c
int f() { y = read(); z = y * 2; z2 = z*3;
          if (z2 == 12) { fail(); }
          else { printf("OK"); } }
```
- `y = L` → `z = 2L` → `z2 = 6L`
- `6L == 12`를 풀면 `L = 2` → `y = 2`이면 `fail()` 도달

**SMT Solver** (Satisfiability Modulo Theory): constraint를 푸는 도구. **SMT = SAT + α** *(p.13)*
- **SAT**: Boolean 식을 참으로 만드는 변수 할당이 존재하는가?
- α: 실수, 정수, 리스트, 배열, 비트벡터, 문자열 등 복잡한 식
- 예: **Z3**(Microsoft), Minisat, Chaff, GRASP

단점 *(p.14)*: 루프 분석 어려움, 프로그램이 길면 constraint 폭발, SMT는 **NP-hard 혹은 undecidable**, 환경(키보드, 네트워크, 인터럽트) 모델링 어려움

### SLAM *(p.15~16, 36~47)*

**SLAM**: API를 쓰는 클라이언트가 API의 **상태 기반 사용 규칙**을 지키는지 검사하는 Microsoft Research의 프로그램 분석(소프트웨어 모델 체킹) 엔진.
- 적용: WDK의 **Static Driver Verifier (SDV)** (디바이스 드라이버 검증)
- CEGAR 흐름: **SLIC rule** + 프로그램 → `slic` → **c2bp**(boolean program 생성) → **bebop**(모델 체킹) → 에러 경로 발견 시 **newton**(실제 C에서 가능한 경로인지 확인, 불가능하면 새 predicate 추가) → 반복 *(p.16, 39)*
- **SLIC**: 규칙을 기술하는 유한 상태 언어 (C 문법, temporal safety property) *(p.40)*
- 예: SpinLock 규칙 - Unlocked에서 Release 또는 Locked에서 Acquire하면 Error *(p.41~47)*
  - 처음엔 boolean program에서 에러 경로가 나오지만, newton이 `b : (nPacketsOld == nPackets)` predicate를 추가하면 에러 경로가 사라짐 → 규칙 준수 확인

### Bounded Model Checking *(p.17)*

**Bounded model checking**: 주어진 **경로 길이까지만** 모델을 검사하는 방법. 루프를 정해진 횟수만큼 펼쳐서 검사.
- 예: `for i=2 to 9 do x=x*i` → `x1=1; x2=x1*2; ... x9=x8*9`
- 도구: **CBMC**, LLBMC, JBMC

## 5. Static Analysis *(p.18~23)*

**Static analysis (정적 분석)**: 코드를 **실행하지 않고** 분석해 버그·보안 취약점을 찾는 기법.

정적 분석 종류 *(p.19)*:
| 분석 | 질문 |
|---|---|
| **Reaching Definition** | `x:=a` 대입이 프로그램 어느 위치들까지 유효한가? |
| **Available Expressions** | 각 위치에서 이미 계산되고 변경되지 않은 식은? |
| **Very Busy Expressions** | 각 위치 출구에서 반드시 쓰일 식은? |
| **Live Variable** | 각 위치 출구에서 살아있는(이후에 쓰일) 변수는? → **dead code 제거**에 사용 |
| **Value Set** | 각 위치에서 변수/메모리가 가질 수 있는 값은? |

사례 *(p.20~21)*:
- **gzip**: `strcpy(ifname, iname)`으로 `argv` 입력이 고정 크기 `ifname[MAX_PATH_LEN]`에 복사 → **buffer overrun** (strcpy 모델 필요)
- **muh** (IRC 도구): 로그 파일에서 읽은 문자열 `s`를 **format 인자로** `vsnprintf`에 넘김 → **format string violation**

도구: Coverity, Veracode(SAST), Fortify. 많이 찾지만 전부는 못 찾음 *(p.22)*

장점/한계 *(p.23)*:
- 장점: 실행 없이 분석
- 한계: 정확한 분석은 **undecidable** (예: 입력에 따라 `z`가 1인지 2인지 + `S()`가 끝나는지)
- 어려운 점: 유연한 타입, **포인터 분석**, format string·가변 인자, 예외처리 분석

## 6. Dynamic Analysis *(p.24~34)*

**Dynamic analysis (동적 분석)**: 코드를 **실행하면서** 버그·취약점을 찾는 기법.

| 기법 | 설명 |
|---|---|
| **Regression testing** | spec에 정해진 **합법적 입력**으로 테스트 (버그 찾기) |
| **Fuzz testing** | spec을 **벗어나는 입력**으로 테스트 (취약점 찾기) |
| **Dynamic taint analysis** | 외부 입력을 오염(tainted)으로 표시해 데이터 흐름 추적 |
| **Concolic testing** | symbolic + concrete 실행 (KLEE, CREST, s2e, SAGE) |

### Fuzz Testing *(p.25~29)*

**Fuzzing**: 대상 프로그램이 다루는 데이터를 **조금씩 비정상적으로** 생성·주입해서 버그/취약점을 찾는 방법.
- 장점: 간단, **false positive 0%** (실제로 크래시가 나니까)
- 단점: 취약점을 찾을 확률이 낮음
- 과정: ① 테스트 케이스 자동 생성(파일 기반 .pdf/.png, 네트워크 기반 http/SNMP, API 기반) ② 실행 및 모니터링
- HTTP 예 *(p.27)*: `AAAA...AAAA /index.html HTTP/1.1`, `GET ///////index.html`, `GET %n%n%n%n.html`, `HTTTTTTTP/1.1` 등
- 실적 *(p.28)*: iPhone Mobile Safari, RealPlayer 취약점 10건(MP3 ID3v2 heap overflow 등), MS Word buffer overflow 등
- **Blackbox fuzzing 단점** *(p.29)*: 경우의 수가 너무 많음 (100바이트 헤더 → 2^800가지)

### Taint Analysis *(p.30)*

**Taint analysis**: **외부 입력을 의심스러운(tainted) 데이터로 간주**하고 실행 중 데이터 흐름을 추적해서, exploit 가능 지점(제어 이동 등)에 tainted 데이터가 도달하는지 검사.
- 장점: 다양한 종류의 버그 탐지
- 단점: **false positive(/negative) 높음**

### Concolic Testing *(p.31~34)*

**Concolic testing**: **Con**crete 실행 + Symb**olic** 실행. 실제 입력으로 실행하면서 경로의 symbolic constraint를 모으고, **마지막 경로 조건을 부정(negate)** 해서 SMT 솔버로 새 입력을 만들어 새 경로를 탐색.

예 *(p.32)*:
1. `x=0, y=0`으로 실행 → `x != 100000` 조건 얻음
2. 부정 → SMT: `x=100000, y=0`
3. 실행 → `x >= z` 조건에서 막힘 → 뒷부분 부정 `x < z (=2y)`
4. SMT: `x=100000, y=50001` → **에러 도달**

- 장점: fuzzing보다 **code coverage를 효율적으로** 높임, 순수 symbolic보다 실용적
- 단점: 복잡한 코드에서 non-deterministic, poor coverage. SMT 솔버가 못 푸는 경우 (`if SHA256(input) == 0xdeadbeef` → 해시 충돌 못 찾음)

### Microsoft SAGE *(p.34)*
- Z3 SMT 솔버 사용, 세계 최대 퍼징 랩 (500+ machine years)
- Windows 보안 버그의 **1/3을 SAGE가 발견**, MS에서 매일 사용

## 7. Conclusion *(p.35)*

- 소프트웨어 보안 공격들
- 안전한 SW 만들기: Security engineering, Secure coding, Formal checking, Static/Dynamic analysis, 컴파일 단계·런타임 단계 방어
