---
created: 2026-07-23
tags:
  - review
---

# 표준 입출력 스트림 (FILE)

## 정의

- **스트림(stream)**: 데이터를 순차적으로 읽고 쓸 수 있게 추상화된 객체. 
	매 호출마다 "어디서부터 읽을지"를 호출자가 명시하지 않아도, 이전 호출이 끝난 지점에서 자동으로 이어서 처리됨.
	

```C
	// 랜덤 액세스 (배열, 메모리)
	char buf[1000];
	char a = buf[0];     // 위치를 매번 명시
	char b = buf[500];   // 순서 상관없이 아무 데나 점프 가능, "이전 호출"과 무관

	// 순차 접근 (스트림)
	FILE *fp = fopen("data.txt", "r");
	char c1 = fgetc(fp);  // 위치 지정 안 함. 그냥 "다음 거 줘"
	char c2 = fgetc(fp);  // c1을 읽은 지점 바로 다음부터 자동으로 이어짐
```
- **표준 입출력(stdio)**: ISO C 언어 표준(ISO/IEC 9899)에 명세된 입출력 라이브러리. `<stdio.h>`에 정의된 `fopen`, `fprintf`, `fread` 등이 여기 속함. "표준"인 이유는 C 표준 자체에 정의돼 있어서 OS·컴파일러가 달라도 동일하게 동작함이 보장되기 때문 — `open()`/`read()`/`write()` 같은 시스템콜은 POSIX 표준이지 C 언어 표준이 아니라서 이 보장이 없음 (Windows엔 없음)

- **FILE\: fd 하나를 감싸서 스트림기능을 지원하게 하는 래퍼 객체
	-> 사용할 때는 포인터를 이용함.
- fd는 커널이 관리하는 외부 자원에 대한 핸들(정수)이고, FILE\*는 그 fd를 감싸서 버퍼링을 얹은 유저 공간(glibc) 객체 — [[02.Area/archive/CS/os/file-descriptor-socket|fd 자체 개념]] 참고

## FILE 구조체 인터페이스

```c
FILE *fopen(const char *pathname, const char *mode);   // 파일 열어서 새 FILE* 생성
FILE *fdopen(int fd, const char *mode);                 // 이미 있는 fd를 FILE*로 감싸기
int   fclose(FILE *stream);                             // 버퍼 flush 후 스트림 닫기

int    fprintf(FILE *stream, const char *format, ...);  // 포맷 문자열 출력
size_t fread(void *ptr, size_t size, size_t nmemb, FILE *stream);   // 읽기
size_t fwrite(const void *ptr, size_t size, size_t nmemb, FILE *stream); // 쓰기

int fflush(FILE *stream);   // 버퍼에 쌓인 내용을 강제로 write() 시스템콜로 내보냄
int fileno(FILE *stream);   // FILE 구조체 안의 fd 필드 값을 꺼내옴
```

```c
FILE *fp = fopen("data.txt", "w");
fprintf(fp, "hello %d\n", 42);
fclose(fp);
```

## 원리

### FILE 구조체가 들고 있는 것

```c
struct _IO_FILE {          // 개념적 표현 (실제 glibc 구현은 더 복잡함)
    int fd;                 // 이 스트림이 감싸고 있는 실제 fd
    char *buffer;           // 데이터 임시 저장용 버퍼 (malloc)
    size_t buffer_size;
    size_t buffer_pos;      // 버퍼 내 현재 위치
    int flags;              // 읽기/쓰기 모드, EOF/에러 여부 등
    ...
};
```

FILE 구조체는 **파일 자체가 아님**. 디스크의 실제 데이터·inode 등은 전부 커널이 관리하고, FILE 구조체는 그걸 하나도 모름. 아는 건 fd 하나와 버퍼뿐. 그래서 소켓이나 파이프의 fd도 `fdopen()`으로 감싸면 똑같이 FILE\*로 다룰 수 있음.

### fopen 동작 흐름

```c
FILE *fp = fopen("data.txt", "w");
```

1. `open()` 시스템콜로 fd 하나 받음 (예: fd=3)
2. `malloc()`으로 `FILE` 구조체 생성, 버퍼도 할당
3. 구조체의 fd 필드에 3 저장
4. 그 구조체의 주소를 `fp`로 리턴

### 버퍼링을 통한 효율화

```c
fprintf(stdout, "hi");
```

1. `stdout`이 가리키는 FILE 구조체를 찾음
2. 버퍼에 "hi"를 복사 (이 시점엔 시스템콜 없음)
3. 버퍼가 차거나 flush 조건(개행, `fflush()` 등)이 되면 → 구조체의 fd(=1)를 이용해 `write(1, buffer, ...)` 시스템콜 한 번 호출
4. 커널이 fd table[1]을 룩업해서 실제 자원에 씀

`write()` 시스템콜은 호출할 때마다 커널 진입(context switch) 비용이 드는데, 한 글자씩 매번 호출하면 비쌈. stdio는 유저 공간 버퍼에 데이터를 모았다가 한 번에 시스템콜을 호출해서 이 비용을 줄임 — 이게 스트림/FILE\*가 존재하는 이유.

### 버퍼링 모드

**버퍼링 모드**: 버퍼에 모인 데이터를 언제 flush(실제 `write` 시스템콜로 전송)할지 정하는 조건

| 모드 | flush 시점 |
| --- | --- |
| `_IOFBF` (full) | 버퍼(보통 4096바이트)가 꽉 찰 때 |
| `_IOLBF` (line) | `\n`이 나올 때 |
| `_IONBF` (none) | 출력 함수 호출할 때마다 즉시 |

- 모든 모드 공통으로 `fflush()` 호출 시, 정상 종료 시에도 flush됨
- stdout 기본 모드는 연결 대상에 따라 다름
  - 터미널 → line 버퍼링
  - 파이프·소켓 → full 버퍼링

### 끝까지 flush 조건을 못 만나면

- 정상 종료(`main`에서 `return`, `exit()`) → 종료 직전 남은 버퍼 전부 flush됨
- 비정상 종료(SIGSEGV 같은 크래시, `kill`, `_exit()`) → 버퍼 내용 출력 안 되고 사라짐
  - 버퍼는 프로세스 메모리 안에 있어서, 커널로 넘어가기 전에 프로세스가 죽으면 같이 날아감

### setvbuf

**setvbuf**: 스트림의 버퍼링 모드를 지정하는 함수

- 이름: set + v(variable) + buf(buffer)

```c
int setvbuf(FILE *stream, char *buf, int mode, size_t size);
```

| 파라미터 | 의미 |
| --- | --- |
| `stream` | 모드를 바꿀 스트림 (`stdin`, `stdout` 등) |
| `buf` | 버퍼로 쓸 메모리. `0`(NULL)이면 라이브러리가 알아서 할당 |
| `mode` | `_IOFBF` / `_IOLBF` / `_IONBF` |
| `size` | 버퍼 크기. `_IONBF`면 의미 없음 |

- 반환값
  - 성공 → `0`
  - 실패 → `0`이 아닌 값 (잘못된 `mode` 등)
- `read`/`write`는 stdio 버퍼를 안 거치는 시스템콜이라 `setvbuf` 영향 없음. 영향받는 건 `printf`, `puts`, `scanf`, `fgets` 같은 stdio 함수뿐

```c
setvbuf(stdin, 0, _IONBF, 0);
setvbuf(stdout, 0, _IONBF, 0);
```

### pwn 문제에 setvbuf가 들어가는 이유

- 문제 서버는 socat으로 소켓에 연결됨 → stdout 기본이 full 버퍼링
- 프롬프트가 버퍼에 갇혀서 데드락 발생

```c
printf("Password: ");   // 버퍼에만 들어가고 안 나감
read(0, buf, 0x10);     // 프로그램은 입력 대기
```

  - 익스 쪽은 `recvuntil(b"Password: ")`로 프롬프트를 대기 → 서로 기다리다 멈춤
- 크래시 직전 출력(leak 값 등)이 버퍼에 남아 있으면 같이 증발함
- `_IONBF`로 꺼두면 출력이 즉시 커널로 넘어가서 둘 다 해결됨 → 풀이와 무관한 환경 세팅 코드라 보통 `init()`에 들어 있음

### 실험 예제

```c
// t.c
#include <stdio.h>
#include <unistd.h>
int main() {
    printf("hello ");
    sleep(3);
    printf("world\n");
}
```

```bash
gcc t.c -o t
./t          # 3초 뒤 "hello world" 한 번에 출력 (\n이 없어서)
./t | cat    # 3초 뒤 한 번에 출력 (full 버퍼링)
```

- `main` 첫 줄에 `setvbuf(stdout, 0, _IONBF, 0);` 추가 → `hello `가 바로 찍히고 3초 뒤 `world` 출력됨

### fd ↔ FILE\* 대응은 선택적

fd table의 모든 fd에 FILE 구조체가 자동으로 대응되는 게 아님.

- `open()` + `read()`/`write()`로 fd를 직접 쓰면 → FILE 구조체 없음
- `fopen()`을 호출하거나, 이미 있는 fd를 `fdopen()`으로 감싸야만 → 그 fd를 감싼 FILE 구조체가 생김

### stdin / stdout / stderr

```c
extern FILE *stdin;   // fd 0을 감싼 FILE*
extern FILE *stdout;  // fd 1을 감싼 FILE*
extern FILE *stderr;  // fd 2를 감싼 FILE*
```

프로그램 시작 시 glibc가 미리 만들어두는 FILE\* 전역 변수. `fprintf(stderr, ...)`에서 넘기는 `stderr`는 fd 2가 아니라 **fd 2를 감싼 FILE\***임 — `fd 2 = stderr`라는 말은 개념적으로만 맞고, 타입 레벨에서는 정수(fd)와 포인터(FILE\*)로 서로 다름.

## 핵심 포인트

- 유저 공간은 커널의 fd table을 직접 dereference 못 함. fd는 시스템콜 호출 시 커널에 넘기는 "핸들"일 뿐이고, 실제 룩업은 시스템콜이 커널에 진입한 순간 커널이 수행함
- `fileno(FILE*)`로 FILE 구조체 안의 fd 값을 꺼낼 수 있음
