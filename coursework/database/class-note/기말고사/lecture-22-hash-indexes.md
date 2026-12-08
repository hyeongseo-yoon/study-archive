# Lecture 22: Hash-Based Indexes — 수업노트

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

정리 노트: `notes/기말고사/lecture-22-hash-indexes.md` (PDF p.1~22)
목표: 해시 인덱스가 equality search를 O(1)로 처리하는 원리를 알고, Extendible Hashing과 Linear Hashing에서 삽입할 때 bucket이 어떻게 변하는지 직접 따라갈 수 있다.

## 0. 선수 개념 점검

| 질문 | 답 |
|---|---|
| Data entry `k*`의 3가지 형태 | Alt 1: 레코드 자체 / Alt 2: `<k, rid>` / Alt 3: `<k, [rid1, rid2, ...]>` (같은 키 값 k를 가진 레코드들의 rid 리스트) |
| ISAM vs B+ Tree | **ISAM (static)**: 처음 정한 페이지 구조가 고정, 넘치면 overflow page를 매단다. **B+ Tree (dynamic)**: 꽉 찬 노드를 split해서 구조가 데이터 양에 맞게 바뀌고 overflow chain이 안 생긴다 |
| Overflow page | primary page가 꽉 찼을 때 그 뒤에 체인으로 이어 붙이는 추가 페이지. 체인이 길면 한 bucket을 찾는 데도 페이지를 여러 장 순서대로 읽어야 해서 I/O가 늘어난다 |
| 13의 이진수, 13 mod 4 | 1101, `13 mod 4 = 1 = 01` = 1101의 **마지막 2비트** |
| 해시 함수 / 해시 충돌 | 키를 정해진 범위(0 ~ M-1)의 정수로 바꾸는 함수(같은 키 → 항상 같은 값) / 서로 다른 키가 같은 해시 값을 받는 것 |

- 오늘의 구도: **Static Hashing = ISAM 쪽**, **Extendible/Linear Hashing = B+ Tree 쪽**
- 오늘 내내 쓰는 성질: `x mod 2^d` = x의 **마지막 d비트**. "마지막 몇 비트를 본다" = "2^d로 나눈 나머지를 본다"
- 해시 인덱스에서 해시 값 = **bucket 번호**. 그래서 충돌한 키들은 같은 bucket에 같이 들어가고, 이게 bucket이 꽉 차는 원인이 된다.

## 1. Introduction *(p.2)*

**Hash-based index**: 검색 키에 해시 함수를 적용해서 data entry가 들어갈 bucket을 바로 계산하는 인덱스.

1. **Data entry 형태는 인덱스 기법과 무관(orthogonal)하다.** Alt 1/2/3는 B+ Tree든 해시든 똑같이 고를 수 있다. 인덱스 기법은 "data entry를 어떻게 찾아가느냐", Alt는 "찾은 data entry 안에 뭐가 들어 있느냐"를 정하는 다른 축이다.
2. **Equality search에 최적, range search는 못 한다.**
   - `age = 30`: h(30)을 계산하면 bucket이 바로 나온다. 트리처럼 루트부터 내려갈 필요가 없다.
   - `age BETWEEN 20 AND 30`: 해시 함수는 값을 고르게 흩어놓는 게 목적이라 순서를 보존하지 않는다. 20과 21이 전혀 다른 bucket에 들어가니 범위 검색은 결국 전체를 훑어야 한다.
3. **Static과 Dynamic 기법이 있다.** 트레이드오프는 ISAM vs B+ Tree와 같다. 구조를 고정하면 단순하지만 overflow chain이 생기고, 구조를 바꾸면 chain은 없지만 관리가 복잡해진다.

### Data entry와 bucket

**Data entry (`k*`)**: 인덱스 안에 저장되는 한 줄. "키 k를 가진 레코드를 어떻게 찾는지"에 대한 정보가 담긴다.

책 뒤의 색인(찾아보기)으로 보면:

```
B+ Tree ........ 312, 318
Hashing ........ 340
Index .......... 290
```

- 한 줄 한 줄이 data entry
- `Hashing ........ 340` → 키 + 위치 = Alt 2 `<k, rid>`
- `B+ Tree ........ 312, 318`처럼 주소 여러 개를 한 줄에 묶으면 Alt 3
- 쪽번호 대신 본문 내용을 통째로 적으면 Alt 1
- `32*` 표기 = **"키가 32인 data entry"**. 슬라이드의 `4* 12* 32*`는 data entry 세 개.

**Bucket**: 해시 값이 같은 data entry들을 모아두는 페이지 단위의 저장 칸. 기본은 primary page 하나이고, 넘치면 overflow page가 뒤에 붙는다.

사물함 비유: 사물함 4칸(bucket 0~3), 칸마다 물건 4개(페이지 하나에 data entry 4개). bucket 4개, `h(k) = k mod 4`일 때:

| data entry | k mod 4 | 들어가는 bucket |
|---|---|---|
| 12\* | 0 | bucket 0 |
| 5\* | 1 | bucket 1 |
| 13\* | 1 | bucket 1 (5\*와 충돌, 같은 칸) |
| 10\* | 2 | bucket 2 |

```
bucket 0: [12*]
bucket 1: [5*, 13*]
bucket 2: [10*]
bucket 3: []
```

- **data entry** = 넣는 **물건** 하나 (`<k, rid>` 같은 한 줄)
- **bucket** = 물건을 담는 **칸** (디스크 페이지)

검색 과정 (`k = 13`):
1. h(13) = 1 → bucket 1 페이지를 읽는다 (I/O 1번)
2. 그 안에서 `13*`를 찾고, rid로 실제 레코드 페이지를 읽는다 (I/O 1번)

→ 뒤에 나오는 해시 인덱스 equality search 비용 **2·D**가 바로 이 2번의 I/O다.

### 확인 문제
1. `학번` 해시 인덱스에서 (a) `WHERE 학번 = 2021012345`는 해시 값으로 bucket이 바로 나와서 도움이 된다. (b) `BETWEEN`은 해시가 값을 흩어놓아서 2021000000과 2021000001이 인접한 bucket에 들어간다는 보장이 없으므로 전체를 훑어야 한다.
2. bucket 4개, `h(k) = k mod 4`, bucket당 2개, Static Hashing에 `8*, 3*, 12*, 7*, 16*` 삽입:

```
bucket 0: [8*, 12*] → overflow page [16*]
bucket 1: []
bucket 2: []
bucket 3: [3*, 7*]
```

- "포인터 같은 걸로 늘린다" = **overflow page를 체인으로 붙이는 것**. primary page가 다음 overflow page를 가리키는 포인터를 든다.
- **bucket 1, 2는 비어 있는데 bucket 0은 넘쳤다** → 이게 Static Hashing의 문제점.

## 2. Static Hashing *(p.3~4)*

**Static Hashing**: bucket(primary page) 수 M을 처음에 고정해두고, `h(k) mod M`으로 bucket을 정하며, 넘치면 overflow page를 붙이는 해시 인덱스.

### 구조 *(p.3)*

```
key → h → h(key) mod M
                │
     ┌──────────┼──────────────┐
  bucket 0   bucket 1  ...  bucket M-1     ← primary pages (고정)
     │                         │
  [overflow]                [overflow]     ← 넘칠 때마다 체인으로 추가
     │
  [overflow]
```

- **Primary page 수 M이 고정**
  - 처음에 M개를 **연속으로(순차적으로) 할당** → "bucket i"의 위치 = 시작 주소 + i로 바로 계산
  - Primary page는 **절대 해제하지 않는다**. 비어도 그대로 남는다.
- 넘치면 **overflow page**를 붙인다. → ISAM과 같은 구도: 구조는 그대로 두고 넘치면 매단다.

### 해시 함수 *(p.4)*

- 레코드의 **search key 필드**에 적용
- 목표: 키들을 **0 ~ M-1에 고르게 분포**
- 흔한 형태: **h(key) = a·key + b** (a, b는 상수), 그다음 mod M
  - `k mod 4`는 a=1, b=0인 경우. 8, 12, 16처럼 4의 배수가 몰려 들어오면 전부 bucket 0으로 간다. a, b를 잘 고르는 게 이런 쏠림을 줄이려는 것. 튜닝 방법은 많이 알려져 있다.

### 문제점 *(p.4)*

**Overflow chain이 길어지면 성능이 떨어진다.**

- 데이터는 계속 늘어나는데 M은 고정 → bucket당 평균 entry 수가 계속 증가
- 특정 bucket에 몰리면 그 bucket 체인만 특히 길어진다
- equality search가 "bucket 1번 읽기"가 아니라 "체인 길이만큼 읽기"가 됨 → 해시의 장점 O(1)이 깨진다

M을 늘리면? M을 4 → 8로 바꾸면 `k mod 4`와 `k mod 8` 결과가 달라진다. **모든 entry의 bucket을 다시 계산해서 파일 전체를 다시 써야** 해서 너무 비싸다.

해결하는 **dynamic** 기법: **Extendible Hashing**, **Linear Hashing**

### 확인 문제
bucket 100개 Static Hashing, 1년 뒤 데이터 10배 (해시는 고르게 분포):
- (a) equality 비용: 처음엔 bucket 하나가 페이지 1장 → 인덱스 I/O 1번. 지금은 bucket마다 entry 10배 → primary 1장 + overflow 약 9장 → 인덱스 I/O 최대 약 10번. 데이터 레코드 페이지 1번은 그대로 더해진다. → "인덱스 쪽 I/O가 체인 길이만큼, 대략 10배"
- (b) bucket 1000개로 늘리려면: M이 바뀌면 `h(k) mod M` 결과가 거의 다 바뀌므로 해시 값을 전부 다시 계산해서 인덱스를 재구성해야 한다. 파일 전체를 다시 써야 해서 비싸다.

## 3. Extendible Hashing: 아이디어와 구조 *(p.5~6)*

**직관**: "bucket 수를 늘리고 싶은데, 파일 전체를 다시 쓰지 않고 **넘친 bucket 하나만** 손댈 수는 없을까?"

### 아이디어 *(p.5)*
bucket을 직접 번호로 찾지 말고, 중간에 **포인터 배열(directory)**을 둔다.

```
h(r)의 마지막 d비트 → directory[그 비트] → bucket 포인터 → bucket 페이지
```

- 확장할 때는 bucket이 아니라 **directory를 2배로**. directory는 포인터만 든 작은 배열이라 2배로 만들어도 싸다.
- 실제 데이터 페이지는 **넘친 bucket 하나만 split**
- 넘치면 split하니까 **overflow page가 없다**

### 최소 예시
directory 크기 2, 마지막 **1비트**로 bucket을 찾는다.

```
directory      bucket
   0  ──────→  A: [2*, 4*]
   1  ──────→  B: [3*]
```

directory만 2배로 (마지막 **2비트** 사용). 새 칸은 **기존 포인터를 그대로 복사**:

```
directory      bucket
  00  ──┐
  10  ──┴───→  A: [2*, 4*]      ← 두 칸이 같은 bucket을 가리킴
  01  ──┐
  11  ──┴───→  B: [3*]
```

- bucket은 하나도 안 건드렸고 데이터도 그대로
- **directory 칸 여러 개가 같은 bucket을 가리킬 수 있다** → 나중에 넘친 bucket만 골라 split하고 해당 칸 포인터만 바꾸면 된다
- 마지막 d비트를 보는 것 = `h(r) mod 2^d`. Static Hashing의 `mod M`에서 **M = 2^d**로 두고 d를 하나씩 늘릴 수 있게 만든 것

### 추적: 슬라이드 예제 *(p.6)*
directory 크기 4, 마지막 **2비트**, bucket당 entry 4개.

| Directory | Bucket | 내용 |
|---|---|---|
| 00 | A | 4\* 12\* 32\* 16\* |
| 01 | B | 1\* 5\* 21\* 13\* |
| 10 | C | 10\* |
| 11 | D | 15\* 7\* 19\* |

`r*`은 h(r) = r인 data entry.

| 찾는 값 h(r) | 이진수 | 마지막 2비트 | directory | bucket |
|---|---|---|---|---|
| 5 | 101 | 01 | 01 | B |
| 32 | 100000 | 00 | 00 | A |
| 10 | 1010 | 10 | 10 | C |
| 19 | 10011 | 11 | 11 | D |

검색 = "마지막 2비트 → directory 칸 → 포인터 따라 bucket"

### 용어
- **Directory**: bucket을 가리키는 포인터 배열. 크기 = 2^(global depth)
- **Global depth**: directory가 h(r)의 **마지막 몇 비트**를 보는지 (위 예제 2)
- **Local depth**: bucket마다 붙는 값 (위 예제 모두 2). 의미는 split에서 확인

### Q&A: doubling할 때 새 칸은 null이어야 하지 않나? 다시 해싱해야 하지 않나?

**null이 아니라 기존 포인터를 복사해야 하고, 다시 해싱할 필요도 없다.**

null로 두면:

```
 00 → A: [2*, 4*]
 01 → B: [3*]
 10 → null
 11 → null
```

- `2*`(= **10**)는 마지막 1비트가 0이라 A에 있다
- `2*` 검색: 마지막 2비트 `10` → directory[10] → **null**. 실제로는 A에 멀쩡히 있는데 **못 찾는다**
- null로 두려면 마지막 2비트가 `10`인 entry를 전부 꺼내 옮겨야 한다 → Static Hashing에서 피하고 싶던 전체 재배치

복사하면 되는 이유:
- directory를 늘려도 **해시 값 h(r) 자체는 안 바뀐다**. 바뀌는 건 "몇 비트를 보느냐"뿐
- 새 칸 `10`의 entry는 마지막 2비트가 `10` → 마지막 1비트는 당연히 `0` → 원래부터 A에 있었다
- 그러니 `10` 칸은 **A를 가리키는 게 정답**. `x0` 칸은 전부 A, `x1` 칸은 전부 B

```
 00 ─┐
 10 ─┴→ A: [2*(10), 4*(00)]    ← 마지막 2비트가 달라도 마지막 1비트(0)는 같음
 01 ─┐
 11 ─┴→ B: [3*(11)]
```

- **bucket A 안에는 마지막 2비트가 서로 다른 entry가 섞여 있어도 된다**. A가 신경 쓰는 건 마지막 1비트까지
- "이 bucket이 마지막 몇 비트까지를 기준으로 모았는가" = **local depth**. 지금 A, B의 local depth는 1, global depth는 2

다시 해싱하는 때: **넘친 bucket 하나를 split할 때만** 그 bucket 안 entry들을 한 비트 더 봐서 나눈다. A가 넘치면 A 안의 entry만 마지막 2비트로 `00`/`10`으로 나누고, directory[10] 포인터만 새 bucket으로 바꾼다.

### 확인 문제
p.6 예제 기준:
1. h(r) = 14 (1110) → 마지막 2비트 `10` → **C**
2. split 없이 directory만 2배로 (global depth 3): (a) `110` 칸 → **C** (b) C의 local depth → **2**

## 3. Extendible Hashing: 삽입과 directory doubling *(p.6~7)*

**직관**: "넘친 bucket을 둘로 쪼갰는데, 지금 directory로는 둘을 구분할 비트가 모자라면?" → **그럴 때만 directory를 2배로**

### 삽입 규칙 *(p.6)*
1. 마지막 global depth 비트로 bucket을 찾는다
2. 자리가 있으면 그냥 넣고 끝
3. 꽉 찼으면 **split**: 새 페이지(split image) 할당, 그 bucket의 entry를 **한 비트 더 봐서** 두 bucket에 나눈다
4. 필요하면 **directory를 2배로** (split이 항상 doubling을 부르진 않는다 → 조건은 p.8)

### 추적: h(r) = 20 삽입 *(p.7)*
20 = **10100**, 마지막 2비트 `00` → bucket A, 그런데 A = [4, 12, 32, 16] 꽉 참.

**① A를 split. A의 4개 + 20 = 5개를 마지막 3비트로 나눔**

| entry | 이진수 | 마지막 3비트 | 가는 곳 |
|---|---|---|---|
| 4 | 100 | **100** | A2 (새 bucket) |
| 12 | 1100 | **100** | A2 |
| 32 | 100000 | **000** | A |
| 16 | 10000 | **000** | A |
| 20 | 10100 | **100** | A2 |

- A = [32\*, 16\*], local depth 3
- **A2** = [4\*, 12\*, 20\*], local depth 3
- A2 = A의 **split image**: 마지막 비트가 같고 맨 앞에 붙은 비트 하나(0/1)만 다른 짝꿍 bucket

**② directory는 아직 2비트만 본다.** A(`000`)와 A2(`100`)는 마지막 2비트가 똑같이 `00`. `00` 칸 하나로는 두 bucket을 못 가리킨다. A의 local depth(2) = global depth(2)였기 때문에 directory가 볼 비트가 하나 더 필요해졌다.

**③ directory 2배 (global depth 2 → 3), 포인터 복사**

```
000 → A     100 → A   (복사)
001 → B     101 → B   (복사)
010 → C     110 → C   (복사)
011 → D     111 → D   (복사)
```

**④ split image 포인터만 수정**: `100` 칸 → A2

### 최종 상태
| Directory | Bucket | Local depth | 내용 |
|---|---|---|---|
| 000 | A | 3 | 32\* 16\* |
| 001, 101 | B | 2 | 1\* 5\* 21\* 13\* |
| 010, 110 | C | 2 | 10\* |
| 011, 111 | D | 2 | 15\* 7\* 19\* |
| 100 | A2 | 3 | 4\* 12\* 20\* |

- 데이터 페이지는 **A와 A2만** 건드림. B, C, D는 그대로, 나머지는 directory 포인터 조작뿐. overflow page 없음
- local depth 2인 B, C, D는 **칸 2개가 bucket 하나를 공유**, local depth 3인 A, A2는 **칸 하나씩**
- bucket 하나를 가리키는 칸 수 = `2^(global depth - local depth)`

### 확인 문제
위 최종 상태에서 28\*, 52\* 삽입 (bucket당 4개):
- (a) 28 = 11100 → `100` → A2 = [4, 12, 20, 28]. 자리가 있어서 split 없음
- (b) global depth → **4**
- (c) 52 = 110100 → `100` → A2 꽉 참 → split. A2의 local depth 3 = global depth 3 → doubling

| entry | 마지막 4비트 | 가는 곳 |
|---|---|---|
| 4 | 0100 | A2 |
| 12 | 1100 | A3 |
| 20 | 0100 | A2 |
| 28 | 1100 | A3 |
| 52 | 0100 | A2 |

- A2 = [4\*, 20\*, 52\*], local depth **4**, directory `0100`
- A3 = [12\*, 28\*], local depth **4**, directory `1100`
- 나머지 bucket은 local depth 그대로, directory 칸만 복사돼서 가리키는 칸 수가 2배

## 4. Global/Local depth와 doubling 조건 *(p.8)*

### 정의
- **Global depth** (directory): 어떤 entry가 어느 bucket에 속하는지 알아내는 데 필요한 **최대 비트 수**. directory 크기 = 2^(global depth)
- **Local depth** (bucket마다): **이 bucket에 속하는 entry들이 공통으로 갖는 마지막 비트 수**. 이 bucket이 실제로 몇 비트까지 보고 모은 건지
- 항상 **local depth ≤ global depth**. directory가 보는 비트보다 더 많이 보고 나눈 bucket은 directory가 가리킬 방법이 없다.

**직관**: "split하려는데 directory에 이미 공유 중인 칸이 있으면 그냥 쓰고, 없으면 그때만 늘린다."

### 언제 doubling이 일어나나

| split 대상 bucket의 상태 | 의미 | 처리 |
|---|---|---|
| local depth **=** global depth | 이 bucket을 가리키는 칸이 1개뿐이라 나눠 줄 칸이 없음 | **directory doubling** 후 split image 포인터 수정 |
| local depth **<** global depth | 이 bucket을 가리키는 칸이 2개 이상 | doubling 없이 split, **칸 절반의 포인터만** 새 bucket으로 |

20, 52 삽입은 둘 다 첫 번째 경우.

### 추적: doubling이 안 일어나는 경우
20 삽입 직후(global depth 3)에 **9\*** 삽입. 9 = 1001, 마지막 3비트 `001` → B = [1, 5, 21, 13] 꽉 참. **B의 local depth 2 < global depth 3**. B는 `001`, `101` 두 칸이 같이 가리키고 있으므로 3비트로 나누면 된다.

| entry | 마지막 3비트 | 가는 곳 |
|---|---|---|
| 1 | 001 | B |
| 5 | 101 | B2 |
| 21 | 101 | B2 |
| 13 | 101 | B2 |
| 9 | 001 | B |

- B = [1\*, 9\*], local depth 3
- B2 = [5\*, 21\*, 13\*], local depth 3
- directory `101` 칸 포인터만 B → B2
- **directory 크기는 그대로 8칸**

### 정리
split되면 그 bucket의 local depth는 항상 1 증가. 그 결과 local depth가 global depth를 넘게 되면 그때만 directory를 2배로 늘려 global depth를 맞춘다.

## 4. 왜 마지막 비트(LSB)를 쓰나 *(p.9)*

**직관**: "directory를 2배로 늘릴 때, 기존 칸들은 **제자리에 두고 뒤에 복사본만 이어 붙이면** 끝나게 하려면 어느 쪽 비트를 봐야 할까?"

### 최소 예시
directory `[A, B, C, D]`(4칸) → 8칸

**LSB 방식** (마지막 비트): 새 비트가 **맨 앞**에 붙는다.
```
이전:  00 01 10 11
이후:  000 001 010 011 | 100 101 110 111
       A   B   C   D   | A   B   C   D
```
`1xx` 칸은 `0xx` 칸과 마지막 2비트가 같으니 같은 bucket. **기존 배열 뒤에 자기 자신을 그대로 이어 붙이면** 된다. 기존 칸 인덱스는 하나도 안 바뀐다.

**MSB 방식** (앞쪽 비트): 새 비트가 **맨 뒤**에 붙는다.
```
이전:  00 01 10 11
이후:  000 001 | 010 011 | 100 101 | 110 111
       A   A   | B   B   | C   C   | D   D
```
기존 칸 하나가 **바로 옆 두 칸**으로 늘어나야 한다. B는 인덱스 1 → 2, C는 2 → 4로 옮겨 간다. **모든 칸을 재배치**해야 한다.

### 추적: 슬라이드 예제 6 = 110

| global depth | LSB 방식에서 6\*의 칸 | MSB 방식에서 6\*의 칸 |
|---|---|---|
| 1 | `0` | `1` |
| 2 | `10` | `11` |
| 3 | `110` | `110` |

LSB에서는 depth가 늘 때 비트가 **왼쪽에** 붙어 `0 → 10 → 110`. 슬라이드에서 MSB 방식 directory 순서를 `000, 100, 010, 110, 001, ...`처럼 뒤집어 적은 건, MSB 방식도 같은 그림으로 놓으면 칸들이 **끼워 넣기(interleave)** 형태가 된다는 걸 보여주려는 것.

### 정리
- **LSB를 쓰는 이유**: directory doubling이 **"배열 복사 후 뒤에 붙이기"**만으로 끝나서
- 수식: LSB에서는 `new[i] = old[i mod 2^d]` = `old ++ old`
- "새 칸은 null이어야 하지 않냐"에 대한 답도 이것: 새 칸 `1xx`는 기존 칸 `0xx`와 같은 bucket을 가리키는 게 맞으니 복사하면 된다

## 5. Extendible Hashing 정리 *(p.10)*

### ① Equality search 디스크 접근 횟수
- directory가 **메모리에 있으면**: bucket 페이지만 → **1번**
- directory가 **디스크에 있으면**: directory 페이지 1 + bucket 페이지 1 → **2번**
- (Alt 2/3이면 실제 레코드 읽는 I/O가 더해진다)

슬라이드 예제:

| 항목 | 값 |
|---|---|
| 파일 크기 | 100MB |
| 레코드(data entry) 하나 | 100 bytes |
| data entry 수 | 100MB / 100B = **1,000,000개** |
| 페이지당 entry | 4KB / 100B ≈ **40개** |
| 필요한 bucket(페이지) 수 | 1,000,000 / 40 = **25,000개** |
| directory 원소 수 | 약 **25,000개** |

directory 원소는 포인터 하나라 몇 바이트. 25,000개라도 수백 KB 수준 → **메모리에 충분히 들어간다** → 보통 I/O 1번.

### ② Directory는 "급격하게(in spurts)" 커진다
조금씩이 아니라 **한 번 커질 때마다 2배**. 25,000 → 50,000으로 한 번에 뛴다.

### ③ Skew면 directory가 쓸데없이 커진다
해시 **값**이 특정 비트 패턴(예: `...0000`)에 몰리면:
- 그 bucket만 계속 넘치고 split
- 그 bucket의 local depth가 global depth를 따라잡을 때마다 **directory 전체가 2배**
- 다른 bucket은 텅 비었는데 directory만 커지고, 대부분의 칸이 같은 bucket을 공유
- directory가 메모리를 넘으면 검색이 I/O 2번으로 늘어난다

### ④ 같은 해시 값을 가진 entry가 많으면 문제
페이지당 4개인데 h(r)이 **완전히 같은** entry가 5개:
- 몇 비트를 더 봐도 해시 값이 같으니 **split해도 안 나뉜다**
- 계속 doubling해도 해결 안 됨
- 결국 **overflow page**를 쓸 수밖에 없다 (Summary p.21 "중복은 overflow page가 필요할 수 있다")

### ⑤ Delete
삽입의 역순.
- entry를 지워 bucket이 **비면**, **split image와 merge**하고 local depth를 1 줄인다
  - 예: A2(`100`)가 비면 A(`000`)와 합쳐서 `x00`을 담는 local depth 2 bucket으로
- **모든 directory 원소가 자기 split image와 같은 bucket을 가리키면** (= 모든 bucket의 local depth < global depth) directory를 **절반으로**. doubling의 역연산이라 뒤쪽 절반을 잘라내기만 하면 된다

### 확인 문제
1. h(r)이 정확히 같은 entry 6개 (bucket당 4개): 아무리 비트 수를 늘려도 똑같아서 bucket이 안 쪼개진다 → **overflow page**로 처리
2. 키는 1~1000에 고르게 퍼졌는데 해시 값 마지막 4비트가 거의 `0000`: **skewed가 맞다**. 키 값이 고르게 퍼져도 해시 **값**이 쏠리면 skew.
   - 1비트 더 봐서 split해도 그 비트가 다 `0`이라 **전부 한쪽으로 가고 split image는 빈 채로** 남는다 → 또 넘친다
   - split할 때마다 local depth가 global depth를 넘어서 매번 **directory가 2배**
   - 마지막 4비트가 다 같으면 최소 몇 번은 헛돌아야 5번째 비트에서 나뉘기 시작한다
   - 피해: **빈 bucket이 계속 생기는 것** + **directory가 짧은 시간에 여러 번 2배가 되어 거대해지는 것**. directory가 메모리를 넘으면 모든 검색이 I/O 2번

## 6. Linear Hashing: 해시 함수 가족, round, 검색 *(p.11~13)*

**직관**: "directory 없이도 bucket을 하나씩 늘려갈 수 없을까? 넘친 bucket을 쪼개는 대신, **정해진 순서대로 하나씩** 쪼개 나가면?"

### 최소 예시: bucket 2개, `mod 2`에서 시작
Static Hashing의 문제는 bucket 수를 늘리려면 **전체를 한꺼번에** 재배치해야 한다는 것. LH는 **bucket 하나씩, 순서대로** 늘려 나간다.

```
bucket 0 (짝수): 2, 4, 6, 8
bucket 1 (홀수): 1, 3, 5
```

bucket을 4개(`mod 4`)로 늘리고 싶은데 하나씩 한다.

**1단계: bucket 0만 `mod 4`로 쪼갠다**

| 값 | mod 4 | 가는 곳 |
|---|---|---|
| 2 | 2 | 새 bucket **2** |
| 4 | 0 | bucket 0에 남음 |
| 6 | 2 | 새 bucket **2** |
| 8 | 0 | bucket 0에 남음 |

```
bucket 0: 4, 8       ← mod 4로 쪼개짐
bucket 1: 1, 3, 5    ← 아직 mod 2 그대로
bucket 2: 2, 6       ← 새로 생김
```

bucket 1은 전혀 안 건드렸다.

**문제**: 6을 찾으려고 `mod 2` → 0 → bucket 0을 보는데, **6은 이미 bucket 2로 이사 갔다**. 못 찾는다.

→ "bucket 0은 이미 쪼개졌다"를 숫자 하나로 기억: **Next = 1** ("bucket 0까지 쪼갰고 다음 차례는 bucket 1")

검색 규칙:
1. 일단 `mod 2`
2. 결과가 **Next보다 작으면** (이미 쪼개진 bucket) `mod 4`로 다시 계산
3. 아니면 그대로

| 찾는 값 | mod 2 | Next(1)보다 작아? | 최종 bucket |
|---|---|---|---|
| 6 | 0 | 예 → mod 4 = 2 | **2** ✓ |
| 8 | 0 | 예 → mod 4 = 0 | **0** ✓ |
| 5 | 1 | 아니오 | **1** ✓ |

**2단계: 다음 차례인 bucket 1을 쪼갠다**

| 값 | mod 4 | 가는 곳 |
|---|---|---|
| 1 | 1 | bucket 1에 남음 |
| 3 | 3 | 새 bucket **3** |
| 5 | 1 | bucket 1에 남음 |

```
bucket 0: 4, 8
bucket 1: 1, 5
bucket 2: 2, 6
bucket 3: 3
```

Next = 2. 원래 bucket 2개를 다 쪼갰으니 **모든 bucket이 `mod 4` 기준**. 이 한 바퀴 = **round**. round가 끝나면 `mod 4`가 기본이 되고 `mod 8`로 하나씩 쪼개 나간다. Next는 다시 0.

| 위에서 쓴 말 | 슬라이드 용어 |
|---|---|
| 기본으로 쓰는 `mod 2` | **h_Level** (지금은 h₀) |
| 쪼개진 bucket에 쓰는 `mod 4` | **h_Level+1** (지금은 h₁) |
| 다음에 쪼갤 bucket 번호 | **Next** |
| 한 바퀴 다 돈 횟수 | **Level** |
| 이번 바퀴 시작할 때 bucket 수 (위에서는 2) | **N_R** |

슬라이드 예제도 같은 구조이고, bucket 4개에서 시작해 h₀ = `mod 4`, h₁ = `mod 8`을 쓸 뿐이다.

### 해시 함수 가족 *(p.11)*

`h_i(key) = h(key) mod (2^i · N)`  (N = 초기 bucket 수)

N = 4 = 2²일 때:

| 함수 | 식 | 보는 비트 | 범위 |
|---|---|---|---|
| h₀ | h mod 4 | 마지막 2비트 | 0 ~ 3 |
| h₁ | h mod 8 | 마지막 3비트 | 0 ~ 7 |
| h₂ | h mod 16 | 마지막 4비트 | 0 ~ 15 |

- N = 2^d₀이면 h_i는 **마지막 d_i = d₀ + i 비트**를 보는 것
- **h_{i+1}은 h_i의 범위를 2배로** → EH의 directory doubling과 같은 효과를 함수 쪽에서 낸다
- h₁(r)은 항상 **h₀(r)** 아니면 **h₀(r) + 4** (앞에 붙는 비트 하나가 0이냐 1이냐). EH의 split image와 같은 관계

### Round와 Next *(p.12~13)*
- **Level**: 현재 round 번호. 기본은 h_Level, 이미 split된 bucket에만 h_{Level+1}
- **N_R**: round 시작 시점 bucket 수 (= N · 2^Level)
- **Next**: 다음에 split될 bucket 번호. **0, 1, 2, … 순서대로(round-robin)**
  - bucket **0 ~ Next-1**: 이번 round에 이미 split됨
  - bucket **Next ~ N_R-1**: 아직 split 안 됨
  - bucket **N_R 이후**: 이번 round에 split하면서 생긴 split image들
- N_R개가 모두 split되면 round 종료 → **Level + 1, Next = 0**

```
 bucket 0       ┐ 이미 split됨 → h_Level+1로 다시 판단
 ...            ┘
 bucket Next    ← 다음 split 대상
 ...            ┐ 아직 split 안 됨 → h_Level로 끝
 bucket N_R-1   ┘
 bucket N_R     ┐ 이번 round에 생긴 split image들
 ...            ┘
```

### 검색 규칙 *(p.12)*
1. `b = h_Level(r)` 계산
2. **b ≥ Next** → 아직 split 안 된 bucket → **bucket b**
3. **b < Next** → 이미 split됨 → **h_{Level+1}(r)**로 **b**인지 **b + N_R**인지 결정

### 추적: 슬라이드 p.15 상태
Level = 0, N_R = 4, **Next = 1** (bucket 0이 split돼서 bucket 4가 생긴 상태)

| h₁ | h₀ | Primary | Overflow |
|---|---|---|---|
| 000 | 00 | 32\* | |
| 001 | 01 | 9\* 25\* 5\* ← Next | |
| 010 | 10 | 14\* 18\* 10\* 30\* | |
| 011 | 11 | 31\* 35\* 7\* 11\* | 43\* |
| 100 | 00 | 44\* 36\* | |

| 찾는 값 | 이진수 | h₀ | h₀ < Next(1)? | h₁ | bucket |
|---|---|---|---|---|---|
| 9 | 1001 | 01 = 1 | 아니오 | 필요 없음 | **1** |
| 43 | 101011 | 11 = 3 | 아니오 | 필요 없음 | **3** (overflow page까지 확인) |
| 32 | 100000 | 00 = 0 | **예** | 000 = 0 | **0** |
| 44 | 101100 | 00 = 0 | **예** | 100 = 4 | **4** |

32와 44는 h₀만 보면 둘 다 bucket 0이지만, bucket 0은 이미 split됐으니 h₁으로 한 번 더 봐서 0과 4로 갈라진다.

### 정리
**Linear Hashing**: directory 없이 해시 함수 가족 h₀, h₁, …과 **Next 포인터**를 써서, bucket을 round-robin 순서로 하나씩 split하며 커지는 동적 해싱 기법.

- **EH**: directory가 "어느 bucket이 몇 비트까지 split됐는지"를 기억
- **LH**: split 순서가 0, 1, 2, …로 정해져 있어서 **Next 숫자 하나**로 어느 bucket이 split됐는지 안다 → directory 불필요

### 확인 문제
p.16 왼쪽 그림 상태 (Level = 0, N_R = 4, Next = 3):

| bucket | Primary | Overflow |
|---|---|---|
| 0 | 32\* | |
| 1 | 9\* 25\* | |
| 2 | 66\* 18\* 10\* 34\* | |
| 3 | 31\* 35\* 7\* 11\* | 43\* |
| 4 | 44\* 36\* | |
| 5 | 5\* 37\* 29\* | |
| 6 | 14\* 30\* 22\* | |

| 값 | 이진수 | h₀ (마지막 2비트) | h₀ < Next(3)? | h₁ (마지막 3비트) | bucket |
|---|---|---|---|---|---|
| 37 | 100101 | 01 = 1 | 예 | 101 = 5 | **5** |
| 11 | 1011 | 11 = 3 | 아니오 | 계산 안 함 | **3** |
| 34 | 100010 | 10 = 2 | 예 | 010 = 2 | **2** |

- 37: bucket 1은 이미 split됐으니 h₁로 다시 → split image **1 + 4 = 5**
- 11: bucket 3은 Next 자기 자신이라 아직 split 전 → h₀ 그대로. primary에 없으면 overflow page(43\*이 있는 곳)까지 본다
- 34: bucket 2는 이미 split됐지만 h₁로 봐도 원래 자리 2. split image로 가는지(5) 원래 자리에 남는지(2)를 h₁의 맨 앞 비트가 가른다

## 7. Linear Hashing: 삽입 *(p.14~16)*

**직관**: "넘친 bucket을 바로 쪼개지 않고 **일단 overflow로 버틴 다음, 순서가 된 bucket을 쪼개면**?"

### 최소 예시
`mod 2` 예시, bucket당 3개, Next = 0:
```
bucket 0: 2, 4      ← Next
bucket 1: 1, 3, 5   (꽉 참)
```
**7** 삽입: `7 mod 2 = 1` → bucket 1인데 꽉 참.
1. **overflow page를 붙여 7을 넣는다** → bucket 1: [1, 3, 5] → [7]
2. split **트리거**. 쪼개는 건 넘친 bucket 1이 **아니라 Next = 0인 bucket 0**
3. bucket 0을 `mod 4`로: 4는 0에 남고, 2는 새 bucket 2로. Next = 1

bucket 1은 당장은 overflow를 단 채로 있지만, Next가 1이니 **다음 split 때 바로 bucket 1 차례**. 순서대로 돌기 때문에 어떤 bucket이든 언젠가 반드시 쪼개진다 → overflow chain이 길게 자라지 않는다.

### 추적 ①: 43\* 삽입 *(p.15)*
초기: Level = 0, N_R = 4, **Next = 0**, bucket당 4개.

| bucket | Primary |
|---|---|
| 0 | 32\* 44\* 36\* ← Next |
| 1 | 9\* 25\* 5\* |
| 2 | 14\* 18\* 10\* 30\* |
| 3 | 31\* 35\* 7\* 11\* |

43 = 101011, h₀ = `11` = 3, 3 ≥ Next(0) → bucket 3인데 꽉 참.

| 단계 | 일어나는 일 |
|---|---|
| ① | bucket 3에 **overflow page**를 붙이고 43\* 삽입 |
| ② | split 트리거 → **Next = 0인 bucket 0** split |
| ③ | h₁로 재분배: 32 = 100**000** → 0에 남음 / 44 = 101**100**, 36 = 100**100** → 새 bucket **4** |
| ④ | Next = 1 |

| bucket | Primary | Overflow |
|---|---|---|
| 0 | 32\* | |
| 1 | 9\* 25\* 5\* ← Next | |
| 2 | 14\* 18\* 10\* 30\* | |
| 3 | 31\* 35\* 7\* 11\* | 43\* |
| 4 | 44\* 36\* | |

### 추적 ②: 50\* 삽입과 round 종료 *(p.16)*
몇 번 더 삽입이 일어나 Next = 3 상태(위 확인 문제의 표). 슬라이드에는 전후 그림만 있고, 비교하면 50\*을 넣은 것.

50 = 110010, h₀ = `10` = 2, 2 < Next(3) → h₁ = `010` = 2 → bucket 2, 꽉 참 (66, 18, 10, 34).

| 단계 | 일어나는 일 |
|---|---|
| ① | bucket 2에 overflow page를 붙이고 50\* 삽입 |
| ② | split 트리거 → **Next = 3인 bucket 3** split |
| ③ | h₁로 재분배: 35 = 100**011**, 11 = 1**011**, 43 = 101**011** → 3에 남음 / 31 = 11**111**, 7 = **111** → 새 bucket **7** |
| ④ | Next = 4 = N_R → 원래 bucket 4개가 **모두 split** → **round 종료** |
| ⑤ | **Level = 1, Next = 0**. 이제 h₁이 기본, h₂(`mod 16`)로 쪼개 나감 |

| bucket | Primary | Overflow |
|---|---|---|
| 0 | 32\* ← Next | |
| 1 | 9\* 25\* | |
| 2 | 66\* 18\* 10\* 34\* | 50\* |
| 3 | 43\* 35\* 11\* | |
| 4 | 44\* 36\* | |
| 5 | 5\* 37\* 29\* | |
| 6 | 14\* 30\* 22\* | |
| 7 | 31\* 7\* | |

- bucket 3의 overflow page(43\*)는 split되면서 **사라졌다**. entry가 primary page로 들어갔기 때문
- bucket 2는 overflow가 새로 생겼지만, 다음 round에서 차례가 오면 쪼개진다
- 슬라이드 오른쪽 그림의 bucket 101 h₀ `11`은 오타 (마지막 2비트는 `01`)

### 정리 *(p.14)*
**LH 삽입**: h_Level 또는 h_{Level+1}로 bucket을 찾아 넣고, 꽉 찼으면 overflow page를 붙인 뒤, (트리거 조건에 따라) **Next bucket을 split하고 Next를 1 증가**시킨다.

- **Split 트리거 조건은 아무거나** 고를 수 있다. "overflow page가 생길 때마다"(슬라이드 예제), "전체 공간 사용률 80% 초과" 등
- **Round-robin이라 긴 overflow chain이 안 생긴다**
- h₀ → h₁ 전환 = **보는 비트 수를 하나 늘리는 것**. EH의 directory doubling과 같은 효과를 directory 없이 낸다

### 확인 문제
추적 ① 직후 상태(Next = 1, 트리거 "overflow page가 생길 때")에 37\*, 29\* 삽입:

**(a) 37\*** = 100101, h₀ = `01` = 1, 1 ≥ Next(1) → bucket 1 [9, 25, 5]에 자리 하나 남음 → **그냥 들어가고 split 없음** → bucket 1: [9, 25, 5, 37]

**(b) 29\*** = 11101, h₀ = `01` = 1 → bucket 1 꽉 참

| 단계 | 일어나는 일 |
|---|---|
| ① | bucket 1에 overflow page를 붙이고 29\* 삽입 |
| ② | split 트리거 → **Next = 1인 bucket 1** split. 이번엔 우연히 넘친 bucket과 Next가 같다 |
| ③ | h₁로 재분배: 9 = 1**001**, 25 = 11**001** → 1에 남음 / 5 = **101**, 37 = 100**101**, 29 = 11**101** → 새 bucket **5** |
| ④ | overflow page는 비어서 사라지고 **Next = 2** |

| bucket | Primary | Overflow |
|---|---|---|
| 0 | 32\* | |
| 1 | 9\* 25\* | |
| 2 | 14\* 18\* 10\* 30\* ← Next | |
| 3 | 31\* 35\* 7\* 11\* | 43\* |
| 4 | 44\* 36\* | |
| 5 | 5\* 37\* 29\* | |

→ bucket 1, 5가 p.16 왼쪽 그림과 같아진다. 슬라이드에서 생략된 중간 과정 중 하나.

## 8. LH를 EH의 변형으로 보기 *(p.17)*

**직관**: "LH는 EH와 완전히 다른 기법일까, 아니면 **EH에서 directory를 빼면 LH가 되는 걸까?**"

### 최소 예시
EH에서 규칙 두 가지만 바꾼다.
- 넘친 bucket 대신 **0, 1, 2, … 순서대로(round-robin)** split
- 넘친 건 일단 **overflow page**로 버틴다

bucket 4개, directory 4칸:
```
dir 0 → B0
dir 1 → B1
dir 2 → B2
dir 3 → B3
```

**B0 split.** EH였다면 directory 2배:
```
dir 0 → B0
dir 1 → B1
dir 2 → B2
dir 3 → B3
dir 4 → B4   ← 새 bucket (B0의 split image)
dir 5 → B1   ← 복사본
dir 6 → B2   ← 복사본
dir 7 → B3   ← 복사본
```
5, 6, 7은 **기존 bucket을 그대로 가리키는 복사본**. 실제로 새로 생긴 정보는 **dir 4 하나뿐** → 8칸을 한꺼번에 만들 필요 없이 **dir 4만 추가**하면 된다.

### 추적: directory가 점진적으로 2배가 되는 과정

| 단계 | split되는 bucket | 새로 추가하는 칸 | directory 내용 |
|---|---|---|---|
| 시작 | - | - | 0→B0, 1→B1, 2→B2, 3→B3 |
| 1 | B0 | 4 | … , 4→B4 |
| 2 | B1 | 5 | … , 4→B4, 5→B5 |
| 3 | B2 | 6 | … , 6→B6 |
| 4 | B3 | 7 | … , 7→B7 (2배 완성 = round 종료) |

- directory가 한꺼번에가 아니라 **한 칸씩 점진적으로** 2배가 된다
- directory가 항상 **"칸 i → bucket i"**. bucket 페이지들도 **순서대로 연속 할당**돼 있으면 bucket i 위치 = `시작 주소 + i` → **directory 자체가 필요 없다** → 이게 LH
- "아직 추가 안 된 칸(예: 단계 1에서 dir 5)을 가리키면 원래 칸으로 돌아간다" = LH의 **"h₀ < Next면 h₁로 다시 본다"** 규칙

### 정리
**LH = round-robin split + overflow page를 쓰는 EH에서, directory가 "i → i" 항등 매핑이 되므로 directory를 없앤 것.**

| | EH | LH |
|---|---|---|
| split 대상 | 넘친 bucket | Next 차례 bucket |
| directory | 있음 (한 번에 2배) | 없음 (사실상 한 칸씩 늘어나는 directory) |
| overflow page | 원칙적으로 없음 (중복은 예외) | 있음 (짧게 유지) |
| split 여부를 기억하는 방법 | directory와 local depth | Next 숫자 하나 |

### 확인 문제
- (a) directory를 실제로 없애려면: bucket 페이지들이 **번호 순서대로 연속 할당**돼 있어야 한다. bucket i 위치 = `시작 주소 + i × 페이지 크기`로 계산만으로 알 수 있으니 포인터 배열이 필요 없다.
- (b) EH가 directory를 못 없애는 이유: EH의 directory는 항등 매핑이 **아니다**. 20 삽입 후 상태에서 `001`과 `101`이 **같은 bucket B**를 가리키고, 칸 수(8)와 bucket 수(5)가 다르다. 어떤 칸이 bucket을 공유하는지는 **넘친 bucket이 어디였느냐**에 따라 달라져서 규칙으로 계산할 수 없다. 그래서 대응을 directory에 적어둬야 한다. LH는 split 순서가 0, 1, 2, …로 고정이라 Next 하나로 계산할 수 있다.

## 9. 비용 분석 *(p.18~20)*

**직관**: "같은 데이터를 heap file, sorted file, tree index, hash index로 저장했을 때, 각 연산은 **디스크 I/O를 몇 번** 해야 할까?" → 20, 21강 비용표에 **Hash Index 열을 추가**하는 것.

### 기호
- **B**: 데이터 페이지 수
- **R**: 페이지당 레코드 수
- **D**: 페이지 하나 읽기/쓰기 시간
- **F**: tree fan-out

### 가정 *(p.18)*

| 대상 | 가정 |
|---|---|
| Heap file | equality는 key에 대해 **정확히 1개 매치** (평균 절반만 읽으면 찾음) |
| Sorted file | 삭제 후 파일을 **압축(compact)** |
| 인덱스 공통 | **Alt 2**, data entry 크기 = 레코드의 **10%** |
| Clustered tree | 정렬된 파일, occupancy **67%** → data file 1.5·B, leaf 0.15·B |
| Unclustered tree | heap file, occupancy 100% → data file B, leaf 0.1·B |
| **Hash** | **overflow 없음**, page occupancy **80%** |

Hash 인덱스 페이지 수:
- data entry 전체 = 데이터의 10% → 0.1·B 페이지 분량
- 80%만 차 있으니 1/0.8 = 1.25배 → **1.25 × 0.1·B = 0.125·B**

데이터 파일은 unclustered tree와 똑같이 **heap file(B 페이지)**. 해시는 값을 흩어놓으니 데이터 순서와 인덱스 순서가 맞을 수 없어서 본질적으로 unclustered.

### Hash Index 열 *(p.19)*

| 연산 | 비용 | 이유 |
|---|---|---|
| Scan all records | **B·D** | 인덱스 없이 데이터 파일만 쭉 읽음 (File Scan) |
| | (인덱스를 타면 B·D·(0.125 + R)) | 인덱스 페이지 0.125·B장 + 레코드 B·R개마다 데이터 페이지 1번 → 훨씬 나빠서 안 씀 |
| Equality search | **2·D** | bucket 페이지 1번 + rid로 데이터 페이지 1번 |
| Range search | **B·D** | 해시로는 범위를 못 찾으니 File Scan |
| Insert | **3·D** | 인덱스 페이지 읽기 + 인덱스 페이지 쓰기 + 데이터 페이지 쓰기 |
| Delete | **3·D** | Insert와 같은 방식 |

### 추적: 숫자로 비교
B = 10,000, R = 100, F = 100에서 **equality search** I/O:

| 구조 | 식 | I/O 수 |
|---|---|---|
| Heap file | 0.5·B | **5,000** |
| Sorted file | log₂B | log₂10,000 ≈ **13.3** |
| Unclustered tree | log_F(0.1·B) + 1 | log₁₀₀1,000 + 1 = 1.5 + 1 ≈ **2.5** |
| Hash index | 2 | **2** |

tree도 충분히 빠르지만 해시는 **데이터 양과 상관없이 항상 2번**. 반대로 range search는 tree가 `log + pages`인데 해시는 B·D(10,000번)라 쓸 수 없다.

### 전체 비용표 *(p.19)*

| 연산 | Heap | Sorted | Clustered Tree | Unclustered Tree | Hash |
|---|---|---|---|---|---|
| Scan | B·D | B·D | 1.5·B·D | B·D | B·D |
| Equality | 0.5·B·D | (log₂B)·D | (log_F(0.15·B) + 1)·D | (log_F(0.1·B) + 1)·D | **2·D** |
| Range | B·D | (log₂B + pages)·D | (log_F(0.15·B) + pages)·D | (log_F(0.1·B) + pages·R)·D | **B·D** |
| Insert | 2·D | (log₂B + B)·D | (log_F(0.15·B) + 2)·D | (log_F(0.1·B) + 2)·D | **3·D** |
| Delete | (0.5·B + 1)·D | (log₂B + B)·D | (log_F(0.15·B) + 2)·D | (log_F(0.1·B) + 2)·D | **3·D** |

### Big-O *(p.20)*

| 연산 | Heap | Sorted | Clustered Tree | Unclustered Tree | Hash |
|---|---|---|---|---|---|
| Scan | O(B) | O(B) | O(B) | O(B) | O(B) |
| Equality | O(B) | O(log₂B) | O(log_F B) | O(log_F B) | **O(1)** |
| Range | O(B) | O(log₂B + pages) | O(log_F B + pages) | O(log_F B + pages·R) | **O(B)** |
| Insert | O(1) | O(B) | O(log_F B) | O(log_F B) | **O(1)** |
| Delete | O(B) | O(B) | O(log_F B) | O(log_F B) | **O(1)** |

### 정리
- Hash index는 **equality, insert, delete가 전부 O(1)**. 표에서 유일하게 세 연산이 모두 상수
- 대신 **range search는 O(B)**로 인덱스가 없는 것과 같다
- "점 조회만 한다" → hash, "범위 조회도 한다" → tree

## 10. Summary *(p.21~22)*

| 기법 | 넘칠 때 처리 | 장점 | 약점 |
|---|---|---|---|
| **Static Hashing** | overflow page를 체인으로 붙임 | 단순 | 데이터가 늘면 **긴 overflow chain** |
| **Extendible Hashing** | **넘친 bucket을 split**, 필요하면 directory 2배 | overflow page 없음 (중복 예외) | directory 필요, **skew면 directory가 커져** 메모리를 넘으면 I/O 추가 |
| **Linear Hashing** | overflow page를 붙이고 **Next bucket을 round-robin으로 split** | directory 없음, overflow chain 짧게 유지, **중복도 쉽게 처리** | 공간 활용도가 EH보다 낮을 수 있음 |

공통: hash 기반 인덱스는 **equality search에 최적**, **range search 지원 안 함**.

### LH의 공간 활용도 *(p.22)*
LH가 쪼개는 건 **넘친 bucket이 아니라 Next 차례 bucket**:
- 데이터가 몰려 꽉 찬 **'dense'한 bucket**은 차례가 올 때까지 overflow로 버틴다
- 별로 안 찬 bucket이 차례가 되면 쪼갤 필요가 없는데도 쪼개져서 **반쯤 빈 bucket 두 개**가 생긴다
- → split이 필요한 곳에 집중되지 않아서 EH보다 **공간 활용도가 낮을 수 있다**

**split 트리거 조건 조절**로 균형:
- split을 덜 자주 → overflow chain이 **약간 길어지는 대신** 페이지가 더 꽉 차서 **공간 활용도 상승**
- split을 자주 → chain은 짧지만 빈 공간 증가

### Skew의 정확한 의미 *(p.22)*
**Hash 기반 인덱스에서 skewed 분포**: data entry들의 **해시 값**이 균등하게 분포하지 않는 것. 키 값 자체의 분포가 아니다.
- 키가 1~1000에 고르게 퍼져도 해시 함수가 나쁘면 skew
- 키 값이 몰려 있어도 해시 함수가 잘 흩어주면 skew가 아니다

### 종료 확인 질문: EH와 LH는 Static Hashing의 긴 overflow chain 문제를 어떻게 해결하고, 각각 무슨 대가를 치르나

**Extendible Hashing**
- 해결: bucket이 넘치면 **그 bucket만 split**. 포인터 배열(directory)을 두고 구분할 비트가 모자랄 때만 directory를 2배로. directory는 포인터뿐이라 2배로 만들어도 싸고, 데이터 페이지는 넘친 bucket 하나만 건드린다. 넘치면 바로 쪼개니 overflow page가 안 생긴다.
- 대가: **directory**를 따로 관리해야 한다. 해시 값이 skew되면 directory가 급격히 커지고, 메모리를 넘으면 검색 I/O가 1번 → 2번. 해시 값이 완전히 같은 entry가 많으면 아무리 쪼개도 안 나뉘어서 결국 overflow page가 필요하다.

**Linear Hashing**
- 해결: 넘치면 일단 overflow page로 버티고, **Next 차례 bucket을 round-robin으로** 하나씩 split. 어떤 bucket이든 한 round 안에 반드시 차례가 오니까 overflow chain이 길게 자랄 틈이 없다. split 순서가 정해져 있어서 Next 숫자 하나로 어느 bucket이 쪼개졌는지 알 수 있어 directory가 필요 없다.
- 대가: **overflow page가 잠깐씩 생긴다**. 넘친 bucket이 아니라 순서대로 쪼개니까 꽉 찬 곳은 차례를 기다리고 덜 찬 곳이 먼저 쪼개질 수 있어서 공간 활용도가 EH보다 낮을 수 있다.

## Self-study

1. 20\*을 넣은 직후 상태(global depth 3: 000→A[32,16] LD3, 001·101→B[1,5,21,13] LD2, 010·110→C[10] LD2, 011·111→D[15,7,19] LD2, 100→A2[4,12,20] LD3)에 6\*, 14\*, 22\*, 2\*를 순서대로 넣으면(bucket당 4개) (a) split이 처음 일어나는 건 몇을 넣을 때야? (b) 그때 directory doubling이 일어나? 이유는? (c) 최종적으로 영향받은 bucket들의 내용, local depth, 그 bucket들을 가리키는 directory 칸은?
2. LH p.16 왼쪽 상태(Level = 0, N_R = 4, Next = 3)에서 37, 11, 34를 검색할 때 각각 어떤 계산을 거쳐서 몇 번 bucket으로 가?
3. LH에서 43\* 삽입 직후 상태(Next = 1, 트리거 "overflow page가 생길 때")에 37\*, 29\*를 순서대로 넣으면 (a) 37\*을 넣을 때 split이 일어나? (b) 29\*을 넣을 때 어떤 일이 순서대로 일어나고, 최종적으로 바뀐 bucket들의 내용과 Next 값은?
4. LH가 directory 없이 동작하려면 (a) bucket 페이지들이 디스크에 어떻게 할당돼 있어야 해? (b) 반대로 EH는 왜 directory를 없앨 수 없어?
5. 다른 가정은 그대로 두고 hash index의 page occupancy만 50%라면 인덱스 페이지 수는 B로 나타내면 얼마야? 이게 바뀌면 equality search 비용(2·D)도 바뀌어?
6. 주문 테이블에 (a) `WHERE order_id = 12345` (b) `WHERE order_date BETWEEN '2026-12-01' AND '2026-12-07'`가 자주 들어온다. 각 쿼리에 hash index와 B+ tree index 중 어느 쪽이 좋은지, 비용표의 어느 칸을 근거로 고르는지?
7. Static Hashing의 긴 overflow chain 문제를 Extendible Hashing과 Linear Hashing이 각각 어떻게 해결하고, 각각 어떤 대가를 치르나?
