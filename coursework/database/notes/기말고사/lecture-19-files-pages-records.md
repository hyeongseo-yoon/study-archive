# Lecture 19: Files, Pages, Records

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

*Database Systems & its Applications — Data Representations: Files, Pages, Records (Part 3 of Chapter 9)*

아래 `p.N`은 PDF 페이지 순서 기준(슬라이드에 쪽번호가 인쇄돼 있지 않음).
구성: **① 개요(Record → Page → File 표현) → ② 설계 출발점: 페이지 단위 → ③ DB File과 Heap File(List vs Page Directory) → ④ Page Layout(고정 길이 Packed/Unpacked, 가변 길이 Slotted Page) → ⑤ Record Format(고정/가변 길이, Record header, LOB) → ⑥ 삽입·삭제·수정과 Overflow page → ⑦ 엔진 구성요소와 Heap File Access Method, Buffer Manager → ⑧ Column Store → ⑨ System Catalog → ⑩ 요약**

## 1. 개요: 데이터 표현 계층 *(p.2~6)*

### Storing Data: Files / File Representations *(p.2~3)*
- 섹션 표지

### Overview: Representations *(p.4)*
- **Record**: `Bob | Harmon | M | 32 | 400` (Varchar, Varchar, Char, Int, Int)
- **Byte Representation of Record**: `Header | M | 32 | 94703 | Bob | Harmon` 처럼 헤더 + 바이트 배열로 표현
- **Slotted Page**: Page Header + 레코드들
- **File**: Page 1 ~ Page 6의 모음
- 테이블 예시

| SSN | Last Name | First Name | Age | Salary |
|---|---|---|---|---|
| 123 | Adams | Elmo | 31 | $400 |
| 443 | Grouch | Oscar | 32 | $300 |
| 244 | Oz | Bert | 55 | $140 |
| 134 | Sanders | Ernie | 55 | $400 |

### Overview: Files of Pages of Records *(p.5)*
- 테이블은 **논리적 파일(logical file)**로 저장됨
  - 파일은 **페이지**들로 구성
  - 페이지는 **레코드**들의 모음을 담음
- 페이지 관리 주체
  - **디스크 위**: Disk Space Manager — 물리 디스크/파일에 페이지를 읽고 씀
  - **메모리 안**: Buffer Manager — DBMS의 상위 계층은 **메모리에서만** 동작

### Query Execution In SimpleDB *(p.6)*
- SeqScan → `hf.next()` → HeapFile for R → `bp.getPage()` → **Buffer Pool Manager** → `hf.readPage()` → 디스크의 OS 파일
- Iterator interface: `open()`, `next()`, `close()`
- HeapFile은 디스크에서 페이지를 읽고/씀
- 데이터베이스 전체가 Buffer Pool의 **단일 캐시를 공유**(HeapFile for S, T, …, N — 다른 relation들의 heap file)

## 2. 설계 출발점 *(p.7~10)*

### Today: Starting at the Bottom *(p.7)*
- 트윗을 저장하는 relation: `Tweets(tid, user, time, content)`
- 이걸 디스크에 어떻게 저장할까?

### Design Exercise *(p.8)*
- 설계 선택 하나: **relation마다 OS 파일 하나**
  - 항상 그래야 하는 건 아님 (예: **SQLite는 DB 전체를 파일 하나**에 저장)
  - DBMS가 디스크 드라이브를 직접 쓸 수도 있음
- OS 파일이 제공하는 API
  - 특정 위치로 **Seek**(또는 B 바이트 "skip")
  - B 바이트 **Read/Write**
- 그림: Tuple → Seek → Read… **그런데 얼마나 읽어야 하나?**

### First Principle: Work with Pages *(p.9)*
- 디스크 읽기/쓰기
  - **Seek은 오래 걸림**
  - **순차 읽기는 빠름**
- 해결책: **페이지 단위로 데이터를 읽고 씀**
  - 전통적으로 페이지 하나 = 디스크 블록 하나
- Buffer Manager를 단순하게 하려면 **같은 크기의 객체들**을 캐시하고 싶음
- 그림: Page 0, Page 1, Page 2, Page 3 … (빈 공간 포함)

### Continuing our Design *(p.10)*
- 핵심 질문
  - 페이지들을 **파일로 어떻게 조직**하나?
  - **페이지 안의 데이터**를 어떻게 조직하나?
- 먼저 모든 튜플이 같은 크기라고 가정: `Tweets(tid int, user char(10), time int, content char(140))`
  - 과제에서는 INT를 4바이트로 가정

## 3. Database Files *(p.11~18)*

### Files of Pages of Records *(p.12)*
- **DB FILE**: 페이지들의 모음이고, 각 페이지는 레코드들의 모음을 담음
- DBMS 상위 계층을 위한 API
  - 레코드 **삽입/삭제/수정**
  - **record id**로 특정 레코드 가져오기
    - **Record id**: (pageID, 페이지 내 위치) 쌍을 인코딩한 포인터
  - 모든 레코드 **스캔**
    - 가져올 레코드에 조건을 걸 수도 있음
- 여러 OS 파일, 심지어 여러 머신에 걸칠 수 있음
  - 또는 "raw" 디스크 장치

### Many DB File Structures *(p.13)*
- **Unordered Heap Files**: 레코드가 페이지들에 임의로 배치
- **Clustered Heap Files**: 레코드와 페이지가 그룹으로 묶임
- **Sorted Files**: 페이지와 레코드가 정렬된 순서
- **Index Files**: B+ Tree, Linear Hashing, …
  - 레코드를 직접 담거나 다른 파일의 레코드를 가리킬 수 있음

### Unordered Heap Files *(p.14)*
- 특별한 순서 없는 레코드들의 모음
  - **"heap" 자료구조와 혼동 금지**
- 파일이 줄어들거나 커지면 페이지를 할당/해제
- 레코드 단위 연산을 지원하려면 다음을 추적해야 함
  - 파일의 **페이지들**
  - 페이지의 **빈 공간(free space)**
  - 페이지 안의 **레코드들**

### Heap File Implemented as List *(p.15~16)*
- *(p.15)* 페이지들의 시퀀스 (SimpleDB의 구현)
  - 어떤 페이지는 공간이 있고 어떤 페이지는 꽉 참
  - 공간이 더 필요하면 끝에 페이지 추가
  - 작은 파일엔 잘 동작
  - 하지만 **빈 공간을 찾으려면 파일을 스캔해야 함**
- *(p.16)* Linked list 구조
  - **Header page ID와 Heap file 이름**은 다른 곳(**Database catalog**)에 저장
  - 각 페이지는 **포인터 2개 + 빈 공간 + 데이터**를 가짐
  - Header Page에서 두 리스트로 연결: **Full Pages** 리스트, **Pages with Free Space** 리스트
  - 뭐가 문제? → 20바이트 레코드가 들어갈 공간이 있는 페이지를 어떻게 찾나? (리스트를 따라가며 페이지를 하나씩 읽어야 함)

### Better: Use a Page Directory *(p.17)*
- Header Page(DIRECTORY)가 Data Page 1 ~ N을 가리킴
- Directory 엔트리는 **참조하는 페이지의 #free bytes** 포함
- Header page는 자주 접근됨 → **캐시에 있을 가능성 높음**
- 레코드가 들어갈 페이지를 찾는 데 linked list보다 **훨씬 적은 페이지 로드**
  - 이유: **header page 하나만 읽어도 여러 페이지의 빈 공간을 알 수 있음**
- Page directory를 더 최적화할 수도 있음
  - 하지만 수확 체감(diminishing returns)?

### Summary *(p.18)*
- 테이블은 **페이지들의 모음인 파일**로 인코딩됨 (SSN 테이블 → File의 Page 1~6)

## 4. Page Layout *(p.19~46)*

### Page Basics: The Header *(p.20)*
- Header에 들어갈 수 있는 것
  - 레코드 개수
  - 빈 공간
  - next/last 포인터 (있을 수도)
  - Bitmap, Slot Table

### Things to Address *(p.21)*
- 레코드 길이? **고정(Fixed)** 또는 **가변(Variable)**
- record id로 레코드 찾기?
  - Record id = (Page, 페이지 내 위치)
- 레코드 추가/삭제는 어떻게?

### Options for Page Layouts *(p.22)*
- 다음에 따라 달라짐
  - **레코드 길이** (fixed or variable)
  - **페이지 packing** (packed or unpacked)

### Indexes: Sneak Preview *(p.23)*
- Heap file로 레코드를 가져오는 방법
  - **record id**(page id + offset) 지정
  - 모든 레코드 **순차 스캔**
- 값으로 가져오고 싶음, 예:
  - "CS" 학과 학생 전부 찾기
  - "GPA" > 3 AND "blue hair"인 학생 전부 찾기
- **Indexes**: 값 기반 쿼리를 효율적으로 처리하기 위한 파일 구조

### A Note On Imagery *(p.24)*
- 데이터는 **선형 순서**로 저장됨
  - 위치당 1바이트
  - 메모리 주소도, 디스크 주소도 순서가 있음
- 화면에 잘 안 맞으니 선형 순서를 **사각형으로 "감아서(wrap around)"** 그림

### Fixed Length Records, Packed *(p.25~28)*
- 레코드를 **빽빽하게(densely)** 채움
- Record id = (pageId, "페이지 내 위치")?
  - → **(pageId, 페이지 내 레코드 번호)**
  - 레코드 크기가 고정이므로 **페이지 시작으로부터의 offset을 계산으로 알 수 있음**
- **추가는 쉬움**: 그냥 끝에 append
- **삭제는?**
  - *(p.26~27)* 예: Record id (Page 2, Record 4)를 삭제 → 그 자리에 빈칸이 생김
  - *(p.28)* Packed를 유지하려면 **재배치(re-arrange)**해야 함 → 뒤의 레코드가 당겨지면서 원래 Record 5였던 것이 (Page 2, Record 3)…처럼 번호가 바뀜
  - **Record Id 포인터들을 갱신해야 함**
    - 그 포인터가 **다른 파일**에 있다면 비용이 클 수 있음

### Fixed Length Records: Unpacked *(p.29~30)*
- Page Header에 **Bitmap**: 각 비트가 "slot"에 레코드가 있는지 표시
- **Record id**: 페이지 내 레코드 번호(슬롯 번호)
- **Insert**: 첫 번째 빈 슬롯을 찾음
- **Delete**: 비트를 clear
- *(p.30)* (Page 2, Record 4) 삭제 시 해당 비트만 꺼지고 다른 레코드는 움직이지 않음 → 다른 record id 그대로

### Variable Length Records *(p.31)*
- 각 레코드가 **어디서 시작하는지** 어떻게 알지?
- 레코드를 추가/삭제하면 어떻게 되나?

### First: Relocate metadata to footer *(p.32)*
- 메타데이터를 페이지 **끝(footer)**으로 옮김 — 왜 편한지 곧 나옴

### Slotted Page *(p.33)*
- Footer에 **slot directory** 도입
  - **빈 공간을 가리키는 포인터**(free space pointer)
  - 각 레코드의 **길이 + 시작 위치 포인터**
    - **역순(reverse order)**으로 배치
- **Record ID = slot table 안의 위치**
  - **오른쪽부터** 셈
- 그림: Footer의 slot directory `18 | 12 | 32 | 24 | 16 | ○(free space ptr)`, Record Id (Page 2, Record 4)
- 삭제는? 예: 페이지의 4번째 레코드

### Slotted Page: Delete Record *(p.34)*
- (Page 2, Record 4) 삭제: **4번째 slot directory 포인터를 null로** 설정
  - **다른 레코드를 가리키는 포인터에 영향 없음**
- slot directory: `18 | (빈칸) | 32 | 24 | 16`

### Slotted Page: Insert Record *(p.35~40)*
- *(p.36)* 페이지의 **빈 공간에 레코드를 배치**
- *(p.37)* slot directory의 **다음 빈 슬롯에 pointer/length 쌍 생성** → `18 | 42 | 32 | 24 | 16` (null이던 4번 슬롯 재사용)
- *(p.38)* **free space pointer 갱신**
- *(p.39)* **Fragmentation?** — 삭제로 생긴 구멍들이 흩어져 있음
- *(p.40)* → **페이지 안의 데이터를 재조직(reorganize)!**

### Slotted Page: Leading Questions *(p.41)*
- 페이지 내 데이터 재조직
  - 안전한가?
    - **안전함. record id가 바뀌지 않기 때문** (slot 번호는 그대로, slot 안의 포인터만 갱신)
- 언제 재조직하나?
  - **삭제할 때마다** 재조직할 수도 있고
  - **단편화 때문에 레코드 추가가 막힐 때까지 기다렸다가** 재조직할 수도 있음
  - 페이지에 레코드가 더 들어오지 않는다면, **조금 sloppy하게 두는 게 이득**인 경우가 많음
- 슬롯이 더 필요하면? → 다음 슬라이드

### Slotted Page: Growing Slots *(p.42~44)*
- slot directory의 **슬롯 개수를 추적** (빈 슬롯이든 찬 슬롯이든)
  - 그림: footer 맨 오른쪽에 슬롯 수 `5`
- **slot directory 확장**
  - **슬롯은 페이지 끝에서 안쪽으로** 자람
  - **레코드는 페이지 시작에서 안쪽으로** 자람
  - 쉬움!
  - 그림: `16 | 18 | 42 | 32 | 24 | 16 | 5` (새 슬롯 추가)
- *(p.44)* **그리고 count 갱신** → `5` → `6`

### Slotted Page: Summary *(p.45~46)*
- *(p.45)* 보통 **Slotted Page**를 씀
  - **가변 길이와 고정 길이 레코드 모두**에 좋음
- 고정 길이 레코드에도 나쁘지 않음. 왜?
  - 재배치(예: 정렬)와 **null 필드 압축(squash)**이 가능
  - 하지만 테이블 전체가 **고정 길이 + non-null** 레코드라면 고정 길이 포맷으로 최적화할 가치가 있을 수 있음
- *(p.46)* 정리 그림 (header 쪽에 slot directory를 둔 버전)
  - Header가 slot directory를 가짐
    - **슬롯 개수**를 추적해야 함
    - **free space pointer (F)**도 추적해야 함
  - 각 슬롯: **<record offset, record length>**
  - **가변 길이 레코드** 처리 가능
  - **RID를 바꾸지 않고** 페이지 안에서 튜플을 옮길 수 있음
  - **RID = (PageID, SlotID)** 조합

## 5. Record Format *(p.47~57)*

### Record Formats *(p.48)*
- 관계형 모델: 테이블의 각 레코드는 **고정된 타입**을 가짐
- **System Catalog가 스키마를 저장**한다고 가정
  - 레코드마다 타입 정보를 저장할 필요 없음 (공간 절약!)
  - Catalog도 그냥 또 하나의 테이블
- 목표
  - 메모리·디스크 포맷 모두에서 레코드가 **compact**해야 함
  - 필드에 **빠르게 접근** (왜?)
- 쉬운 경우: **고정 길이 필드**
- 흥미로운 경우: **가변 길이 필드**

### Record Formats: Fixed Length *(p.49)*
- 파일 안 모든 레코드의 필드 타입이 같음
  - 타입 정보는 system catalog에 따로 저장
- **디스크의 바이트 표현 = 메모리의 표현**
- i번째 필드 찾기?
  - **산술 계산**으로 (빠름)
- Compact한가? (**Null**은?)
- 예: 총 24바이트 레코드

| 필드 | 값 | 타입 | 크기 |
|---|---|---|---|
| 1 | 3 | INTEGER | 4 |
| 2 | 3.142 | DOUBLE | 8 |
| 3 | T | BOOLEAN | 1 |
| 4 | 3 | INTEGER | 4 |
| 5 | HELLO_W | CHARACTER(7) | 7 |

### Record Formats: Variable Length *(p.50~54)*
- 예시 레코드: `Bob | Big, St. | M | 32 | 94703` (VARCHAR, VARCHAR, CHAR, INT, INT)
- *(p.50)* **패딩으로 저장(고정 길이)?** — CHAR(20), CHAR(18), CHAR, INT, INT
  - `Bob`처럼 짧으면 **공간 낭비(Wasted Space)**
  - `Alice | Boulevard of the Allies`처럼 길면 **필드가 충분히 크지 않음(Field Not Big Enough)**
- *(p.51~52)* **구분자 사용(CSV)?** — `Bob , Big, St. , M , 32 , 94703`
  - 문제점
    - 필드에 접근하려면 **스캔이 필요**
    - **텍스트에 쉼표가 들어 있으면?** (예: `Big, St.`)
- *(p.53)* **필드 앞에 길이 정보 저장**
  - 여전히 필드 접근에 스캔 필요
  - 아이디어: **가변 길이 필드를 전부 뒤로 옮겨서** 빠른 접근 가능하게
- *(p.54)* **Record header 도입**
  - `Header | M | 32 | 94703 | Bob | Big, St.` (CHAR, INT, INT, VARCHAR, VARCHAR) — 고정 길이 필드 먼저, 가변 길이 필드는 뒤로, header에 가변 필드 위치(포인터)
  - **직접 접근(direct access)** 가능 & **"escaping" 불필요**. 다른 장점?
    - **Null 필드를 쉽게 처리**
    - **고정 길이 레코드에도 유용**

### Record Formats: Header 그림 *(p.55)*
- 가변 길이 레코드: `[Record header | Field 1 | Field 2 | ... | Field K]`, header의 각 칸이 각 필드 시작 위치를 가리킴
- Remark: **NULL은 공간을 전혀 차지하지 않음** (왜?)
  - header에서 해당 필드의 시작 포인터와 다음 필드의 시작 포인터가 같으면(길이 0) null로 표현할 수 있으므로 필드 데이터 자체는 저장하지 않음

### LOB *(p.56)*
- **Large objects**
  - Binary large object: **BLOB**
  - Character large object: **CLOB**
- 최신 DB 시스템에서 지원
- 예: 이미지, 소리, 텍스트 등
- 저장: **블록들을 모아서(cluster) 저장**하려고 시도

### Summary 2 *(p.57)*
- Record → Byte Representation of Record(`Header | M | 32 | 94703 | Bob | Harmon`) → Slotted Page → File(Page 1~6)

## 6. 수정 연산: 삽입·삭제·갱신 *(p.58~61)*

### Modifications: Insert Tuple *(p.58)*
- **파일이 정렬 안 됨 (= heap file)**
  - 공간이 있는 아무 곳에 추가 (쉬움)
  - 공간이 없으면 페이지 추가
- **파일이 정렬됨**
  - 맞는 페이지에 공간이 있나?
    - Yes: 운 좋음, 거기 저장
  - 이웃 페이지에 공간이 있나?
    - 왼쪽/오른쪽 1~2 페이지를 보고 레코드를 shift
  - 다 실패하면 **overflow page** 생성

### Overflow Pages *(p.59)*
- 그림: Page n-1, Page n, Page n+1 중 Page n에 Overflow 페이지가 매달림
- 시간이 지나면 파일이 **overflow page로 뒤덮이기** 시작 → **재조직할 때**

### Modifications: Deletions *(p.60)*
- 페이지 안에서 **레코드를 shift해서 빈 공간 확보**
  - **slot에 주의**
  - **남은 튜플의 RID는 절대 바뀌면 안 됨**
- overflow page를 없앨 수도 있음

### Modifications: Updates *(p.61)*
- 새 레코드가 이전보다 **짧으면** 쉬움
- **길면** 레코드들을 shift해야 함
  - **overflow page**를 만들어야 할 수도 있음

## 7. 엔진의 나머지와의 상호작용 *(p.62~70)*

### Continuing our Design *(p.62)*
- 튜플을 heap file로 디스크에 저장하는 법은 앎
- 이 파일들이 엔진의 나머지와 어떻게 상호작용하나?

### How Components Fit Together *(p.63)*
- 계층: **Query Processor**(Operators: Sequential Scan 등) → **Access Methods**(HeapFile 등) → **Buffer Manager** → **Storage Manager / Disk Space Mgr** → Data on disk
- **Operator**는 relation을 **레코드들의 모음**으로 봄
- **Access method**는 이 모음을 **어떻게 조직할지**를 신경 씀

### Heap File Access Method API *(p.64)*
- 파일 생성/삭제
- 레코드 삽입
- 주어진 **rid**로 레코드 삭제
  - **rid**: 고유한 튜플 식별자
- 주어진 rid로 레코드 가져오기
  - Sequential scan 연산자에는 필요 없음
  - 하지만 **인덱스와 함께 사용**됨 (다음 강의)
- 파일의 모든 레코드 스캔

### Query Execution *(p.65)*
- 쿼리 플랜 트리, 각 연산자가 자식에게 `next()` 호출
  - π sname — **On the fly**
  - σ sscity='Seattle' ⋀ sstate='WA' ⋀ pno=2 — **On the fly**
  - ⋈ sno = sno — **Nested loop**
  - Suppliers (**File scan**), Supplies (**File scan**)

### Query Execution In SimpleDB *(p.66~67)*
- *(p.66)* SeqScan: 플랜 맨 아래 연산자, `open()` / `next()` 호출
  - SimpleDB에서 SeqScan은 **Catalog에서 HeapFile을 찾음**
  - Heap File Access Method: iterator interface(`open()`, `next()`, `close()`) 제공, 디스크에서 페이지 읽고/쓰는 법을 앎
  - 하지만 **Heap File이 디스크에서 직접 데이터를 읽으면 Buffer Pool에 캐시되지 않음!**
- *(p.67)* 해결: HeapFile → `getPage()` → **Buffer Pool Manager** → `readPage()` → 디스크
  - **모두가 하나의 캐시를 공유**(HeapFile, HeapFile2, HeapFile3, …, HeapFileN — 다른 relation들의 heap file)

### Buffer Manager *(p.68~69)*
- *(p.68)*
  - 페이지를 가져와서 **캐시**
  - **Eviction policy**
    - Random page (SimpleDB에선 OK)
    - Least-recently used (LRU)
    - "clock" 알고리즘
  - **어떤 페이지가 dirty인지 추적**
    - Dirty page: 디스크에 반영되지 않은 변경을 가진 페이지
    - 구현: 각 페이지에 **dirty bit**
- *(p.69)* 그림: 상위 코드(Access methods)의 페이지 요청 → Buffer pool manager → Main memory의 Buffer pool(Disk page / Free frame) ↔ Disk
  - Disk는 블록들의 모음
  - **페이지 1개 = 디스크 블록 1개**

### Pushing Updates to Disk *(p.70)*
- 튜플 **삽입** 시 HeapFile은 페이지에 넣기만 하고 **디스크에 쓰지 않음**
- 튜플 **삭제** 시 HeapFile은 페이지에서 지우기만 하고 **디스크에 쓰지 않음**
- **언제 디스크에 쓸지(그리고 언제 읽을지)는 Buffer Manager가 결정**
- 파일에 **새 페이지를 추가**해야 할 때: HeapFile이 **디스크의 파일에 페이지를 추가한 뒤, Buffer Manager를 통해 읽음**

## 8. Alternate Design: Column Store *(p.71~73)*

### Alternate Design: Column Store *(p.71)*
- Row store: **행이 디스크에 연속 저장** (+ 튜플 헤더)
- Column store: **열이 디스크에 연속 저장** (헤더 불필요)

### Column Store Illustration *(p.72)*
- 같은 데이터(2개 컬럼, 행: A1, A2, A2, A2, B2, B4, C4, C4)
  - Row-based (4 pages): 페이지마다 `(A,1) (A,2)` 처럼 행 단위로 저장
  - Column-based (4 pages): 첫 번째 열 `A A A A B B C C`, 두 번째 열 `1 2 2 2 2 4 4 4`를 각각 연속으로 저장
- C-Store는 **큰 튜플 헤더도 피함**

### Column Store Example *(p.73)*
- Figure 1.1: column-oriented vs row-oriented DB의 물리적 레이아웃 (Sales 테이블: saleid, prodid, date, region)
  - (a) **Column Store with Virtual Ids**: 열마다 따로 저장, id는 위치로 암묵적
  - (b) **Column Store with Explicit Ids**: 열마다 id를 명시적으로 같이 저장
  - (c) **Row Store**: 행 단위 저장
- 출처: *The Design and Implementation of Modern Column-Oriented Database Systems* (Abadi, Boncz, Harizopoulos, Idreos, Madden. Foundations and Trends in Databases, Vol 5, Issue 3, 2012, pp 197-280)

## 9. System Catalogs *(p.74~77)*

### System Catalogs *(p.74~75)*
- **각 relation마다**
  - 이름, 파일 위치, 파일 구조(예: Heap file)
  - 각 attribute의 이름과 타입
  - 각 index의 이름
  - 무결성 제약(integrity constraints)
- **각 index마다**
  - 구조(예: B+ tree)와 search key 필드
- *(p.75)* **각 view마다**
  - view 이름과 정의
- 그 외 통계, 권한(authorization), buffer pool 크기 등
- **Catalog 자체도 relation으로 저장됨!**

### PostgreSQL Information Schema *(p.76)*
- `\d information_schema.columns` 결과: View "information_schema.columns"
  - 컬럼 예: `table_catalog`, `table_schema`, `table_name`, `column_name`, `ordinal_position`, `column_default`, `is_nullable`, `data_type`, `character_maximum_length`, `character_octet_length`, `numeric_precision`, `numeric_precision_radix`, `numeric_scale`, `datetime_precision`, `interval_type`, `interval_precision`, `character_set_catalog`, `character_set_schema`, `character_set_name`, `collation_catalog`, `collation_schema`, `collation_name`, `domain_catalog`, `domain_schema` …
  - 타입: `information_schema.sql_identifier`, `cardinal_number`, `character_data`, `yes_or_no` 등

### sqlite_master *(p.77)*

```sql
sqlite> select * from sqlite_master;
type   name             tbl_name  rootpage  sql
table  Sailors          Sailors   2         CREATE TABLE Sailors (
                                              sid INTEGER,
                                              sname CHAR(20),
                                              rating INTEGER,
                                              age REAL,
                                              PRIMARY KEY (sid))
table  Boats            Boats     3         CREATE TABLE Boats (
                                              bid INTEGER,
                                              bname CHAR (20),
                                              color CHAR(10),
                                              PRIMARY KEY (bid))
table  Reserves         Reserves  4         CREATE TABLE Reserves (
                                              sid INTEGER,
                                              bid INTEGER,
                                              day DATE,
                                              PRIMARY KEY (sid, bid, day),
                                              FOREI...
index  sqlite_autoindex_Reserves  Reserves  5
```

- SQLite는 스키마(테이블·인덱스 정의)를 `sqlite_master`라는 테이블에 저장 → catalog도 relation

## 10. Files: Summary *(p.78)*
- DBMS "File"은 **페이지들**과 **페이지 안의 레코드들**로 구성
  - **Heap file**: 순서 없는 레코드들을 **directory**로 조직
- Page layout
  - **고정 길이**: packed / unpacked
  - **가변 길이 레코드**: **slotted page**, 페이지 내 재조직
- 가변 길이 레코드 포맷
  - **i번째 필드에 직접 접근**, null 값 처리
- **Catalog relation**이 relation, index, view에 대한 정보를 저장

---

## 수업에서 다룬 섹션

1. 데이터 표현 계층 (record, page, file)
2. 설계 출발점: 왜 page 단위인가
3. DB file과 heap file (linked list vs page directory)
4. Page layout (packed, unpacked, slotted page)
5. Record format (고정/가변 길이, record header, LOB)
6. 삽입·삭제·갱신과 overflow page
7. 엔진 계층, heap file access method, buffer manager
8. Column store
9. System catalog
10. 요약
