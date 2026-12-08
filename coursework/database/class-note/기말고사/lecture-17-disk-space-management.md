# Lecture 17: Disk and Disk Space Management — 수업노트

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

정리 노트: `notes/기말고사/lecture-17-disk-space-management.md` (슬라이드 p.2~118)
목표: DBMS가 디스크에서 데이터를 읽어오는 과정과, 그 비용을 줄이려고 왜 그렇게 설계하는지를 설명할 수 있다.

## 0. 선수 개념 점검

- **RAM vs 디스크**: RAM은 상대적으로 빠르고 작고 휘발된다. 디스크는 느리고 크고 저장이 유지된다.
- **캐시**: 느린 저장소의 데이터 중 다시 쓸 것 같은 걸 더 빠른 곳에 복사해두는 것. CPU 캐시는 한 사례이고, 어느 두 계층 사이에서든 성립한다. 이번 강의에서는 RAM이 디스크의 캐시다.
- **RPM**: Revolutions Per Minute, 1분 동안 도는 바퀴 수. 6,000 RPM은 1초에 100바퀴이므로 한 바퀴에 10ms.
- **Fragmentation(단편화)**: 저장 공간이 낭비되거나 쓸 수 없는 형태로 조각나는 현상.
    - **Internal**: 할당받은 블록 안쪽이 남는 것. 4KB 블록에 9KB 파일을 저장하면 블록 3개, internal fragmentation 3KB.
    - **External**: 할당 영역 바깥의 빈 공간이 잘게 흩어져, 합치면 충분해도 연속 공간이 없는 것.
- **관계 대수 트리**: SQL이 어떤 연산을 어떤 순서로 할지 나타낸 트리. 아래에서 위로 읽는다.
    - σ (selection): 조건에 맞는 행만 남김 (`WHERE`)
    - π (projection): 원하는 열만 남김 (`SELECT` 컬럼 목록)
    - ⋈ (join): 조건이 맞는 두 테이블의 행을 짝지어 붙임

```
      π name           ← 3) 이름 열만
        │
   σ grade='A'         ← 2) A인 행만
        │
        ⋈ sid=sid      ← 1) 먼저 붙이고
      ╱    ╲
Students  Enrolled
```

## 1. DBMS 계층 구조 *(p.2~11)*

**DBMS 아키텍처**: SQL 쿼리를 디스크의 바이트까지 내려보내는 일을 여러 계층으로 나눠 쌓은 구조.

지금까지는 맨 위에서 SQL을 던지는 것까지였고(p.3), 이제 질문은 "그 SQL은 어떻게 실행되나?"다.

```
SQL Client
    ↓
Query Parsing & Optimization
    ↓
Relational Operators
    ↓
Files and Index Management
    ↓
Buffer Management
    ↓
Disk Space Management
    ↓
Database (디스크)
```

### 각 계층이 하는 일 *(p.4~8)*

쿼리 하나가 위에서 아래로 내려가는 걸 따라가 본다. 예시는 "30살 넘는 선원들의 예약 건수를 나이별로 세기"다.

```sql
SELECT S.age, COUNT(*)
FROM Sailors S, Reserves R
WHERE S.sid = R.sid AND S.age > 30
GROUP BY S.age;
```

p.4의 원래 쿼리는 두 테이블에 별칭 `R`을 똑같이 붙이는 등 SQL로는 틀려서 고쳐 썼다.

#### 1) Query Parsing & Optimization: "무엇을"을 "어떻게"로

**역할**: SQL을 검사하고, 효율적인 실행 계획(query plan)으로 바꾼다.

SQL에는 원하는 결과만 적혀 있고 구하는 방법은 없다. 어느 테이블을 먼저 읽을지, 인덱스를 쓸지는 이 계층이 정한다.
- 문법이 맞는지, `Sailors` 테이블과 `age` 열이 실제로 있는지, 권한이 있는지 검사한다.
- 같은 결과를 내는 방법 여러 개 중 비용이 싸 보이는 것을 고른다.

결과물은 연산자를 이어 붙인 트리다.

```
        GroupBy (age)          ← 나이별로 세기
             │
        Indexed Join           ← sid가 같은 것끼리 붙이기
        ╱          ╲
Heap Scan       Indexed Scan
Reserves        Sailors
(전부 훑기)     (인덱스로 찾기, age > 30만 통과)
```

#### 2) Relational Operators: 계획을 실제로 돌리기

**역할**: 트리의 연산자를 실행해서 레코드를 아래에서 위로 흘려보낸다(dataflow).

1. Heap Scan이 `Reserves`에서 예약 레코드 하나를 꺼낸다. (예: `sid=22`)
2. Indexed Join이 그 `sid=22`인 선원을 인덱스로 `Sailors`에서 찾는다.
3. 나이가 30 넘으면 둘을 붙여 위로 올린다.
4. GroupBy가 해당 나이의 개수를 1 올린다.
5. `Reserves`가 끝날 때까지 반복한다.

이 계층은 "다음 레코드 줘", "sid가 22인 레코드 줘"라고만 요청한다. 그 레코드가 어디에 저장돼 있는지는 모른다.

#### 3) Files and Index Management: 레코드가 어느파일 몇 번 페이지에 있는지

**역할**: 테이블과 레코드를, 페이지 묶음으로 된 논리적 파일로 정리한다.

**페이지(page)**: DBMS가 데이터를 읽고 쓰는 고정 크기 단위. 레코드 여러 개가 한 페이지에 담긴다.

```
테이블 Sailors  =  파일 하나
┌─ Page 1 ──────┐ ┌─ Page 2 ──────┐ ┌─ Page 3 ──────┐
│ 레코드 레코드 │ │ 레코드 sid=22 │ │ 레코드 레코드 │
└───────────────┘ └───────────────┘ └───────────────┘
```

- "`sid=22`인 레코드 줘"를 받으면, 인덱스를 뒤져 "`Sailors` 파일의 Page 2에 있다"를 알아낸다.
- 그리고 아래 계층에 "Page 2 줘"라고 요청한다.

여기서부터 요청 단위가 **레코드에서 페이지로** 바뀐다.

#### 4) Buffer Management: 그 페이지가 RAM에 있는지

**역할**: 디스크의 페이지를 RAM에 올려두고, 위 계층이 모든 데이터가 메모리에 있는 것처럼 일하게 해준다(illusion).

CPU는 디스크에 있는 데이터를 바로 계산할 수 없어서, 먼저 RAM으로 가져와야 한다.
- "Page 2 줘"가 왔는데 RAM에 **있으면**: 바로 건네준다. 디스크에 안 간다.
- RAM에 **없으면**: Disk Space Management에 읽어달라고 한 뒤, RAM에 올리고 건네준다.
- RAM이 꽉 찼으면: 페이지 하나를 내보내서 자리를 만든다. 내보낼 페이지가 수정된 상태면 디스크에 먼저 쓴다.

#### 5) Disk Space Management: 그 페이지가 디스크 어디에 있는지

**역할**: 페이지 요청을 하나 이상의 장치 위의 물리적 위치(바이트)로 바꿔 읽고 쓴다.

- "Page 2"라는 번호를 "어느 디스크의 어느 블록"으로 바꿔서 읽어온다.
- 새 페이지를 위한 공간을 할당하고, 안 쓰는 공간을 반납받는 것도 여기서 한다.

위 계층은 디스크의 물리적 구조를 몰라도 페이지 번호만으로 요청할 수 있다.

#### 전체 흐름 한눈에

```
SQL 문장
 │
 ▼ Parsing & Optimization
실행 계획 (연산자 트리)
 │
 ▼ Relational Operators
"sid=22인 레코드 줘"
 │
 ▼ Files and Index Management
"Sailors의 Page 2 줘"
 │
 ▼ Buffer Management
RAM에 있나? ── 있음 ──→ 바로 위로 반환
 │ 없음
 ▼ Disk Space Management
"디스크의 이 블록 읽어"
 │
 ▼
디스크 → RAM → 레코드 → 연산자 → 결과
```

요청은 위에서 아래로 내려가고, 데이터는 아래에서 위로 올라온다. 내려갈수록 요청이 SQL → 연산 → 레코드 → 페이지 → 블록으로 구체적이 된다.

### 계층으로 나누는 이유 *(p.9)*

각 계층은 아래 계층을 추상화한다.
- **복잡도 관리**: 위 계층은 아래의 구현을 몰라도 된다.
- **성능 가정**: 아래 계층에 대해 "이건 빠르다 / 느리다"를 가정하고 설계할 수 있다.

### 계층을 가로지르는 문제 *(p.10)*

- **Concurrency Control**: 여러 사용자가 동시에 접근해도 꼬이지 않게
- **Recovery**: 장애가 나도 데이터를 복구할 수 있게

둘 다 Files ~ Disk Space 쪽 여러 계층에 걸쳐 있다 (cross-cutting).

### 앞으로의 방향 *(p.11)*

SQL 쪽은 끝났고 이번 목적지는 맨 아래 Disk Space Management다. 그 전에 쿼리가 위에서 어떻게 내려오는지 훑는다.

### 확인 문제

Q. Relational Operators 코드를 짜는 사람은 데이터가 SSD인지 HDD인지 신경 써야 할까?
A. 안 써도 된다. 각 계층이 아래 계층을 추상화하기 때문. 다만 "다음 페이지는 빨리 읽힌다" 같은 성능 가정은 아래에서 올라온다. 구현은 숨기되 비용 특성까지 다 숨기지는 않는다.

## 2. Query Processor *(p.12~26)*

### DBMS의 구성 요소 *(p.12~17)*

```
Process Manager
  Admission Control, Connection Mgr
Query Processor
  Parser → Query Rewrite → Optimizer → Executor
Storage Manager
  Access Methods, Buffer Manager,
  Lock Manager, Log Manager
Shared Utilities
  Memory Mgr, Disk Space Mgr,
  Replication Services, Admin Utilities
```

이번 강의에서 속을 채우는 건 Query Processor와 Storage Manager다.

**Query Processor**: SQL 문장을 받아 실행 계획으로 바꾸고 실제로 실행하는 부분.

### 예제 *(p.19~20)*

```
Supplier(sno, sname, scity, sstate)
Part(pno, pname, psize, pcolor)
Supplies(sno, pno, price)
```

```sql
-- View = 유도된(derived) 테이블: 시애틀 공급자
CREATE VIEW NearbySupp AS
SELECT sno, sname
FROM Supplier
WHERE scity='Seattle' AND sstate='WA';

-- 부품 2번을 공급하는 시애틀 공급자 이름
SELECT sname
FROM NearbySupp
WHERE sno IN (SELECT sno FROM Supplies WHERE pno = 2);
```

### Step 1: Parser *(p.21)*

**Parser**: SQL 문자열을 DBMS 내부 형식으로 바꾸면서 검사하는 단계.

검사에는 **catalog**(어떤 테이블·컬럼·뷰가 있는지 같은, DB에 대한 정보를 모아둔 곳)를 쓴다.

### Step 2: Query Rewrite *(p.21~22)*

**Query Rewrite**: 결과는 같게 두고, 최적화하기 좋은 형태로 쿼리를 고쳐 쓰는 단계.

```sql
SELECT S.sname
FROM Supplier S, Supplies U
WHERE S.scity='Seattle' AND S.sstate='WA'
  AND S.sno = U.sno
  AND U.pno = 2;
```

- **View rewriting**: `NearbySupp`를 원래 정의로 펼침
- **Flattening**: `IN` 서브쿼리를 조인으로 평탄화

### Step 3: Optimizer *(p.23)*

**Optimizer**: 같은 결과를 내는 방법들 중 효율적인 실행 계획을 고르는 단계.

**Logical plan** *(p.24)*: 무슨 연산을 하는지. 확장 관계 대수 트리.

```
        π sname
           │
  σ scity='Seattle' ∧
    sstate='WA' ∧ pno=2
           │
      ⋈ sno = sno
      ╱         ╲
 Supplier    Supplies
```

**Physical plan** *(p.25~26)*: 그 연산을 어떻게 할지 주석을 붙인 것.

```
(On the fly)   π sname
                  │
(On the fly)   σ (위와 동일)
                  │
(Nested loop)  ⋈ sno = sno
              ╱         ╲
        Suppliers     Supplies
       (File scan)   (File scan)
```

- 각 연산자의 **implementation**: 예) 조인을 nested loop(한쪽 행마다 다른 쪽을 전부 훑기)로
- 각 테이블의 **access path**: 트리 맨 아래(디스크에서 읽기)에서 file scan(처음부터 끝까지)이냐 index냐
- **On the fly**: 중간 결과를 따로 모아두지 않고 튜플이 올라오는 대로 하나씩 처리

### Step 4: Executor *(p.23)*

**Executor**: physical plan을 실제로 실행하는 단계.

## 3. Query Executor *(p.27~32)*

### Tuple *(p.28)*

**Tuple**: 행 하나를 나타내는 객체로, 연산자 사이를 오가는 데이터의 단위.

SimpleDB(수업용 간단한 DBMS)에서는 `Tuple.java`. 관계 대수를 행들에 대한 변환의 연속으로 보듯, 실제 DB도 행을 넘겨가며 동작한다.

### Push vs Pull *(p.29)*

```
Pull:  위 → "튜플 하나 줄래?"
       아래 → "여기"

Push:  아래 → "여기" (요청 없이 밀어 올림)
```

- **Pull**: 필요한 쪽이 요청해서 받는 방식. SimpleDB가 쓴다. 단순하고, 전부 한 머신에서 돌기 때문.
- **Push**: 만든 쪽이 알아서 넘기는 방식. 많은 현대 DB가 쓴다. 분산 시스템에서 네트워크 호출이 줄어든다.

### Iterator 인터페이스 *(p.30)*

**Iterator 인터페이스**: 모든 연산자가 `open() / next() / close()`라는 같은 모양으로 튜플을 하나씩 내주게 하는 약속.

`OpIterator.java` = Operator Iterator.

```java
void open();
Tuple next();
void close();
```

| 메서드 | 파라미터 | 하는 일 | 반환값 |
|---|---|---|---|
| `open()` | 없음 | 상태 초기화, selection 조건 같은 설정 | 없음 |
| `next()` | 없음 | 자식의 `next()`를 호출해 입력을 받고 처리 | 출력 `Tuple` |
| `close()` | 없음 | 상태 정리 | 없음 |

각 연산자는 자식 연산자의 참조를 들고 있어 `child.open()`, `child.next()`를 부를 수 있다.

### 예제: Filter (selection σ 연산자)

이해용으로 단순화한 코드. 튜플이 더 없을 때 `null` 반환은 슬라이드에 없는 가정이다.

```java
class Filter implements OpIterator {
    private OpIterator child;
    private Predicate p;

    Filter(Predicate p, OpIterator child) {
        this.p = p;
        this.child = child;
    }

    public void open() {
        child.open();
    }

    public Tuple next() {
        Tuple t;
        while ((t = child.next()) != null) {
            if (p.matches(t)) {
                return t;
            }
        }
        return null;
    }

    public void close() {
        child.close();
    }
}
```

- `child`: Filter 바로 아래 연산자 (예: 테이블을 읽는 File scan)
- `p` (Predicate): 검사할 조건 (예: `age > 30`)
- `p.matches(t)`: 튜플이 조건에 맞으면 `true`
- `child.next()`: 아래 연산자에게 다음 튜플 하나를 요청

```
       Executor
          │ next()
          ▼
    Filter (σ age > 30)
          │ child.next()
          ▼
    File scan (테이블)
```

### 실행 흐름 *(p.31~32)*

```
        Executor
        │ open() / next()
        ▼        ▲ 튜플
        π        │
        ▼        │
        σ        │
        ▼        │
        ⋈        │
      ╱   ╲      │
Suppliers  Supplies
```

1. **open()**: Executor가 맨 위 π의 `open()`을 부르면, 각 연산자가 자기 아래를 차례로 `open()`해 File scan까지 내려간다.
2. **next()**: 호출은 아래로 전파되고 튜플은 위로 올라온다 (pull-based execution).

### 확인 문제

Q. 자식이 튜플 100개를 갖고 있고 조건에 맞는 게 하나도 없다. `Filter.next()`를 한 번 호출하면 `child.next()`는 몇 번 불리고, 반환값은?
A. 101번, `null`. 100번은 튜플을 받고, 101번째에 `null`을 받아야 끝난 걸 알고 루프를 빠져나온다. Filter는 자식의 튜플 개수를 미리 모른다. `next()` 한 번 호출이 안에서는 아래를 여러 번 부를 수 있다.

## 4. Access Methods와 Buffer Manager *(p.33~46)*

### 계층별 역할 *(p.33)*

```
Query Processor (연산자: SeqScan 등)
        ↓
Access Methods (HeapFile 등)
        ↓
Buffer Manager      ┐ Storage
        ↓           │ Manager
Disk Space Manager  ┘
        ↓
Data on disk
```

- **Operators**: 데이터를 처리
- **Access methods**: 원하는 레코드에 빨리 접근하도록 데이터를 조직
- **Buffer manager**: 메모리에 캐시하고, 필요할 때 디스크에서 읽고 씀
- **Disk space manager**: 파일에 디스크 공간을 할당

### 디스크 읽기의 성질 *(p.34)*

**Block**: 디스크가 한 번의 read로 가져오는 고정 크기 덩어리.

- read 한 번에 1블록만. 보통 512B ~ 4KB.
- 튜플 하나만 필요해도 블록째 읽는다.
- 순차 읽기가 랜덤 읽기보다 빠르다: 전체의 1~2%를 랜덤하게 읽는 비용 ≈ 전체를 순차로 읽는 비용

### Access Methods *(p.35)*

**Page**: DBMS가 데이터를 쪼개 저장하는 단위로, 크기가 디스크 블록과 같고 디스크 I/O의 단위.

**Access Method**: 페이지들을 파일로 조직하고, 연산자가 데이터를 꺼낼 API를 주는 부분.

- 페이지들을 DB file이라는 묶음으로 조직
- 페이지 안의 데이터 배치를 조직
- 연산자에게 접근 API 제공
- 토론거리: OS 파일 vs DBMS 파일, OS buffer manager vs DBMS buffer manager

### Buffer Manager (SimpleDB의 BufferPool) *(p.36~37)*

**Buffer Pool**: 디스크 페이지를 올려두는 메인 메모리 영역.
**Frame**: buffer pool 안에서 페이지 하나가 들어가는 칸.

```
   Access Methods
        │ 페이지 요청
        ▼
 ┌─ Buffer Pool (RAM) ──┐
 │ [P1] [P7] [빈칸] [P3]│  ← frame
 └───────────┬──────────┘
             │ read / write
             ▼
      Disk (블록 모음)
      1 page = 1 block
```

1. 페이지를 가져와 캐시
2. **Eviction(교체)**: 빈 frame이 없을 때 내보낼 페이지 정하기
    - Random (SimpleDB에선 이걸로도 괜찮음)
    - LRU (Least Recently Used: 가장 오래 안 쓴 것)
    - Clock 알고리즘
3. **Dirty page 추적**

**Dirty page**: 메모리에서 수정됐지만 아직 디스크에 반영되지 않은 페이지. 페이지마다 dirty bit로 표시한다.

Q. 내보낼 페이지가 dirty일 때와 아닐 때 할 일이 어떻게 다른가?
A. dirty면 최신 내용이 RAM에만 있으므로 디스크에 먼저 써야 한다. 아니면 디스크에 같은 사본이 있으므로 그냥 비운다.

### SeqScan과 HeapFile *(p.38~39)*

**SeqScan**: 테이블을 처음부터 끝까지 읽는 맨 아래 연산자.
**HeapFile**: 테이블이 저장된 디스크 파일을 읽고 쓸 줄 아는 access method.

- SeqScan도 `open() / next()`를 가진 연산자.
- 읽을 HeapFile은 Catalog에서 찾는다.
- HeapFile도 iterator(`open / next / close`)를 제공한다.
- 데이터는 OS 파일에 있고, HeapFile은 그 바이트를 튜플로 해석(decode)할 줄 안다.
- 문제: HeapFile이 디스크에서 직접 읽으면 그 페이지는 Buffer Pool에 캐시되지 않는다.

### Buffer Pool을 통한 읽기 *(p.40~46)*

```
SeqScan
   │ iterate / next()
   ▼
HeapFile ──① getPage()──▶ BufferManager
   ▲                          │
   └──② readPage() ───────────┘
   │      (캐시에 없을 때)
   ▼
OS File (disk)
```

1. SeqScan이 HeapFile의 iterator를 호출 *(p.40)*
2. HeapFile이 현재 페이지 안의 튜플을 하나씩 넘김 *(p.40~42)*
3. 페이지 끝에 닿으면 다음 페이지가 필요 *(p.43)*
4. HeapFile이 `bp.getPage()`로 Buffer Manager에 요청 *(p.44)*
5. 캐시에 없으면 Buffer Manager가 `hf.readPage()`를 불러 HeapFile이 디스크에서 읽어옴
6. Page 2가 올라오고 다시 튜플을 하나씩 *(p.45)*

| 구성 요소 | 위치 | 책임 |
|---|---|---|
| SeqScan | 연산자 | HeapFile에 다음 튜플을 요청 |
| HeapFile | access method | 페이지 안의 튜플 해석, 디스크 읽기/쓰기 구현 |
| BufferManager | 메모리 관리 | 페이지가 Buffer Pool에 있는지 관리 |
| Buffer Pool | RAM | 읽어온 페이지 보관 |
| OS File | 디스크 | 테이블 데이터 원본 |

| 메서드 | 부르는 쪽 → 받는 쪽 | 의미 | 불리는 조건 |
|---|---|---|---|
| `getPage()` | HeapFile → BufferManager | 이 페이지가 필요함. 메모리에 있게 보장하고 돌려줌 | 페이지가 필요할 때 항상 |
| `readPage()` | BufferManager → HeapFile | 디스크에서 실제로 읽음 | Buffer Pool에 없을 때만 |
| `writePage()` | BufferManager → HeapFile | 디스크에 실제로 씀 | |

정확한 파라미터와 실패 시 반환값은 슬라이드에 없다. 언제 디스크에 갈지는 BufferManager가 정하고, 파일 형식을 알고 실제로 읽는 일은 HeapFile이 한다.

처리 순서:

```
1. HeapFile: 페이지 P가 필요
2. HeapFile → BufferManager: getPage(P)
3. BufferManager: P가 Buffer Pool에 있는지 확인
     ├─ 있음 → 4로
     └─ 없음 → readPage(P) → Pool에 저장 → 4로
4. BufferManager → HeapFile: P 반환
5. HeapFile: P의 튜플을 하나씩 SeqScan에 전달
```

Buffer Pool의 상태 규칙:
- 한 번 올라온 페이지는 내보낼 때까지 남는다.
- eviction은 빈 frame이 없을 때 한다.
- 스캔이 끝났다고 Pool이 비워지지 않는다.
- 테이블 S, T 등의 HeapFile도 전부 같은 Buffer Pool을 쓴다. DB 전체에 캐시가 하나다 *(p.44)*.

### 확인 문제

Q. Pool이 비어 있고 frame이 충분할 때, 3페이지 테이블 R을 두 번 SeqScan하면?

| 스캔 | `getPage()` | `readPage()` |
|---|---|---|
| 1번째 | 3 | 3 |
| 2번째 | 3 | 0 |

요청 횟수는 그대로인데 디스크 I/O만 사라진다. 이게 Buffer Manager가 있는 이유다.

## 5. 저장 매체와 저장 계층 *(p.48~52)*

### Disk *(p.49)*

대부분의 DB는 원래 자기 디스크(magnetic disk)를 전제로 설계됐다. "기계적 시대착오물"이지만, 그때의 설계 아이디어가 SSD에도 그대로 적용된다.

**디스크 접근 모델**: 디스크 데이터는 포인터로 직접 접근할 수 없고, 페이지 단위 전송 API로만 접근한다.
- **READ**: 페이지를 디스크 → RAM
- **WRITE**: 페이지를 RAM → 디스크
- 둘 다 매우 느려서 신중히 계획해야 한다.
- 명시적 API라 C에서 보는 식의 포인터 오류가 줄어드는 장점도 있다.

### 가격 *(p.50, 2018년 $1000 기준)*

| 매체 | 용량 |
|---|---|
| Magnetic Disk | 약 40TB |
| SSD | 약 2.3TB |
| RAM | 80GB |

### Storage Hierarchy *(p.51)*

**저장 계층**: 빠르고 작은 것부터 느리고 큰 것까지 저장 장치를 층으로 배치한 구조.

```
Registers      빠름, 작음
L1 Cache         ▲
L2 Cache         │
RAM            현재 쓰는 데이터
SSD            배치 환경에 따라 다름
Disk           DB 본체, 백업/로그
               느림, 큼
```

### 지연 시간 *(p.52)*

| 접근 | 지연 |
|---|---|
| L1 cache 참조 | 0.5 ns |
| L2 cache 참조 | 7 ns |
| Main memory 참조 | 100 ns |
| SSD에서 1MB 순차 읽기 | 1 ms |
| Disk에서 1MB 순차 읽기 | 20 ms |

위 세 줄은 참조 한 번, 아래 두 줄은 1MB 읽기라 바로 나눠 비교하면 안 된다.

Q. 1GB(= 1000MB)를 순차로 읽으면?
A. SSD 1초, Disk 20초. 20배 차이.

## 6. 디스크 구조 *(p.53~67)*

**Disk drive**: 회전하는 원판 위의 데이터를, 움직이는 head로 읽고 쓰는 기계 장치.

### 용어 *(p.53~64)*

| 용어 | 뜻 |
|---|---|
| Platter | 회전하는 원판. 윗면·아랫면 |
| Surface | platter의 한 면 |
| Spindle | platter를 돌리는 중심축 |
| Track | surface 위의 동심원 하나 |
| Sector | track을 나눈 조각. 사이에 gap |
| Cylinder | 모든 surface에서 같은 반지름에 있는 track들의 묶음 |
| Head | 읽기/쓰기 장치 |
| Arm / Actuator | head를 안팎으로 옮기는 팔과 구동부 |

```
        spindle
           │
   ════════╪════════ ←head  platter 0
           │                (위·아래 2면)
   ════════╪════════ ←head  platter 1
           │
 포함 관계: platter > surface > track > sector
```

### 동작 *(p.53~58, p.65~67)*

- platter는 고정된 속도로 계속 회전한다 (예: 15000 RPM).
- head는 arm 끝에 달려 surface 위를 얇은 공기층을 두고 떠 있다.
- arm이 반지름 방향으로 움직여 원하는 track 위로 간다.
- head들은 다 같이 움직인다.
- 한 번에 head 하나만 읽기/쓰기를 한다.
- Block(page) 크기는 (고정된) sector 크기의 배수다 *(p.58)*.

### 드라이브 내부 *(p.59~60)*

기계 부품 외에 전자부가 있고 사실상 작은 컴퓨터다: 제어 프로세서, 캐시 메모리, Control ASIC, 디스크·모터 연결부, 외부 인터페이스.

### 제품 예: Seagate Barracuda XT 3TB *(p.61)*

| 항목 | 값 |
|---|---|
| Interface | SATA 6Gb/s |
| 최대 지속 전송률 | 149MB/s |
| Cache | 64MB |
| Spindle speed | 7200 RPM |
| 평균 latency | 4.16ms |
| Heads / Disks | 10 / 5 |
| Sector 크기 | 512 bytes |
| 연간 고장률(AFR) | 0.34% |
| MTBF | 750,000시간 |

그 밖: load/unload 300K회, 읽기 오류 최대 10^14비트당 1회, 보증 5년, 전력 약 0.55W(대기)~9.23W(동작), 3.5인치.

### 확인 문제

Q. platter 3장, 모든 면 사용. cylinder 하나는 track 몇 개? 같은 cylinder의 다른 track을 읽을 때 arm을 움직여야 하나?
A. 6개. 안 움직인다. surface마다 head가 있고 다 같이 움직이므로 이미 모든 head가 같은 반지름 위에 있다. 어느 head를 켤지만 바꾸면 된다. 회전은 같은 track 안에서 원하는 sector를 head 밑으로 데려오는 역할이다.

## 7. 디스크 접근 시간 *(p.68~79)*

### sector 하나를 읽는 과정 *(p.68~76)*

원판은 반시계 방향으로 돌고, 파란 sector를 읽은 뒤 빨간 sector 요청이 들어온다.

```
파란 sector 읽기 완료
   ↓
① Seek: 빨간 sector의 track으로 arm 이동
   ↓
② Rotational latency: 빨간 sector가 올 때까지 대기
   ↓
③ Data transfer: 지나가는 동안 읽기
```

**디스크 접근 시간**: seek time + rotational latency + transfer time.

| 요소 | 뜻 | p.77 값 | p.78 값 |
|---|---|---|---|
| Seek | head를 목표 cylinder로 이동 | 평균 2~3ms | 보통 3~5ms |
| Rotation | 목표 sector가 head 밑에 올 때까지 대기 | 0~4ms (15000 RPM) | RPM으로 계산 |
| Transfer | 실제로 비트를 읽음 | 64KB당 약 0.25ms | RPM과 track당 sector 수로 계산 |

I/O 비용을 낮추는 핵심은 seek와 rotational delay를 줄이는 것이다 *(p.77)*.

### 계산 예제 *(p.79)*

7,200 RPM, 평균 seek 5ms, track당 평균 sector 1,000개.

| 항목 | 공식 | 값 |
|---|---|---|
| 한 바퀴 | 60초 / RPM | 1/120초 ≈ 8.33ms |
| Seek | 주어짐 | 5ms |
| Rotation | 한 바퀴 × 1/2 | ≈ 4.17ms |
| Transfer | 한 바퀴 / (track당 sector 수) | ≈ 0.008ms |
| 합 | seek + rotation + transfer | ≈ 9.18ms |

rotation이 반 바퀴인 이유: 대기 시간이 0~1바퀴 사이에 고르게 나올 수 있어 평균이 0.5바퀴다.

슬라이드 주의점:
- rotation을 4ms로 써서 합이 9.008ms다. 7,200 RPM의 반 바퀴는 정확히는 약 4.17ms.
- transfer 식에 `1/400`이라 적혀 있는데 주어진 값은 1,000이다. 결과 0.008ms는 1,000으로 계산한 것과 맞는다.

### p.78의 다른 예 (10,000 RPM, track당 1,000 sector)

- rotation 3ms, transfer 0.006ms
- 512 bytes sector 기준 전송률 약 85MB/s

### 결론 *(p.79)*

- 접근 시간은 seek와 rotation이 지배한다.
- sector의 첫 비트가 가장 비싸고 나머지는 거의 공짜다.
- SRAM은 doubleword당 약 4ns, DRAM은 약 60ns. 디스크에서 word 하나를 꺼내는 건 DRAM보다 약 10만 배 걸린다.
- 시험 대비: 연속인지 랜덤인지 먼저 보고, seek·rotation을 몇 번 내는지 센다.

## 8. 블록 배열, 용량, I/O 버스 *(p.80~89)*

### OS가 보는 디스크 *(p.80)*

OS에게 디스크는 번호 붙은 블록의 배열이다 (SCSI, IDE/ATA 프로토콜).

```
[0][1][2][3][4] ... [N-1]
블록 수 = 장치 용량 / 블록 크기
```

- 일반적인 logical block 크기: 512 bytes
- 요청에 담기는 것: R/W, block 번호, block 개수, 메모리 source/destination

### LBN *(p.81, p.84)*

**LBN(Logical Block Number)**: 물리적 sector에 순서대로 붙인 논리 블록 번호.

```
바깥 track   :  0 ~ 11
   ↓            12 ~ 23
   ↓            24 ~ 35
안쪽 track   : 36 ~ 47
```

연속 번호는 같은 track에서 이어지고, track이 끝나면 인접 track으로 넘어간다.

### 용량 *(p.82~83)*

**Capacity**: 저장할 수 있는 최대 비트 수. 제조사는 1GB = 10^9 bytes로 표기한다 (슬라이드는 기만 광고라며 소송 중이라고 적음).

| 밀도 | 뜻 |
|---|---|
| Recording density (bits/in) | track 1인치에 담는 비트 수 |
| Track density (tracks/in) | 반지름 1인치에 넣는 track 수 |
| Areal density (bits/in²) | 위 둘의 곱 |

```
Capacity = bytes/sector × sectors/track
         × tracks/surface
         × surfaces/platter × platters/disk
```

슬라이드 계산식에는 tracks 자리에 20,000이 아니라 80,000이 들어가 409.6GB로 나온다. 문제 조건과 안 맞으므로 풀 때는 20,000을 쓴다.

### 디스크에서 읽는 과정 *(p.85~89)*

```
CPU ── system bus ── I/O bridge ── memory bus ── Main memory
                         │
                      I/O bus
          ┌──────────┬───┴──────┬───────────┐
       USB ctrl   graphics   disk ctrl   확장 슬롯
     (키보드,마우스) (모니터)    (disk)    (network 등)
```

CPU chip 안에는 register file, ALU, bus interface가 있다.

1. CPU → disk controller: port에 READ 명령, LBN, 블록 수, 목적지 메모리 주소를 씀
2. Disk controller → main memory: sector를 읽어 DMA로 전송
3. Disk controller → CPU: 전송이 끝나면 interrupt로 알림

**DMA(Direct Memory Access)**: 장치가 CPU를 거치지 않고 메모리와 직접 데이터를 주고받는 방식.
**Interrupt**: 장치가 CPU의 interrupt 핀에 신호를 줘 일이 끝났다고 알리는 것.

Q. DMA를 쓰면 CPU는 뭘 할 수 있고, interrupt는 왜 필요한가?
A. 기다리는 동안 다른 일을 할 수 있다. 다른 일을 하느라 전송이 끝났는지 모르므로 장치가 interrupt로 알려줘야 한다.

## 9. Flash(SSD)와 저장 트렌드 *(p.90~98)*

### Flash의 특성 *(p.90)*

**Flash(NAND SSD)**: 기계 부품 없이 전자적으로 저장하되, 읽기보다 쓰기에 제약이 큰 저장 장치.

- 읽기 단위는 작고(4~8K), 쓰기 단위는 크다(1~2MB).
- 2,000~3,000번 erase하면 고장 → 쓰는 위치를 계속 옮김 (**wear leveling**)
- **Write amplification**: 큰 단위로 써야 해서 wear 관리와 garbage collection을 위한 재배치 때문에 요청보다 많이 쓰게 되는 현상

### 성능 *(p.91~92)*

| 항목 | 읽기 | 쓰기 |
|---|---|---|
| 단일 접근 시간 | 0.03ms | 0.03ms |
| 4KB random | 약 500MB/s | 약 120MB/s |
| Sequential | 약 525MB/s | 약 480MB/s |

64K 읽기는 0.48ms. 읽기는 빠르고 예측 가능하지만 쓰기는 특히 random에서 느리다.

### SSD vs HDD *(p.93~94)*

- 이상적인 HDD 대비 대역폭 1~10배 (이상적인 HDD 수치는 실제론 내기 어려움)
- 비순차 읽기에서는 10~100배
- Locality는 둘 다 중요
    - HDD: 먼 블록은 seek/rotation 지연
    - SSD: 먼 블록 2개를 쓰면 큰 쓰기 단위 여러 개를 건드릴 수 있음 (고급 제품은 개선 중)
- $당 용량은 디스크가 약 10배

### 트렌드 *(p.95~98)*

- 중요한 DB 중 크지 않은 것도 많다: 일별 날씨(1929~2009), US Census, 2009 영어 Wikipedia 모두 수백 GB 이하
- 동시에 데이터는 무어의 법칙보다 빨리 증가한다: Boeing 787은 비행당 0.5TB, Walmart는 시간당 100만 트랜잭션에 2.5PB data warehouse

| 규모 | 상황 |
|---|---|
| 매우 큰 DB | 전통적. cost/MB는 디스크가 압도적, SSD는 성능과 편차 개선 |
| 작은 DB | 빠르게 변화. 저가 영역은 flash 승, 상당수는 RAM에 들어감 |

disk, flash, RAM의 역할 분담은 아직 논쟁 중이고, 대규모에서는 당분간 자기 디스크를 계속 고려하게 된다.

Q. SSD는 random 읽기와 sequential 읽기가 비슷한데 쓰기는 왜 크게 벌어지나?
A. 큰 단위로 써야 하기 때문. random 쓰기는 4KB짜리가 여기저기 흩어져 그때마다 큰 쓰기 단위를 건드리고 재배치까지 해야 한다 (write amplification). sequential 쓰기는 큰 단위 하나를 꽉 채워 한 번에 처리한다.

## 10. Disk Space Management *(p.99~115)*

**Disk Space Management**: 페이지를 디스크 위치에 매핑하고 읽기/쓰기를 담당하는 DBMS의 최하위 계층.

### 전제 *(p.100~101)*

DBMS는 대부분 디스크나 SSD에 저장한다. 디스크는 느리고, SSD는 더 빠르지만 메모리보다 느리고 쓰기가 비싸다.

- 크고 연속된 덩어리로 읽고 쓴다.
- "다음" 블록이 가장 빠르다.
- 한 번 갈 때 데이터를 최대한 많이 써서 seek(HDD), 쓰기(SSD) 비용을 amortize(여러 데이터에 나눠 부담)한다. "명왕성까지 갈 거면 우주선을 꽉 채워라"
- 미래 예측: 인기 블록 caching, 곧 쓸 블록 pre-fetch, 순차 블록 쓰기 buffering

### 용어 *(p.102)*

- **Block**: 디스크 read/write의 전송 단위. 요즘은 64~128KB가 적당, 교재는 4KB
- **Page**: 보통 block의 동의어 (어떤 책은 RAM 쪽 블록 크기 덩어리를 뜻함)
- 이 강의에서는 block = page

### 'Next' block *(p.103)*

**Next block**: 지금 블록 다음에 가장 싸게 읽을 수 있는 블록.

```
1순위  같은 track의 이어지는 블록
2순위  같은 cylinder의 블록
3순위  인접 cylinder의 블록
```

파일의 페이지를 이 순서로 놓으면 seek와 rotational delay가 최소가 되고, 순차 스캔 때 여러 블록을 한꺼번에 pre-fetch해 큰 단위로 읽을 수 있다.

Q. 같은 cylinder가 인접 cylinder보다 앞 순위인 이유는?
A. arm을 그대로 두고 head만 바꾸면 되므로 seek가 0이다. arm을 움직이는 비용은 크다.

### 이 계층의 일 *(p.104~105)*

| 목적 | 상위 계층이 요청하는 것 |
|---|---|
| 페이지 → 디스크 위치 매핑 | 페이지 read / write |
| 디스크 → 메모리 로드 | 논리 페이지 allocate / de-allocate |
| 디스크에 저장하고 쓰기 보장 | |

물리적 세부사항은 숨기되, 위 계층은 "Next page는 빠르다"고 믿고 설계할 수 있어야 한다. 그래서 연속 페이지 요청은 디스크에도 순차 저장돼 있는 게 가장 좋다.

### 파일 저장 전략 *(p.106)*

| 방식 | 내용 |
|---|---|
| Segment | 연속된 n바이트를 통째로 할당 |
| Paging | k바이트 블록 ⌈n/k⌉개로 나눠 할당 |

segment 방식은 파일이 커지면 디스크에서 옮겨야 해서 비싸고 external fragmentation이 생긴다. 그래서 모든 파일 시스템은 파일을 고정 크기 블록으로 자르고, 블록들이 인접할 필요는 없게 한다.

### 블록 크기의 trade-off *(p.107~108)*

| 블록 크기 | 얻는 것 | 잃는 것 |
|---|---|---|
| 크게 | 전송률(시간 효율) ↑ | 공간 효율 ↓ (internal fragmentation) |
| 작게 | 공간 효율 ↑ | 전송률 ↓ |

일반적인 크기: 512B, 1KB(UNIX), 4KB(Linux 3.x~5.x).

p.108 그래프 (모든 파일이 2KB라고 가정):

```
블록 크기    공간 활용도   data rate
~2K          약 100%       블록이 커질수록
4K           약 50%        계속 증가
8K           약 25%        (16K에서
16K          약 12%         약 1000KB/s)
```

### 계산 예시 *(p.109)*

track당 131,072 bytes, 회전 시간 8.33ms, 평균 seek 10ms. k바이트 블록 하나를 읽는 시간:

```
시간 = seek + 회전/2 + (k / 131072) × 회전
     = 10 + 4.165 + (k / 131072) × 8.33

k = 1024 (1KB)이면
     = 14.165 + 0.065
     = 약 14.23ms
```

**Disk space efficiency**: 블록 중 실제 데이터가 차지하는 비율. 모든 파일이 1KB라고 가정할 때, 평균적으로 마지막 블록의 절반이 빈다는 관찰이 덧붙어 있다.

Q. 블록을 1KB → 64KB로 키우면 읽는 시간도 64배가 되나?
A. 아니다. transfer 시간은 64배가 되지만 seek와 회전이 커서 전체는 약 1.3배만 늘어난다.

| 블록 | seek + 회전/2 | transfer | 합 |
|---|---|---|---|
| 1KB | 14.165ms | 0.065ms | 14.23ms |
| 64KB | 14.165ms | 4.165ms | 18.33ms |

데이터는 64배이므로 전송률은 약 50배 좋아진다.

### 빈 블록 추적 *(p.110~111)*

**Linked list**: 디스크 블록에 빈 블록 번호 목록을 담고 그 블록들을 연결.

```
1KB 블록, 32-bit 블록 번호
→ 1024 × 8 / 32 = 256칸
→ 빈 블록 번호 255개 + next 포인터 1개

[16 | 255개 번호] → [17 | …] → [18 | …]
```

**Bitmap**: 블록마다 1비트. 슬라이드 기준 빈 블록 = 1, 할당 = 0. n블록이면 n비트.

16GB 디스크, 1KB 블록 (블록 2^24개):

| 방식 | 필요한 블록 수 |
|---|---|
| Bitmap | 2^24비트 → 2,048블록 |
| Linked list | 2^24 / 255 → 65,793블록 |

linked list의 블록들은 디스크가 차면서 해제될 수 있다. bitmap이 메모리에 다 올라간다면 보통 bitmap이 낫다.

Q. linked list가 오히려 공간을 덜 쓰는 경우는?
A. 빈 블록이 많지 않을 때. bitmap 크기는 전체 블록 수에, linked list 크기는 빈 블록 수에 비례한다. 위 예에서는 빈 블록이 약 52만 개(2,048 × 255) 밑, 전체의 약 3% 이하일 때다.

### 파일 시스템 레이아웃 예 *(p.112)*

```
디스크: [MBR][Partition table][partition]...

partition:
[Boot block][Super block]
[Free space mgmt][I-nodes]
[Root dir][Files and directories]
```

### DBMS의 구현 방안 *(p.113~115)*

| 방안 | 장점 | 단점/조건 |
|---|---|---|
| 장치와 직접 통신 | 장치를 잘 알면 매우 빠름 | 장치가 바뀌면 문제 |
| 파일 시스템 위에서 실행 | FS가 순차 접근에 맞게 배치를 최적화해줌 | 큰 파일의 순차·근접 접근이 빠르다고 가정 |

두 번째 방안은 빈 디스크에 큰 "연속" 파일 하나를 잡으면 대체로 원하는 배치를 얻는다. DBMS의 "파일" 하나는 여러 디스크·머신의 여러 FS 파일에 걸칠 수 있다 *(p.115)*.

```
Disk Space Mgmt: "Page 4, Page 5 줘"

Big File 1: Page 1~3  (File System A)
Big File 2: Page 4~6  (File System B)
Big File 3: Page 7~9  (File System C)
```

위에서는 연속된 페이지로 보이지만 실제로는 나뉘어 저장된다.

## 11. 요약 *(p.116~118)*

**Disk Space Management** *(p.116)*
- 장치에 페이지를 read/write하는 API 제공
- Page: 디스크 바이트를 블록 단위로 조직한 것
- "next" locality 제공, 파일 시스템·장치 세부사항 추상화

**Disks and Files** *(p.117)*
- HDD의 기본 동작 방식, SSD의 write amplification
- 가까운(near) 페이지 개념이 접근 비용을 좌우
- Random vs sequential 접근은 약 10배
- Disk, RAM, register의 차이는 엄청나다: 명왕성 vs 새크라멘토 vs 네 머릿속

**Files** *(p.118)*
- DB 파일은 보통 FS 파일 위에 저장
- Disk space manager가 페이지를 로드·저장하고, 블록 수준에서 다루며, 장치와 FS를 추상화해 빠른 "next"를 제공

## Self-study

1. logical plan 하나에서 physical plan이 여러 개 나올 수 있을까? 된다면 수업 예제(`Supplier`, `Supplies`)로 다른 physical plan 하나를 말해봐.
2. 7,200 RPM, 평균 seek 5ms, track당 sector 1,000개인 디스크에서 sector 10개를 읽을 때 각각 대략 몇 ms?
    - (a) 10개가 같은 track에 연속으로 있을 때
    - (b) 10개가 디스크 여기저기 랜덤하게 흩어져 있을 때
3. 512 bytes/sector, 평균 1,000 sectors/track, 20,000 tracks/surface, 2 surfaces/platter, 5 platters/disk인 디스크의 용량은 몇 GB?
4. 쿼리 하나가 실행될 때, SQL에서 디스크까지 어떤 순서로 내려가?
5. 디스크 접근 시간의 세 요소는 뭐고, 그중 뭐가 지배적이야?
6. 그래서 DBMS는 페이지를 어떻게 배치하고, 어떻게 읽으려고 해?
