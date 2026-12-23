# Chapter 12: Software Defense, Secure Coding (수업노트)

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

슬라이드 번호는 PDF 페이지 기준(`p.N`).

## 1. 교재 나머지 챕터 overview *(p.3~6)*

- Ch.12 **OS Security**: OS hardening, Application security, Linux/Unix·Windows·Virtualization security
- Ch.13 **Cloud & IoT Security**
- Part 3 Management: IT 보안 관리·위험 평가, 통제·계획·절차, 물리 보안, 인적 보안, 보안 감사, 법·윤리
- Part 4~5: 대칭키, 공개키, SSL/TLS(Ch.22), IPSec(Ch.23), 무선 보안 WEP/WPA(Ch.24)

## 2. Secure Coding for C (행정안전부 C 시큐어 코딩 가이드) *(p.7~15)*

가이드 목차: **입력데이터 검증 및 표현 / 보안 기능 / 시간 및 상태 / 에러처리 / 코드 오류 / 캡슐화 / API 오용** *(p.8)*

입력데이터 검증 및 표현 항목 *(p.9)*: SQL 삽입, 자원 삽입, 크로스사이트 스크립트, 운영체제 명령어 삽입, LDAP 삽입, 디렉터리 경로 조작, 정수 오버플로우, 보호 메커니즘 우회 입력값 변조, 스택/힙 버퍼오버플로우, 시스템 설정의 외부 제어, 프로세스 제어, 버퍼 시작 이전 쓰기, 범위 초과 읽기, 검사되지 않은 배열 인덱싱, 널 종료 문제, 의도하지 않은 부호 확장, 무부호→부호 정수 변환 오류

| 항목 | 취약한 코드 | 안전한 코드 |
|---|---|---|
| **SQL 삽입** *(p.10~12)* | 외부 입력(`getenv`, `user_id`/`password`)을 그대로 `sprintf`로 쿼리에 넣음 → `name' OR 'a'='a' --`로 WHERE가 항상 참 → **인증 우회** | 정규식으로 `select/delete/update/insert/create/alter/drop` 같은 위험 키워드를 필터링하고 길이 제한 (`makeSecureString`) |
| **자원 삽입** *(p.13)* | 외부 입력 포트 번호를 검증 없이 `connect`에 사용 | 허용 범위(예: 3000~3003) 밖이면 기본값으로 |
| **디렉터리 경로 조작** *(p.14)* | `getenv("reportName")`을 경로에 붙여 `unlink` → `../`로 **임의 파일 삭제** | 외부 입력 대신 고정 파일명 사용 |
| **정수 오버플로우** *(p.15)* | `size * sizeof(int)`를 바로 `malloc` → 오버플로우로 작은 버퍼 할당 | 계산 결과가 **음수(<0)인지 검사** 후 할당 |

## 3. Secure Coding for Java (행정안전부 Java 시큐어코딩 가이드) *(p.16~33)*

목차: 1절 입력데이터 검증 및 표현, 2절 보안 기능, 3절 시간 및 상태, 4절 에러 처리, 5절 코드 오류, 6절 캡슐화, 7절 API 오용 *(p.17)*

Java 입력 검증 항목에 추가로: 위험한 형식 파일 업로드, 신뢰되지 않은 URL 자동 접속, **XQuery/XPath 삽입**, **크로스사이트 요청 위조(CSRF)**, DOM XSS, 안전하지 않은 리플렉션, 무결성 점검 없는 코드 다운로드, 보안 결정을 신뢰할 수 없는 입력값에 의존 *(p.18)*

### 1절 입력데이터 검증 및 표현

| 항목 | 취약 | 안전 |
|---|---|---|
| **운영체제 명령어 삽입** *(p.19)* | 외부 입력 `version`을 `Runtime.exec("cmd.exe ... " + version)`에 그대로 → 임의 명령 실행 | 입력은 **선택 번호로만** 받고 실제 값은 미리 정한 목록(`{"1.0","1.1"}`)에서 고름 |
| **XQuery 삽입** *(p.20~21)* | `"...[uname='"+name+"']"`로 쿼리 조립 → `something' or '1'='1` 입력 시 전체 출력 | **`bindString`** 으로 외부 입력을 바인딩해서 쿼리 구조가 바뀌지 않게 |
| **DOM XSS** *(p.22)* | `request.getParameter("name")`을 `document.write`에 그대로 | `<`, `>`, `&`, `"`, `'` 등을 `&lt;` `&gt;` 등으로 **치환(escape)** |

### 2절 보안 기능

| 항목 | 내용 |
|---|---|
| **중요 자원에 대한 잘못된 권한 설정** *(p.23)* | `umask 0` → 파일 `rw-rw-rw-` (누구나 읽기/쓰기). → **`umask 77`** 로 사용자 외 접근 차단 |
| **취약한 암호화 알고리즘 사용** *(p.24)* | 안전한 알고리즘·키 길이 표: 최소 112비트 보안강도, 블록암호 ARIA·SEED·LEA, 해시 SHA-224/256/384/512, MAC HMAC·CMAC·GMAC, 공개키 RSAES(2048+), 서명 RSA-PSS·KCDSA·ECDSA, 키 설정 DH·ECDH |
| 사용자 중요정보 평문 저장/전송, **하드코드된 패스워드**, 충분하지 않은 키 길이 *(p.25)* | Trivial (이름 그대로) |
| **적절하지 않은 난수값 사용** *(p.26)* | `Math.random()`은 seed 재설정 불가 → 위험. `java.util.Random`에 **`setSeed(new Date().getTime())`** 처럼 매번 바뀌는 seed |

### 3절 시간 및 상태
- **경쟁조건: 정적 데이터베이스 연결** *(p.27~28)*: DB 연결 객체를 `static` 필드에 두면 **스레드 간 공유** → race condition. **static이 아닌 필드**에 저장

### 4절 에러 처리
- **적절하지 않은 예외처리** *(p.29~30)*: `catch (Exception ex)`처럼 광범위하게 잡지 말고, 반환값 검사 + `FileNotFoundException`, `IOException` 등 **구체적인 예외**별로 처리. `fileName`이 NULL인지도 검사

### 5절 코드 오류
- **null 포인터 역참조** *(p.31)*: `System.getProperty("cmd")`가 null일 수 있는데 바로 `cmd.trim()` → **`if (cmd != null)` 체크**
- **부적절한 자원 해제** *(p.32~33)*: 예외가 나면 `conn.close()`가 실행 안 돼 JDBC 자원 고갈 → **`finally` 블록**에서 `stmt`, `conn`을 null 체크 후 close

## 4. SEI CERT C++ Coding Standard *(p.34~45)*

목차: DCL(선언·초기화), EXP(표현식), INT, STR, MEM, I/O, ERR(예외·에러), OOP, Concurrency, Misc *(p.35)*

| 규칙 | 내용 |
|---|---|
| **DCL50-CPP** *(p.36)* | **C-style 가변인자 함수(`...`, `va_list`) 정의 금지** → 타입 안전한 **variadic template** 사용 |
| **DCL51-CPP** *(p.37~38)* | **예약 식별자** 선언/정의 금지. `_`+대문자 또는 `__` 포함 이름은 구현 예약 → `_MY_HEADER_H_` 대신 `MY_HEADER_H` |
| **DCL52-CPP** *(p.39)* | 참조 타입에 const/volatile 붙이지 말 것. `char &const p;`(무시됨) → `char const &p;` |
| **DCL54-CPP** *(p.40)* | 오버로딩한 할당/해제 함수(`operator new`/`operator delete`)는 **같은 scope에 쌍으로** 정의 |
| **EXP62-CPP** *(p.41~42)* | 객체의 값 표현이 아닌 비트(**padding**) 접근 금지. `memcmp`로 구조체 비교 시 padding 값이 달라 오작동 → `operator==`로 멤버별 비교 |
| **STR51-CPP** *(p.43)* | **null 포인터로 `std::string` 생성 금지**. `std::getenv("TMP")`가 null을 반환할 수 있음 → null이면 `""`로 |
| **ERR57-CPP** *(p.44~45)* | 예외 처리 시 **자원 누수 금지**. `catch(...)`에서 rethrow 전에 `delete pst;` |

## 5. Tizen OS 27000 에러 (2017) *(p.46)*
PVS-Studio **정적 분석기**로 Tizen 코드의 3.3%만 검사해도 실제 에러 약 900개 → 전체로 외삽하면 약 27000개. 대규모 프로젝트에서 **정적 분석은 필수**라는 사례.
