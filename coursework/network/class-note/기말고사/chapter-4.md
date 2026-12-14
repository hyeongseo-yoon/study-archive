# Chapter 4 수업노트: Network Layer — Data Plane

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

## 시험 범위 : 기말 (Chapter 4 Network Layer: Data Plane, Chapter 5)

**이번 수업 목표**: router 하나가 받은 datagram을 어떻게 다음 링크로 넘기는지, 그리고 IP 주소가 어떻게 할당·변환(DHCP, NAT, IPv6)되는지 설명할 수 있게 되는 것.

진행 순서
1. Network Layer 개요 — services, forwarding vs routing, data/control plane, service model, best-effort *(p.2~12)*
2. What's inside a router — 구조, input port, longest prefix matching, switching fabric, 큐잉, buffer 관리, scheduling, 망중립성 *(p.13~41)*
3. IP — datagram format, addressing, subnet, CIDR, DHCP, 계층적 주소, NAT, IPv6 *(p.42~80)*
4. Generalized Forwarding / SDN — match+action, flow table, OpenFlow *(p.81~91)*
5. Middleboxes — IP hourglass, 인터넷 설계 원칙, end-end argument *(p.92~101)*

---

## 0. 선수지식 점검

배경수업(`background.md`)에서 다룬 내용 확인.

1. 캡슐화 단위: transport layer = **segment**, network layer = **datagram**
2. router는 **3계층까지만** 열어봄. 목적지 IP를 보고 어느 output 링크로 내보낼지만 정하면 되기 때문. port나 payload는 router가 볼 일이 없음.
3. `200.23.16.0/23`: 앞 23비트가 network 부분, 나머지가 host 부분
4. prefix 두 개에 동시에 매칭되면 **더 길게 매칭되는 쪽**
5. forwarding = router에서 어느 link로 보낼지 / routing = host에서 host까지 전체 경로 계산

---

## 1. Network Layer 개요 *(p.2~12)*

### 1-1. Network layer가 하는 일 *(p.4)*

**Network layer**: 송신 host의 transport segment를 수신 host까지, 중간 router들을 거쳐 전달하는 계층.

- **송신 측**: segment를 받아서 IP header를 붙여 **datagram**으로 캡슐화하고 link layer에 넘김
- **수신 측**: datagram에서 header를 떼고 segment를 transport layer에 올려줌
- **router**: 지나가는 모든 datagram의 header를 검사하고, input port로 들어온 걸 알맞은 output port로 옮김

포인트: network layer는 **host와 router 모두에** 있다. transport나 application layer는 host에만 있는데, network layer는 경로상의 장치 전부에 있음. router가 하는 일이 바로 network layer 일이기 때문.

### 1-2. Forwarding vs Routing *(p.5)*

- **forwarding**: router 하나 안에서 input link → output link로 옮기는 동작
- **routing**: source부터 destination까지 경로 전체를 정하는 일(routing algorithm)

여행 비유: forwarding은 **고속도로 분기점 하나를 통과하는 것**, routing은 **출발 전에 전체 경로를 짜는 것**. 시간 단위도 다름 — forwarding은 packet마다 나노초 단위, routing은 훨씬 느리게(초~분 단위).

### 1-3. Data plane vs Control plane *(p.6~8)*

- **Data plane**: router마다 **local**하게 동작하는 기능. 도착한 datagram의 header 값을 보고 어느 output port로 보낼지 정함 → forwarding
- **Control plane**: **network 전체**를 보는 로직. datagram이 router들을 거쳐 어떤 경로로 갈지 정함 → routing

control plane 구현 방식 두 가지:

1. **Traditional (per-router control plane)** *(p.7)*: router마다 routing algorithm이 들어 있음. router끼리 정보를 주고받으면서 각자 자기 forwarding table을 계산
2. **SDN (Software-Defined Networking)** *(p.8)*: 원격 **controller**(서버)가 forwarding table을 계산해서 각 router에 내려줌. router 안에는 controller와 통신하는 **CA(control agent)**만 있음

차이는 **forwarding table을 누가 계산하냐**. traditional은 router 각자가, SDN은 중앙 controller가. router는 받은 table대로 forwarding만 함. 4장은 data plane, control plane은 5장 범위.

### 1-4. Network service model *(p.9~11)*

질문: "sender에서 receiver로 datagram을 실어 나르는 채널이 어떤 서비스를 보장해줘야 하나?"

보장할 수 있는 것:
- **datagram 하나 단위**: 도착 보장, 40ms 이내 도착 보장
- **datagram flow 단위**: 순서대로 도착, 최소 bandwidth 보장, packet 사이 간격 변화 제한

| Architecture | Service Model | Bandwidth | Loss | Order | Timing |
|---|---|---|---|---|---|
| Internet | best effort | none | no | no | no |
| ATM | Constant Bit Rate | constant rate | yes | yes | yes |
| ATM | Available Bit Rate | guaranteed min | no | yes | no |
| Internet | Intserv Guaranteed | yes | yes | yes | yes |
| Internet | Diffserv | possible | possibly | possibly | no |

시험 포인트는 첫 줄. **인터넷의 기본 서비스는 best effort**이고 아무것도 보장하지 않음.
- 도착 보장 X
- 도착 순서·타이밍 보장 X
- bandwidth 보장 X

"최선을 다해 보내보겠지만 책임은 안 진다." 그러면 TCP의 신뢰성은? → network layer가 아니라 **그 위 transport layer가 end host에서 따로 만들어내는 것**.

### 1-5. Best-effort가 왜 성공했나 *(p.12)*

1. **메커니즘이 단순해서** 널리 배포되기 쉬웠음
2. **bandwidth를 넉넉히 깔면** 음성·영상 같은 실시간 앱도 대부분 충분히 잘 돌아감
3. **datacenter, CDN** 같은 분산 서비스를 client 가까이 복제해두면, 멀리 갈 일이 줄어서 품질이 좋아짐
4. **elastic 서비스(TCP 같은)의 congestion control**이 혼잡을 알아서 조절

결론: "best-effort 모델의 성공은 반박하기 어렵다." 보장을 network에 넣는 대신 단순하게 두고, 부족한 건 edge와 인프라로 메운 것.

### 확인 질문

1. SDN에서 router 안에 남아 있는 건 뭐고, forwarding table은 누가 만들어?
   → CA, 원격 서버(controller). 덧붙여 router에는 **받은 table대로 forwarding하는 data plane**도 그대로 남아 있음. 빠지는 건 table을 계산하는 부분뿐.
2. 인터넷 network layer는 packet 도착도 순서도 보장 안 하는데, 웹페이지가 깨지지 않고 순서대로 오는 건 어디 덕분이야?
   → 처음엔 "분산서비스와 TCP"라고 답함. 분산 서비스(CDN, datacenter)는 서버를 사용자 가까이 둬서 경로를 짧게 하고 지연을 줄이는 것일 뿐, 경로가 짧아도 packet은 유실되거나 순서가 바뀔 수 있고 그걸 고치는 기능은 없음. 질문은 "잃어버리거나 순서가 바뀐 packet을 누가 바로잡냐"였음.
   → 최종 답: **host에서 일어나는 transport 계층의 TCP**. **network는 best effort만 하고, 신뢰성은 end host의 TCP가 만든다.** 이게 인터넷 설계의 큰 줄기라 5절(end-end argument)에서 다시 나옴.

---

## 2. What's inside a router *(p.13~41)*

전반은 **packet이 router를 통과하는 경로**(구조 → input port → lookup → switching fabric), 후반은 **막혔을 때 어떻게 되냐**(queuing, buffer, scheduling).
## 슬라이드 그림 참조 ㄱㄱ
### 2-1. Router 구조 *(p.14~15)*

**Router**: input port로 들어온 datagram을 forwarding table에 따라 switching fabric을 거쳐 알맞은 output port로 내보내는 장치.

| 구성요소 | 역할 | plane |
|---|---|---|
| **input ports** | packet 수신, table lookup | data |
| **switching fabric** | input → output으로 옮겨줌 | data |
| **output ports** | packet을 링크로 내보냄 | data |
| **routing processor** | routing 계산, table 관리 | control |

- **control plane**: **software**로 구현, **millisecond** 단위
- **data plane**: **hardware**로 구현, **nanosecond** 단위

왜 data plane은 hardware여야 하나: 100Gbps 링크면 packet이 몇 나노초마다 하나씩 들어옴. 소프트웨어로 처리하면 절대 못 따라감. 반대로 routing은 가끔만 계산하면 되니까 소프트웨어로도 충분.

p.15 비유는 **회전교차로**: 진입로 = input port, 로터리 = switching fabric, 출구 = output port, 관제소장 = routing processor.

### 2-2. Input port *(p.16~17)*

```
line termination → link layer protocol → lookup, forwarding / queueing → switch fabric
  (1계층: 비트 수신)    (2계층: Ethernet 등)    (3계층: 어디로?)
```

- **decentralized switching**: lookup을 중앙 processor가 아니라 **각 input port가 자기 메모리에 있는 forwarding table 사본으로 직접** 함. port마다 병렬 처리.
- 목표는 **line speed**로 처리하는 것. 들어오는 속도만큼 빨리 lookup해야 쌓이지 않음.
- 그래도 fabric으로 넘기는 속도보다 빨리 도착하면 **input port queuing** 발생 (2-5).

lookup 방식 두 가지:
- **destination-based forwarding**: **목적지 IP 주소만** 보고 결정. 전통적인 방식
- **generalized forwarding**: header의 **여러 필드 조합**(출발지 IP, port 등)으로 결정. 4절 SDN

### 2-3. Destination-based forwarding과 LPM *(p.18~22)*

p.18 table은 주소 **범위**마다 interface를 지정.

```
11001000 00010111 00010000 00000000 ~ 11001000 00010111 00010111 11111111 → 0
11001000 00010111 00011000 00000000 ~ 11001000 00010111 00011000 11111111 → 1
11001000 00010111 00011001 00000000 ~ 11001000 00010111 00011111 11111111 → 2
otherwise → 3
```

범위가 깔끔하게 안 나뉘면? → 범위 대신 **prefix**로 적고, 여러 개가 겹치면 **가장 긴 prefix**를 고름.

**Longest prefix matching**: forwarding table에서 destination address와 일치하는 가장 긴 prefix의 entry를 사용하는 것.

p.19 table:

| Destination Address Range | Link |
|---|---|
| `11001000 00010111 00010*** ********` | 0 |
| `11001000 00010111 00011000 ********` | 1 |
| `11001000 00010111 00011*** ********` | 2 |
| otherwise | 3 |

앞 16비트는 셋 다 같으니까 **3번째 바이트만** 보면 됨.

- **예제 1**: `11001000 00010111 00010110 10100001` → **interface 0**. 3번째 바이트가 `00010110`이라 `00011...`로 시작하는 1, 2번과는 안 맞음. **0번 entry 하나에만** 매칭되므로 longest match까지 갈 필요가 없는 케이스.
- **예제 2**: `11001000 00010111 00011000 10101010` → 1, 2번에 둘 다 매칭, 더 긴 1번을 골라 **interface 1**.

참고(노트 밖): 실제 router는 이 lookup을 nanosecond 안에 끝내려고 **TCAM**(Ternary Content Addressable Memory)을 씀. table 전체를 한 클럭에 비교하는 하드웨어.

### 2-4. Switching fabric *(p.24~28)*

**Switching fabric**: input port의 packet을 알맞은 output port로 물리적으로 옮겨주는 router 내부 연결망.

성능 지표는 **switching rate**. input이 N개고 각 line rate가 R이면, 이론적으로 **NR**까지 처리할 수 있어야 병목이 안 생김.

**(1) Memory** *(p.26)*: 1세대 router. 일반 컴퓨터처럼 **CPU가 직접** 처리.
- packet을 input port → **system memory**로 복사 → CPU가 lookup → memory → output port로 복사
- datagram 하나가 **bus를 2번** 지나감(들어올 때, 나갈 때). 속도가 **memory bandwidth**에 막힘.

**(2) Bus** *(p.27)*: CPU를 거치지 않고 input port memory → output port memory로 **공유 bus** 하나를 통해 바로 보냄.
- bus는 한 번에 packet 하나만 지나갈 수 있음. 여러 port가 동시에 쓰려고 하면 경쟁 → **bus contention**
- 속도가 **bus bandwidth**에 막힘. 예: Cisco 5600, 32Gbps bus. access router 정도면 충분.

**(3) Interconnection network** *(p.28)*: **crossbar**, **Clos network** 등. 원래 multiprocessor에서 CPU끼리 연결하려고 만든 것.
- 길이 여러 개라 **서로 다른 output으로 가는 packet은 동시에** 지나갈 수 있음. bus의 "한 번에 하나" 한계를 깸.
- **multistage switch**: 작은 switch를 여러 단 이어서 큰 n×n switch를 만듦(그림: 작은 switch들로 만든 8×8).
- **병렬성 활용**: 입구에서 datagram을 **고정 길이 cell**로 쪼개고 → fabric에서 cell 단위로 병렬 전송 → 출구에서 다시 datagram으로 **reassemble**.

정리: 병목 위치가 **memory → bus → (병렬화로 해소)** 순으로 바뀌어 감.

### 확인 질문

1. LPM 예제 1, 2의 interface 번호랑 이유 → 0, 1 / longest match (예제 1은 사실 하나에만 매칭)
2. bus 방식에서 서로 다른 output port로 가는 packet 두 개가 동시에 도착하면? crossbar라면?
   → bus: 경쟁이 생겨서 한쪽이 지연됨 / crossbar: 각자 지연 없이 잘 감.
   → 단, crossbar는 **서로 다른 output**으로 갈 때만 동시에 감. 둘 다 **같은 output**으로 가면 crossbar여도 한쪽이 기다려야 함. 이게 다음 HOL blocking으로 이어짐.

### 2-5. Input port queuing과 HOL blocking *(p.30)*

fabric이 모든 input port 속도의 합보다 느리면 input port에 packet이 쌓임:
- **queueing delay**
- buffer가 넘치면 **loss**

**HOL(Head-of-the-Line) blocking**: input queue 맨 앞 packet이 막히면, 그 뒤 packet은 자기가 갈 output이 비어 있어도 못 나가는 현상.

p.30 그림 상황:

```
input 1: [빨강→X] [초록→Y]
input 3: [빨강→X]
```

- input 1과 3의 맨 앞 빨강 둘 다 output X로 가려고 함 → **output port contention**. 한 번에 하나만 갈 수 있어서 input 3의 빨강이 먼저 감.
- input 1의 빨강은 기다려야 함.
- 문제는 그 **뒤의 초록**. 초록은 output Y로 가고 Y는 비어 있는데, queue는 FIFO라서 앞의 빨강이 빠질 때까지 못 나감.

비유: 마트 계산대 줄. 앞사람이 카드 결제에서 막혀 있으면 뒷사람은 옆 계산대가 비어 있어도 그 줄에 갇혀 있음.

### 2-6. Output port queuing *(p.31~32)*

```
switch fabric (NR) → datagram buffer → link layer (send) → line termination → link (R)
```

**fabric이 output으로 보내는 속도가 링크 속도 R보다 빠르면** output에 쌓임. p.32: 여러 input에서 동시에 같은 output으로 packet이 몰리면, 들어오는 속도는 최대 NR인데 나가는 속도는 R이라 buffer에 쌓임. 결과는 **queueing delay**, buffer가 넘치면 **loss**.

"This is a really important slide"인 이유: **인터넷에서 packet loss와 delay가 실제로 생기는 대표적인 곳이 여기**. 중간고사 1장의 queueing delay와 packet loss의 물리적 실체가 바로 router output buffer.

필요한 두 가지 정책:
- **drop policy**: buffer가 꽉 찼을 때 **누구를 버릴지** → 2-7
- **scheduling discipline**: 쌓인 packet 중 **누구부터 보낼지** → 2-8

### 2-7. Buffer management *(p.34)*

queue 추상화: `도착 → queue(대기실) → link(server, rate R) → 출발`

**drop** — buffer가 꽉 찼을 때:
- **tail drop**: 새로 **도착한 packet**을 버림. 가장 단순.
- **priority**: priority 기준으로 낮은 걸 골라서 버림(queue에 있던 걸 빼낼 수도 있음).

**marking** — 버리는 대신 혼잡 표시를 붙여 송신자에게 알림:
- **ECN**(Explicit Congestion Notification), **RED**(Random Early Detection)
- 꽉 차기 전에 미리 신호를 줘서 송신 측 TCP가 속도를 줄이게 만듦.

### 2-8. Packet scheduling *(p.35~38)*

**Packet scheduling**: output link로 다음에 보낼 packet을 고르는 방법.

**(1) FCFS** *(p.35)*: 도착한 순서대로. **FIFO**라고도 함.

**(2) Priority** *(p.36)*:
- 도착 traffic을 class로 분류해 class별 queue에 넣음. 분류할 때 **header의 어떤 필드든** 쓸 수 있음.
- 항상 **packet이 있는 queue 중 가장 높은 priority** 것부터 보냄.
- 같은 class 안에서는 FCFS.
- 그림: 1~5번 도착, 1, 3이 high, 2, 4, 5가 low → 출발 순서 **1 3 2 4 5**.
- 단점: high가 계속 들어오면 low는 영원히 못 나갈 수도 있음(starvation).

**(3) Round Robin** *(p.37)*:
- class별 queue를 **돌아가면서** 확인하고, 각 class에서 **완전한 packet 하나씩** 보냄.
- 모두가 공평하게 차례를 받음.

**(4) WFQ (Weighted Fair Queueing)** *(p.38)*:
- **일반화된 Round Robin**. class마다 가중치 wi.
- class i는 매 cycle마다 전체 중 **wi / Σwj** 비율만큼 서비스.
- 예: A=2, B=1, C=1이면 A는 2/4 = 50%.
- class별 **최소 bandwidth 보장**. 링크가 R이면 class i는 최소 R × wi/Σwj.

| 방식 | 기준 | 특징 |
|---|---|---|
| FCFS | 도착 순서 | 단순 |
| Priority | 우선순위 | low는 starvation 가능 |
| RR | 순번 | 공평 |
| WFQ | 가중치 비율 | 최소 bandwidth 보장 |

### 2-9. Sidebar: Network neutrality *(p.39~41)*

priority scheduling이 가능하다는 건, ISP가 **특정 traffic만 빠르게(또는 느리게)** 처리할 수 있다는 뜻 → 망중립성 논쟁.

**Network neutrality**: ISP가 traffic을 내용·출처에 따라 차별하지 않고 동등하게 다뤄야 한다는 원칙.

세 가지 관점:
- **기술적**: ISP가 자원을 어떻게 나눌지의 문제. 수단이 **scheduling과 buffer management**.
- **사회·경제적**: 표현의 자유 보호, 혁신과 경쟁 장려.
- **법적**: 나라마다 규칙이 다름.

**2015 미국 FCC Order** — "clear, bright line" 규칙 3가지:
1. **no blocking**: 합법적인 content, app, service, 무해한 device를 차단 금지
2. **no throttling**: 합법적인 traffic을 일부러 느리게 만드는 것 금지
3. **no paid prioritization**: 돈 받고 우선 처리해주는 것 금지

(1, 2는 "합리적인 network management"면 예외)

**ISP가 Title I이냐 Title II이냐** *(p.41)* — 미국 통신법(1934, 1996) 기준:
- **Title II (telecommunications service)**: **common carrier 의무** — 합리적인 요금, 차별 금지 → **규제 대상**. ISP를 여기 넣으면 망중립성을 강제할 수 있음.
- **Title I (information service)**: common carrier 의무 없음 → **규제 안 함**. 다만 FCC에 "직무 수행에 필요한 범위"의 권한은 있음.

ISP를 어디로 분류하냐가 망중립성 규제가 가능하냐를 가르는 핵심.

### 확인 질문

1. HOL blocking은 input queue와 output queue 중 어디서 생기고, 왜 거기서만 생겨?
   → input queue. output queue에 있는 packet은 **전부 같은 링크로 나가니까** 맨 앞 packet이 막혀도 뒤 packet이 대신 갈 다른 출구가 애초에 없음. "뒤 packet이 갈 수 있는데 못 가는" 상황 자체가 안 생김.
2. WFQ에서 weight가 3, 1, 1이고 링크가 10Mbps면, weight 3인 class의 최소 bandwidth는?
   → 10 × 3/5 = **6Mbps**

---

## 3. IP: the Internet Protocol *(p.42~80)*

4장에서 제일 크고 시험에도 제일 많이 나올 파트.
- **3-A**: IP 개관, datagram format, 주소, subnet, CIDR *(p.43~53)*
- **3-B**: DHCP, 주소 할당 계층 *(p.54~65)*
- **3-C**: NAT, IPv6 *(p.67~80)*

## 3-A. IP 개관과 주소 *(p.43~53)*

### 3-1. Internet network layer 구성 *(p.43)*

| 구성 | 하는 일 |
|---|---|
| **IP protocol** | datagram format, 주소 체계, packet 처리 규칙 |
| **routing protocol** (OSPF, BGP, SDN controller) | 경로 계산 → **forwarding table** 채움 |
| **ICMP protocol** | error 보고, router "signaling" |

위에는 transport layer(TCP, UDP), 아래에는 link/physical layer. routing과 ICMP는 5장, 4장은 IP protocol 자체에 집중.

### 3-2. IP datagram format *(p.44)*

**IP datagram**: IP header(보통 20바이트)와 상위 계층 segment(payload)로 이루어진 network layer의 전송 단위.

```
 0                  8                 16                 24               31
+------+----------+------------------+----------------------------------+
| ver  | head.len | type of service  |          length (total)          |
+------+----------+------------------+-------+--------------------------+
|        16-bit identifier            | flgs  |    fragment offset       |
+-----------------+------------------+-------+--------------------------+
| time to live    | upper layer      |         header checksum          |
+-----------------+------------------+----------------------------------+
|                    32-bit source IP address                           |
+-----------------------------------------------------------------------+
|                  32-bit destination IP address                        |
+-----------------------------------------------------------------------+
|                      options (if any)                                 |
+-----------------------------------------------------------------------+
|     ->  (여기부터 segment)    payload data (보통 TCP/UDP segment)      |
+-----------------------------------------------------------------------+
```

역할별로 묶기:

**(1) 해석 정보**
- **ver**: IP 버전 (4 또는 6)
- **head. len**: header 길이. options 때문에 길이가 바뀔 수 있어서 필요
- **length**: **datagram 전체** 길이(header + payload), 바이트 단위

**(2) 서비스 품질**
- **type of service**: 앞 6비트는 **diffserv**(우선순위 class), 뒤 2비트는 **ECN**(혼잡 표시). 2-7의 marking이 여기 찍힘

**(3) Fragmentation/reassembly**
- **16-bit identifier, flgs, fragment offset**: 큰 datagram이 쪼개졌을 때 어떤 원본의 조각인지·마지막 조각인지·원본에서 몇 번째 위치인지 표시

**(4) 전달 관련**
- **TTL(time to live)**: 남은 최대 hop 수. router를 지날 때마다 1씩 줄고, 0이 되면 버림. 경로에 loop가 생겨도 packet이 영원히 돌지 않게 막음
- **upper layer**: payload가 어떤 protocol인지(TCP/UDP). 수신 host가 어느 transport로 올릴지 정할 때 씀
- **header checksum**: header 오류 검출. TTL이 router마다 바뀌니까 checksum도 **router마다 다시 계산**

**(5) 주소**: **source / destination IP address** 각 32비트

**(6) 기타**: **options** — timestamp, 지나간 경로 기록 등

크기:
- 최대 64KB(length 필드가 16비트), 보통 1500바이트 이하
- **overhead**: TCP 20바이트 + IP 20바이트 = **40바이트** + app layer header

### 3-3. IP 주소와 interface *(p.45~47)*

**IP address**: host나 router의 **interface**에 붙는 32비트 식별자.

**Interface**: host/router와 물리 링크 사이의 연결 지점.

**IP는 장치가 아니라 interface에 붙는다.**
- router는 링크가 여러 개 연결돼 있으니 interface가 여러 개, **IP도 여러 개**
- host는 보통 1~2개(유선 Ethernet, 무선 WiFi). 노트북에 유선이랑 WiFi가 둘 다 연결돼 있으면 IP가 2개

**dotted-decimal 표기**: 8비트씩 끊어서 10진수로.
```
223.1.1.1 = 11011111 00000001 00000001 00000001
```

interface끼리 실제로 어떻게 연결되는지(Ethernet switch, WiFi base station)는 6, 7장 내용.

### 3-4. Subnet *(p.48~50)*

**Subnet**: 중간에 router를 거치지 않고 물리적으로 서로 직접 도달할 수 있는 interface들의 집합.

- **subnet part**(상위 비트): 같은 subnet이면 전부 같음
- **host part**(하위 비트): subnet 안에서 각 interface를 구분

p.48 그림: router 하나에 subnet 3개.
```
223.1.1.0/24   223.1.2.0/24   223.1.3.0/24
```
223.1.1.x끼리는 router 없이 바로 통신, 223.1.1.x → 223.1.2.x는 router를 거쳐야 함.

**subnet mask /24**: 상위 24비트가 subnet part.

**subnet 찾는 recipe** *(p.49)*: **interface를 host/router에서 전부 떼어내** 봄. 고립된 "섬"들이 생기는데, 그 섬 하나하나가 subnet.

p.50 연습: router 3개가 서로 연결된 그림에서 subnet은 **6개**.
- host가 붙은 subnet 3개: 223.1.1/24, 223.1.2/24, 223.1.3/24
- **router끼리 연결된 링크**도 각각 subnet: 223.1.7/24, 223.1.8/24, 223.1.9/24

시험 함정: host가 없어도 **router-router 사이의 링크 하나가 subnet 하나**. recipe대로 interface를 떼어내면 그 링크도 독립된 섬이 됨.

### 3-5. Classful addressing (obsolete) *(p.51~52)*

예전엔 subnet part 길이를 **첫 바이트의 앞 비트**로 고정.

| Class | 첫 비트 | 첫 바이트 범위 | network 부분 | block 크기 | 용도 |
|---|---|---|---|---|---|
| A | 0 | 0~127 | 첫 1바이트(/8) | 16,777,216 | unicast |
| B | 10 | 128~191 | 첫 2바이트(/16) | 65,536 | unicast |
| C | 110 | 192~223 | 첫 3바이트(/24) | 256 | unicast |
| D | 1110 | 224~239 | - | - | multicast |
| E | 1111 | 240~255 | - | - | reserved |

(block 수: A 128, B 16,384, C 2,097,152, D·E 각 1)

버려진 이유: 크기 선택지가 너무 극단적. host 2,000개짜리 조직이면 C(256개)는 너무 작고, B(65,536개)를 받으면 6만 개 넘게 낭비. 주소가 빠르게 고갈됨.

### 3-6. CIDR *(p.53)*

**CIDR(Classless InterDomain Routing)**: subnet part 길이를 class에 묶지 않고 임의의 비트 수로 정하는 주소 체계. "사이더".

- 표기: **a.b.c.d/x** (x = subnet part 비트 수)
- 예: `200.23.16.0/23`
```
11001000 00010111 0001000|0 00000000
|<------ subnet part 23bit ------>|<- host 9bit ->|
```
- host part 9비트 → 주소 2⁹ = 512개짜리 block

2,000개 조직이면 /21(2¹¹ = 2,048개)을 주면 됨. 필요한 만큼 딱 맞게 자를 수 있음.

### 확인 질문

1. router가 forwarding할 때 header checksum을 다시 계산해야 하는 이유? → **TTL 필드**가 router마다 1씩 줄면서 header 내용이 바뀌니까.
2. `10.0.0.0/22` block의 주소 개수? → 2¹⁰ = **1024개**
3. router 2개가 링크 하나로 직접 연결, 각 router에 host LAN 하나씩. subnet 개수? → host LAN 2개 + router 사이 링크 1개 = **3개**

## 3-B. 주소는 어떻게 받나 *(p.54~65)*

### 3-7. 두 가지 질문 *(p.54)*

1. **host**는 자기 host part를 어떻게 받나? → 3-8 **DHCP**
2. **network(조직)**는 자기 subnet part를 어떻게 받나? → 3-9 **ISP에서 할당**

host가 주소를 얻는 방법:
- sysadmin이 설정 파일에 직접 적음 (예: UNIX의 `/etc/rc.config`)
- **DHCP**로 서버에게 자동으로 받음 — "plug-and-play"

### 3-8. DHCP *(p.55~60)*

**DHCP(Dynamic Host Configuration Protocol)**: host가 네트워크에 접속할 때 서버로부터 IP 주소 등 네트워크 설정을 자동으로 받아오는 protocol.

**목표** *(p.55)*
- 쓰고 있는 주소의 **lease(임대) 갱신** 가능
- 주소 **재사용**. 접속해 있는 동안만 주소를 갖고 있다가 나가면 반납 → 주소 수보다 사용자가 많아도 됨
- 들어왔다 나갔다 하는 **mobile user** 지원(카페 WiFi 등)

**구성** *(p.56)*: 보통 DHCP server는 **router 안에 같이 있음(co-located)**. router에 연결된 모든 subnet에 서비스.

#### 4단계 교환 *(p.55, 57)*

외우는 법: **DORA** — Discover → Offer → Request → Ack.

p.57 예시 (DHCP server 223.1.2.5, 새로 온 client):

```
client                                               server(223.1.2.5)
  |                                                          |
  | 1. DHCP discover                                         |
  |   src 0.0.0.0:68  → dst 255.255.255.255:67               |
  |   yiaddr 0.0.0.0, transaction ID 654                     |
  |   "DHCP 서버 있어?"                                       |
  |--------------------------------------------------------->|
  |                                                          |
  | 2. DHCP offer                                            |
  |   src 223.1.2.5:67 → dst 255.255.255.255:68              |
  |   yiaddr 223.1.2.4, ID 654, lifetime 3600s               |
  |   "나 서버야. 이 주소 써도 돼"                            |
  |<---------------------------------------------------------|
  |                                                          |
  | 3. DHCP request                                          |
  |   src 0.0.0.0:68  → dst 255.255.255.255:67               |
  |   yiaddr 223.1.2.4, ID 655, lifetime 3600s               |
  |   "그 주소 쓸게"                                          |
  |--------------------------------------------------------->|
  |                                                          |
  | 4. DHCP ACK                                              |
  |   src 223.1.2.5:67 → dst 255.255.255.255:68              |
  |   yiaddr 223.1.2.4, ID 655, lifetime 3600s               |
  |   "확정. 이제 네 주소야"                                  |
  |<---------------------------------------------------------|
```

시험 포인트:
- **src 0.0.0.0**: client는 아직 주소가 없으니 "주소 없음"을 0.0.0.0으로.
- **dst 255.255.255.255**: 서버 주소를 모르니 LAN 전체에 **broadcast**. offer와 ack도 broadcast로 옴 — client가 아직 주소가 없어서 unicast로 받을 수가 없기 때문.
- **port 67/68**: server **67**, client **68**. DHCP는 **UDP** 위에서 돎.
- **yiaddr**: "your IP address", client에게 줄 주소. discover에서는 0.0.0.0, offer부터 223.1.2.4.
- **transaction ID**: 어떤 요청에 대한 응답인지 맞춰보는 번호. discover-offer가 654, request-ack가 655로 한 쌍씩.
- **lifetime 3600s**: lease 기간(1시간). 끝나기 전에 갱신해야 함.

offer 다음에 request를 한 번 더 보내는 이유: LAN에 DHCP 서버가 **여러 대** 있을 수 있음. offer가 여러 개 오면 client가 하나를 골라 "이걸로 할게"라고 broadcast. 다른 서버들도 그걸 보고 자기 offer가 선택 안 된 걸 앎.

**1, 2단계는 생략 가능** [RFC 2131]. 이전에 받았던 주소를 기억하면 바로 request부터. 그래서 discover, offer가 [optional].

#### DHCP는 IP 말고도 준다 *(p.58)*

ACK에 같이 담겨 오는 것:
- **first-hop router 주소** (= default gateway). 다른 subnet으로 보낼 때 일단 넘길 곳
- **DNS server**의 이름과 IP
- **network mask** (몇 비트가 subnet part인지)

이 셋에 IP까지 있어야 인터넷을 쓸 수 있음. 주소만 있고 gateway를 모르면 LAN 밖으로 못 나가고, DNS를 모르면 도메인 이름을 못 씀.

#### 캡슐화 관점 예시 *(p.59~60)*

```
DHCP request
  → UDP로 캡슐화 (port 67/68)
    → IP로 캡슐화 (dst 255.255.255.255)
      → Ethernet으로 캡슐화 (dst MAC FF:FF:FF:FF:FF:FF, broadcast)
```

1. frame이 LAN 전체에 broadcast되고, DHCP server가 있는 router가 받음.
2. router는 **Ethernet → IP → UDP → DHCP** 순으로 열어봄(demux).
3. server가 client IP, first-hop router IP, DNS server 이름·IP를 담은 **DHCP ACK**를 만들어 같은 방식으로 캡슐화해 돌려보냄.
4. client도 역순으로 demux해서 DHCP까지 올림.
5. 이제 client는 자기 IP, DNS server, first-hop router를 다 앎.

### 3-9. Network는 주소 블록을 어떻게 받나 *(p.61)*

**provider ISP가 가진 주소 공간의 일부를 할당받음.**

예: ISP가 `200.23.16.0/20`을 갖고 있으면 /23 8개로 쪼개서 조직에 나눠줌.

```
ISP block:      11001000 00010111 0001|0000 00000000   200.23.16.0/20

Organization 0: 11001000 00010111 0001000|0 00000000   200.23.16.0/23
Organization 1: 11001000 00010111 0001001|0 00000000   200.23.18.0/23
Organization 2: 11001000 00010111 0001010|0 00000000   200.23.20.0/23
...
Organization 7: 11001000 00010111 0001111|0 00000000   200.23.30.0/23
```

/20 → /23이면 비트가 3개 늘어나니 2³ = 8개 블록. 그 3비트가 000~111로 조직 번호가 됨. 3번째 바이트가 16, 18, 20, ..., 30으로 2씩 느는 것도 이 때문.

### 3-10. Hierarchical addressing과 route aggregation *(p.62~64)*

**Route aggregation**: 여러 개의 작은 prefix를 이를 포함하는 큰 prefix 하나로 묶어서 광고하는 것.

p.62:
- **Fly-By-Night-ISP**는 조직 0~7의 /23 8개를 하나하나 광고하지 않고 "**200.23.16.0/20**으로 시작하는 건 전부 나한테 보내"라고 **하나만** 광고.
- **ISPs-R-Us**는 "**199.31.0.0/16**으로 시작하는 건 나한테"라고 광고.

인터넷의 다른 router들은 table에 entry 하나만 있으면 됨. 계층적으로 주소를 나눠준 덕분.

**조직이 ISP를 옮기면?** *(p.63~64)*

Organization 1(200.23.18.0/23)이 주소를 그대로 들고 ISPs-R-Us로 갈아탐.
- ISPs-R-Us: "**199.31.0.0/16 또는 200.23.18.0/23**" 광고. Organization 1에 대한 **더 구체적인 route(more specific route)** 추가.
- Fly-By-Night: 여전히 200.23.16.0/20 광고.

200.23.18.x로 가는 packet은 두 entry에 다 걸림.
```
200.23.16.0/20 → Fly-By-Night
200.23.18.0/23 → ISPs-R-Us
```
**longest prefix matching**이 /23을 골라 ISPs-R-Us로 감. Fly-By-Night가 광고를 고칠 필요 없이, 더 긴 prefix가 예외를 처리. LPM이 실제로 쓰이는 이유.

### 3-11. 주소 관리 마무리 *(p.65)*

**ISP는 주소 블록을 어디서?** → **ICANN**(Internet Corporation for Assigned Names and Numbers)
- **5개 regional registry(RR)**를 통해 할당. RR은 다시 local registry에 나눠줄 수 있음.
- DNS root zone 관리, TLD(.com, .edu 등) 관리 권한 위임.

할당 계층: **ICANN → RR → (local registry) → ISP → 조직 → host(DHCP)**

**32비트로 충분한가?**
- ICANN이 마지막 IPv4 블록을 RR에 할당한 게 **2011년**. 사실상 고갈.
- 해결책: **NAT**(고갈 완화)와 **IPv6**(128비트 주소).
- Vint Cerf: "Who the hell knew how much address space we needed?" — IPv4를 32비트로 정한 걸 돌아보며.

### 확인 질문

1. DHCP offer는 왜 unicast가 아니라 broadcast? → client가 아직 IP가 없어서 그 주소로 보낼 수가 없음.
2. 이전 주소를 기억하는 client가 생략할 수 있는 단계? → **discover, offer**
3. `200.23.16.0/20`을 /22로 쪼개면 몇 개, 두 번째 블록은?
   → 처음엔 "8개 / 200.23.20.0/22"라고 답함. 주소는 맞았지만 개수가 틀림.
   → 블록 개수는 **prefix가 몇 비트 길어졌냐**로 정해짐. 늘어난 비트 수가 k면 2^k개. (3-9 예시는 /20 → /23, k = 3이라 8개)
   → 확인법: 블록 하나가 3번째 바이트 기준 얼마씩 차지하는지 보고 16부터 /20 범위 끝(31)까지 몇 칸이 들어가는지 셈.
   → 최종: /20 → /22는 2비트 늘어나니 2² = **4개**. 블록 하나가 3번째 바이트 기준 4씩 차지해서 16, **20**, 24, 28.

## 3-C. NAT와 IPv6 *(p.67~80)*

### 3-12. NAT *(p.67~72)*

**NAT(Network Address Translation)**: 내부 네트워크의 여러 장치가 공인 IPv4 주소 하나를 같이 쓰도록, router가 나가고 들어오는 datagram의 주소와 port를 바꿔주는 기술.

#### 기본 구조 *(p.67)*

```
     local network (10.0.0/24)              |        나머지 인터넷
                                            |
  10.0.0.1  ─┐                              |
  10.0.0.2  ─┼── [NAT router] 10.0.0.4 | 138.76.29.7 ───── ...
  10.0.0.3  ─┘                              |
```

- **안쪽**에서는 평소처럼 10.0.0.x 주소끼리 통신.
- **밖으로 나가는** datagram은 전부 source IP가 **138.76.29.7 하나**로 바뀜. 대신 **source port 번호가 서로 다름**. 이 port 번호로 내부의 누구인지 구분.

#### Private address *(p.71)*

내부 장치들은 **private IP 주소**를 씀. 로컬 네트워크 안에서만 의미가 있고, 인터넷 router는 이 주소로 가는 packet을 라우팅하지 않음.

| 범위 | 개수 |
|---|---|
| 10.0.0.0 ~ 10.255.255.255 (10/8) | 2²⁴ |
| 172.16.0.0 ~ 172.31.255.255 (172.16/12) | 2²⁰ |
| 192.168.0.0 ~ 192.168.255.255 (192.168/16) | 2¹⁶ |

집 공유기에서 받는 192.168.0.x가 바로 이것. 전 세계 수많은 집이 같은 192.168.0.2를 동시에 써도 문제없음. 밖에서는 각 집의 공인 IP 하나만 보이니까.

#### 장점 *(p.68)*

1. ISP에게 받을 IP가 장치 수와 상관없이 **하나**
2. 내부 주소를 바꿔도 **외부에 알릴 필요 없음**
3. ISP를 바꿔도 **내부 주소는 그대로**
4. **보안**: 외부에서 내부 장치를 직접 지정해서 접근할 수 없음. 안 보이니까.

#### 동작 방식 *(p.69)*

NAT router가 투명하게(장치들이 모르게) 하는 일:

1. **나가는 datagram**: (source IP, port) → (NAT IP, **새 port**)로 바꿈
2. **NAT translation table**: 그 변환 쌍을 기록
3. **들어오는 datagram**: destination의 (NAT IP, 새 port)를 table에서 찾아 원래 (내부 IP, port)로 되돌림

#### 예시 *(p.70)*

```
① 10.0.0.1이 웹서버로 요청
   S: 10.0.0.1, 3345    D: 128.119.40.186, 80
                 │
② NAT router가 source를 바꾸고 table에 기록
   S: 138.76.29.7, 5001 D: 128.119.40.186, 80

   NAT translation table
   WAN side             LAN side
   138.76.29.7, 5001 ↔ 10.0.0.1, 3345
                 │
③ 웹서버가 응답 (서버는 138.76.29.7만 앎)
   S: 128.119.40.186, 80   D: 138.76.29.7, 5001
                 │
④ NAT router가 table 보고 destination 복원
   S: 128.119.40.186, 80   D: 10.0.0.1, 3345
```

포인트: **웹서버는 10.0.0.1의 존재를 전혀 모름**. 138.76.29.7:5001이랑 통신한다고 생각함.

#### NAT는 논쟁적이다 *(p.72)*

- **router는 3계층까지만 처리해야 함.** 그런데 NAT는 4계층인 port 번호를 건드림. "router는 3계층까지만 연다"는 원칙을 깸.
- 주소 부족은 NAT 같은 땜질이 아니라 **IPv6로 해결**해야 함.
- **end-to-end argument 위반**: 중간 장치가 통신 내용을 조작하면 안 된다는 원칙(5절).
- **NAT traversal 문제**: NAT 뒤에 서버가 있으면 외부 client가 어떻게 접속? 외부에서 먼저 들어오는 packet은 table에 기록이 없으니 어디로 보낼지 모름.

그럼에도 **가정·기관 네트워크, 4G/5G 셀룰러망**에서 광범위하게 쓰임. 현실적으로 너무 유용.

### 3-13. IPv6 *(p.73~80)*

**IPv6**: 128비트 주소와 40바이트 고정 길이 header를 쓰는 차세대 IP 버전.

#### 동기 *(p.73)*

- **초기 동기**: 32비트 IPv4 주소가 곧 다 떨어질 것.
- **추가 동기**:
  - **40바이트 고정 header**로 router의 처리·forwarding 속도 향상. 길이가 고정이면 하드웨어가 파싱하기 쉬움.
  - **flow** 단위로 다른 처리.

#### IPv6 datagram format *(p.74)*

```
+-----+------+---------------------------------------------+
| ver | pri  |              flow label                     |
+-----+------+-----------------+--------------+------------+
|   payload len                | next hdr     | hop limit  |
+------------------------------+--------------+------------+
|            source address (128 bits)                     |
+----------------------------------------------------------+
|          destination address (128 bits)                  |
+----------------------------------------------------------+
|                   payload (data)                         |
+----------------------------------------------------------+
```

| IPv6 | 역할 | IPv4 대응 |
|---|---|---|
| ver | 버전(6) | ver |
| **pri** | flow 안 datagram 간 우선순위 | type of service |
| **flow label** | 같은 flow의 datagram 식별 | (없음) |
| payload len | payload 길이 | length(전체 길이) |
| next hdr | 상위 protocol | upper layer |
| hop limit | 남은 hop 수 | TTL |
| src/dst address | **128비트** | 32비트 |

flow label: 슬라이드에서 "flow 개념은 잘 정의돼 있지 않다"고 짚음.

**IPv4에서 없어진 것 3가지** (시험에 제일 잘 나옴):

1. **checksum 없음**: router마다 다시 계산하던 부담을 없애 처리 속도를 높이려고. 오류 검출은 link layer와 transport layer에도 있음.
2. **fragmentation/reassembly 없음**: router에서 쪼개지 않음. 너무 크면 버리고 송신자에게 알림.
3. **options 없음**: 대신 **next header**로 확장 header를 이어 붙일 수 있음.

셋 다 같은 방향: **router가 할 일을 줄여서 빠르게 만드는 것.**

#### IPv4 → IPv6 전환: tunneling *(p.75~78)*

전 세계 router를 한날한시에 업그레이드할 수 없음 → **"flag day" 없음**. IPv4 router와 IPv6 router가 섞인 상태로 돌아가야 함.

**Tunneling**: IPv6 datagram 전체를 IPv4 datagram의 payload에 넣어서 IPv4 구간을 통과시키는 방법. "packet within a packet". 4G/5G 같은 다른 맥락에서도 많이 쓰임.

```
+---------------------------------------------------------+
| IPv4 header (src B, dst E) | IPv4 payload:              |
|                            | +-------------------------+|
|                            | | IPv6 header (src A, dst F)|
|                            | | UDP/TCP payload          ||
|                            | +-------------------------+|
+---------------------------------------------------------+
```

p.76~77 비교:
- IPv6 router 둘이 **Ethernet**으로 연결 → IPv6 datagram이 link-layer frame의 payload로. 평소랑 같음.
- IPv6 router 둘이 **IPv4 네트워크**로 연결 → IPv6 datagram이 **IPv4 datagram의 payload**로. IPv4 네트워크를 하나의 링크처럼 씀.

p.78 예시:

```
logical view:   A ──── B ════════ E ──── F       (전부 IPv6처럼 보임)
                IPv6   IPv6/v4    IPv6/v4  IPv6

physical view:  A ──── B ── C ── D ── E ──── F
                       └─ IPv4 구간 ─┘
```

1. **A → B**: 평범한 IPv6 datagram (src A, dst F, flow X)
2. **B**: 그 IPv6 datagram을 통째로 IPv4 datagram(**src B, dst E**)에 넣음
3. **B → C → D → E**: C, D는 IPv4 router라 바깥 IPv4 header만 보고 forwarding. 안에 IPv6가 있는지 모름
4. **E**: IPv4 header를 벗기고 IPv6 datagram을 꺼냄
5. **E → F**: 다시 평범한 IPv6로 전달

**주소가 두 겹**:
- 안쪽 IPv6 header: **A → F** (진짜 출발지·목적지)
- 바깥 IPv4 header: **B → E** (터널 입구·출구)

#### IPv6 보급 현황 *(p.79~80)*

- Google: 약 **40%**의 client가 IPv6로 접속(2023)
- NIST: 미국 정부 도메인의 **1/3**이 IPv6 지원
- 보급에 **25년 넘게** 걸리는 중. 같은 기간 WWW, social media, streaming, gaming, telepresence 같은 application 계층 변화는 엄청 빨랐음.

슬라이드의 "Why?": network layer는 모든 router와 host에 박혀 있어서 바꾸려면 전 세계 장비를 다 바꿔야 하고, application은 edge에서 각자 바꾸면 되기 때문. 5절 hourglass와 이어짐.

### 확인 질문

1. NAT 뒤 10.0.0.2에서 게임 서버를 열었는데, 외부 친구가 138.76.29.7로 접속하면 왜 안 돼?
   → "내부의 구체적인 host IP를 알지 못함"이라고 답함. 방향은 맞음. 정확히는 **NAT router가** 모르는 것. 이 packet은 밖에서 먼저 들어온 거라 NAT translation table에 entry가 없음. 그래서 NAT router가 10.0.0.1, 2, 3 중 누구에게 넘길지 결정할 수 없음. (그래서 공유기에서 "포트 포워딩"으로 table entry를 미리 수동으로 박아둠.)
2. IPv6에서 checksum을 없앤 이유는?
   → "없어도 다른 계층에서 검증이 가능하니까"라고 답함. 이건 **없애도 괜찮은 근거**이고, **없앤 목적**은 따로 있음 → 4절 뒤 확인 질문에서 다시 물음.
3. p.78 tunneling에서 C router가 보는 destination 주소는? → **E**. C는 바깥 IPv4 header만 봄.

---

## 4. Generalized Forwarding, SDN *(p.81~91)*

### 4-1. Match plus action *(p.82)*

**Match plus action**: 도착한 packet의 header 비트가 어떤 패턴과 맞으면(match) 정해진 동작(action)을 하는 것.

- **destination-based forwarding**: match = destination IP **하나만**, action = forward **하나만**
- **generalized forwarding**: match = **여러 header 필드**, action = **drop / copy / modify / log** 등 다양

destination-based는 generalized의 특수한 경우. 2-2에서 예고했던 것.

### 4-2. Flow table *(p.83~84)*

generalized forwarding에서는 forwarding table을 **flow table**이라고 부름.

**Flow**: link·network·transport 계층의 header 필드 값으로 정의되는 packet 묶음.

| 구성 | 내용 |
|---|---|
| **match** | header 필드의 패턴 값 |
| **actions** | drop, forward, modify, controller로 전송 |
| **priority** | 패턴이 겹칠 때 어느 걸 적용할지 |
| **counters** | 매치된 바이트 수, packet 수 |

예 (`*` = wildcard):
```
src=*.*.*.*,   dest=3.4.*.*  → forward(2)
src=1.2.*.*,   dest=*.*.*.*  → drop
src=10.1.2.3,  dest=*.*.*.*  → send to controller
```

priority가 필요한 이유: src 1.2.0.1, dest 3.4.0.1인 packet은 첫째와 둘째 규칙에 둘 다 걸림. forward할지 drop할지 정해줘야 함. destination-based에서는 LPM이 이 역할을 했는데, 필드가 여러 개면 "더 긴 것"이라는 기준이 안 통하니까 priority를 따로 줌.

### 4-3. OpenFlow *(p.85~87)*

**OpenFlow**: generalized forwarding의 flow table을 정의하고 controller가 이를 설치하는 표준 protocol.

**entry 구조** *(p.85)*: **Match + Action + Stats**(packet, byte counter)

**Action 4가지**:
1. port(들)로 forward
2. drop
3. header 필드 수정(modify)
4. encapsulate해서 **controller로** 보냄

**match할 수 있는 필드**:

| 계층 | 필드 |
|---|---|
| (switch) | Ingress Port |
| link | Src MAC, Dst MAC, Eth Type, VLAN ID, VLAN Pri |
| network | IP Src, IP Dst, IP Proto, IP ToS |
| transport | TCP/UDP Src Port, TCP/UDP Dst Port |

2, 3, 4계층을 다 볼 수 있다는 게 핵심. router는 원래 3계층까지만 본다고 했는데 여기선 그 경계가 없음.

**예시** *(p.86~87)*

| 용도 | Match | Action | 의미 |
|---|---|---|---|
| destination-based forwarding | IP Dst = 51.6.0.8 | port6 | 그 주소로 가는 건 port 6으로 |
| firewall | TCP dst port = 22 | drop | ssh 접속 전부 차단 |
| firewall | IP Src = 128.119.1.1 | drop | 그 host가 보낸 건 전부 차단 |
| L2 forwarding | MAC dst = 22:A7:23:11:E1:02 | port3 | 그 MAC으로 가는 frame은 port 3으로 |

### 4-4. OpenFlow abstraction *(p.88)*

이 절의 핵심: match+action 하나로 **서로 다른 장치들을 다 표현**.

| 장치 | Match | Action |
|---|---|---|
| **Router** | 가장 긴 destination IP prefix | link로 forward |
| **Switch** | destination MAC | forward 또는 flood |
| **Firewall** | IP 주소, TCP/UDP port | permit 또는 deny |
| **NAT** | IP 주소, port | 주소·port rewrite |

원래는 router, switch, firewall, NAT가 각각 다른 전용 장비였음. 그런데 전부 "어떤 필드를 보고 → 뭘 한다"로 똑같이 표현됨. **같은 하드웨어에 table만 다르게 넣으면** 어떤 장치든 될 수 있음.

### 4-5. OpenFlow 예시: network-wide 동작 *(p.89~90)*

```
         h1(10.1.0.1) h2(10.1.0.2)
                  \    /
                   [s1]
              4 /       \
               /         \
            [s3]---------[s2]
           /    \       /    \
  h5(10.3.0.5) h6(10.3.0.6)  h3(10.2.0.3) h4(10.2.0.4)

            controller ─── s1, s2, s3 전부에 table 설치
```

**목표**: h5, h6에서 h3, h4로 가는 datagram은 **s1을 경유해서** s2로. (s3-s2 직접 링크가 있지만 일부러 돌아감)

```
s3: IP Src = 10.3.*.* & IP Dst = 10.2.*.*                     → forward(3)   (s1 쪽으로)
s1: ingress port = 1 & IP Src = 10.3.*.* & IP Dst = 10.2.*.*  → forward(4)   (s2 쪽으로)
s2: ingress port = 2 & IP Dst = 10.2.0.3                      → forward(3)   (h3으로)
s2: ingress port = 2 & IP Dst = 10.2.0.4                      → forward(4)   (h4로)
```

switch 하나하나는 자기 table만 보고 local하게 움직이는데, **controller가 table들을 맞춰서(orchestrated) 설치하면 네트워크 전체 동작이 만들어짐**. 일반 routing이었으면 최단 경로인 s3 → s2로 갔을 텐데, 출발지 주소까지 보고 경로를 정책대로 바꿈. destination-based로는 불가능한 일.

### 4-6. Summary *(p.91)*

- match+action은 **어떤 계층이든** header 비트를 match하고 action을 함.
- local action(drop, forward, modify, controller로 전송)을 조합해서 **network 전체 동작을 "프로그래밍"**.
- **network programmability**의 단순한 형태.
  - 역사적 뿌리: **active networking**
  - 오늘날 더 일반화된 버전: **P4**(p4.org)

---

## 5. Middleboxes *(p.92~101)*

### 5-1. Middlebox *(p.93~94)*

**Middlebox (RFC 3234)**: source와 destination 사이 경로에서, 표준 IP router 기능 **외의** 기능을 수행하는 모든 중간 장치.

| Middlebox | 주로 있는 곳 |
|---|---|
| **NAT** | 가정, cellular, 기관 |
| **Firewall, IDS** | 기업, 기관, 서비스 제공자, ISP |
| **Load balancer** | 기업, 서비스 제공자, data center, mobile net |
| **Cache** | 서비스 제공자, mobile, CDN |
| **Application-specific** | 서비스 제공자, 기관, CDN |

발전 방향 (4절과 이어짐):
1. **처음**: 기능마다 전용 독점(proprietary, closed) 하드웨어
2. **"whitebox" 하드웨어 + open API**: 범용 하드웨어에 match+action으로 기능을 프로그래밍. 혁신과 차별화가 **소프트웨어**로 넘어감
3. **SDN**: control과 설정을 (논리적으로) 중앙에서 관리, 보통 cloud에 위치
4. **NFV(Network Functions Virtualization)**: whitebox 네트워킹·컴퓨팅·스토리지 위에서 network 기능을 소프트웨어 서비스로

4-4의 "table만 바꾸면 어떤 장치든 된다"가 현실에서 이렇게 이어진 것.

### 5-2. IP hourglass *(p.95~96)*

```
    HTTP  SMTP  RTP  QUIC  DASH        ← 위: 많은 protocol
          TCP     UDP
              \   /
               IP                       ← thin waist: 하나뿐
              /   \
    Ethernet  PPP  PDCP  WiFi  Bluetooth
    copper    radio   fiber             ← 아래: 많은 protocol
```

**Thin waist**: 인터넷의 network layer protocol은 **IP 하나뿐**이고, 인터넷에 연결된 수십억 개 장치가 전부 이걸 구현해야 함.

위아래로는 protocol이 얼마든지 늘어날 수 있지만 가운데는 IP 하나라서, 무엇이든 IP 위에서 돌고 IP는 무엇 위에서든 돌 수 있음. 인터넷 확장성의 비결. 동시에 IPv6 보급이 느린 이유 — 허리는 모두가 공유하니까 바꾸기가 제일 어려움.

**at middle age** *(p.96)*: 인터넷이 중년이 되면서 허리에 **"love handles"(옆구리 군살)**. 네트워크 안에서 동작하는 middlebox(cache, firewall 등)를 비유. 원래 얇아야 할 허리가 두꺼워지고 있다는 것.

### 5-3. 인터넷 아키텍처 원칙 *(p.97)*

RFC 1958: 인터넷 커뮤니티는 "아키텍처는 없고 전통만 있다"고 말하겠지만, 일반적으로 **목표는 connectivity, 도구는 IP, intelligence는 network 안이 아니라 end to end에**라고 믿는다.

3가지 기본 신념:
1. **simple connectivity**
2. **IP protocol: 좁은 허리(narrow waist)**
3. **intelligence와 복잡성은 network edge에**

### 5-4. End-end argument *(p.98~99)*

```
end-end 구현:      host ──── router ──── router ──── host
                  [RDT]                              [RDT]
                   양 끝 transport에서만

hop-by-hop 구현:   host ──── router ──── router ──── host
                     [RDT]       [RDT]       [RDT]
                    링크마다
```

reliable data transfer, congestion control 같은 기능은 network 안(hop-by-hop)이나 edge(end-end)에 구현할 수 있음.

**End-to-end argument** (Saltzer, Reed, Clark 1981): 어떤 기능은 통신의 **양 끝에 있는 application의 지식과 도움이 있어야만 완전하고 올바르게** 구현할 수 있다. 그러니까 그 기능을 통신 시스템 자체에 넣는 건 불가능하다. (다만 network가 불완전한 버전을 제공하는 건 **성능 향상용**으로는 쓸모 있을 수 있다.)

예: 모든 hop에서 신뢰성을 보장해도 **router 메모리 안에서** 데이터가 깨질 수 있음. 링크 단위 검사는 그걸 못 잡음. 결국 양 끝에서 한 번 더 확인해야 하니까 진짜 보장은 end-end에서만 가능. network 안에 넣은 건 중복.

이 원칙으로 연결되는 것들:
- **1절**: network는 best effort, 신뢰성은 end host의 **TCP**가 만든다.
- **3-12**: NAT가 논쟁적인 이유 중 하나가 **end-to-end argument 위반**.
- **3-13**: IPv6가 checksum을 뺀 것도 같은 맥락.

### 5-5. Intelligence는 어디에? *(p.100)*

| 시대 | intelligence 위치 |
|---|---|
| 20세기 전화망 | **network switch** 안 (단말은 전화기일 뿐) |
| 인터넷 (2005 이전) | **edge** (host) |
| 인터넷 (2005 이후) | **programmable network device** + edge + 대규모 application 인프라 |

전화망은 network가 똑똑하고 단말이 멍청했고, 초기 인터넷은 정반대. SDN, middlebox가 나오면서 지금은 network 안에도 다시 intelligence가 들어오고 있음. 4장 전체 흐름이 이 표 하나에 요약됨.

### 확인 질문 (답 요청함)

1. IPv6가 checksum, fragmentation, options를 없앤 **공통 목적**은?
   → **router의 처리 부담을 줄여 forwarding 속도를 높이는 것.** checksum은 TTL(hop limit)이 바뀔 때마다 router가 재계산해야 했고, fragmentation은 router가 쪼개는 작업이었고, options는 header 길이를 가변으로 만들어 파싱을 느리게 했음. 셋을 빼서 40바이트 고정 header가 됨. "다른 계층에서 검증 가능"은 checksum을 빼도 **괜찮은 근거**(end-to-end argument)이지 목적은 아님.
2. OpenFlow firewall로 "외부에서 들어오는 ssh(22번)만 막고 나머지는 통과"시키려면 match에 어떤 필드?
   → **TCP dst port = 22**로 ssh를 잡고, "외부에서 들어오는" 걸 구분하려면 **Ingress Port**(외부 링크가 연결된 port)를 같이 match. action은 drop. 나머지는 priority가 더 낮은 forward 규칙으로 통과. (IP Src를 내부 prefix가 아닌 것으로 구분하는 방법도 있지만, "들어오는 방향"은 ingress port가 가장 직접적.)
3. 모든 링크가 오류 없이 전달을 보장해도 양 끝 host에서 또 검사해야 하는 이유는?
   → 링크 단위 보장은 **링크 위에서의** 오류만 잡음. router 메모리·buffer 안에서 깨지거나, router가 packet을 버리거나, 송신 host 자체의 오류는 못 잡음. 데이터가 제대로 왔는지는 **양 끝의 application/transport만 최종 판단**할 수 있음. 그래서 end-end 검사는 어차피 필요하고, 링크 단위 검사는 성능 향상용일 뿐.
4. (종료 확인) 4장 전체 한 문단 요약
   → network layer는 best effort로 datagram을 host에서 host까지 나르고, 신뢰성은 end host(TCP)에 맡긴다. router 안에서는 input port가 destination IP를 forwarding table과 **longest prefix matching**해 output port를 정하고, switching fabric(memory → bus → interconnection network)이 옮기며, 속도 차이로 input(HOL blocking)·output queue에 쌓이면 delay와 loss가 생기고 drop policy와 scheduling(FCFS, priority, RR, WFQ)이 처리한다. IP 주소는 interface에 붙는 32비트로 subnet part/host part로 나뉘며(CIDR), 조직은 ISP에게 블록을(ICANN → RR → ISP, route aggregation과 LPM), host는 DHCP(DORA)로 주소·gateway·DNS·mask를 받는다. 주소 고갈은 NAT(공인 IP 하나 + port 변환)와 IPv6(128비트, 고정 header, tunneling으로 전환)로 대응한다. generalized forwarding은 match+action으로 여러 계층 필드를 보고 다양한 action을 해서 router·switch·firewall·NAT를 하나로 통합하고, controller가 table을 설치해 network 전체 동작을 프로그래밍(SDN)할 수 있게 했다. 그 결과 IP라는 thin waist 주변에 middlebox가 늘며 intelligence가 edge에서 다시 network 안으로 일부 들어오고 있다.

---

## Self-study

- IPv6가 checksum, fragmentation, options를 없앤 공통 목적은?
- OpenFlow로 firewall을 만들 때, "외부에서 들어오는 ssh(22번)만 막고 나머지는 다 통과"시키려면 match에 어떤 필드를 써야 해?
- end-to-end argument에 따르면, 모든 링크가 오류 없이 전달을 보장해도 양 끝 host에서 또 검사해야 하는 이유는?
- 4장 전체를 한 문단으로 요약해봐. router 하나가 datagram을 처리하는 과정 + IP 주소가 어떻게 주어지는지 + generalized forwarding이 뭘 바꿨는지를 네 말로.
