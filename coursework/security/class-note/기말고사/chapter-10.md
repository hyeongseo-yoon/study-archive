# Chapter 10: Buffer Overflow (수업노트)

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

슬라이드 번호는 PDF 페이지 기준(`p.N`).

## 1. Buffer Overflow 정의 *(p.3, 6)*

**Buffer overflow**: 버퍼에 할당된 용량보다 많은 입력이 들어가서 **인접한 다른 정보를 덮어쓰는** 상태.
- 1988년 **Morris Worm**이 처음 대규모로 사용
- 방지 기법은 알려져 있지만 레거시 코드와 부주의한 프로그래밍 때문에 여전히 문제
- **C는 쓰기가 범위 안인지 검사하지 않음**
- 종류: **Stack-based**(수업 범위) / **Heap-based**(더 고급, 시스템·라이브러리 버전 의존)

## 2. 스택 프레임 구조 *(p.7~8)*

**cdecl**: Linux & gcc의 기본 호출 규약. 인자는 caller가 스택에 push.

스택 프레임 (높은 주소 → 낮은 주소):

| 위치 | 내용 |
|---|---|
| 위 | 인자 (`b`, `a`) |
| | **return addr** |
| `%ebp` → | **caller's ebp** (saved frame pointer, sfp) |
| | 지역변수 (`buf` 등) |
| `%esp` → | 스택 top (아래로 자람) |

**핵심**: 지역 버퍼 `buf` **위쪽에** saved ebp와 return address가 있어서, buf를 넘치게 쓰면 이것들을 덮을 수 있다.

## 3. Stack Smashing 예제 *(p.9~14)*

```c
#include <string.h>
int main(int argc, char **argv) {
    char buf[64];
    strcpy(buf, argv[1]);
}
```

- 정상 입력 `"123456"` → buf 안에 들어감 *(p.10)*
- 공격 입력 `"A"x68 . "\xEF\xBE\xAD\xDE"` *(p.11)*
  - 64바이트 buf + 4바이트 saved ebp = `"A"` 68개로 채우고
  - 그 다음 4바이트가 **return address**를 `0xDEADBEEF`로 덮음 (리틀엔디언이라 역순)
- **Frame teardown** *(p.12~14)*
  - `leave` = `mov %ebp,%esp` + `pop %ebp` → `%ebp = AAAA`
  - `ret` → `%eip = 0xDEADBEEF` → 원하는 주소로 **제어 흐름 탈취** (여기선 크래시)

## 4. Shellcode *(p.15~20)*

**Shellcode**: 버퍼에 주입하는 기계어 코드. 전통적으로 `exec("/bin/sh")`를 실행해 셸을 띄움. return address를 **버퍼 주소(&buf)** 로 덮어서 실행시킨다.

### 시스템 콜 호출 (x86, `int 0x80`) *(p.16)*
1. `eax`에 syscall 번호 (`execve` = `0xb`)
2. 인자: `ebx`(arg1), `ecx`(arg2), `edx`(arg3)
3. `int 0x80` 호출 (sysenter가 더 빠르지만 전통적 설명)
4. 결과는 `eax`

### Shellcode 예시 *(p.17~19)*
```asm
xor ecx, ecx        ; ecx = 0
mul ecx             ; eax = edx = 0
push ecx            ; 문자열 끝 NULL
push 0x68732f2f     ; "//sh"
push 0x6e69622f     ; "/bin"
mov ebx, esp        ; ebx = "/bin//sh" 주소
mov al, 0xb         ; execve
int 0x80
```
- **NULL 문자(`\x00`)가 없어야 함**: `strcpy`가 NULL에서 복사를 멈추기 때문
- 테스트 컴파일: `gcc -fno-stack-protector -z execstack`

### NOP slide *(p.20)*

**NOP slide (NOP sled)**: shellcode 앞에 `0x90`(nop)을 잔뜩 깔아서, return address가 **nop 영역 아무 곳에나 떨어져도** 미끄러져 shellcode에 도달하게 하는 기법.
- 환경변수(`OLDPWD` 등)에 따라 **buf 주소가 달라지므로** 오차를 흡수하기 위함

### Recap *(p.21)*
공격 문자열 = **shellcode(computation) + padding + &buf(control)**
1. 버퍼 시작~return addr까지 크기 파악
2. 정확한 크기로 overflow

## 5. Buffer Overflow 방어 *(p.22~37)*

| 단계 | 목적 | 기법 |
|---|---|---|
| **Compile-time** | 새 프로그램을 공격에 강하게 | 고수준 언어, Secure coding, Static analysis, 컴파일러 확장(Stack-shield, StackGuard) |
| **Run-time** | 기존 프로그램에서 공격 탐지·중단 | StackGuard, **DEP**, **ASLR** |

### 고수준 언어 *(p.24~26)*
- OCaml, Haskell, Erlang, Rust 등: 컴파일러가 **범위 검사**와 허용 연산을 강제 → overflow에 안전
- 단점: 런타임 검사 오버헤드, 하드웨어 접근 제한 (디바이스 드라이버 작성 어려움)
- C 계열: 고수준 제어구조 + **메모리 직접 접근** 허용 → 취약, 레거시 코드 많음
- **Strong typing**: 컴파일 타임에 엄격한 타입 규칙 → 오류가 컴파일 중에 드러남

### Unsafe C 함수 (Table 10.2) *(p.27)*
`gets`, `sprintf`, `strcat`, `strcpy`, `vsprintf` → **길이 검사 없음**

**Secure coding**: 보안 취약점을 제거해 안전한 SW를 개발하는 기법 (취약 API 사용 금지, 에러처리 구체화, NULL 포인터 체크, 버퍼 크기 체크) *(p.28)*

### Static source code analysis *(p.29~30)*
- 실행하지 않고 소스를 검사해 overflow 탐지. 예: gcc가 `gets`를 쓰면 "dangerous" 경고
- 도구: Coverity, Veracode(SAST), Fortify, SLINT, its4
- 버그를 많이 찾지만 **전부는 아님**, **false positive 많음**

### StackGuard (Canary) *(p.31~32)*

**StackGuard**: 스택 프레임의 지역변수와 saved fp/ret 사이에 **canary** 값을 넣고, 함수 리턴 직전에 canary가 **변조되었는지 검사**하는 기법.
- 프레임 배치: `local | canary | sfp | ret | str`
- 구현: gcc의 **ProPolice** (`gcc -fstack-protector`), VS의 `/GS`
- 재컴파일 필요, 성능 영향 작음 (Apache 8%)
- 한계: canary를 건드리지 않는 공격도 있음 → 완벽하지 않음

### DEP (Non-executable stack) *(p.33~34)*

**DEP (Data Execution Prevention)**: 스택 세그먼트를 **실행 불가**로 표시해서 스택에 주입한 shellcode가 실행되지 않게 함.
- 한계
  - 실행 가능한 스택이 필요한 앱 (LISP 인터프리터 등)
  - **return-to-libc** 공격은 못 막음 (주입 코드 없이 libc 함수로 점프)
  - heap overflow (함수 포인터 덮기) 등 일반 overflow는 못 막음

### ASLR *(p.35~37)*

**ASLR (Address Space Layout Randomization)**: 프로세스마다 **스택·힙·전역 데이터·라이브러리의 위치를 랜덤**으로 이동시켜 공격자가 주소를 예측하지 못하게 함.
- PaX ASLR: libc 위치 랜덤화 → exec 함수로 바로 점프 불가
- Windows(Vista~), Linux, macOS 지원
- 단점: **레거시 라이브러리는 ASLR 미지원** → **ROP**로 공격 가능

## 6. Return-to-libc *(p.40~43)*

**Control flow hijack** = **computation(shellcode) + control(&buf)** *(p.40)*

**Return-to-libc**: return address를 **libc 함수(`system`) 주소**로 덮고, 그 위에 가짜 return address와 인자(`"/bin/sh"` 포인터)를 배치해서 `ret`이 libc 함수를 "호출"하게 하는 공격. **주입 코드가 없어서 DEP를 우회**한다. *(p.41)*
- 문제: ASLR 때문에 `"/bin/sh"`의 **절대 주소를 모르면**? → esp 기반으로 동작하는 명령어 조각(**gadget**)이 필요 *(p.42~43)*

## 7. ROP (Return-Oriented Programming) *(p.44~60)*

**ROP**: **코드 주입 없이**, 프로그램에 이미 존재하는 `ret`으로 끝나는 명령어 조각(gadget)들을 스택에 주소로 나열해 이어 실행함으로써 원하는 shellcode 효과를 만드는 공격. (Shacham, CCS 2007)

**Gadget**: `ret`으로 끝나는 임의의 명령어 시퀀스. *(p.48)*

### ROP 만드는 법 *(p.45)*
1. 코드 디스어셈블
2. 쓸모 있는 시퀀스를 gadget으로 식별
3. gadget을 조립해 원하는 shellcode 구성

### 예: `Mem[v2] = v1` *(p.47~58)*
같은 효과를 내는 **의미적으로 동등한** 여러 구현이 가능하다.

| Implementation 1 (직접 코드) | Implementation 2 (gadget) |
|---|---|
| `mov eax, [esp]` | `a1: pop eax; ret` |
| `mov ebx, [esp+8]` | `a2: pop ebx; ret` |
| `mov [ebx], eax` | `a3: mov [ebx], eax` |

- 스택을 `a1 | v1 | a2 | v2 | a3` 순으로 덮음 (return addr 자리에 a1)
- `ret` → a1 실행: `eax = v1`, `ret` → a2 실행: `ebx = v2`, `ret` → a3: `Mem[v2] = v1` 완료

### ROP 요구조건과 역사 *(p.50)*
- 요구: **취약점 + gadget + 랜덤화되지 않은 코드 일부**
- 역사: 코드 주입 → DEP 기본화 → libc gadget 이용 ROP(~2007) → libc 랜덤화 → ASLR → `.text` 섹션 이용 ROP 컴파일러(Q) → Windows 7은 text 랜덤화, Linux는 어려움

### Attack Surface *(p.59~60)*
- Linux: **Program Image는 랜덤화 안 됨**, Libc·Stack·Heap은 랜덤화
- Windows: Stack·Heap은 랜덤화, Program Image·Libc는 **랜덤화가 불완전**(두 영역에 걸쳐 있음)
- → 랜덤화되지 않은 영역의 gadget으로 ROP 가능
