# Chapter 9: Firewalls and Intrusion Prevention Systems (수업노트)

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

슬라이드 번호는 PDF 페이지 기준(`p.N`).
방화벽은 결국 "패킷 헤더를 보고 통과시킬지 말지 정하는 장치"라서 패킷 헤더와 TCP 동작을 먼저 배우고 시작했다.

## 선수 개념

### A. 계층과 헤더

**계층 모델**: 네트워크 통신을 역할별 층으로 나눈 것. 위층 데이터를 아래층이 자기 헤더로 감싸서 내려보내는 구조.

```
[ Application ]   HTTP, SMTP, FTP ...      ← 실제 데이터 (웹페이지, 메일 내용)
[ Transport   ]   TCP / UDP 헤더 추가       ← "어느 프로그램한테?" (포트 번호)
[ Internet    ]   IP 헤더 추가              ← "어느 컴퓨터한테?" (IP 주소)
[ Network access] 이더넷 헤더 추가          ← "바로 옆 장비 누구한테?" (MAC)
```

실제로 선을 타고 가는 패킷의 모양:

```
| Ethernet 헤더 | IP 헤더 | TCP 헤더 | 애플리케이션 데이터 |
```

택배 비유
- **IP 주소** = 건물 주소 (어느 컴퓨터)
- **포트 번호** = 호수 (그 컴퓨터 안의 어느 프로그램)

방화벽이 보는 헤더 필드

**IP 헤더** (Internet 계층)
| 필드 | 의미 |
|---|---|
| Source IP | 보낸 컴퓨터 주소 |
| Destination IP | 받을 컴퓨터 주소 |
| Protocol | 안에 든 게 TCP인지 UDP인지 ICMP인지 |

**TCP 헤더** (Transport 계층)
| 필드 | 의미 |
|---|---|
| Source Port | 보낸 프로그램의 포트 |
| Destination Port | 받을 프로그램의 포트 |
| Flags | 이 패킷이 연결에서 어떤 역할인지 (SYN, ACK, FIN 등) |

9장의 **패킷 필터 방화벽**은 이 다섯 가지(출발지/목적지 IP, 출발지/목적지 포트, flag)만 보고 판단한다. 데이터 내용은 안 본다.

### B. 포트 번호

**포트 번호**: 한 컴퓨터 안에서 어느 프로세스가 통신하는지 구분하는 16비트 번호(0~65535).

| 구분 | 범위 | 누가 씀 |
|---|---|---|
| **Well-known 포트** | 0~1023 | **서버**. 고정 번호로 열어두고 기다림 |
| **High-numbered 포트** (ephemeral) | 1024~65535 | **클라이언트**. 접속할 때 OS가 임시로 아무 번호나 배정 |

서버는 누구나 찾아올 수 있어야 하니까 번호가 고정돼 있어야 하고, 클라이언트는 답장만 받으면 되니까 아무 번호나 써도 된다.

```
내 PC 192.168.1.100 : 51234   →   네이버 서버 : 80
      (임시 포트, 매번 바뀜)            (고정)
```

| 서비스 | 포트 |
|---|---|
| FTP | 21 (control), 20 (data) |
| SMTP (메일 전송) | 25 |
| HTTP | 80 |
| HTTPS | 443 |

### C. TCP 동작 — 3-way handshake와 flag

**TCP**: 데이터를 보내기 전에 양쪽이 먼저 연결을 맺고, 순서와 도착을 보장해주는 transport 프로토콜.

**3-way handshake**: TCP 연결을 맺기 위해 패킷 세 개를 주고받는 절차.

```
클라이언트                          서버
    |  ---- SYN ------------------->  |   ① "연결하자"
    |  <--- SYN + ACK --------------  |   ② "좋아, 네 요청 받았어"
    |  ---- ACK ------------------->  |   ③ "확인"
    |                                 |
    |  ==== 데이터 (모두 ACK 붙음) ==  |   연결 성립 후
```

| Flag | 뜻 |
|---|---|
| **SYN** | synchronize. 연결 시작 요청 |
| **ACK** | acknowledge. "앞에서 받은 거 확인했어" |
| **FIN** | finish. 연결 종료 |
| **RST** | reset. 연결 강제 끊기 |

방화벽 입장에서 중요한 성질
- **연결의 맨 첫 패킷(①)만 ACK가 없다.** ② 이후 모든 패킷에는 ACK가 붙는다.
- "ACK 없는 패킷" = 누군가 **새 연결을 시작**하려는 것, "ACK 있는 패킷" = **이미 진행 중인 연결의 일부**.
- 이 성질이 p.12(Example D)에서 바로 쓰인다.

**UDP**: 연결 맺기 없이 그냥 던지는 transport 프로토콜. handshake도 flag도 없어서, 방화벽이 헤더만으로는 새 연결인지 응답인지 구분할 수 없다.

### D. FTP는 연결을 2개 쓴다

**FTP**: 명령용 연결과 데이터용 연결을 따로 쓰는 파일 전송 프로토콜.

```
① Control connection:  클라이언트:임시포트  →  서버:21     (명령: "이 파일 줘")
② Data connection:     서버:20             →  클라이언트:임시포트   (파일 내용)
```

핵심은 ②. **데이터 연결은 서버가 클라이언트 쪽으로 새로 거는 연결**이고, 목적지가 클라이언트의 **high-numbered 포트**다(active 모드 기준, 슬라이드도 이 모델을 전제). 방화벽 입장에선 "외부에서 내부로 새 연결이 들어오는" 셈이라 골치 아프다.

### E. IDS vs 방화벽 (8장 p.7 복습)

- **IDS**: 트래픽을 지켜보다가 이상하면 **경고**만 함. 패킷마다 끼어들지 않음.
- **방화벽**: 모든 패킷 흐름 사이에 끼어서 **통과/차단을 결정**함 (check-then-pass/deny).
- 9장 마지막의 IPS는 이 둘을 합친 것.

### 확인 Q&A

Q. 외부 웹서버 `210.9.88.29:80`에서 내부 PC `192.168.1.100:51234`로 ACK flag가 켜진 패킷이 왔다. (a) 외부의 새 연결 vs (b) 내부가 건 연결의 응답, 어느 쪽인가?

A. **(b)**.
- **근거 1 (flag)**: 새 연결의 첫 패킷(SYN)엔 ACK가 없다. ACK가 켜져 있으니 진행 중인 연결의 일부다.
- **근거 2 (포트)**: 출발지가 80(well-known → 서버), 목적지가 51234(high-numbered → 클라이언트 임시 포트). 서버가 클라이언트에게 보내는 방향이므로 응답이다.

방화벽은 IP만으로는 누가 서버고 누가 클라이언트인지 모른다. 결국 **포트 번호와 flag로 추측**하는 거고, 이 "추측"이 패킷 필터의 한계로 이어진다.

## 1. 방화벽 정의 *(p.3)*

**Firewall**: WAN이나 인터넷으로의 외부 접근은 허용하면서, 내부 네트워크를 네트워크 기반 위협으로부터 보호하는 장치.

```
[ Internal (protected) network ] ── [ Firewall ] ── [ External (untrusted) network ]
        예: 기업망                                          예: 인터넷
```

"막는다"만 있는 게 아니라 **"외부 접근은 허용하면서"**가 포인트다. 다 막으면 랜선을 뽑으면 된다. **허용과 차단 사이에서 통제하는 것**이 방화벽의 일이다.

## 2. 설계 원칙 *(p.4)*

### 왜 방화벽이 필요해졌나
1. 조직에게 **인터넷 연결은 더 이상 선택이 아니다.** 끊을 수 없다.
2. 회사 PC·서버 수천 대에 하나하나 강력한 보안을 거는 건 **비현실적**이다. 패치 안 된 PC가 하나만 있어도 뚫린다.
3. 그래서 **내부망과 인터넷 사이에 방화벽 하나를 끼워서** 그 링크를 통제한다(controlled link).

### 목표 두 가지
- 내부망을 인터넷 기반 공격으로부터 보호
- **Single choke point** 제공

**Choke point**: 모든 트래픽이 반드시 지나가야 하는 단 하나의 좁은 통로.

성문이 하나뿐인 성과 같다. 성벽 전체에 경비를 세우는 대신 **성문 하나만 지키면** 된다. 보안 정책도 감사 로그도 그 한 곳에서 처리한다.

## 3. 방화벽 특성 *(p.5~7)*

### 3-1. 설계 목표 3가지 *(p.5)*

| # | 목표 | 깨지면? |
|---|---|---|
| 1 | 내부↔외부 **모든 트래픽이 방화벽을 통과**해야 함 (다른 경로는 물리적으로 차단) | 우회로가 생기면 방화벽이 무의미 |
| 2 | 보안 정책이 정의한 **인가된 트래픽만** 통과 | 그냥 라우터가 됨 |
| 3 | **방화벽 자체는 뚫리지 않아야** 함 (secure OS를 가진 trusted system) | 성문지기가 매수당하면 끝 |

셋 다 choke point 개념에서 나온다. ①통로가 하나여야 하고 ②그 통로에서 검사하고 ③통로 자체가 튼튼해야 한다.

### 3-2. 일반 기법 4가지 *(p.6)*

방화벽이 "무엇을 기준으로" 통제하느냐의 분류.

| 기법 | 기준 | 예시 |
|---|---|---|
| **Service control** | **어떤 서비스**를 허용? | IP 주소·포트 번호로 필터링. "80번(웹)은 허용, 23번(telnet)은 차단" |
| **Direction control** | **어느 방향**으로 허용? | "내부→외부 웹 요청은 OK, 외부→내부 웹 요청은 차단" |
| **User control** | **누가** 접근? | 인증된 사용자만 FTP 허용 (내부·외부 사용자 모두) |
| **Behavior control** | **어떻게** 쓰는지 | 메일은 허용하되 스팸은 걸러냄 |

아래로 갈수록 **더 깊이 들여다봐야** 한다. Service/Direction은 헤더만 보면 되고, User는 인증이 필요하고, Behavior는 내용(애플리케이션 데이터)을 봐야 한다. 이 차이가 방화벽 종류 구분과 그대로 이어진다.

### 3-3. 방화벽의 능력 *(p.7)*
- **Single choke point**: 보안 기능을 한 시스템에 모음
- **모니터링 위치**: 보안 이벤트 감사(auditing)·경보(alarming)
- **부가 인터넷 기능 플랫폼**: 주소 변환(NAT), 인터넷 사용 로깅, 대역폭 제어 등. 어차피 모든 트래픽이 지나가니 여기서 하기 편하다.
- **IPSec 플랫폼**: VPN 구현에 사용 (p.33 그림)

### 3-4. 방화벽의 한계 *(p.7)* ⭐

| 한계 | 이유 | 예 |
|---|---|---|
| **우회하는 공격**은 못 막음 | 설계 목표 ①이 깨진 상황 | 직원이 몰래 dial-up 모뎀(요즘이면 개인 LTE 핫스팟)을 연결 |
| **내부 위협**은 못 막음 | 방화벽은 내부↔외부 경계에만 있고, 내부끼리 통신은 안 지나감 | 불만 품은 직원(disgruntled employee) |
| **바이러스 감염 파일 전송**은 못 막음 | 내부에 OS·앱이 너무 다양해서 들어오는 파일·메일을 전부 검사하는 게 비현실적 | 메일 첨부 악성 파일 |

이 한계 때문에 8장의 IDS, 뒤에 나올 host-based 방화벽 같은 **추가 방어층**이 필요하다.

### 확인 Q&A

Q. 기법 4개 중 IP·TCP 헤더만으로 할 수 있는 것과 불가능한 것은?

A. **Service·Direction control은 가능, User·Behavior control은 불가능.**
- **User control**: IP는 "컴퓨터"지 "사람"이 아니다. 한 PC를 여러 명이 쓸 수도 있고 IP는 위조(spoofing)도 된다. 사람을 확인하려면 **인증**이 따로 필요하다.
- **Behavior control**: 스팸인지는 **메일 본문(애플리케이션 데이터)**을 봐야 안다. 헤더엔 "25번 포트로 간다"밖에 없다.

## 4. 방화벽 종류 개요 *(p.8~9)*

**"어느 계층까지 들여다보냐"**로 나뉜다.

```
                  보는 계층              비유
Packet filter     IP + TCP 헤더          봉투 겉면만 보는 경비
Stateful          + 연결 상태 기억       봉투 겉면 + 방문자 명부
Circuit-level     TCP 연결 단위로 중계   전화 교환원 (누구랑 통화할지만 결정)
Application-level 애플리케이션 데이터까지 봉투 뜯어서 내용 확인하는 비서
```

Figure 9.1 *(p.9)*: 각 방화벽에서 "어디서 연결이 끊기냐"

| 종류 | 그림에서의 특징 |
|---|---|
| (b) Packet filtering | 방화벽이 **Internet 계층까지만**. 양 끝 사이 TCP 연결은 **하나로 쭉 이어짐** (지나가는 걸 들여다볼 뿐) |
| (c) Stateful inspection | (b) + **State info** 박스 |
| (d) Application proxy | 내부↔방화벽, 방화벽↔외부 연결이 **Application 계층에서 둘로 쪼개짐** |
| (e) Circuit-level proxy | 연결이 **Transport 계층에서 둘로 쪼개짐** |

**"연결이 하나냐 둘이냐"**가 중요하다. packet filter는 패킷이 그냥 통과하고, proxy 계열은 방화벽이 **중간에서 연결을 받아서 새로 걸어준다.**

## 4-1. Packet-Filtering Firewall *(p.10~13)*

**Packet-filtering firewall**: 각 IP 패킷의 헤더 필드를 규칙 목록과 비교해서 forward 또는 discard를 결정하는 방화벽.

### 동작 방식 *(p.10)*
- 규칙은 **위에서부터 순서대로** 비교
- 매칭되는 규칙이 있으면 그 규칙의 action 적용 (그리고 끝)
- 아무것도 안 맞으면 **default policy** 적용

| Default policy | 의미 | 편의성 | 보안 |
|---|---|---|---|
| **Discard** | "허용한다고 안 쓴 건 다 버려" (화이트리스트) | ↓ | ↑ |
| **Forward** | "금지한다고 안 쓴 건 다 통과" (블랙리스트) | ↑ | ↓ |

Discard가 더 안전한 이유: 새로운 서비스나 공격이 나와도 **기본적으로 막혀 있다.** 대신 새 서비스를 쓸 때마다 관리자가 규칙을 추가해야 해서 불편하다.

### 규칙표 읽기 *(p.11)*

- `ourhost` / `port`: **우리(내부)** 쪽 호스트와 포트
- `theirhost` / `port`: **상대(외부)** 쪽 호스트와 포트
- `*`: 아무거나

**Example A**: 인바운드 메일은 gateway 호스트로만 허용. 단 SPIGOT은 차단.

| action | ourhost | port | theirhost | port | comment |
|---|---|---|---|---|---|
| block | * | * | SPIGOT | * | we don't trust these people |
| allow | OUR-GW | 25 | * | * | connection to our SMTP port |

1. 상대가 SPIGOT이면 무조건 차단
2. 우리 쪽 OUR-GW의 25번(SMTP)으로 오는 건 허용
3. 나머지는 default policy

**순서가 중요하다.** 두 줄 순서가 바뀌면 SPIGOT이 OUR-GW:25로 보낸 메일은 2번째 줄에 먼저 매칭돼서 **허용돼 버린다.** 그래서 예외(block)를 위에 둔다.

**Example B**: default policy를 명시적으로 적음

| action | ourhost | port | theirhost | port | comment |
|---|---|---|---|---|---|
| block | * | * | * | * | default |

모든 게 `*`라서 무조건 매칭된다. **규칙 목록 맨 끝**에 두면 "위에서 허용 안 된 건 다 버려" = Discard 정책.

**Example C**: 내부 호스트 누구나 외부로 메일 보내기 허용

| action | ourhost | port | theirhost | port | comment |
|---|---|---|---|---|---|
| allow | * | * | * | 25 | connection to their SMTP port |

의도는 "우리가 외부 메일서버(25번)로 보내는 것 허용". 슬라이드는 "25번이 SMTP 수신용이라는 건 **기본값일 뿐**"이라며 문제 있는 규칙이라고 한다.

#### Q&A: Example C의 문제

Q. 공격자가 자기 컴퓨터의 포트 25를 출발지로, 우리 내부 PC의 아무 포트(예: 23 telnet)로 패킷을 보내면 이 규칙에 걸리나?

A. **걸려서 허용된다.** 이 표는 **방향을 구분하지 않는다.** "우리 쪽 아무 포트 ↔ 상대 쪽 25번"이면 들어오든 나가든 다 매칭된다.

```
의도한 것:  내부 PC:51234  ──→  외부 메일서버:25     ✅ 매칭
공격:      내부 PC:23     ←──  공격자 PC:25         ✅ 이것도 매칭!
```

공격자는 자기 컴퓨터니까 **출발지 포트를 25로 마음대로 고를 수 있다.** 그러면 내부 아무 호스트의 아무 포트(telnet, DB 등)에 **새 연결을 걸 수 있다.** "25번 = SMTP"는 관례지 강제가 아니라는 게 "only a default"의 뜻이다.

C의 문제 두 개
1. **방향 구분이 없다** (src/dest가 아니라 ourhost/theirhost)
2. **새 연결인지 응답인지 구분이 없다**

### Example D — C를 고친 규칙 *(p.12)*

열이 `src`, `port`, `dest`, `port`, `flags`로 바뀐다. **방향이 생기고 flag도 볼 수 있다.**

수업에서 직접 만들어 본 과정
- 처음 답: `호스트/25/*/25/*`, `*/*/host/25/ACK` → 방향을 나누고 둘째 줄에 ACK를 건 아이디어는 맞았지만 포트 두 군데가 틀림
- 포트 다시 생각하기:

```
① 보내는 패킷:   우리 PC : 51234   ──→   외부 메일서버 : 25
② 응답 패킷:     우리 PC : 51234   ←──   외부 메일서버 : 25
```

  - 서버(외부 메일서버)는 고정 포트 25, 클라이언트(우리 PC)는 매번 바뀌는 임시 포트라 규칙에 특정 번호를 적을 수 없다 → 우리 쪽 포트는 `*`
  - 응답 패킷은 ①을 **거울에 비춘 것**처럼 src와 dest가 뒤바뀐다 → 25는 **src 쪽 포트**
  - 둘째 줄 src 포트를 `*`로 두면 "외부 **아무 포트**에서 오는 ACK 패킷은 다 허용"이 되므로 25로 좁힌다

완성된 Example D (슬라이드와 동일)

| action | src | port | dest | port | flags | comment |
|---|---|---|---|---|---|---|
| allow | {our hosts} | * | * | 25 | | our packets to their SMTP port |
| allow | * | 25 | * | * | ACK | their replies |

(슬라이드는 둘째 줄 dest를 `*`로 뒀는데, 들어오는 건 어차피 우리 호스트라 `{our hosts}`로 적어도 같은 뜻.)

아까 공격이 왜 막히나

```
공격자 PC:25  ──→  내부 PC:23   (새 연결 시도 = SYN, ACK 없음)
```
- 첫 줄: src가 our hosts가 아니라서 ✗
- 둘째 줄: src port 25는 맞지만 **ACK가 없어서** ✗
- → default policy(discard)로 차단

**ACK flag 하나로 "새 연결 시작"을 걸러냈다.** 외부에서 내부로 새 연결을 시작하는 건 불가능해지고, 우리가 시작한 연결의 응답만 들어온다.

참고: 공격자가 ACK를 억지로 켜서 보낼 수는 있다. 그래도 handshake 없이 ACK만 보내면 내부 PC가 받을 연결이 없으니 RST로 끊어서 새 연결은 못 만든다. 다만 이런 패킷이 방화벽을 통과해서 내부를 스캔하는 데 쓰일 수 있다는 한계가 남는다 → stateful 방화벽으로 이어진다.

### Example E — FTP 처리 *(p.12)*

FTP는 **데이터 연결을 서버가 클라이언트 쪽으로 새로 건다.** 진짜 새 연결(SYN)이라 ACK 트릭으로 해결이 안 된다.

| action | src | port | dest | port | flags | comment |
|---|---|---|---|---|---|---|
| allow | {our hosts} | * | * | * | | our outgoing calls |
| allow | * | * | * | * | ACK | replies to our calls |
| allow | * | * | * | >1024 | | traffic to nonservers |

- 1줄: 우리가 거는 연결은 전부 허용
- 2줄: 그 응답(ACK)은 전부 허용
- 3줄: **목적지 포트가 1024보다 큰** 건 ACK 없어도 허용 → FTP 서버가 거는 데이터 연결을 받기 위함

3줄의 논리는 "내부 서버들은 1024 미만 포트에서 도니까, 1024 넘는 포트는 클라이언트 임시 포트일 것"이다. **위험한 가정**이다. 내부 PC에 8080 같은 고번호 포트로 서비스가 떠 있으면 외부에서 그냥 접속 가능해진다. high-numbered 포트를 **통째로 열어버린** 것.

### 장단점 *(p.13)*

| 장점 | 단점 |
|---|---|
| **Simplicity** — 헤더 몇 필드만 비교 | **애플리케이션 처리 어려움** — FTP처럼 연결이 복잡하면 E처럼 구멍이 생김 |
| **Transparency** — 사용자는 방화벽 존재를 몰라도 됨 | **규칙 설정이 어려움** — A의 순서 문제, C의 방향 문제처럼 실수하기 쉬움 |
| **High speed** — 내용 안 보니까 빠름 | **인증 없음** — User control 불가 |

장점도 단점도 전부 **헤더만 본다**는 데서 온다.

## 4-2. Stateful Inspection Firewall *(p.14)*

**Stateful inspection firewall**: 내부에서 나간 TCP 연결 정보를 표(connection state table)에 기억해두고, 들어오는 패킷이 그 표에 있는 연결에 속할 때만 통과시키는 packet filter.

해결하려는 문제
- 전통 packet filter: well-known 포트(1024 미만)는 개별 지정 가능
- 하지만 클라이언트 응답이 high-numbered 포트(1024~65535)로 오니까, TCP가 동작하려면 **그 범위 전체를 허용해야** 한다 (Example E의 3줄처럼)

해결 방법: **아웃바운드 연결을 기록해두고, 기록된 것만** 고번호 포트로 받는다.

| Source Address | Source Port | Destination Address | Destination Port | Connection State |
|---|---|---|---|---|
| 192.168.1.100 | 1030 | 210.9.88.29 | 80 | Established |
| 192.168.1.102 | 1031 | 216.32.42.123 | 80 | Established |
| 192.168.1.101 | 1033 | 173.66.32.122 | 25 | Established |
| 192.168.1.106 | 1035 | 177.231.32.12 | 79 | Established |
| 223.43.21.231 | 1990 | 192.168.1.6 | 80 | Established |
| ... | | 192.168.1.6 | 80 | Established |

- 위 4줄: 내부(192.168.1.x)가 **외부로 건 연결**. 웹(80), 메일(25), finger(79)
- 아래 줄들: 외부가 **내부 웹서버 192.168.1.6:80으로 건 연결** (공개 웹서버라 허용)

`210.9.88.29:80 → 192.168.1.100:1030`이 오면 표 첫 줄에 있으니 통과. `210.9.88.29:80 → 192.168.1.100:4444`가 오면 표에 없으니 **ACK가 켜져 있어도 차단**. Example D의 "ACK 위조" 한계가 여기서 해결된다.

Figure 9.1 (c)의 **"State info"** 박스가 이 표다.

### 확인 Q&A

Q. Example D 둘째 줄은 "응답처럼 보이는 패킷"을, stateful은 "실제 응답인 패킷"만 허용한다. 판단 근거 기준으로 차이는?

A. stateful은 실제 아웃바운드 연결에 대한 응답인지 표로 확인하는 근거가 있어서 실제 응답인지 알 수 있다.
- **Packet filter (stateless)**: 패킷 **하나만 보고** 판단. 이전에 무슨 일이 있었는지 모름 → 헤더를 조작하면 속일 수 있음
- **Stateful**: **이전 패킷들의 기록(상태)**까지 근거로 판단 → 진짜 우리가 시작한 연결인지 확인 가능

## 4-3. Application-Level Gateway *(p.15~16)*

**Application-level gateway (proxy server)**: 클라이언트와 서버 사이에서 애플리케이션 계층 트래픽을 대신 받아서 다시 전달(relay)하는 방화벽.

packet filter는 패킷이 **지나가는 걸 들여다보는** 것이고, proxy는 **중간에서 대신 받는** 것이다.

```
packet filter:   내부 PC ─────────[검사]─────────→ 외부 서버     (연결 1개)

proxy:           내부 PC ──→ [Proxy] ──→ 외부 서버               (연결 2개)
                         연결①      연결②
```

내부 PC는 외부 서버와 직접 대화하지 않는다. proxy에게 "저 서버에서 이거 받아줘" 하면 proxy가 **내용을 확인하고** 대신 가져다준다. Figure 9.1 (d)에서 연결이 Application 계층에서 둘로 쪼개진 이유.

### 특징 *(p.15)*
- **proxy 코드가 구현된 애플리케이션만 지원.** HTTP proxy만 있으면 FTP는 아예 못 쓴다 → 이게 곧 보안 정책(화이트리스트)이 된다
- **애플리케이션 기능 일부만 허용** 가능. 예: FTP에서 다운로드(GET)는 허용, 업로드(PUT)는 차단. 헤더만 보는 packet filter는 절대 못 하는 일
- **인증**: 원격 호스트 이름, user ID, 인증 정보를 요구 → **User control**이 가능해짐

### 장단점 *(p.16)*

| 장점 | 단점 |
|---|---|
| packet filter보다 **더 안전** | 연결마다 **처리 오버헤드** |
| 허용할 **몇 개 애플리케이션만** 면밀히 보면 됨 (TCP/IP 수준의 무수한 허용/금지 조합을 따질 필요 없음) | 방화벽이 **splice point**(연결 이음매)라서 양방향 모든 트래픽을 검사·전달해야 함 |
| 애플리케이션 수준에서 **로깅·감사 쉬움** (누가 어떤 URL에 갔는지까지) | |

packet filter와 정확히 반대: **깊이 보니까 안전하지만 느리다.**

## 4-4. Circuit-Level Gateway *(p.17~19)*

**Circuit-level gateway**: 내부·외부와 각각 TCP 연결을 맺고, 어떤 연결을 허용할지만 결정한 뒤 내용은 검사하지 않고 TCP 세그먼트를 중계하는 방화벽.

### 동작 *(p.17)*
```
Outside host ←─ Outside connection ─→ [Circuit-level gateway] ←─ Inside connection ─→ Inside host
                                         (Out ↔ In 짝지어 중계)
```
- 연결이 **2개**인 건 proxy와 같다
- 하지만 **내용을 안 본다.** 연결 허용 여부만 결정하면 바이트를 이쪽에서 저쪽으로 넘겨줄 뿐
- 그래서 Figure 9.1 (e)에서 Transport 계층에서 쪼개져 있다

전화 교환원 비유: "누구한테 연결해드릴까요?" 확인하고 연결해주면, 통화 내용은 안 듣는다.

### 셋 비교

| | 연결 개수 | 내용 검사 | 속도 |
|---|---|---|---|
| Packet filter | 1 (통과) | ✗ 헤더만 | 빠름 |
| Circuit-level | 2 (중계) | ✗ 연결 허용만 | 중간 |
| Application-level | 2 (중계) | ✅ 애플리케이션 데이터까지 | 느림 |

### 언제 쓰나 *(p.18)*
관리자가 **내부 사용자를 신뢰하는** 상황. 방향별로 섞어 쓴다.

| 방향 | 방식 | 이유 |
|---|---|---|
| **인바운드** (외부→내부) | application-level / proxy | 외부는 못 믿으니 들어오는 데이터에 금지 기능이 있는지 검사 (오버헤드 감수) |
| **아웃바운드** (내부→외부) | circuit-level | 내부 사용자는 믿으니 내용 검사 생략 → 오버헤드 없음 |

### 구현 예: SOCKS *(p.19)*

**SOCKS**: circuit-level gateway를 구현한 표준 프로토콜 (RFC 1928, 버전 5). 이름은 "SOCKetS"에서 옴.

구성요소 3개
- **SOCKS server**: UNIX 기반 방화벽에서 실행
- **SOCKS client library**: 내부 호스트에서 실행
- **SOCKS-ified 클라이언트**: FTP, TELNET 같은 프로그램의 SOCKS 지원 버전

절차 4단계
1. 클라이언트가 SOCKS 서버의 **TCP 1080** 포트로 연결
2. 협상된 방법으로 **인증**
3. **relay 요청** 전송 ("저 서버 저 포트에 연결해줘")
4. SOCKS 서버가 평가 후 **연결 수립 or 거부**

1080번 포트는 시험에 나올 수 있다.

### 확인 Q&A

Q. 외부 FTP 서버에서 다운로드는 허용, 업로드는 차단하고 싶다. 4종류 중 가능한 건?

A. **Application-level gateway만 가능.** 애플리케이션 데이터를 볼 수 있으니까.

FTP의 다운로드와 업로드는 **같은 포트(21 control, 20 data)**, 같은 연결 구조를 쓰고 차이는 control 연결로 보내는 **명령어**뿐이다.
- 다운로드: `RETR 파일명`
- 업로드: `STOR 파일명`

이 명령어는 **애플리케이션 데이터 안에** 있다.
- Packet filter / Stateful: 헤더(IP, 포트, flag)만 봄 → 둘이 똑같아 보임
- Circuit-level: 연결 허용 여부만 정하고 내용은 안 봄 → 구분 불가
- **Application-level**: FTP proxy가 명령어를 읽고 `STOR`만 거부 ✅

p.15의 "애플리케이션 기능 일부만 지원하도록 설정 가능"이 바로 이것.

## 5. 방화벽 구성/토폴로지 *(p.20~34)*

지금까진 "방화벽 한 대가 **어떻게** 판단하냐", 여기선 "방화벽(들)을 **어디에 어떻게 배치하냐**". 목록 *(p.20)*을 흐름으로 묶으면:

```
호스트 하나 지키기     Host-based FW, Personal FW
        ↓
경계에 라우터 하나     Screening router (= Single bastion inline)
        ↓
라우터 + bastion       Screened host (single-homed → dual-homed)
        ↓
라우터 2개 + 사이 공간  Screened subnet
        ↓
DMZ 일반화            Single/Double bastion inline/T, Distributed
```

아래로 갈수록 **방어선이 겹겹이** 늘어난다.

### 5-1. Host-Based Firewall *(p.21)*

**Host-based firewall**: 네트워크 경계가 아니라 개별 호스트 위에서 돌면서 그 호스트로 오가는 패킷을 필터링하는 방화벽.

- OS 내장(리눅스 iptables, 윈도우 방화벽) 또는 add-on 패키지
- 흔한 위치: **서버**
- 장점
  - 규칙을 **그 호스트 환경에 맞게** 설정 (DB 서버면 DB 포트만)
  - **토폴로지와 무관**하게 보호 (네트워크 구조가 바뀌어도 따라감)
  - **추가 보호 계층** — 경계 방화벽이 뚫리거나 **내부 위협**에도 어느 정도 대응

### 5-2. Personal Firewall *(p.22)*

**Personal firewall**: PC나 workstation 한 대와 인터넷/기업망 사이의 트래픽을 통제하는, 개인용 host-based 방화벽.

- 가정·기업 모두 사용
- 보통 PC의 소프트웨어 모듈, 또는 집 공유기(라우터)에 탑재
- 서버용·독립형 방화벽보다 **훨씬 단순**
- 주 역할: **비인가 원격 접근 차단**
- **나가는 트래픽**도 감시해서 웜·악성코드 활동 탐지·차단 (감염된 PC가 밖으로 퍼뜨리는 것을 막음)

### 5-3. Screening Router *(p.23)*

**Screening router**: 내부망과 외부망 사이에 packet-filtering 라우터 한 대만 둔 가장 단순한 경계 구성.

```
Internet ── [Packet-filtering router] ── Private Network
                  └──── Security Perimeter ────┘
```
- stateless 또는 full packet filtering
- 이 라우터가 general 방화벽 역할을 하면 **Single bastion inline**이라고도 부름

문제: **라우터 하나 뚫리면 끝.** 그리고 packet filter라서 인증 없음·애플리케이션 못 봄 한계를 그대로 가진다.

### 5-4. Bastion Host *(p.24, p.26)*

**Bastion host**: 외부 네트워크에 유일하게 노출되어 외부 접근을 받는, 특별히 강화된 호스트.

"보루, 요새"라는 뜻. 성문 앞 망루처럼 **공격을 정면으로 받는 자리**라 극도로 단단하게 만든다. 통상 **application-level 또는 circuit-level gateway**가 이 역할을 한다.

공통 특성 *(p.26)* — 키워드는 **"최소화"와 "격리"**

| 분류 | 특성 |
|---|---|
| 시스템 자체 | secure OS의 **trusted system**, **필수 서비스만** 설치 |
| 접근 | proxy 쓰려면 **추가 인증** |
| 기능 최소화 | 각 proxy는 표준 명령어의 **일부만** 지원, **특정 호스트에만** 접근 허용 |
| 감사 | 각 proxy가 **상세 감사 정보** 유지 |
| 격리·작게 | 각 proxy는 **매우 작은 SW**, 다른 proxy와 **독립**, 설정 파일 읽기 외엔 **디스크 접근 안 함**, **비특권 사용자**로 private 디렉터리에서 실행 |

마지막 줄의 이유: proxy 하나가 뚫려도 **피해가 그 proxy에만 머물게** 하려는 것. 작으면 버그가 적고, 독립이면 전염이 안 되고, 비특권이면 시스템 장악이 안 된다.

### 5-5. Screened Host, Single-Homed Bastion *(p.25, p.27)*

**두 시스템**의 조합
- **Packet-filtering router**: bastion host로 오가는 패킷만 통과
- **Bastion host**: 인증과 proxy 기능

```
Internet ── [Router] ──┬── Bastion host
                       ├── Information server
                       └── Private network hosts
                 (모두 같은 내부 네트워크 선 하나)
```

"Single-homed" = bastion의 **네트워크 인터페이스가 하나.** 라우터 뒤 같은 선에 다른 호스트들과 나란히 붙어 있다.

정상 흐름: 외부 → 라우터(bastion 주소만 허용) → bastion(인증·proxy) → 내부 호스트

장점 *(p.27)*
- **packet-level + application-level 필터링** 둘 다 → 정책 유연성
- 침입자가 **두 시스템을 모두 뚫어야** 함
- 공개 정보 서버(웹서버)는 라우터 설정으로 **인터넷에서 직접 접근** 허용 가능

단점 *(p.27)*
- **라우터가 완전히 장악되면**, 공격자가 라우터 규칙을 바꿔서 bastion을 건너뛰고 내부 호스트로 **직접** 갈 수 있다. 물리적으로 같은 선에 붙어 있으니까.

### 5-6. Screened Host, Dual-Homed Bastion *(p.28)*

**"Dual-homed"** = bastion에 **네트워크 인터페이스가 두 개.**

```
Internet ── [Router] ── [Bastion host] ── Private network hosts
                  │       (인터페이스 2개)
            Information server
```

bastion이 라우터 쪽 네트워크와 내부망 쪽 네트워크를 **물리적으로 갈라놓는다.** 라우터가 장악돼도 내부로 가는 선 자체가 bastion을 거치게 돼 있어서 우회가 **물리적으로 불가능.** single-homed의 단점을 해결했고 장점은 그대로 유지.

### 5-7. Screened Subnet Firewall *(p.29)*

**Screened subnet**: packet-filtering 라우터 두 대 사이에 격리된 subnet을 만들고, 거기에 bastion과 공개 서버를 두는 구성.

```
Internet ── [Outside router] ──┬── [Inside router] ── Private network
                               ├── Bastion host
                               ├── Information server
                               └── Modem
                         └─ screened subnet (격리 구역) ─┘
```

가운데 격리 구역이 뒤에 나올 **DMZ**의 원형.

장점
- **3단계 방어**: outside router → bastion → inside router
- **Outside router**는 인터넷에 **screened subnet만** 광고 → 내부망은 인터넷에서 **아예 안 보임**
- **Inside router**는 내부망에 **screened subnet만** 광고 → 내부 시스템은 인터넷으로 가는 **직접 경로를 못 만듦** (무조건 subnet의 bastion을 거쳐야 함)

양방향 다 "중간 구역만 보인다"가 포인트. 밖에서도 안이 안 보이고, 안에서도 밖이 안 보인다.

### 확인 Q&A

Q. 공격자가 packet-filtering 라우터 하나를 완전히 장악했을 때 내부망까지 바로 갈 수 있나?

A. 갈 수 있음 / 갈 수 없음 / 갈 수 없음

| 구성 | 라우터 장악 시 | 이유 |
|---|---|---|
| Single-homed | **갈 수 있음** | bastion과 내부 호스트가 같은 선에 있어서, 라우터 규칙만 바꾸면 bastion 건너뛰기 가능 |
| Dual-homed | **갈 수 없음** | 내부망으로 가는 물리적 경로가 bastion을 관통함 |
| Screened subnet | **갈 수 없음** | outside router를 장악해도 bastion + **inside router**가 남음. 라우터가 둘이라 하나로는 부족 |

dual-homed와 screened subnet의 차이는 **남는 방어선 개수**. dual-homed는 bastion 하나, screened subnet은 bastion + inside router 둘.

### 5-8 ~ 5-12. DMZ 기반 구성들 *(p.20, p.30~34)*

**DMZ (DeMilitarized Zone)**: 외부에 공개해야 하는 서버(Web, Email, DNS)를 내부망과 분리해서 따로 두는 중간 네트워크 구역.

screened subnet의 "격리 구역"을 일반화한 것. 웹서버는 외부에서 접근돼야 하니 공격받기 쉽다. 뚫려도 내부망으로 번지지 않게 **따로 떼어둔다.**

용어 구분
- **inline**: 방화벽들이 **일렬로** 놓이고 DMZ가 그 **사이**에 있음
- **T**: 방화벽에 **세 번째 인터페이스**를 달아 DMZ를 **옆으로** 뺌 (T자 모양)

#### Single bastion inline *(p.20, p.23)*
내부↔외부 사이 **방화벽 하나**. DMZ 없음. screening router가 이 형태.

#### Single bastion T *(p.20, p.30)*
```
Internet ── [External firewall] ── LAN switch ──┬── Service network (Web, mail, DNS)
                                                └── Internal network
```
방화벽 하나에 인터페이스 3개: 외부 / DMZ(service network) / 내부. 그림의 **Honeypot**이 1·2·3 위치에 있는데, 8장처럼 외부·DMZ·내부 각각에 미끼를 둔 것.

#### Double bastion inline *(p.20, p.31, Figure 9.2)*
```
Internet
   │
Boundary router
   │
[External firewall]
   │
LAN switch ── Internal DMZ network (Web, Email, DNS server)
   │
[Internal firewall]
   │
LAN switch ── Internal protected network (Application/DB servers, Workstations)
```
DMZ가 두 방화벽 사이에 **끼어 있다(sandwiched).** screened subnet 구조를 방화벽으로 업그레이드한 형태. 내부망에 가려면 방화벽 두 개를 모두 넘어야 한다.

#### Double bastion T *(p.20, p.32)*
```
Internet ── [external firewall] ── LAN switch ──┬── service network (Web, Mail, DNS)
                                                ├── [internal firewall] ── internal server/data networks
                                                └── [internal firewall] ── workstation networks
```
DMZ가 방화벽의 **별도 인터페이스**로 빠져 있고, 내부도 **서버망과 workstation망을 각각 다른 내부 방화벽으로** 분리. 그림의 1~4는 모니터링(IDS 센서) 위치.

#### VPN Security Scenario *(p.33, Figure 9.3)*
**VPN**: 인터넷 같은 공용망 위에 암호화 터널을 만들어서, 떨어진 사이트끼리 사설망처럼 통신하게 하는 기술.

```
[사이트 A]                                              [사이트 B]
IP Header | IP Payload                                  IP Header | IP Payload
     │                                                        │
[Firewall with IPSec] ══ IP Hdr | IPSec Hdr | Secure IP Payload ══ [Firewall with IPSec]
                              (인터넷 구간은 암호화)
                                     ║
                         [User system with IPSec] (원격 사용자)
```
- 사이트 **내부**에선 평문 IP 패킷
- 방화벽이 나갈 때 **IPSec 헤더를 붙이고 payload를 암호화**
- 원격 사용자는 자기 PC에서 직접 IPSec 처리

3-3의 "방화벽은 IPSec 플랫폼 역할 가능"이 이 그림. 방화벽이 어차피 경계에 있으니 암호화/복호화 지점으로 딱 좋다.

#### Distributed Firewall Configuration *(p.34, Figure 9.4)*
```
Remote users ── Internet
                  │
            Boundary router
                  │
      External DMZ network (Web servers)   ← 가장 바깥, 공개용
                  │
           [External firewall]
                  │
      Internal DMZ network (Web, Email, DNS)
                  │
           [Internal firewall]
                  │
      Internal protected network
         (App/DB servers, Workstations ← 각각 host-resident firewall)
```
- **대기업·정부 기관**용
- **DMZ가 두 겹** (external DMZ + internal DMZ)
- 내부 호스트마다 **host-resident firewall**까지 → 경계 방화벽 + 호스트 방화벽을 **중앙에서 함께 관리**
- 지금까지 배운 거의 전부를 합친 형태

## 6. IPS (Intrusion Prevention System) *(p.35)*

**IPS**: 탐지한 악성 활동을 차단하는 능력까지 갖춘, IDS의 확장.

- **IDPS**(Intrusion Detection and Prevention System)라고도 함
- IDS처럼 **host-based / network-based / distributed(hybrid)** 다 가능
- 탐지 방식도 IDS와 같음
  - **Anomaly detection**: 정상 사용자 행동이 아닌 것 식별
  - **Signature/heuristic detection**: 알려진 악성 행위 식별
- **방화벽처럼 트래픽을 차단**하지만, **언제 차단할지는 IDS 알고리즘**으로 결정

| | 개입 방식 | 판단 근거 |
|---|---|---|
| IDS | 지켜보고 **경고만** | anomaly / signature |
| Firewall | 끼어들어서 **차단** | 미리 정한 규칙 (헤더, 연결 상태, 애플리케이션) |
| **IPS** | 끼어들어서 **차단** | **anomaly / signature** |

**IPS = 방화벽의 몸 + IDS의 머리.**

## 7. Summary *(p.36)*
- 방화벽의 필요성, 특성과 접근 정책
- 종류: Packet filtering / Stateful inspection / Application-level / Circuit-level
- 구성: DMZ, VPN, Distributed, 위치와 토폴로지
- IPS: Host / Network / Distributed

## 종료 점검 (답 공개)

### 1. 방화벽 4종류: 어디까지 들여다보냐

| 종류 | 보는 범위 | 보안 | 속도 |
|---|---|---|---|
| Packet filter | IP·TCP **헤더만**, 패킷 하나씩 | 낮음 (위조·방향 실수에 취약, 인증 없음) | 가장 빠름 |
| Stateful | 헤더 + **연결 상태 표** | 실제 응답만 통과시켜 고번호 포트 구멍을 막음 | 빠름 |
| Circuit-level | **TCP 연결 단위**로 허용 여부만, 내용은 안 봄 | 연결 통제·인증은 되지만 내용 검사 없음 | 중간 |
| Application-level | **애플리케이션 데이터**까지 | 가장 높음 (명령어 단위 통제, 인증, 상세 로그) | 가장 느림 (연결마다 오버헤드) |

깊이 볼수록 안전하지만 느려진다. 그래서 p.18처럼 인바운드는 application-level, 아웃바운드는 circuit-level로 섞어 쓰기도 한다.

### 2. 방화벽 한계 3가지와 보완 수단

| 한계 | 보완 수단 |
|---|---|
| 방화벽을 **우회하는 공격** (dial-up 등) | **Host-based / Personal firewall**: 호스트마다 방화벽이 있으니 경계를 우회해도 막힘 |
| **내부 위협** | **Host-based firewall**, **Distributed 구성**(내부 호스트마다 host-resident FW), 내부 방화벽으로 서버망과 workstation망 분리(Double bastion T) |
| **감염 파일 전송** | **Application-level gateway**(내용 검사), **IPS**(signature로 알려진 악성 행위 차단), Personal FW의 아웃바운드 감시(웜 확산 차단) |

## Self-study

- 선수 개념 확인 질문 5개 (TCP/IP 계층에서 IP 주소와 포트 번호는 각각 어느 계층 헤더에 있는가 / TCP 3-way handshake에서 맨 첫 패킷만 가진 flag상의 특징은 / 웹 접속 시 서버 쪽 포트와 클라이언트 쪽 포트는 보통 어떤 범위를 쓰고 왜 차이가 생기는가 / SMTP·HTTP·FTP의 기본 포트와, FTP가 연결을 몇 개 쓰는가 / IDS와 방화벽의 결정적 차이를 한 줄로)
- 방화벽 4종류를 "어디까지 들여다보냐" 기준으로 정리하고, 그에 따라 보안과 속도가 어떻게 바뀌는지 설명해보라.
- 방화벽이 막을 수 없는 것 3가지는 무엇이고, 이번 장에서 그 한계를 보완하는 수단은 무엇이 나왔는지 하나 이상 연결해보라.
