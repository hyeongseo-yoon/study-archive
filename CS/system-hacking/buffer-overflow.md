---
created: 2026-12-30
tags:
  - review
---

# 버퍼 오버플로우와 메모리 보호기법

관련 노트: [[02.Area/archive/CS/system-hacking/pwnable/pwnable-intro]] · [[02.Area/archive/CS/architecture/x86-64-assembly-reading]] · [[02.Area/archive/CS/security/software-security-analysis]]

## 정의

**버퍼 오버플로우**: 버퍼에 할당된 크기보다 많은 입력이 들어가 인접한 메모리를 덮어쓰는 것.

- C는 쓰기가 범위 안인지 검사하지 않음
- 길이 검사가 없는 함수: `gets`, `strcpy`, `strcat`, `sprintf`, `vsprintf`

## 스택 프레임 (x86, cdecl)

| 주소 | 내용 |
|---|---|
| 높음 | 인자 |
| | return address |
| `%ebp` → | saved ebp |
| | 지역변수 (`buf` 등) |
| `%esp` → 낮음 | 스택 top |

스택은 낮은 주소로 자라지만 버퍼는 높은 주소 방향으로 채워짐 → 넘치면 saved ebp와 return address를 덮음.

## Stack smashing

```c
#include <string.h>

int main(int argc, char **argv) {
    char buf[64];
    strcpy(buf, argv[1]);
}
```

입력: `"A" × 68 + "\xEF\xBE\xAD\xDE"`

1. 68바이트 = buf 64 + saved ebp 4
2. 다음 4바이트가 return address를 `0xDEADBEEF`로 덮음 (little-endian이라 역순)
3. 함수가 끝날 때 `leave`(`mov %ebp,%esp` + `pop %ebp`) → `ret`이 덮인 값을 꺼내 점프 → 제어 흐름 탈취

## Shellcode 주입

**Shellcode**: 취약점으로 주입해 실행시키는 기계어 코드. 전통적으로 `execve("/bin/sh")`로 셸을 띄움.

공격 문자열 = shellcode + padding + &buf (return address를 버퍼 주소로)

- x86 시스템 콜: `eax`에 번호(execve = `0xb`), `ebx`·`ecx`·`edx`에 인자, `int 0x80`
- `\x00`이 있으면 안 됨. `strcpy`가 거기서 복사를 멈춤 → `xor ecx, ecx`처럼 0이 안 들어가는 명령으로 0을 만듦
- **NOP sled**: 환경변수 등으로 버퍼 주소가 조금씩 달라짐 → 앞에 `0x90`을 깔아 근처에만 떨어져도 shellcode까지 흘러가게 함

## 보호기법과 우회

| 보호기법 | 막는 것 | 한계, 우회 |
|---|---|---|
| **StackGuard (canary)** | 지역변수와 saved ebp/ret 사이에 값을 넣고 리턴 직전에 변조 검사 | canary를 건드리지 않는 공격은 못 막음 |
| **DEP (NX)** | 스택을 실행 불가로 표시 → 주입한 shellcode 실행 불가 | return-to-libc, ROP처럼 기존 코드를 쓰는 공격은 못 막음 |
| **ASLR** | 스택·힙·라이브러리 위치 랜덤화 → 주소 예측 불가 | 랜덤화되지 않은 영역이 있으면 그곳의 코드로 ROP |

실습용으로 끄는 gcc 옵션: `-fno-stack-protector`(canary), `-z execstack`(DEP)

공격과 방어의 흐름:

```
코드 주입 → DEP → return-to-libc / ROP → ASLR → 랜덤화되지 않은 코드로 ROP
```

## Return-to-libc

**Return-to-libc**: return address를 libc 함수(`system`) 주소로 덮고, 스택에 가짜 return address와 인자(`"/bin/sh"` 포인터)를 놓아 함수가 호출된 것처럼 만드는 공격.

- 주입한 코드를 실행하는 게 아니라서 DEP를 우회함
- 주소를 알아야 해서 ASLR에 막힘

## ROP (Return-Oriented Programming)

**ROP**: 프로그램에 이미 있는, `ret`으로 끝나는 명령어 조각(gadget)들의 주소를 스택에 나열해 이어서 실행하는 공격.

예시: `Mem[v2] = v1`

```
스택 (return address 자리부터 높은 주소로)      gadget
a1                                               a1: pop eax; ret
v1                                               a2: pop ebx; ret
a2                                               a3: mov [ebx], eax
v2
a3
```

1. `ret` → a1로 점프, `pop eax`가 v1을 꺼냄
2. `ret` → a2로 점프, `pop ebx`가 v2를 꺼냄
3. `ret` → a3로 점프, `Mem[v2] = v1`

- `ret`이 스택에서 다음 주소를 꺼내므로, 스택이 프로그램 역할을 하고 esp가 명령 포인터 역할을 함
- 조건: 취약점 + gadget + 주소를 아는(랜덤화되지 않은) 코드 영역

## 근본적인 방어

- 범위 검사를 해주는 언어 사용 (Rust, OCaml, Haskell 등)
- Secure coding: 취약한 API 금지, 버퍼 크기 검사
- 정적 분석으로 미리 탐지
