---
created: 2026-12-30
tags:
  - review
---

# 소프트웨어 취약점 분석과 시큐어 코딩

관련 노트: [[02.Area/archive/CS/system-hacking/buffer-overflow]]

## 분석 기법 한눈에

| 기법 | 실행 여부 | 장점 | 단점 |
|---|---|---|---|
| Formal verification | X | 명세를 만족함을 수학적으로 증명 | 복잡한 프로그램은 거의 불가능 |
| Model checking | X | 기계적으로 검사, 위반 시 반례 제시 | 요구조건을 사람이 작성 |
| Static analysis | X | 실행 없이 많은 버그 탐지 | false positive, 정확한 분석은 undecidable |
| Symbolic execution | 심볼로 실행 | 특정 경로에 도달하는 입력을 계산 | 루프, 긴 프로그램에서 식이 폭발 |
| Fuzzing | O | 간단함, 실제로 터지니 false positive 없음 | 조건이 까다로운 취약점은 찾기 어려움 |
| Taint analysis | O | 다양한 버그 탐지 | false positive/negative 높음 |
| Concolic testing | O | fuzzing보다 커버리지를 효율적으로 높임 | solver가 못 푸는 조건에서 막힘 |

## Fuzzing

**Fuzzing**: 비정상적인 입력을 자동으로 만들어 넣고 크래시를 관찰해 취약점을 찾는 기법.

- 과정: 테스트 케이스 생성(파일, 네트워크, API 기반) → 실행 및 모니터링
- Regression testing은 명세 안의 합법적 입력, fuzzing은 명세를 벗어난 입력으로 테스트함
- Blackbox의 한계: 경우의 수가 너무 많음 (100바이트 헤더 = 2^800가지)

## Symbolic execution

**Symbolic execution**: 입력을 구체적인 값 대신 심볼로 두고, 분기 조건을 식으로 모아 풀어서 각 경로에 도달하는 입력을 찾는 기법.

```c
int f() {
    y = read();
    z = y * 2;
    z2 = z * 3;
    if (z2 == 12) {
        fail();
    }
}
```

- y = L이면 z2 = 6L → 6L = 12를 풀면 L = 2 → `y = 2`에서 `fail()` 도달
- 식은 **SMT solver**(예: Z3)가 품. SMT = SAT + 정수·배열·비트벡터 등의 이론

## Concolic testing

**Concolic testing**: 구체적인 값으로 실행(concrete)하면서 경로 조건을 심볼로 모으고(symbolic), 조건을 뒤집어 새 경로로 가는 입력을 만드는 기법.

1. `x=0, y=0`으로 실행 → `x != 100000` 조건 수집
2. 조건을 뒤집어 solver로 풂 → `x=100000, y=0`
3. 다시 실행 → 다음 조건에서 막히면 또 뒤집음
4. `x=100000, y=50001` → 에러 도달

- 못 푸는 예: `if (SHA256(input) == 0xdeadbeef)`
- 도구: KLEE, S2E, SAGE(Microsoft)

## Taint analysis

**Taint analysis**: 외부 입력을 오염된(tainted) 데이터로 표시하고, 그 데이터가 제어 이동 같은 위험한 지점까지 흘러가는지 추적하는 기법.

## Static analysis가 잡는 전형적인 버그

- 외부 입력(`argv`)을 고정 크기 버퍼에 `strcpy` → buffer overrun
- 외부 문자열을 format 인자로 전달 → format string 취약점
- 도구: Coverity, Fortify, Veracode

## 시큐어 코딩 체크

공통 원칙: **외부 입력(인자, 환경변수, 네트워크)을 믿지 않음**.

| 취약점 | 원인 | 대응 |
|---|---|---|
| SQL/XQuery 삽입 | 입력을 쿼리 문자열에 그대로 붙임 | 값을 바인딩해서 쿼리 구조가 바뀌지 않게 함 |
| OS 명령어 삽입 | 입력을 명령 문자열에 붙임 | 번호로만 받고 실제 값은 정해둔 목록에서 고름 |
| 경로 조작 | 입력의 `../`로 다른 파일에 접근 | 외부 입력을 경로로 쓰지 않음 |
| 정수 오버플로우 | `size * sizeof(int)`가 넘쳐 작은 버퍼가 할당됨 | 할당 전에 크기 검사 |
| XSS | 입력을 그대로 HTML에 출력 | `<`, `>`, `&`, 따옴표를 escape |
| 잘못된 권한 | `umask 0` → 누구나 읽기/쓰기 | `umask 77` |
| NULL 역참조 | `getenv` 등의 반환값을 검사 없이 사용 | NULL 검사 |
| 자원 누수 | 예외가 나면 해제 코드를 건너뜀 | `finally` 등에서 해제 보장 |
| 패딩 비교 (C++) | 구조체를 `memcmp`로 비교하면 padding까지 비교됨 | 멤버별로 비교 |
