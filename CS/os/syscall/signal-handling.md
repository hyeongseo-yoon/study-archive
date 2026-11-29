---
created: 2026-07-22
tags:
  - review
---

# 시그널 핸들러 안전성 (Signal Handler Safety)

관련 노트: [[02.Area/archive/CS/os/syscall/fork-exec-pipe]] · [[02.Area/archive/CS/os/syscall/read-write-syscall]]

## 정의

- **시그널(signal)**: OS가 프로세스에게 보내는 비동기 알림. 예: 터미널에서 `Ctrl+C` → `SIGINT`
- **시그널 핸들러**: 특정 시그널이 도착했을 때 실행되도록 등록해둔 함수 (`signal(SIGINT, handler)`로 등록)

## 원리

시그널은 프로그램이 어느 지점을 실행 중이든 상관없이 도착할 수 있다(비동기적). 시그널이 도착하면 OS는 현재 실행 흐름을 일시정지시키고 핸들러를 실행한 뒤, 끝나면 원래 실행하던 지점으로 복귀한다. 즉 핸들러는 별도의 실행 흐름이 언제 어디서든 끼어드는 것과 비슷하다.

이 비동기성 때문에 두 가지 문제가 생길 수 있다.

### 1) 컴파일러 최적화와 `volatile`

컴파일러는 최적화 시 특정 변수가 함수 내에서 바뀌는지 분석해서, 안 바뀐다고 판단되면 값을 레지스터에 캐싱하고 메모리를 다시 읽지 않는다. 그런데 시그널 핸들러가 전역 변수를 바꾸는 것은 컴파일러의 일반적인 제어 흐름 분석 범위 밖이라, 컴파일러가 이를 감지하지 못할 수 있다.

```c
int done = 0;
void handler(int sig) { done = 1; }
int main() {
    signal(SIGINT, handler);
    while (!done) sleep(1);   // 최적화 빌드에서 done을 캐싱해버리면 무한루프
}
```

- **해결**: `volatile sig_atomic_t done;`으로 선언
  - `volatile`: "이 변수는 컴파일러가 모르는 경로로 바뀔 수 있으니 매번 메모리에서 다시 읽어라"라고 지시
  - `sig_atomic_t`: 표준이 시그널 핸들러-메인 코드 간 안전한 접근을 명시적으로 보장하는 타입

### 2) Async-signal-safe 함수

`printf`, `malloc` 같은 표준 라이브러리 함수는 내부적으로 상태(버퍼, 락)를 유지한다. 메인 코드가 이런 함수를 실행하는 도중(내부 상태를 만지는 도중)에 시그널이 도착해서 핸들러가 같은 함수를 다시 호출하면, 같은 내부 상태에 재진입하게 된다 → 데이터 손상, 최악의 경우 데드락으로 이어질 수 있다.

- **async-signal-safe 함수**: 시그널 핸들러 안에서 호출해도 안전하다고 표준이 보장하는 함수 목록. `printf`는 이 목록에 없음
- **해결**: `write()` 같은 저수준 시스템콜 사용 (버퍼링/락 없이 커널에 직접 전달되므로 async-signal-safe 목록에 포함됨)

## 이유 (왜 중요한가)

- 타이밍에 의존적인 버그라서 로컬 테스트에서 우연히 재현이 안 될 수 있다 (시그널이 마침 안전한 타이밍에만 도착하면 정상 동작하는 것처럼 보임) → 발견이 어려움
- `-Wall -Wextra` 같은 일반 컴파일러 경고로는 잡히지 않음

## 핵심 차이/포인트

- `volatile` 단독으로도 캐싱 문제는 해결되지만, 표준이 명시적으로 보장하는 타입은 `sig_atomic_t`이므로 관례적으로 `volatile sig_atomic_t`를 세트로 씀
- **발견 방법**: CERT C 시큐어 코딩 가이드라인의 `SIG30-C`(핸들러 안에서는 async-signal-safe 함수만 호출), `SIG31-C`(공유 객체는 보호 없이 핸들러 안에서 접근 금지) 규칙 참고. `clang-tidy`의 `cert-sig30-c`, `cppcheck`, Clang Static Analyzer 같은 정적 분석 툴이 이 규칙들을 체크해줌

## SIGCHLD: 자식 종료 비동기 감지

### 정의
- **SIGCHLD**: 자식 프로세스가 종료되거나 상태가 바뀔 때(정지/재개 포함) 커널이 부모 프로세스에게 자동으로 보내는 시그널
- 자식 종료를 **폴링 없이** 비동기로 감지하기 위한 용도

### 원리

```c
void sigchld_handler(int sig) {
    while (waitpid(-1, NULL, WNOHANG) > 0) {
    }
}

int main() {
    signal(SIGCHLD, sigchld_handler);
    // ...
}
```

- **`waitpid(-1, ...)`**: 첫 인자 `-1`은 "특정 pid 말고 종료된 아무 자식이나" — 핸들러 안에서는 어떤 자식이 죽었는지 미리 알 수 없어서 필요
- **`WNOHANG`**: `waitpid`는 기본적으로 자식 종료까지 블로킹하는데, 핸들러 안에서 블로킹되면 안 되므로 "종료된 자식 없으면 즉시 0 반환" 옵션을 줌
- **왜 `while` 루프여야 하는가**: 일반 시그널(standard signal)은 **큐잉되지 않음**. 이미 pending 중인 시그널과 같은 종류가 또 오면 병합(merge)됨. 그래서 자식 A, B, C가 거의 동시에 죽어도 핸들러는 한 번만 호출될 수 있음 → 그 한 번의 호출 안에서 `waitpid`를 반복 호출해 죽은 자식을 전부 거둬야 함 (`-1` 또는 `0` 반환 시 루프 종료)

### 대기 방식 비교

| 방식 | CPU 사용 | 동작 |
|---|---|---|
| busy-wait (`while(!flag){}`) | 계속 소모 | 조건을 스스로 계속 확인 (스핀) |
| `waitpid()` 블로킹 | 0 (슬립) | 커널이 자식 종료 감지 → 직접 깨움. 단, 그동안 다른 이벤트 처리 불가 |
| `pause()` | 0 (슬립) | 아무 시그널이나 도착 → 깨어나서 조건 재확인. 여러 이벤트 소스를 다루는 구조로 확장하기 좋음 |

- `pause()`는 항상 `-1`을 반환하며 `errno = EINTR`. "아무 시그널"에나 깨어나므로 `while (!flag) pause();` 형태로 조건을 다시 체크해야 함 (원하는 시그널이 아닌 다른 시그널로 깨어났을 수도 있어서)

### 이유 (왜 이 방식을 쓰는가)
- job 러너처럼 여러 클라이언트/자식을 동시에 감시해야 하는 이벤트 루프 구조에서는, `waitpid()` 블로킹처럼 "자식 하나 끝날 때까지 통째로 멈추는" 방식이 안 맞음
- SIGCHLD + `pause()`(또는 이후 select) 조합은 "이벤트 하나로 깨어나서 처리하고 다시 대기"하는 흐름이라, 여러 이벤트 소스를 하나의 루프에서 다루는 구조(select 이벤트 루프)로 자연스럽게 확장됨

### 실습: 자식 stdout 캡처 + SIGCHLD로 종료 대기

```c
volatile sig_atomic_t child_done = 0;

void sigchld_handler(int sig) {
    while (waitpid(-1, NULL, WNOHANG) > 0) {
    }
    child_done = 1;
}

int main(void) {
    signal(SIGCHLD, sigchld_handler);
    // ... fork + pipe + dup2 + exec, 부모는 read()로 자식 stdout 캡처 ...

    while (child_done == 0) {
        pause();
    }
    return 0;
}
```

- `waitpid()`를 직접 호출하는 대신 SIGCHLD 핸들러가 자식을 거두고 `child_done` 플래그를 세움
- 메인은 `pause()`로 재웠다가 시그널로 깨어나 조건 재확인 — busy-wait 없음

### 남은 과제
- **핸들러 ↔ 메인루프 race condition**: 메인루프가 job 테이블을 읽는 도중 핸들러가 같은 테이블을 수정하면 문제 발생. 왜 이때 mutex를 못 쓰는지(핸들러가 signal-safe 락만 써야 하는 제약)는 아직 안 다룸 — 1주차 본격 적용 시 재검토
