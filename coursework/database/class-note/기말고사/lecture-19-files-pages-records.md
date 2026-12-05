# Lecture 19: Files, Pages, Records — 수업노트

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

정리 노트: `notes/기말고사/lecture-19-files-pages-records.md` (PDF p.1~78)
목표: 테이블의 레코드가 page와 file 안에 어떤 모양으로 저장되고, 어떻게 찾고 넣고 지우는지 설명할 수 있다.

## 0. 선수 개념 점검

- **디스크 I/O 단위**: page(block). random access는 head 이동(seek)과 회전 대기가 매번 붙어서 느리다.
- **page를 얻는 경로**: 상위 계층이 buffer manager에 요청하면 주소를 받는다. buffer pool에 없으면 buffer manager가 디스크에서 읽어 올린 다음 주소를 준다.
- **수정한 page**: 수정한 쪽이 dirty bit를 1로 세우고, 그 frame이 교체될 때 디스크에 쓴다.
- **배열의 i번째 원소**: `시작 주소 + i * 원소 크기`.

### CHAR vs VARCHAR

- `CHAR(10)`: **항상 10칸을 차지하는 고정 길이 문자열**.
- `VARCHAR(10)`: **최대 10글자까지 실제 길이만큼만 쓰는 가변 길이 문자열**.

| 저장하는 값 | `CHAR(10)` | `VARCHAR(10)` |
|---|---|---|
| `'Bob'` | `Bob` + 공백 패딩 7칸 | `Bob` 3글자 (+ 길이를 알기 위한 부가 정보) |
| `'Alexander'` (9글자) | 9글자 + 패딩 1칸 | 9글자 (+ 부가 정보) |

### 길이가 제각각이면

100번지부터 3바이트, 10바이트, 5바이트 문자열이 빈틈없이 붙어 있을 때:

Q. 2번 문자열의 시작 주소는? `시작 주소 + i * 크기` 한 번으로 구할 수 있나?
A. 113번지. 한 번에 못 구한다. 앞 원소들의 크기를 알아야 한다.

이 문제가 page layout(4번)과 record format(5번)의 핵심이다.

## 1. 데이터 표현 계층 *(p.2~6)*

**테이블은 file로 저장되고, file은 page들의 모음이며, page는 record들의 모음이다.**

### 테이블이 저장되는 모양 *(p.4~5)*

| SSN | Last Name | First Name | Age | Salary |
|---|---|---|---|---|
| 123 | Adams | Elmo | 31 | $400 |
| 443 | Grouch | Oscar | 32 | $300 |
| 244 | Oz | Bert | 55 | $140 |
| 134 | Sanders | Ernie | 55 | $400 |

```
Record        Bob | Harmon | M | 32 | ...          논리적인 한 행
   ↓
Byte 표현     [Header | M | 32 | ... | Bob | Harmon]   바이트 배열
   ↓
Slotted Page  [Page Header | record | record | ...]    record 여러 개
   ↓
File          [Page 1][Page 2][Page 3] ... [Page 6]    page 여러 개
```

- **Record**: 테이블의 한 행.
- **Byte 표현**: 그 행을 실제 바이트로 늘어놓은 것. header가 붙고 필드 순서가 바뀌어 있다(이유는 5번).
- **Page**: record들을 담는 단위. Slotted Page 구조는 4번.
- **File**: page들의 모음. 테이블 하나가 이 **논리적 파일(logical file)**로 저장된다.

### page는 누가 관리하나 *(p.5)*

| page가 있는 곳 | 담당 | 하는 일 |
|---|---|---|
| 디스크 | Disk Space Manager (17강) | 물리 디스크/파일에 page를 읽고 씀 |
| 메모리 | Buffer Manager (18강) | page를 캐시. 상위 계층은 **메모리에서만** 작업 |

### 쿼리가 record를 읽는 경로 (SimpleDB) *(p.6)*

```
SeqScan                    open() / next() / close()
  │ hf.next()
  ▼
HeapFile (relation R)      테이블 R의 file
  │ bp.getPage()
  ▼
Buffer Pool Manager        ← HeapFile S, T, ... N도 같은 곳에 요청
  │ hf.readPage()
  ▼
디스크의 OS 파일
```

- 연산자는 **iterator interface**를 쓴다. `open()`으로 시작하고, `next()`로 하나씩 받고, `close()`로 닫는다.
- HeapFile은 디스크에서 page를 읽고 쓰는 방법을 안다. 다만 page를 가져올 때는 buffer pool을 거친다.
- buffer pool은 테이블마다 따로 있지 않고, **DB 전체가 하나의 캐시를 공유**한다.

Q. SeqScan이 page를 가져올 때는 HeapFile을 통해서 받는 게 아닌가?
A. 맞다. SeqScan은 HeapFile한테만 요청하고, **buffer pool에 요청하는 건 HeapFile**이다.

```
SeqScan
  │ ① hf.next()          "다음 record 줘"
  ▼
HeapFile
  │ ② bp.getPage()       "이 page 줘"
  ▼
Buffer Pool  ── pool에 있으면 바로 반환
  │ ③ 없을 때만 hf.readPage()
  ▼
HeapFile의 readPage  →  디스크의 OS 파일
```

| 함수 | 부르는 쪽 | 하는 일 |
|---|---|---|
| `hf.next()` | SeqScan | record를 하나씩 넘겨줌 |
| `hf.readPage()` | Buffer Pool | 디스크에서 page를 실제로 읽음 |

HeapFile은 디스크 읽는 법을 알지만, `next()`를 처리하면서 `readPage()`를 **직접 부르지 않고** `bp.getPage()`를 먼저 부른다. 직접 읽으면 그 page가 buffer pool에 캐시되지 않기 때문이다 *(p.66~67)*.

### open / next / close

`open()` / `next()` / `close()`는 **스캔 전체**에 대한 호출이지, page 하나나 record 하나에 대한 호출이 아니다.

| 호출 | 파일 읽기로 치면 | 몇 번 |
|---|---|---|
| `open()` | 파일 열기 | 스캔 시작할 때 1번 |
| `next()` | 한 줄 읽기 | 받을 record가 있는 동안 반복 |
| `close()` | 파일 닫기 | 스캔 끝낼 때 1번 |

### 확인 문제

Q. 필요한 page가 이미 buffer pool에 있으면 `hf.readPage()`는 불리나?
A. 안 불린다. HeapFile이 `bp.getPage()`를 부르면 pool에서 바로 받는다. page를 받았다고 `close()`하지 않고, 그 page의 record를 다 넘겨줄 때까지 스캔은 계속된다.

Q. record 3개가 한 page에 있을 때 `open()`, `next()`, `close()`의 호출 순서는?
A. `open()` 1번 → `next()` 3번 → `close()` 1번. record를 하나 받으면 다음 호출은 또 `next()`.

## 2. 설계 출발점: 왜 page 단위인가 *(p.7~10)*

**seek은 느리고 순차 읽기는 빠르니까, DBMS는 데이터를 같은 크기의 page 단위로 읽고 쓴다.**

### 문제 상황 *(p.7~8)*

```
Tweets(tid, user, time, content)
```

첫 번째 설계 선택은 **relation 하나당 OS 파일 하나**. 반드시 그래야 하는 건 아니다. SQLite는 DB 전체를 파일 하나에 저장하고, DBMS가 디스크 드라이브를 직접 쓸 수도 있다.

OS 파일이 제공하는 것:

- 특정 위치로 **seek** (또는 B 바이트 skip)
- B 바이트 **read / write**

tuple 하나를 원할 때 seek한 다음 읽는데, **한 번에 얼마나 읽어야 할까?**

### 첫 번째 원칙: page로 다룬다 *(p.9)*

```
OS 파일:  [Page 0][Page 1][Page 2][Page 3] ...
```

| 이유 | 설명 |
|---|---|
| 디스크 특성 | seek은 오래 걸리고 순차 읽기는 빠르다. 한 번 갔을 때 덩어리로 가져오는 게 이득 |
| Buffer Manager 단순화 | 캐시하는 대상이 **전부 같은 크기**면 아무 frame에나 넣을 수 있다 |

전통적으로 **page 하나 = 디스크 block 하나**. page 안에 빈 공간이 남을 수도 있다.

### 풀어야 할 질문 두 개 *(p.10)*

1. page들을 **file로 어떻게 조직**할까? → 3번
2. **page 안의 데이터**를 어떻게 조직할까? → 4번

일단 모든 tuple의 크기가 같다고 가정한다.

```sql
Tweets(tid int, user char(10), time int, content char(140))
```

`user`와 `content`가 `CHAR`라서 고정 길이다. 과제에서는 INT를 4바이트로 가정한다.

### 확인 문제

Q. tuple 크기 단위로 읽고 캐시하면 생기는 문제 두 가지는?
A. 작은 단위로 읽으니 디스크 접근(seek)이 tuple마다 붙을 수 있다. 크기가 제각각이면 교체할 때 빈자리에 새 tuple이 안 맞아 틈이 생기고 공간이 낭비된다.

## 3-1. DB file과 heap file *(p.11~14)*

**heap file은 record를 특별한 순서 없이 page들에 담아 두는 DB file이다.**

### DB file *(p.12)*

**DB file**: page들의 모음이고, 각 page는 record들의 모음을 담는다.

DBMS 상위 계층에 제공하는 기능:

- record **삽입 / 삭제 / 수정**
- **record id**로 특정 record 가져오기
- 모든 record **scan** (조건을 걸 수도 있음)

**Record id**: record의 위치를 가리키는 포인터. (page ID, page 안 위치) 쌍.

```
record id (2, 4)  →  2번 page의 4번 위치
```

여기서 말하는 file은 OS 파일 하나와 꼭 같지 않다. 여러 OS 파일, 심지어 여러 머신에 걸칠 수 있고, OS를 거치지 않는 raw 디스크 장치일 수도 있다.

### file 구조의 종류 *(p.13)*

| 구조 | 배치 방식 |
|---|---|
| Unordered Heap File | record가 page들에 임의로 배치 |
| Clustered Heap File | record와 page가 그룹으로 묶임 |
| Sorted File | page와 record가 정렬된 순서 |
| Index File (B+ tree, Linear Hashing 등) | record를 직접 담거나, 다른 file의 record를 가리킴 |

### Unordered heap file *(p.14)*

순서 없는 record의 모음. 자료구조의 **heap(우선순위 큐)과는 아무 상관 없다.**

file이 커지거나 줄면 page를 할당하거나 해제한다. record 단위 연산을 하려면 세 가지를 추적해야 한다.

| 추적 대상 | 왜 필요한가 |
|---|---|
| file에 속한 **page들** | scan할 때 어디를 읽을지 |
| page의 **빈 공간** | 삽입할 때 어디에 넣을지 |
| page 안의 **record들** | 특정 record를 찾고 지울 때 |

## 3-2. Heap file 조직: linked list vs page directory *(p.15~18)*

질문: **새 record를 넣을 자리가 있는 page를 어떻게 빨리 찾을까?**

### 방법 1: linked list *(p.15~16)*

page들을 줄줄이 연결한다. SimpleDB는 page들의 시퀀스로 구현하고, 공간이 더 필요하면 끝에 page를 추가한다.

```
              ┌→ [Full] ⇄ [Full] ⇄ [Full]              Full Pages
[Header Page]─┤
              └→ [Free] ⇄ [Free] ⇄ [Free]              Pages with Free Space
```

- 각 data page는 **포인터 2개 + 데이터 + 빈 공간**을 가진다.
- header page ID와 heap file 이름은 **database catalog**에 따로 저장한다.
- 작은 file에는 잘 동작한다.

문제는 20바이트 record를 넣고 싶을 때다. "빈 공간이 있다"는 건 알아도 **얼마나** 있는지는 그 page를 읽어 봐야 안다.

| 읽는 page (설명용 수치) | 남은 공간 | 20바이트가 들어가나 |
|---|---|---|
| Free page 1 | 5바이트 | X → 다음 |
| Free page 2 | 12바이트 | X → 다음 |
| Free page 3 | 50바이트 | O |

page 하나 확인할 때마다 디스크에서 한 번씩 읽어야 한다.

### 방법 2: page directory *(p.17)*

```
[Header Page = DIRECTORY]
  ├ page 1 위치, 빈 공간  5 bytes  →  [Data Page 1]
  ├ page 2 위치, 빈 공간 12 bytes  →  [Data Page 2]
  └ page 3 위치, 빈 공간 50 bytes  →  [Data Page 3]
```

directory 엔트리마다 해당 page의 **빈 바이트 수**를 적어 둔다.

| | linked list | page directory |
|---|---|---|
| 20바이트 자리 찾기 | data page를 하나씩 읽음 | directory만 보면 바로 page 3 |
| page 로드 수 | 많음 | 훨씬 적음 |

- header page는 자주 접근되니 buffer pool에 **캐시돼 있을 가능성이 높다.**
- directory를 더 최적화할 수도 있지만, 이득은 점점 줄어들 수 있다(diminishing returns).

### 정리 *(p.18)*

테이블은 **page들의 모음인 file**로 인코딩되고, unordered heap file은 그 page들을 linked list나 page directory로 관리한다.

### 확인 문제

Q. page directory 방식에서 20바이트 record를 page 3(빈 공간 50바이트)에 삽입할 때 읽는 page와 바뀌는 page는? (directory도 pool에 없다고 가정)
A. header page를 pool에 가져와 읽고, page 3을 가져와 20바이트를 삽입한다. 둘 다 바뀐다(directory의 page 3 항목은 50 → 30). 둘 다 dirty bit가 1이 되고, 디스크에는 나중에 buffer manager가 쓴다.

## 4-1. Page layout: 무엇을 해결해야 하나 *(p.19~24)*

**page layout은 page 안에서 record들을 어떻게 배치하고 찾을지 정한 구조다.**

### Page header *(p.20)*

page 앞부분(또는 뒤)에 page 자체에 대한 정보를 둔다.

- record 개수
- 빈 공간
- next / last 포인터 (있을 수도 있음)
- bitmap, slot table

### 해결해야 할 것 *(p.21)*

1. record 길이가 **고정**인가 **가변**인가
2. **record id**로 record를 어떻게 찾나. record id = (page, page 안 위치)
3. record를 어떻게 **추가 / 삭제**하나

### 선택지 *(p.22)*

| 기준 | 선택 |
|---|---|
| record 길이 | fixed / variable |
| page packing | packed(빈틈없이) / unpacked(빈틈 허용) |

### Index 맛보기 *(p.23)*

heap file에서 record를 가져오는 방법은 두 가지다.

- **record id**(page id + offset)를 지정
- 모든 record를 **순차 scan**

그런데 실제로는 **값**으로 찾고 싶다.

```
"CS 학과 학생 전부"
"GPA > 3 이고 머리가 파란 학생 전부"
```

**Index**: 값 기반 query를 효율적으로 처리하기 위한 file 구조 (21, 22강).

### 그림 읽는 법 *(p.24)*

데이터는 실제로는 **한 줄로 된 바이트 나열**이다. 위치 하나가 1바이트고, 메모리 주소든 디스크 주소든 순서가 있다. 화면에 한 줄로 안 들어가니 **사각형으로 접어서** 그리는 것뿐이다.

```
실제:   [0][1][2][3][4][5][6][7][8][9][10][11]

그림:   [0][1][2][3]
        [4][5][6][7]
        [8][9][10][11]
```

page 그림에서 윗줄 오른쪽 끝 다음은 아랫줄 왼쪽 처음이다.

## 4-2. 고정 길이 record: Packed *(p.25~28)*

질문: **record 크기가 다 같을 때, 빈틈없이 채우면 무엇이 편하고 무엇이 곤란할까?**

### 구조 *(p.25)*

```
[Header][Rec 1][Rec 2][Rec 3][Rec 4][Rec 5][Rec 6][   빈 공간   ]
```

### 찾기와 추가 *(p.25~26)*

record id는 **(page id, page 안의 record 번호)**. 크기가 고정이라 page 시작부터의 offset을 계산할 수 있다. header 8바이트, record 20바이트라면(설명용 수치)

```
Record 4의 시작 = 8 + (4 - 1) * 20 = 68
```

추가는 마지막 record 뒤에 **append**하면 끝이다.

### 삭제 *(p.27~28)*

(Page 2, Record 4)를 지운다. packed를 유지하려면 뒤의 record를 앞으로 당겨야 한다.

| 단계 | page 2의 상태 (A~F는 record 내용) |
|---|---|
| 삭제 전 | 1:A 2:B 3:C **4:D** 5:E 6:F |
| D 삭제 | 1:A 2:B 3:C 4:(빈칸) 5:E 6:F |
| 재배치 후 | 1:A 2:B 3:C 4:E 5:F |

| record | 원래 id | 바뀐 id |
|---|---|---|
| E | (2, 5) | (2, 4) |
| F | (2, 6) | (2, 5) |

record id를 들고 있던 **포인터를 전부 갱신**해야 한다. 안 하면 (2, 5)로 E를 찾던 쪽이 F를 받는다. 그 포인터가 **다른 file**(예: index file)에 있으면 거기까지 읽고 고쳐야 해서 비용이 크다.

| 연산 | Packed |
|---|---|
| 찾기 | 쉬움 (offset 계산) |
| 추가 | 쉬움 (append) |
| 삭제 | 비쌈 (재배치 + record id 갱신) |

## 4-3. 고정 길이 record: Unpacked *(p.29~30)*

**unpacked는 빈칸을 허용하고, 어느 slot이 차 있는지를 bitmap으로 관리하는 방식이다.**

### 구조 *(p.29)*

page를 record 크기만 한 **slot**으로 나누고, page header에 **bitmap**을 둔다. 비트 하나가 slot 하나에 대응한다.

```
[Header: bitmap 11111100][slot1 A][slot2 B][slot3 C][slot4 D][slot5 E][slot6 F][slot7  ][slot8  ]
```

**Record id**는 (page id, **slot 번호**).

### 삭제 *(p.30)*

(Page 2, Record 4)를 지우면 **4번 비트만 0**으로 바꾼다.

| 상태 | bitmap (왼쪽이 slot 1) | slot 4 | slot 5 |
|---|---|---|---|
| 삭제 전 | `11111100` | D | E |
| 삭제 후 | `11101100` | (빈 slot) | E 그대로 |

아무 record도 움직이지 않으니 **다른 record id는 하나도 안 바뀐다.**

### 삽입 *(p.29)*

bitmap에서 **첫 번째 빈 slot**을 찾아 넣고 비트를 1로 세운다.

| 상태 | bitmap | slot 4 |
|---|---|---|
| 삽입 전 | `11101100` | (빈 slot) |
| G 삽입 후 | `11111100` | G |

slot 4의 시작 위치는 packed처럼 offset 계산으로 안다.

| | Packed | Unpacked |
|---|---|---|
| record id | page 안의 record 번호 | slot 번호 |
| 삭제 | 재배치 + id 갱신 | 비트 하나 clear |
| 삽입 | 끝에 append | bitmap에서 빈 slot 찾기 |
| 추가로 드는 것 | 없음 | bitmap 공간, page에 구멍이 남음 |

## 4-4. 가변 길이 record와 slotted page *(p.31~33)*

질문: **record 길이가 제각각이면, 4번째 record가 어디서 시작하는지 어떻게 알까?**

### 문제 *(p.31)*

| (header 제외) | 길이가 전부 20 | 길이가 16, 24, 32, 12, ... |
|---|---|---|
| Record 4의 시작 | 3 * 20 = 60 | 곱셈으로는 못 구함 |

삭제하거나 추가하면 위치가 또 달라진다.

### 해결 1: metadata를 footer로 *(p.32)*

page에 대한 정보를 page **끝(footer)**으로 옮긴다. 왜 편한지는 4-7.

### 해결 2: slot directory *(p.33)*

**Slotted page**: footer에 각 record의 시작 위치와 길이를 적어 둔 표(slot directory)를 두고, record를 slot 번호로 찾는 page 구조.

```
page 시작
┌──────────┬────────────┬────────────────┬──────┬─────────┬──────────┐
│ R1 (16)  │  R2 (24)   │    R3 (32)     │R4(12)│ R5 (18) │ 빈 공간  │
└──────────┴────────────┴────────────────┴──────┴─────────┴──────────┘
0          16           40               72     84        102

footer (slot directory)
        ← slot 번호는 오른쪽부터 센다
┌─────────┬─────────┬─────────┬─────────┬─────────┬─────────┐
│ slot 5  │ slot 4  │ slot 3  │ slot 2  │ slot 1  │ free ptr│
│ 84, 18  │ 72, 12  │ 40, 32  │ 16, 24  │  0, 16  │   102   │
└─────────┴─────────┴─────────┴─────────┴─────────┴─────────┘
                                                           page 끝
```

각 칸은 (시작 위치, 길이). 슬라이드 그림에서는 길이만 숫자로 쓰고 위치는 화살표로 그렸다.

| 구성 | 내용 |
|---|---|
| free space pointer | 빈 공간이 시작하는 위치 |
| slot | record의 **시작 위치 pointer + 길이** |
| 배치 순서 | **역순**. slot 1이 맨 오른쪽 |

### record 찾기

**Record id = slot directory 안의 위치.** (Page 2, Record 4)를 찾는 과정:

| 단계 | 하는 일 | 결과 |
|---|---|---|
| 1 | page 2를 가져옴 | |
| 2 | footer에서 오른쪽부터 4번째 slot을 읽음 | 위치 72, 길이 12 |
| 3 | 72번 위치부터 12바이트를 읽음 | R4 |

앞 record의 길이를 더할 필요 없이 slot 하나만 보면 된다. record id가 **record의 실제 위치가 아니라 slot 번호**를 가리키는 게 핵심이다.

### 확인 문제

```
│ (60, 8) │ (25, 35) │ (0, 15) │ (15, 10) │ free ptr = 68 │
```

Q. record id (7, 2)는 몇 번 위치부터 몇 바이트인가?
A. 0번 위치부터 15바이트 (오른쪽부터 두 번째 slot).

Q. data 영역에는 앞(0번지)부터 어떤 slot 순서로 놓여 있나?
A. 2 → 1 → 3 → 4.

```
위치:   0          15         25                 60      68
        [ slot 2 ][ slot 1 ][      slot 3       ][slot 4][ 빈 공간
```

- footer에서 칸의 순서 → slot **번호**를 정한다.
- 칸 안의 시작 위치 → record가 data 영역 **어디에** 있는지를 정한다.
- slot 번호 순서와 data 배치 순서는 별개다.

## 4-5. Slotted page: 삭제와 삽입 *(p.34~38)*

**slotted page에서는 삭제하면 slot을 null로 만들고, 삽입하면 빈 공간에 record를 쓴 뒤 slot에 등록한다.**

### 삭제: (Page 2, Record 4) *(p.34)*

4번 slot의 pointer를 **null**로 바꾼다.

| | slot 5 | slot 4 | slot 3 | slot 2 | slot 1 | free ptr |
|---|---|---|---|---|---|---|
| 삭제 전 | 84, 18 | 72, 12 | 40, 32 | 16, 24 | 0, 16 | 102 |
| 삭제 후 | 84, 18 | **null** | 40, 32 | 16, 24 | 0, 16 | 102 |

다른 record도, 다른 slot도 안 건드리니 **다른 record id에 영향이 없다.**

### 삽입: 20바이트 record *(p.35~38)*

| 단계 | 하는 일 | 상태 |
|---|---|---|
| 1 *(p.36)* | 빈 공간에 record를 씀 | 102 ~ 121번 위치에 기록 |
| 2 *(p.37)* | 다음 빈 slot에 (pointer, length) 기록 | null이던 slot 4 = (102, 20) |
| 3 *(p.38)* | free space pointer 갱신 | 102 → 122 |

| | slot 5 | slot 4 | slot 3 | slot 2 | slot 1 | free ptr |
|---|---|---|---|---|---|---|
| 삽입 후 | 84, 18 | **102, 20** | 40, 32 | 16, 24 | 0, 16 | **122** |

```
[R1 16][R2 24][R3 32][구멍 12][R5 18][새 record 20][ 빈 공간
0      16     40     72       84     102           122
```

- slot 번호 4는 **재사용**됐지만, 새 record가 놓인 곳은 예전 R4 자리가 아니라 **free space**다.
- 예전 R4가 있던 72 ~ 83번 위치는 **구멍**으로 남는다.

## 4-6. 단편화와 page 재조직 *(p.39~41)*

질문: **삭제로 생긴 구멍을 메우려고 record를 옮겨도 괜찮을까?**

### Fragmentation *(p.39)*

삭제한 자리에 구멍이 흩어져 남는 것이 **단편화**.

```
[R1 16][R2 24][R3 32][구멍 12][R5 18][R6 20][ 빈 공간
0      16     40     72       84     102    122
```

### 재조직 *(p.40)*

record를 앞으로 당겨 구멍을 없애고, **slot 안의 pointer만 갱신**한다. (R6은 4-5에서 넣은 20바이트 record)

```
[R1 16][R2 24][R3 32][R5 18][R6 20][      빈 공간
0      16     40     72     90     110
```

| | slot 5 (R5) | slot 4 (R6) | slot 3 | slot 2 | slot 1 | free ptr |
|---|---|---|---|---|---|---|
| 재조직 전 | 84, 18 | 102, 20 | 40, 32 | 16, 24 | 0, 16 | 122 |
| 재조직 후 | **72**, 18 | **90**, 20 | 40, 32 | 16, 24 | 0, 16 | **110** |

### 안전한가 *(p.41)*

**안전하다. record id가 안 바뀌기 때문이다.**

| | Packed | Slotted page |
|---|---|---|
| record id가 가리키는 것 | page 안의 몇 번째 record | slot 번호 |
| record를 당기면 | 번호가 바뀜 | slot 번호 그대로, 안의 pointer만 바뀜 |
| 바깥 pointer 갱신 | 필요 | 불필요 |

R5를 (page, 5)로 들고 있던 쪽은 여전히 slot 5를 보고, 거기 적힌 새 위치 72로 가면 된다.

### 언제 재조직하나 *(p.41)*

| 방식 (eager/lazy는 슬라이드에 없는 이름) | 내용 |
|---|---|
| eager | 삭제할 때마다 바로 |
| lazy | 단편화 때문에 record 추가가 **막힐 때까지** 미룸 |

그 page에 record가 더 들어오지 않는다면 정리해 봐야 쓸 데가 없으니 **조금 어질러 두는 게 이득**인 경우가 많다.

### 확인 문제

```
[R1 16][R2 24][R3 32][구멍 12][R5 18][R6 20][빈 공간 8]
0      16     40     72       84     102    122       130
```

Q. 15바이트 record를 지금 상태 그대로 넣을 수 있나?
A. 못 넣는다. 빈 곳이 12바이트와 8바이트로 합치면 20바이트지만 떨어져 있다. 재조직으로 당긴 다음 뒤에 넣는다.

Q. 당기면 R5, R6의 시작 바이트는? R1~R3은? footer에서 고쳐 쓰는 slot은?
A. R5는 72, R6은 90. R1~R3은 안 바뀐다. 고치는 slot은 R5, R6. R5를 (page, 5)로 부르던 쪽은 이름을 바꿀 필요가 없다. 새 record는 110~124에 쓰고 free space pointer는 125.

| 용어 | 정체 | 어디에 적혀 있나 |
|---|---|---|
| record id | (page, **slot 번호**). 바깥에서 record를 부를 때 쓰는 이름 | page 바깥 (index 등) |
| slot 안의 값 | (**시작 위치**, 길이). 지금 실제로 어디 있는지 | page 안 footer |

휴대폰 연락처로 치면 record id는 저장된 **이름**이고, slot 안의 값은 그 이름에 적힌 **주소**다.

## 4-7. Slot directory 늘리기 *(p.42~44)*

질문: **record가 늘어서 slot이 모자라면, slot 표는 어디로 늘리지?**

### slot 개수 추적 *(p.42)*

footer 맨 오른쪽에 **slot 개수**를 적는다. 빈 slot이든 찬 slot이든 전부 센다.

```
│ slot 5 │ slot 4 │ slot 3 │ slot 2 │ slot 1 │ free ptr │ 5 │
```

### 양쪽에서 안쪽으로 *(p.43~44)*

```
page 시작                                                    page 끝
[R1][R2][R3][R4][R5] →          빈 공간          ← [slot 5]...[slot 1][free][5]
      record는 앞에서 안쪽으로                slot은 끝에서 안쪽으로
```

6번째 record를 넣을 때:

| 단계 | 하는 일 |
|---|---|
| 1 | free space pointer 위치에 record를 씀 |
| 2 | slot directory **왼쪽에** slot 6을 추가 |
| 3 | free space pointer 갱신 |
| 4 *(p.44)* | slot 개수 5 → **6** |

```
추가 후:  [R1]...[R5][R6]   빈 공간   [slot 6][slot 5]...[slot 1][free][6]
                        → ←
```

### 왜 footer인가 *(p.32)* (슬라이드가 "쉬움"이라고만 한 부분의 풀이)

| | record | slot directory |
|---|---|---|
| 시작하는 곳 | page 앞 | page 끝 |
| 자라는 방향 | → | ← |

둘이 **가운데 빈 공간 하나를 나눠 쓴다.** record가 몇 개 들어올지, slot이 몇 칸 필요할지 미리 정할 필요가 없다. 새 slot이 왼쪽에 붙으니 기존 slot의 위치와 번호도 그대로다. slot 번호를 오른쪽부터 세는 이유다.

## 4-8. Slotted page 정리 *(p.45~46)*

**slotted page는 slot directory를 한 단계 거쳐 record를 찾기 때문에, RID를 바꾸지 않고 record를 옮길 수 있는 page 구조다.**

### 언제 쓰나 *(p.45)*

보통 slotted page를 쓴다. **가변 길이와 고정 길이 record 모두**에 좋다.

고정 길이에도 나쁘지 않은 이유:

- RID를 유지한 채 **재배치** 가능 (예: page 안 정렬)
- **null 필드를 압축(squash)** 가능. record 길이가 달라져도 slot에 길이가 있으니 문제없다.

다만 테이블 전체가 **고정 길이 + non-null**이라면 고정 길이 포맷으로 최적화할 가치가 있을 수 있다.

### 다른 그림 *(p.46)*

slot directory를 **header 쪽(앞)**에 둔 버전. 배치만 뒤집혔고 원리는 같다.

```
[Header: slot 개수 | F | slot 1 | slot 2 | ...] →   빈 공간   ← [record][record]
```

| 항목 | 내용 |
|---|---|
| header가 추적 | slot 개수, free space pointer (F) |
| 각 slot | <record offset, record length> |
| RID | (PageID, SlotID) |
| 장점 | 가변 길이 record 처리, RID 변경 없이 page 안에서 tuple 이동 |

footer 버전이든 header 버전이든 핵심은 **slot directory와 record가 서로 반대쪽에서 자란다**는 것.

### Page layout 전체 비교

| | Packed | Unpacked | Slotted |
|---|---|---|---|
| record 길이 | 고정 | 고정 | 가변, 고정 모두 |
| RID | record 번호 | slot 번호 | slot 번호 |
| 삭제 | 재배치 + RID 갱신 | 비트 clear | slot을 null |
| 부가 정보 | 최소 | bitmap | slot directory |

## 5-1. Record format: 목표와 고정 길이 *(p.47~49)*

**record format은 record 하나의 필드들을 바이트로 어떻게 늘어놓을지 정한 방식이다.**

### 전제 *(p.48)*

- 테이블의 각 record는 필드 타입이 **정해져** 있다.
- schema는 **system catalog**가 저장한다. 그래서 record마다 타입 정보를 넣을 필요가 없다(공간 절약).
- catalog도 그냥 또 하나의 테이블이다.

### 목표 *(p.48)*

| 목표 | 이유 (슬라이드의 "왜?"에 대한 풀이) |
|---|---|
| 메모리와 디스크 모두에서 **compact** | 한 page에 record가 많이 들어갈수록 I/O가 줄어듦 |
| 필드에 **빠르게 접근** | query가 record마다 필드를 꺼내 비교하니 반복 횟수가 많음 |

쉬운 경우는 고정 길이 필드, 까다로운 경우는 가변 길이 필드.

### 고정 길이 record *(p.49)*

총 24바이트 예시:

| 필드 | 값 | 타입 | 크기 | 시작 offset |
|---|---|---|---|---|
| 1 | 3 | INTEGER | 4 | 0 |
| 2 | 3.142 | DOUBLE | 8 | 4 |
| 3 | T | BOOLEAN | 1 | 12 |
| 4 | 3 | INTEGER | 4 | 13 |
| 5 | HELLO_W | CHARACTER(7) | 7 | 17 |

- **디스크의 바이트 표현 = 메모리의 표현**. 변환 없이 그대로 쓴다.
- i번째 필드는 **산술 계산**으로 찾는다. 앞 필드들의 타입 크기를 catalog에서 알 수 있다. 4번 필드는 4 + 8 + 1 = 13.

### compact한가? null은?

값이 **NULL**이어도 타입 크기만큼의 자리를 차지한다. 4번 필드가 NULL이라도 4바이트가 비어 있어야 뒤 필드의 offset이 유지된다. 게다가 NULL인지 구분할 표시가 따로 필요하다.

## 5-2. 가변 길이 record: 안 되는 방법들 *(p.50~53)*

질문: **VARCHAR처럼 길이가 제각각인 필드를 어떻게 담으면, 낭비 없이 빠르게 찾을 수 있을까?**

```
Bob | Big, St. | M | 32 | 94703
VARCHAR, VARCHAR, CHAR, INT, INT
```

### 방법 1: padding해서 고정 길이로 *(p.50)*

`CHAR(20), CHAR(18), CHAR, INT, INT`로 바꾼다.

| 데이터 | 문제 |
|---|---|
| `Bob` (3글자를 20칸에) | **공간 낭비** (wasted space) |
| `Boulevard of the Allies` (23글자를 18칸에) | **필드가 안 들어감** (field not big enough) |

### 방법 2: 구분자 사용 (CSV) *(p.51~52)*

```
Bob,Big, St.,M,32,94703
```

| 문제 | 설명 |
|---|---|
| 접근에 **scan 필요** | 4번째 필드를 찾으려면 앞에서부터 쉼표를 세야 함 |
| 데이터에 구분자가 있으면? | `Big, St.`의 쉼표 때문에 필드가 둘로 쪼개져 보임 |

### 방법 3: 필드 앞에 길이 적기 *(p.53)*

```
[3]Bob [8]Big, St. [1]M [4]32 [4]94703
```

(`[ ]`는 뒤에 오는 데이터의 바이트 수. 설명용 표기)

| 해결된 것 | 남은 것 |
|---|---|
| 쉼표가 있어도 어디까지인지 앎 | **여전히 scan 필요**. 3번째 필드의 위치를 알려면 1번, 2번의 길이를 차례로 읽어야 함 |

### 아이디어 *(p.53)*

**가변 길이 필드를 전부 record 뒤로 옮긴다.** 고정 길이 필드들은 앞에 모여서 계산으로 바로 찾을 수 있다.

## 5-3. Record header *(p.54~55)*

**record header는 record 앞에 필드 위치를 가리키는 pointer들을 모아 둬서, 가변 길이 필드에 scan 없이 바로 접근하게 하는 부분이다.**

### 구조 *(p.54)*

가변 필드를 뒤로 옮기고, header에 pointer를 둔다.

```
원래:  Bob | Big, St. | M | 32 | 94703

저장:  [ Header      ][M][ 32 ][94703][Bob][Big, St.]
       [ p1=16 | p2=24 ]
offset  0            4  5      9      13   16        24
```

(pointer 하나를 2바이트로 잡은 설명용 수치) p.54 그림에서 각 pointer는 해당 가변 필드가 **끝나는 위치**를 가리킨다.

| 찾는 것 | 방법 | 범위 |
|---|---|---|
| `32` (고정 필드) | 앞의 크기로 계산: 4 + 1 | 5부터 4바이트 |
| `Bob` (첫 가변 필드) | 시작은 고정 부분 끝(13), 끝은 p1 | 13 ~ 15 |
| `Big, St.` | 시작은 p1, 끝은 p2 | 16 ~ 23 |

### 장점 *(p.54)*

- **직접 접근**: 앞 필드를 읽어 나갈 필요가 없다.
- **escaping 불필요**: 구분자를 안 쓰니 `Big, St.`의 쉼표는 그냥 데이터.
- **NULL 처리가 쉬움**
- **고정 길이 record에도 유용**

### 일반형과 NULL *(p.55)*

필드 K개가 전부 가변이면, header의 pointer들이 각 필드의 경계를 가리킨다.

```
[ p0 | p1 | p2 | p3 ][ Field 1 ][ Field 2 ][ Field 3 ]
Field i의 범위 = p(i-1)부터 p(i) 직전까지
```

**NULL은 왜 공간을 전혀 안 차지할까?** 위 예시에서 `Bob` 자리가 NULL이면:

| | p1 | p2 | 첫 가변 필드 길이 | record 길이 |
|---|---|---|---|---|
| `Bob` | 16 | 24 | 16 - 13 = 3 | 24 |
| NULL | **13** | 21 | 13 - 13 = **0** | 21 |

시작과 끝이 같으니 **길이 0**이고, 데이터 영역에 아무것도 안 쓴다. 다만 header의 pointer 자리는 여전히 든다.

(슬라이드에 없는 내용: 길이 0만으로는 빈 문자열과 NULL을 구분할 수 없다. 실제로 구분하려면 별도 표시가 필요하다.)

### 확인 문제

schema `(INT, CHAR, VARCHAR a, VARCHAR b)`, pointer 2바이트, `p1 = 9, p2 = 14`.

Q. a의 길이와 의미는?
A. 0바이트, NULL. 고정 부분이 header 4 + INT 4 + CHAR 1 = 9에서 끝나므로.

Q. b의 위치와 길이는?
A. 9번 바이트부터 5바이트 (9 ~ 13).

## 5-4. LOB *(p.56~57)*

**LOB은 이미지나 긴 텍스트처럼 아주 큰 데이터를 담는 타입이다.**

| 약자 | 풀이 | 담는 것 |
|---|---|---|
| BLOB | Binary Large OBject | 이진 데이터 (이미지, 소리 등) |
| CLOB | Character Large OBject | 큰 텍스트 |

- 최신 DB 시스템에서 지원한다.
- 저장할 때는 **block들을 모아서(cluster)** 두려고 한다. 흩어지면 하나 읽는 데 seek이 여러 번 든다.

### 여기까지 쌓은 구조 *(p.57)*

```
Record        Bob | Harmon | M | 32 | ...
   ↓ 5번: record format (header + 고정 필드 + 가변 필드)
Byte 표현     [Header | M | 32 | ... | Bob | Harmon]
   ↓ 4번: page layout (slotted page)
Page          [record][record] ... [slot directory]
   ↓ 3번: heap file (list / page directory)
File          [Page 1] ... [Page 6]
```

## 6. 삽입, 삭제, 갱신과 overflow page *(p.58~61)*

**overflow page는 record가 들어가야 할 page에 자리가 없을 때 추가로 매달아 쓰는 page다.**

### 삽입 *(p.58)*

**Heap file (정렬 안 됨)**: 공간 있는 아무 곳에나 넣고, 없으면 page를 추가한다.

**Sorted file**: 순서 때문에 들어갈 자리가 정해져 있다. 25를 넣는 경우 (page당 3칸, 설명용 예시):

```
[10 15 __] [20 30 40] [50 60 70]
             ↑ 25가 들어갈 page인데 꽉 참
```

| 순서 | 시도 | 이 예시에서 |
|---|---|---|
| 1 | 맞는 page에 공간이 있으면 거기 저장 | 꽉 참 |
| 2 | 좌우 이웃 1~2 page를 보고 record를 밀기 | 왼쪽에 빈칸 있음 → 20을 왼쪽으로 보내고 25 삽입 |
| 3 | 다 실패하면 **overflow page** 생성 | 이웃도 꽉 찼을 때 |

2번이 성공하면 `[10 15 20] [25 30 40] [50 60 70]`.

### Overflow page *(p.59)*

```
[Page n-1] — [Page n] — [Page n+1]
                │
            [Overflow]
```

시간이 지나면 file이 overflow page로 뒤덮이는데, 그러면 **재조직할 때**다. overflow를 따라가느라 page를 더 읽게 된다.

### 삭제 *(p.60)*

- page 안에서 record를 당겨 빈 공간을 확보한다.
- **slot에 주의**: 남은 tuple의 **RID는 절대 바뀌면 안 된다.** slot 안의 값만 고친다.
- 비게 된 overflow page는 없앨 수도 있다.

### 갱신 *(p.61)*

| 새 record 길이 | 처리 |
|---|---|
| 기존보다 짧거나 같음 | 쉬움. 그 자리에 덮어씀 |
| 기존보다 긺 | 다른 record들을 밀어야 함. page에 자리가 없으면 **overflow page**가 필요할 수 있음 |

## 7-1. 엔진 계층과 heap file access method *(p.62~65)*

**access method는 relation의 record들을 file로 어떻게 조직하고 접근할지를 담당하는 계층이다.**

### 계층 *(p.62~63)*

```
Query Processor              Operator (Sequential Scan 등)
        ↓
Access Methods               HeapFile 등
        ↓
Buffer Manager
        ↓
Storage Manager / Disk Space Manager
        ↓
Data on disk
```

| | relation을 어떻게 보나 |
|---|---|
| Operator | 그냥 **record들의 모음** |
| Access method | 그 모음을 **어떻게 조직할지**를 신경 씀 |

Operator는 slotted page인지 directory인지 몰라도 된다.

### 작은 query로 보기

SQL 한 줄을 쳤을 때, **누가 무슨 일을 나눠서 하는가?**

```sql
SELECT sname FROM Suppliers WHERE sstate = 'WA';
```

| 담당 | 하는 말 | 몰라도 되는 것 |
|---|---|---|
| Operator | "다음 record 줘. WA면 이름만 뽑을게" | record가 어느 page에 있는지 |
| Access method (HeapFile) | "다음 record는 이 page의 이 slot이네. page 줘" | 그 page가 메모리에 있는지 |
| Buffer Manager | "pool에 있으면 주고, 없으면 읽어 올게" | 디스크 어디에 있는지 |
| Disk Space Manager | "디스크에서 읽어 줄게" | query가 뭔지 |

위에서 아래로 요청이 내려가고, 결과가 거꾸로 올라온다. query plan은 이 작업을 연산자로 쌓은 것이고, **아래에서 위로** 데이터가 흐른다 *(p.65)*.

```
π sname           ③ 이름만 남김
  │
σ sstate='WA'     ② WA인지 검사
  │
Scan Suppliers    ① HeapFile에서 record를 하나 꺼냄
```

| scan이 꺼낸 record (설명용 데이터) | σ (WA인가) | π의 출력 |
|---|---|---|
| (1, Kim, WA) | 통과 | Kim |
| (2, Lee, CA) | 버림 | 없음 |
| (3, Park, WA) | 통과 | Park |

record 하나가 올라가서 처리되고, 그다음 record를 꺼낸다. 중간 결과를 디스크에 모아 두지 않는 이 방식이 **on the fly**.

### 보충: 요청은 아래로, 데이터는 위로

**데이터는 아래에서 위로** 가지만, **요청(`next()` 호출)은 위에서 아래로** 간다.

```
결과를 받는 쪽
   │ "이름 하나 줘"              ▲ Kim
   ▼                             │
π (이름만 뽑음)
   │ "WA record 하나 줘"         ▲ (1, Kim, WA)
   ▼                             │
σ (WA인지 거름)
   │ "record 하나 줘"            ▲ (1, Kim, WA)
   ▼                             │
Scan (HeapFile에서 꺼냄)
```

**결과를 받는 쪽**은 연산자가 아니라 **맨 위 연산자 π의 `next()`를 부르는 코드**(SQL을 실행한 프로그램, 화면에 결과를 찍는 부분)다. π만 알고, 한 번에 **한 개씩** 받는다 (Kim → Park → 더 없음). 각 층은 바로 아래만 믿고 부른다.

### 연산자 기호 (관계대수, 10~11강)

SQL이 "뭘 원하는지"라면, 이 기호들은 "**어떤 작업을 어떤 순서로 할지**"를 적는 표기다.

| 기호 | 이름 | 하는 일 | SQL |
|---|---|---|---|
| σ | selection | 조건에 맞는 **행**만 남김 | `WHERE` |
| π | projection | 원하는 **열**만 남김 | `SELECT` |
| ⋈ | join | 두 table에서 짝이 맞는 행을 붙임 | `JOIN` |
| × | cartesian product | 모든 행 조합 | `CROSS JOIN` |
| ∪ | union | 합집합 | `UNION` |
| ∩ | intersection | 교집합 | `INTERSECT` |
| − | difference | 차집합 | `EXCEPT` |
| γ | grouping, aggregation | 묶어서 집계 | `GROUP BY`, `SUM` 등 |
| τ | sort | 정렬 | `ORDER BY` |
| δ | duplicate elimination | 중복 제거 | `DISTINCT` |
| ρ | rename | 이름 바꾸기 | `AS` |

`SELECT` 절은 π이고, `WHERE`가 σ다.

### 연산자별 코드 (의사코드)

각 함수는 **부르면 결과를 하나 돌려준다.**

```python
def scan_next():
    return 파일에서_다음_행()      # 없으면 None

def select_next():                 # σ sstate='WA'
    while True:
        row = scan_next()          # 아래에 "하나 줘"
        if row is None:            # 더 없으면
            return None            # 나도 없다고 알림
        if row.sstate == 'WA':     # WA면
            return row             # 위로 올림
                                   # 아니면 반복해서 다음 행

def project_next():                # π sname
    row = select_next()
    if row is None:
        return None
    return row.sname               # 이름만
```

- σ에 `while`이 있는 이유: Lee처럼 버리는 행이 나오면 빈손으로 돌아가지 말고 다음 걸 가져와야 한다. σ는 π에게 돌아가지 않고 Scan을 다시 부른다.
- π는 거르지 않으니 `while`이 없다.

| 함수 | 아래에서 받는 것 | 위로 주는 것 |
|---|---|---|
| `scan_next` | (file) | 행 하나 (모든 열) |
| `select_next` | 행 하나 | **WA인** 행 하나 (모든 열) |
| `project_next` | WA인 행 하나 | **이름** |

| 호출 | 일어나는 일 | 결과 |
|---|---|---|
| 1번째 | Scan이 Kim 반환 → σ 통과 → π | Kim |
| 2번째 | Lee는 σ가 버리고 Scan 재호출 → Park 통과 → π | Park |
| 3번째 | Scan이 "더 없음" → σ, π도 "더 없음" | 끝 |

record 3개일 때 `next()` 3번은 record를 받아 오는 호출만 센 것이다. 끝을 `None`으로 알리는 이 의사코드에서는 Scan이 한 번 더 불린다. 실제 SimpleDB는 `hasNext()`로 먼저 확인한다.

- **iterator 방식**: 위 연산자가 `next()`를 부를 때마다 아래에서 tuple이 **하나씩** 올라오는 실행 방식
- **on the fly**: 받은 tuple을 디스크에 모아 두지 않고 바로 처리해서 위로 넘기는 것. 100만 행이어도 연산자 사이에 100만 행짜리 중간 결과를 만들지 않는다.

Q. `WHERE`가 없는 query라면 `project_next` 안의 `select_next()`를 `scan_next()`로 고쳐야 하나? 그러면 query마다 함수를 다르게 짜야 하나?
A. `WHERE`가 없으면 π가 Scan을 바로 부르는 게 맞다. 하지만 함수를 다시 짜지는 않는다. 위 코드는 아래 함수 이름을 박아 넣은 단순화이고, 실제로는 **누구한테 달라고 할지를 밖에서 넣어 준다.**

```python
def project_next(child, column):     # child: 아래 연산자, column: 남길 열
    row = child.next()
    if row is None:
        return None
    return row[column]

def select_next(child, condition):
    while True:
        row = child.next()
        if row is None:
            return None
        if condition(row):
            return row
```

```python
# SELECT sname FROM Suppliers WHERE sstate = 'WA'
plan = Project(Select(Scan(Suppliers), sstate == 'WA'), sname)

# SELECT sname FROM Suppliers
plan = Project(Scan(Suppliers), sname)
```

연산자는 미리 만들어진 블록이고, query가 오면 DBMS가 **어떻게 끼울지(query plan)**를 정한다. 모든 연산자가 같은 **iterator interface**(`open()`, `next()`, `close()`)를 가지기 때문에, π는 아래가 σ인지 Scan인지 구분할 필요가 없다.

Q. 쿼리 실행 전에는 operator의 부모자식 관계만 정하면 되는 건가?
A. 연결 관계가 핵심이고, 각 연산자에 **무엇을 넣을지**도 같이 정한다(Scan은 table, σ는 조건, π는 열, join은 조건과 nested loop 같은 알고리즘). 그 뒤 실행은 맨 위의 `next()`를 반복해서 부르면 된다.

### 슬라이드의 query plan *(p.65)*

```
π sname                                           (on the fly)
  │
σ sscity='Seattle' ∧ sstate='WA' ∧ pno=2          (on the fly)
  │
⋈ sno = sno                                       (nested loop)
  ├── Suppliers   (file scan)
  └── Supplies    (file scan)
```

- table이 두 개라서 **join**이 하나 더 있다. nested loop join은 한쪽 record 하나마다 다른 쪽을 훑으며 짝을 찾는다.
- 위 연산자가 아래 연산자에게 `next()`를 호출해서 tuple을 받는다.
- 맨 아래 **file scan**이 access method(HeapFile)를 쓰는 지점이다.

### Heap file access method API *(p.64)*

| 기능 | 비고 |
|---|---|
| file 생성 / 삭제 | |
| record 삽입 | |
| **rid**로 record 삭제 | rid = 고유한 tuple 식별자 |
| rid로 record 가져오기 | sequential scan에는 필요 없고, **index와 함께** 씀 |
| 모든 record scan | |

### 확인 문제

Q. page 안을 재조직해서 record 위치가 전부 바뀌면 `π`, `σ` 연산자 코드를 고쳐야 하나?
A. 안 고쳐도 된다. 바뀌는 건 slot directory이고, `π`와 `σ`는 record만 받고 **위치는 아예 모른다.** 위치를 아는 계층이 바뀐 걸 흡수한다.

## 7-2. SimpleDB 경로와 buffer manager *(p.66~69)*

### SeqScan이 file을 찾는 법 *(p.66~67)*

```
SeqScan ──(catalog에서 R의 HeapFile을 찾음)
  │ open() / next()
  ▼
HeapFile ──getPage()──► Buffer Pool ──readPage()──► 디스크
```

- SeqScan은 **catalog에서 HeapFile을 찾는다.**
- HeapFile이 디스크를 직접 읽으면 **buffer pool에 캐시가 안 된다.** 그래서 `getPage()`를 거친다.
- 모든 relation의 HeapFile이 **캐시 하나를 공유**한다.

### Buffer manager가 하는 일 *(p.68~69)*

| 일 | 내용 |
|---|---|
| 캐시 | page를 가져와서 메모리에 보관 |
| eviction policy | 자리가 없을 때 누굴 내보낼지. random(SimpleDB에선 OK), LRU, clock |
| dirty page 추적 | **dirty page** = 디스크에 반영 안 된 변경이 있는 page. page마다 **dirty bit**로 구현 |

```
Access methods
     │ page 요청
     ▼
Buffer pool manager
     │
Main memory의 buffer pool:  [disk page][disk page][free frame][free frame]
     ↕
Disk: block들의 모음 (page 1개 = block 1개)
```

## 7-3. 수정 사항은 언제 디스크로 가나 *(p.70)*

**HeapFile은 page 내용을 바꾸기만 하고, 디스크에 읽고 쓰는 시점은 buffer manager가 정한다.**

| 연산 | HeapFile이 하는 일 | 디스크 쓰기 |
|---|---|---|
| tuple 삽입 | page에 넣기만 함 | 직접 안 함 |
| tuple 삭제 | page에서 지우기만 함 | 직접 안 함 |

**예외처럼 보이는 경우: file에 새 page를 추가할 때**

| 순서 | 하는 일 |
|---|---|
| 1 | HeapFile이 **디스크의 file에 page를 먼저 추가** |
| 2 | 그 page를 **buffer manager를 통해 읽음** |
| 3 | 이후 수정은 평소처럼 pool 안에서 |

file에 page가 실제로 있어야 buffer manager가 page id로 읽어 올 수 있어서 이 순서다.

Q. buffer manager를 안 거치고 직접 추가한 다음, buffer manager를 통해서 읽는다는 건가?
A. 맞다. **빈 page를 file에 붙이는 것만** buffer manager를 안 거치고, 그 page를 쓸 때는 buffer manager를 통해 읽는다.

```
① HeapFile ──────────────────► 디스크 file 끝에 빈 page 추가   (BM 안 거침)
② HeapFile ─getPage()─► BM ─► 디스크에서 그 page를 읽어 pool에 올림
③ HeapFile이 pool의 page에 record를 씀 → dirty
④ 나중에 BM이 디스크에 씀
```

①에서 디스크에 생기는 건 **내용 없는 빈 page**다.

## 8. Column store *(p.71~73)*

질문: **table을 꼭 행 단위로 저장해야 할까?**

**column store는 table을 행이 아니라 열 단위로 디스크에 연속 저장하는 방식이다.**

### 두 방식 *(p.71~72)*

행이 `(A,1) (A,2) (A,2) (A,2) (B,2) (B,4) (C,4) (C,4)`인 컬럼 2개짜리 table:

```
Row store (4 pages)
[A1 A2] [A2 A2] [B2 B4] [C4 C4]

Column store (4 pages)
[A A A A] [B B C C]    ← 첫 번째 열
[1 2 2 2] [2 4 4 4]    ← 두 번째 열
```

| | Row store | Column store |
|---|---|---|
| 연속 저장 단위 | 행 | 열 |
| tuple header | 필요 | 불필요 (C-Store는 큰 tuple header를 피함) |

### 어떤 차이가 나나 (슬라이드에 없는 보충)

| 하는 일 | Row store | Column store |
|---|---|---|
| 두 번째 열의 합 구하기 | 4 page 전부 읽음 | **2 page만** 읽음 |
| 한 행 전체 가져오기 | 1 page | 열마다 하나씩 2 page |
| 한 행 삽입 | 한 곳에 씀 | 열마다 따로 씀 |

### 행을 어떻게 다시 맞추나 *(p.73)*

Sales(saleid, prodid, date, region) 예시:

| 방식 | 행을 식별하는 법 |
|---|---|
| (a) Column store, **virtual id** | id를 저장하지 않음. **위치(몇 번째)**가 곧 id |
| (b) Column store, **explicit id** | 열마다 값 옆에 id를 같이 저장 |
| (c) Row store | 한 행이 붙어 있으니 문제없음 |

위 예시는 virtual id 방식. 첫 번째 열의 5번째 값 `B`와 두 번째 열의 5번째 값 `2`가 같은 행이다.

출처 논문: Abadi 외, *The Design and Implementation of Modern Column-Oriented Database Systems*, 2012

## 9. System catalog *(p.74~77)*

**system catalog는 table, index, view의 정의 같은 "DB에 대한 정보"를 DB가 스스로 저장해 두는 relation이다.**

3번의 heap file header page 위치, 5번의 record 타입 정보가 있는 곳이 이 catalog다.

### 무엇을 저장하나 *(p.74~75)*

| 대상 | 저장 내용 |
|---|---|
| 각 relation | 이름, file 위치, file 구조(예: heap file), attribute 이름과 타입, index 이름, 무결성 제약 |
| 각 index | 구조(예: B+ tree), search key 필드 |
| 각 view *(p.75)* | view 이름과 정의 |
| 그 외 | 통계, 권한(authorization), buffer pool 크기 등 |

**catalog 자체도 relation으로 저장된다.** 그래서 SQL로 조회할 수 있다.

### PostgreSQL: information_schema *(p.76)*

```
\d information_schema.columns
```

`View "information_schema.columns"`가 나오고, 이런 컬럼들이 있다.

| 컬럼 | 담는 것 |
|---|---|
| `table_catalog`, `table_schema`, `table_name` | 어느 table인지 |
| `column_name`, `ordinal_position` | 컬럼 이름과 순서 |
| `data_type`, `character_maximum_length` | 타입 |
| `is_nullable`, `column_default` | NULL 허용, 기본값 |

이 밖에도 numeric 정밀도, datetime, character set, collation, domain 관련 컬럼이 더 있다.

### SQLite: sqlite_master *(p.77)*

```sql
sqlite> select * from sqlite_master;
```

| type | name | tbl_name | rootpage | sql |
|---|---|---|---|---|
| table | Sailors | Sailors | 2 | `CREATE TABLE Sailors (...)` |
| table | Boats | Boats | 3 | `CREATE TABLE Boats (...)` |
| table | Reserves | Reserves | 4 | `CREATE TABLE Reserves (...)` |
| index | sqlite_autoindex_Reserves | Reserves | 5 | |

`CREATE TABLE` 문장 자체와 table이 시작하는 page(`rootpage`)가 **table의 행으로** 들어 있다. `Reserves`의 `PRIMARY KEY (sid, bid, day)` 때문에 index도 하나 자동으로 생겼다.

## 10. 요약 *(p.78)*

**DBMS의 file은 page들로, page는 record들로 구성되고, 각 층마다 배치 방식이 정해져 있다.**

| 층 | 핵심 | 선택지 |
|---|---|---|
| File | page들의 모음 | **Heap file**: 순서 없는 record를 directory로 조직 |
| Page layout (고정 길이) | offset 계산 | packed / unpacked |
| Page layout (가변 길이) | slot directory | **slotted page**, page 안에서 재조직 |
| Record format (가변 길이) | record header | **i번째 필드에 직접 접근**, null 처리 |
| Catalog | DB에 대한 정보 | relation, index, view 정보를 relation으로 저장 |

전체를 관통하는 질문 두 가지:

1. **찾기**: 길이가 제각각이어도 어떻게 바로 찾나 → page에서는 slot directory, record에서는 record header
2. **옮기기**: 위치가 바뀌어도 바깥 pointer를 어떻게 안 깨뜨리나 → RID가 위치가 아니라 slot 번호를 가리킴

### 마무리 확인

| 질문 | 답 |
|---|---|
| 재조직해도 record id가 안 깨지는 이유 | record id가 slot 번호를 가리키기 때문 |
| record header가 CSV보다 좋은 점 | 데이터에 구분자가 있어도 상관없고, 구분자를 세지 않고 필드에 바로 접근 |
| tuple 삽입 때 역할 분담 | HeapFile이 공간 있는 page를 찾아(없으면 새로 추가) 요청 → BM이 주소 제공 → HeapFile이 tuple을 쓰고 dirty bit 세팅 → BM이 교체할 때 디스크에 반영 |

## Self-study

1. linked list보다 page directory가 삽입할 자리를 빨리 찾는 이유는? directory 엔트리에는 무엇이 적혀 있고, 그래서 어떤 page를 안 읽어도 돼?
