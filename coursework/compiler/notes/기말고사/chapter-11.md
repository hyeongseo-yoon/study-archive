# Chapter 11: Memory Allocation

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

*2026 Fall, Hunjun Lee*

기준 자료: `11. Memory Allocation.pdf` (38쪽). 슬라이드 쪽번호는 우측 하단 번호 기준. 이 강의는 storage organization(code / static / stack / heap)을 복습하고, heap을 자동으로 관리하는 **Garbage Collection**의 네 가지 방식(**Mark and Sweep**, **Stop and Copy**, **Conservative Collection**, **Reference Counting**)과 그 장단점을 다룬다.

## 1. Review: Storage Organization *(p.2~5)*

### 1-1. Storage Organization *(p.2)*

- 컴파일러의 책임
  - **코드 생성** (Generating code)
  - **데이터 영역 사용을 조율** (Orchestrating use of the data area)
- 메모리 레이아웃: Low Addr 쪽에 **Code**, High Addr 쪽에 **Data**
  - 코드가 메모리의 데이터를 조작한다

### 1-2. Stack Management *(p.3)*

- Stack 데이터는 **low address부터 저장되고 아래쪽(high address 방향)으로 자란다** (슬라이드 그림 기준: Code 아래에 Stack)
- 하나의 activation(함수 호출)을 관리하는 정보를 **activation record (AR)** 또는 **frame**이라고 한다
  - 그림: `AR for main` → `AR for f()` → `AR for g()` 순으로 쌓임

### 1-3. Global Memory *(p.4)*

- **Static 변수는 code 메모리 바로 다음에** 할당한다
- 레이아웃: Code → **Static Data** → Stack

### 1-4. Dynamic Allocation *(p.5)*

- 동적 할당된 값은 그것을 만든 **프로시저보다 오래 산다** (먼저 delete하지 않는 한)
  - 그래서 stack(AR)에 둘 수 없다
- 동적 할당 데이터는 **heap**에 저장한다
- 레이아웃: Code → Static Data → Stack → … → **Heap** (High Addr 쪽)

## 2. Manual Memory Management *(p.6)*

- Storage 관리는 현대 프로그래밍에서도 **여전히 어려운 문제**
- **C / C++**는 수동 메모리 관리를 요구하고, 이는 버그가 나기 쉽다
  - 안 쓰는 메모리를 **free하는 걸 잊음** (memory leak)
  - **Dangling pointer 역참조** 등
- Storage 버그는 복잡한 시스템에서 찾기 어렵다
  - 버그가 **나중에(later in time)** 발현되기 때문 (원인 지점과 증상 지점이 떨어져 있음)

## 3. Automatic Memory Management *(p.7)*

- **Java(1990s)**의 등장과 함께 자동 메모리 관리가 대중화됨
- 자동 메모리 관리의 핵심 작업: **"다시는 사용되지 않을 데이터의 메모리 공간을 free(deallocate)하는 것"**
  - 다시 안 쓰일 데이터를 식별하기만 하면, memory manager가 그냥 free하면 된다

## 4. Object Reachability *(p.8~9)*

### 4-1. Reachability 정의 *(p.8)*

- **Reachability**: 프로그램이 찾아갈 수 있는(그 객체를 가리키는 포인터가 있는) 객체

```cpp
Obj * x = new Obj(A);
Obj * y = new Obj(B);
x = y;
```

- `x = y` 이후 x, y 모두 B를 가리키고, **A를 가리키는 포인터가 없어짐** → A는 더 이상 reachable하지 않다
- 정의: 객체 x가 reachable ⟺
  - **레지스터(또는 stack의 포인터)가 x를 가리키거나**,
  - **다른 reachable 객체 y가 x를 가리키는 포인터를 가지고 있을 때**
- **Unreachable 객체는 절대 사용될 수 없다** ➔ **garbage**로 간주한다

### 4-2. Root에서부터 탐색 *(p.9)*

- Reachability는 **root에서부터 데이터를 traverse**해서 결정한다
  - **Root**: **register file, stack, global memory 등에 있는 포인터**
  - Reachable 객체들의 포인터를 따라가며 탐색
- 그림: Heap에 A~G, Stack에 Frame1~3
  - Register file과 stack frame들이 B, C, E를 직접 가리킴 (파란색)
  - 거기서 포인터를 따라 A, G까지 도달 → reachable
  - **D, F(빗금)는 어디서도 도달할 수 없음 → garbage**

## 5. Garbage Collection *(p.10)*

- GC는 두 단계로 구성된다
  - 새 객체를 위한 공간을 **필요할 때마다 할당**
  - **공간이 부족해지면 unreachable 객체를 free**
- 일부 전략은 **공간이 바닥나기 전에** garbage를 수거하기도 한다

## 6. Variants in Garbage Collection *(p.11)*

- **Mark and Sweep**
- **Stop and Copy**
- **Conservative Collection**
- **Reference Counting**

## 7. Mark and Sweep *(p.12~21)*

### 7-1. 개요 *(p.12)*

- 두 단계로 구성
  - **Mark phase**: reachable 객체를 추적(trace)해서 mark
  - **Sweep phase**: garbage 객체를 수거
- 객체마다 **mark bit 1개를 추가로 예약**
  - 초기값 0, mark phase에서 reachable 객체는 1로 설정

### 7-2. Mark Phase Pseudocode *(p.13)*

```
set todo = {all pointers accessible from root}
while (todo != empty)
    pop v in todo;
    if mark(v) = 0 then
        mark(v) = 1;
        for vi for the pointers in v
            todo = todo + {vi}
```

- root에서 닿는 포인터들로 `todo`를 초기화 → 하나씩 꺼내서 아직 mark 안 됐으면 mark하고, 그 객체 안의 포인터들을 `todo`에 추가
- `mark(v) = 0` 검사 덕분에 이미 방문한 객체는 다시 처리하지 않음 (cycle이 있어도 종료)

### 7-3. Sweep Phase *(p.14)*

- Heap을 **스캔**하며 **mark가 0인 객체**를 찾는다
  - unreachable 객체이므로 메모리에서 free해야 함
- 이 객체(메모리 영역)들은 **free list에 추가**된다
  - free list는 이후 메모리 할당에 사용
- **mark가 1인 객체는 다시 0으로 reset** (다음 GC를 위해)

### 7-4. Sweep Phase Pseudocode *(p.15)*

```
// sizeof(p) is the size of the block starting at p

p = bottom(heap)
while p < top(heap)
    if mark(p) = 1
        mark(p) = 0;
    else
        add block p…(p+sizeof(p)-1) to freelist
    p = p + sizeof(p)
```

- heap의 바닥부터 꼭대기까지 블록 단위로 순회 (mark phase와 달리 **heap 전체**를 훑는다)

### 7-5. Example *(p.16)*

- 초기 상태: Root → A. 포인터: A → C, C → E, B → D. Free list → F
- 진행

| 단계 | A | B | C | D | E | F |
|---|---|---|---|---|---|---|
| Original | 0 | 0 | 0 | 0 | 0 | 0 (free) |
| After Mark | **1** | 0 | **1** | 0 | **1** | 0 (free) |
| After Sweep | 0 | 0 (free) | 0 | 0 (free) | 0 | 0 (free) |

- Mark: Root → A → C → E 순으로 도달 → A, C, E가 1
- Sweep: mark 0인 B, D가 free list에 추가됨 (free list: F → B → D 식으로 연결), A, C, E의 mark는 0으로 reset
- B → D 포인터가 있어도 B 자체가 unreachable이므로 둘 다 garbage

### 7-6. Class Exercise *(p.17)*

- Mark and sweep 후 무슨 일이 일어나는지 살펴보기
- 초기 상태: Root → A, 객체 A~H, 포인터 A → B, A → E, B → C, C → B, D → F, F → D. Free list: H → G
- (After GC 그림은 슬라이드 p.17 참고)

### 7-7. Practical Implementation Issues *(p.18)*

- GC 구현에는 까다로운 세부사항이 많다
- **Mark phase의 심각한 문제**
  - GC는 보통 **공간이 바닥났을 때** 호출된다
  - 그런데 mark phase는 **todo 집합을 만들어야** 한다
  - 따라서 **todo 집합이 추가 메모리를 쓰면 안 된다**

### 7-8. Pointer Reversal *(p.19~20)*

- **Trick: 보조 데이터를 객체 안에 저장 (pointer reversal)**
  - **포인터가 자기 부모를 가리키도록 뒤집는다** → 별도 stack/todo 없이 DFS 후 되돌아갈 수 있음
  - **Free list도 메모리를 추가로 쓰지 않음**: free list는 **free 객체 자체 안에** 저장한다
- 예시 (객체 0x100~0x400, 각 객체 = mark bit + 포인터 필드들, `prev ptr` 변수 1개)
  - 초기 상태: 0x100(mark 1)의 첫 포인터 → 0x200, 두 번째 포인터 → 0x400. 0x200의 포인터 → 0x300

| 단계 | 동작 | prev ptr |
|---|---|---|
| ① *(p.19 왼쪽)* | 0x100을 mark(1). 첫 포인터는 0x200을 가리킴 | - |
| ② *(p.19 가운데)* | 0x200으로 내려감: 0x200을 mark(1). 0x100의 첫 포인터는 **부모 방향으로 뒤집혀** 저장되고, 돌아갈 위치 **0x100**을 prev ptr에 기록 | 0x100 |
| ③ *(p.19 오른쪽 / p.20 왼쪽)* | 0x300으로 내려감: 0x300을 mark(1). 0x200의 포인터는 **부모 0x100을 가리키도록** 뒤집히고, prev ptr = **0x200** | 0x200 |
| ④ *(p.20 오른쪽)* | 0x300에 더 따라갈 포인터가 없으므로 prev ptr을 따라 되돌아가며 **뒤집었던 포인터를 원래대로 복원**. 이후 0x100의 두 번째 포인터(→ 0x400)를 탐색 | (비워짐) |

### 7-9. Memory Allocation in Mark and Sweep *(p.21)*

- 새 객체의 공간은 **free list에서 할당**
  - **충분히 큰 블록**을 골라서 필요한 크기만큼 떼어 할당
  - **남은 부분(left-over)은 free list에 다시 넣는다**
  - 그림: `Free → [ ] → [큰 블록] → [ ]` 에서 큰 블록 앞부분(빗금)을 할당하고 나머지가 리스트에 남음
- **Mark and sweep은 memory fragmentation을 일으킨다**
  - 가능할 때마다 **블록들을 병합(merge)**해야 한다
- **장점: GC 중에 객체가 이동하지 않는다**
  - 객체를 가리키는 **포인터를 갱신할 필요가 없음**
  - **C / C++에서도 잘 동작**

## 8. Stop and Copy *(p.22~31)*

### 8-1. Stop and Copy Organization *(p.22)*

- 메모리를 **두 영역**으로 나눈다
  - **Old space**: 할당에 사용
  - **New space**: GC용 예비 공간
- **Heap pointer**는 old space의 **다음 빈 word**를 가리킨다
  - 할당 = heap pointer를 **전진**시키는 것

### 8-2. Old → New로 복사 *(p.23)*

- **Old space가 가득 차면** GC 시작
  - Reachable 객체를 식별
  - **Reachable 객체를 전부 new space로 (연속적으로, contiguously) 복사**
  - **Garbage는 old space에 남겨둔다**
  - **Old space와 new space의 역할을 뒤바꾼다**
- 예시: Old space `A B C D E F` 중 reachable한 A, C, F만 new space에 `A C F`로 복사 → 원래 old space는 "Invalid data"가 되어 새 new space가 되고, `A C F`가 있는 쪽이 새 old space. Heap Ptr은 F 다음

### 8-3. Pointer Adjustment *(p.24)*

- 할당된 데이터의 **위치가 바뀐다**
  - 그 데이터를 가리키던 **모든 포인터를 고쳐야** 함 ➔ **매우 느릴 수 있다**
- **Lazy update**로 포인터를 갱신
  - old → new로 복사할 때, (old space의) 원래 자리에 **데이터가 어디로 옮겨졌는지를 덮어쓴다** → **forwarding pointer**
  - 포인터가 (이제 new space가 된 예전 old space)를 참조하면, 거기 적힌 forwarding pointer를 이용해 포인터를 갱신
- 그림: `Fwd A | Invalid | Fwd C | Invalid | Invalid | Fwd F` (New space) → 각각 `A | C | F` (Old space)를 가리킴

### 8-4. Simple Sweep in Stop and Copy *(p.25)*

- Mark phase를 최소화하는 특별한 trick
  - New space를 **세 포인터 start, scan, alloc**으로 나눈다

| 구간 | 의미 |
|---|---|
| start ~ scan | **Copied and Scanned**: 복사도 됐고, 안의 포인터도 스캔(처리) 완료 |
| scan ~ alloc | **Copied**: 복사는 됐지만 포인터는 아직 스캔 안 됨 ➔ **Work list** (= mark phase의 todo 역할) |
| alloc ~ | **Empty** |

- 즉 todo 집합을 **new space 안의 구간 자체로** 표현하므로 추가 메모리가 필요 없다

### 8-5. Recall: Mark Phase Pseudocode *(p.26)*

```
set todo = {all pointers accessible from root}
while (todo != empty)
    pop v in todo;
    if mark(v) = 0 then
        mark(v) = 1;
        for vi for the pointers in v
            todo = todo + {vi}
```

- Stop and copy에서는 이 `todo`가 scan ~ alloc 구간에 해당

### 8-6. Stop and Copy Implementation *(p.27~30)*

- 예시 heap: Root → A, 포인터 A → C, C → F, F → A, B → A, B → D 등. Reachable: **A, C, F**

| 단계 | 동작 | New space (scan ~ alloc) |
|---|---|---|
| **Step #1** *(p.27)* | Root가 가리키는 객체(A)를 new space로 복사하고, old space의 A 자리에 **forwarding pointer** 설정 | `[A]` (scan은 A 앞, alloc은 A 뒤) |
| **Step #2** *(p.28)* | 아직 scan 안 된 객체(A)의 포인터를 따라감: 가리키는 객체(C)를 복사하고 forwarding pointer 설정, **A 안의 포인터를 새 C 위치로 수정**. scan이 A 뒤로 이동 | `A [C]` |
| **반복** *(p.29)* | C를 scan: C가 가리키는 F를 복사, forwarding pointer 설정, C의 포인터 수정 | `A C [F]` |
| **종료** *(p.30)* | F를 scan: F → A인데 A는 이미 복사됨(forwarding pointer 있음) → **forwarding pointer로 F의 포인터만 갱신 (lazy update)**. **scan == alloc**이 되면 종료 | `A C F` |

- 이미 복사된 객체를 다시 만나면 새로 복사하지 않고 forwarding pointer를 따라 주소만 고친다

### 8-7. Stop and Copy 정리 *(p.31)*

- 일반적으로 **가장 빠른 GC 기법**으로 여겨진다
- **할당이 매우 싸다** (heap pointer 증가만 하면 됨)
- **수거도 비교적 싸다** (특히 garbage가 많을 때) — **reachable 객체만** 건드리기 때문
- **C/C++은 객체를 복사해서 위치를 바꾸는 것을 허용하지 않는다** (stop and copy를 못 씀)

## 9. Garbage Collection and Types *(p.32)*

- Reachable 객체를 찾으려면 **객체 안에서 포인터를 찾고** 가리키는 객체를 스캔해야 한다
- 어떤 언어(예: C/C++)에서는 포인터가 **동적으로 cast**되므로, **어떤 필드가 포인터인지 알기 어렵다**

## 10. Conservative Collection *(p.33)*

- **모든 것을 보수적으로(conservative) 처리**
  - **포인터처럼 보이는 memory word는 포인터라고 가정**
    - **정렬(aligned)되어 있고 유효한 주소**여야 함
  - Reachable 객체를 **과대평가(overestimate)**한다 (사용 가능한 메모리 공간이 줄 수 있음)
- 그래도 conservative collection은 C/C++에 **stop and copy를 허용하지 않는다**
  - 진짜 포인터인지 확신할 수 없으니 그 값을 고칠(객체를 옮길) 수 없기 때문

## 11. Reference Counting *(p.34~36)*

### 11-1. 개요 *(p.34)*

- 메모리가 바닥날 때까지 기다리지 않고, **객체를 가리키는 포인터가 더 이상 없으면 그때 free**
- 각 객체에 **자신을 가리키는 포인터 개수**를 저장 → **reference count**
- **모든 대입 연산이 reference count를 조작**한다

### 11-2. Counting Method *(p.35)*

- **`new`는 reference count 1인 객체를 반환**
  - `rc(x)`: x의 reference count
- x, y가 각각 객체 o, p를 가리킨다고 할 때, 모든 대입 `x = y;`는 다음으로 바뀐다

```
rc(p) = rc(p) + 1;
rc(o) = rc(o) - 1;
if (rc(o) == 0) {free o;}
x = y;
```

### 11-3. Reference Counting Overview *(p.36)*

- **구현이 쉽다**
- **큰 pause 없이 점진적(incremental)으로** garbage를 수거
  - **QoS(Quality-of-Service) 유지에 유리**
- 단점
  - **순환 구조(circular structure)를 수거하지 못한다**
    - 그림: x → 객체1(rc 2) ⇄ 객체2(rc 1). x가 끊겨도 서로 가리키므로 rc가 0이 안 됨
    - **x를 더 이상 안 쓰기 전에 포인터를 NULL로 설정**해줘야 함
  - **느리다**: 매 대입마다 reference count를 조작하기 때문

## 12. Overview of Automatic Memory Management *(p.37)*

- 자동 메모리 관리는 **심각한 storage 버그를 막아준다**
- 하지만 단점도 있다
  - **프로그래머의 제어권 감소** (메모리 레이아웃, 언제 해제될지)
  - **실시간(real-time) 애플리케이션에서 문제**가 될 수 있음 (GC pause)
  - **최적이 아닌 GC (memory leak)**
    - 안 쓰는 객체의 참조를 프로그래머가 **명시적으로 바꿔줘야** 함
      - `x = NULL` (unreachable로 만들기 위해)

## 13. Optimizing Garbage Collection *(p.38)*

- GC는 매우 중요하다
- 빠른 GC를 위한 고급 전략들
  - **Concurrent**: GC 중에도 프로그램이 실행되도록 허용
  - **Generational**: 오래 사는(long-lived) 객체는 매 수거마다 스캔하지 않음
  - **Real time**: pause 길이에 상한을 둠
  - **Parallel**: 여러 collector가 동시에 작동

---

## 수업에서 다룬 섹션 (2026-12-07)

1. Review: Storage Organization
2. Manual Memory Management
3. Automatic Memory Management
4. Object Reachability
5. Garbage Collection
6. Variants in Garbage Collection
7. Mark and Sweep
8. Stop and Copy
9. Garbage Collection and Types
10. Conservative Collection
11. Reference Counting
12. Overview of Automatic Memory Management
13. Optimizing Garbage Collection
