# Chapter 6 수업노트: The Link Layer and LANs

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

## 시험 범위 : 기말

배포된 PDF는 발췌본이라 error detection, Ethernet frame, switch, VLAN은 없다.

진행 순서
1. Multiple access 문제와 MAC protocol 3분류 *(p.17~24, 39)*
2. CSMA와 CSMA/CD *(p.29~31)*
3. Ethernet CSMA/CD와 backoff *(p.32)*
4. MAC address vs IP address *(p.41~43)*
5. ARP *(p.44~47)*
6. 다른 subnet으로 보내기 *(p.48~53)*

---

## 1. Multiple access *(p.17~24, 39)*

**Link layer**: 바로 옆에 연결된 node까지 frame을 전달하는 계층.

**node**: link layer에서 frame을 주고받는 장치 전부. host뿐 아니라 router, WiFi AP, switch도 node다.

```
[laptop] ~~WiFi~~ [AP] ---- [switch] ---- [router]
 node              node      node          node
```

WiFi에선 laptop만 channel을 쓰는 게 아니라 AP도 같은 공기에 frame을 쏘니까, AP도 순서를 다투는 node 중 하나다.

**link**: 이웃한 node 둘(또는 여럿)을 잇는 통신 구간. 두 종류가 있다.
- **point-to-point**: Ethernet switch와 host 사이 link, dial-up의 PPP
- **broadcast**(선이나 매체를 공유): 옛날 Ethernet, cable의 upstream HFC, 802.11, 4G·satellite

multiple access는 broadcast link에서 생기는 문제다. 다음 차례는 MAC address, ARP, 다른 subnet routing 같은 LAN 주제로 이어진다.

### 풀려는 질문
여러 명이 선 하나(또는 공기)를 같이 쓰는데, 누가 언제 말할 것인가?

A, B가 같은 WiFi에서 동시에 전송하면 신호가 섞여 둘 다 깨진다. 이게 **collision**(node가 동시에 둘 이상의 signal을 받는 것)이다.

**multiple access protocol(MAC protocol)**: 공유 channel을 node들이 어떻게 나눠 쓸지 정하는 분산 알고리즘. 조정용 선(out-of-band channel)이 따로 없어서 조율도 그 channel로 해야 한다.

### 이상적인 조건 (channel 속도 R)
- 혼자 보내면 R을 다 씀
- M명이 보내면 각자 평균 R/M
- 중앙 관리자도, clock·slot 동기화도 없음
- 단순함

### 해결 방식 3가지

| 분류 | 방법 | 예 |
| --- | --- | --- |
| channel partitioning | 시간·주파수·code로 쪼개서 전용 할당 | TDM, FDM |
| random access | 안 쪼개고 그냥 보냄, 충돌하면 복구 | ALOHA, slotted ALOHA, CSMA, CSMA/CD(Ethernet), CSMA/CA(802.11) |
| taking turns | 차례대로, 보낼 게 많으면 더 길게 | central site의 polling, token passing(Bluetooth, FDDI, token ring) |

- random access는 보낼 게 있으면 full rate R로 보내고 node 간 사전 조정이 없다. protocol이 정하는 것은 **충돌 감지 방법**과 **복구 방법**(예: 지연 후 재전송)이다.
- 시험 포인트: 분류와 예시 짝짓기. Ethernet은 CSMA/CD, 802.11은 CSMA/CA.

### 확인 문제
WiFi에 노트북 10대가 붙어 있는데 1대만 전송 중이다. TDM 10칸 방식과 random access 방식에서 그 1대가 낼 수 있는 속도는?

답: **R/10과 R**. TDM은 남의 칸이 비어 있어도 못 쓰고, random access는 혼자면 channel 전체를 쓴다.

## 2. CSMA와 CSMA/CD *(p.29~31)*

### 풀려는 질문
막 보내면 자꾸 부딪히는데, 어떻게 덜 부딪히고 덜 낭비할까?

- **CSMA**: 보내기 전에 channel을 듣고, 조용하면 보내고 누가 쓰고 있으면 기다리는 방식 (비유: 남의 말 끊지 않기)
- **CSMA/CD**: CSMA에 더해, 보내는 중에도 듣다가 충돌을 감지하면 바로 전송을 끊는 방식 (비유: 예의 바른 대화 상대)

### 듣고 보내는데 왜 부딪히나
신호가 상대에게 닿는 데 시간이 걸리기 때문이다(**propagation delay**). 선 양 끝에 B와 D가 있다면

| 시각 | B | D | channel |
| --- | --- | --- | --- |
| t0 | 조용함 → 전송 시작 | 대기 중 | B 신호가 퍼지는 중 |
| t1 | 전송 중 | 아직 B 신호가 안 옴 → 조용하다고 판단, 전송 시작 | 두 신호가 퍼짐 |
| 잠시 뒤 | D 신호 도착 | B 신호 도착 | **collision** |

| | CSMA | CSMA/CD |
| --- | --- | --- |
| 충돌 후 | 깨진 frame을 끝까지 보냄 | 감지 즉시 중단 |
| 낭비 | frame transmission time 전체 | 감지할 때까지만 |

- carrier sensing을 해도 충돌은 나고, 원인은 propagation delay다. 거리가 멀수록 확률이 올라간다.
- collision detection은 유선에선 쉽고 무선에선 어렵다. (carrier sensing 자체도 wire에선 쉽고 wireless에선 어렵다.)

### CSMA/CA
CSMA의 한 종류. CA는 **Collision Avoidance(충돌 회피)**의 약자다.

```
CSMA  (보내기 전에 듣기)
 ├─ CSMA/CD : 충돌을 감지하면 끊음   → Ethernet (유선)
 └─ CSMA/CA : 충돌을 애초에 피하려 함 → 802.11 (WiFi)
```

무선에선 내가 쏘는 신호가 너무 세서 남의 약한 신호를 같이 듣기 어렵다. 그래서 감지 대신 회피를 쓴다. 이번 슬라이드는 CA의 동작 방식까지는 다루지 않는다.

## 3. Ethernet CSMA/CD와 backoff *(p.32)*

### 풀려는 질문
충돌해서 둘 다 끊었는데, 바로 다시 보내면 또 부딪힌다. 얼마나 기다려야 할까?

**Binary exponential backoff**: 충돌이 반복될수록 대기 시간 후보 범위를 2배씩 늘리고, 그 안에서 랜덤으로 골라 기다리는 방법.

### 알고리즘
1. datagram을 받아 frame 생성
2. channel을 듣고 idle이면 전송, busy면 idle까지 대기
3. 충돌 없이 끝까지 보내면 완료
4. 전송 중 충돌 감지 → 중단하고 **jam signal** 전송 (다른 node도 충돌을 확실히 알게)
5. **backoff** 후 2번으로

### backoff 추적 (A, B가 충돌한 상황)

| 충돌 횟수 m | K 후보 | 둘이 같은 K를 고를 확률 |
| --- | --- | --- |
| 1 | {0, 1} | 1/2 |
| 2 | {0, 1, 2, 3} | 1/4 |
| 3 | {0, …, 7} | 1/8 |

- m번째 충돌 후: **K를 {0, 1, …, 2^m − 1}에서 랜덤 선택**
- 대기 시간: **K × 512 bit times**
- 예: 3번째 충돌에서 K=5 → 5 × 512 = 2560 bit times (10 Mbps면 256 μs)
- 범위를 늘리는 이유: 충돌이 잦다는 건 경쟁자가 많다는 뜻이라 더 넓게 흩어져야 한다.
- 시험 포인트: K 범위와 대기 시간 공식 (계산 문제)

## 4. MAC address vs IP address *(p.41~43)*

### 풀려는 질문
IP 주소가 이미 있는데 주소가 왜 또 필요할까?

**MAC address**: 같은 subnet 안에서 바로 옆 interface까지 frame을 전달할 때 쓰는 48-bit 주소.

택배로 치면 IP는 최종 목적지 주소고, MAC은 지금 이 구간에서 누구에게 건네줄지다.

| | IP address | MAC address |
| --- | --- | --- |
| 길이 | 32-bit | 48-bit |
| 계층 | network (layer 3) | link |
| 용도 | 목적지까지 forwarding | 같은 subnet 안 frame 전달 |
| 정해지는 곳 | 붙은 subnet에 따라 | NIC ROM에 새겨짐 (software 변경 가능하기도) |
| 구조 | 계층적 (subnet 부분 있음) | **flat** |
| 이동하면 | 바뀜 | 그대로 (**portable**) |
| 비유 | 우편 주소 | 주민등록번호 |

- 표기 예: `1A-2F-BB-76-09-AD` (16진수, 숫자 하나가 4 bit)
- IEEE가 할당을 관리하고, 제조사가 주소 구간을 사서 겹치지 않게 한다.
- interface마다 하나씩이라, router처럼 interface가 여러 개면 MAC도 여러 개다.

## 5. ARP *(p.44~47)*

### 풀려는 질문
상대 IP는 아는데 MAC을 모른다. 어떻게 알아낼까?

**ARP (Address Resolution Protocol)**: 같은 subnet에 있는 interface의 IP address로 MAC address를 알아내는 protocol.

방 안에서 "철수 누구야?"라고 모두에게 외치면, 철수만 "나야" 하고 너한테만 대답하는 식이다.

**ARP table**: host와 router가 각자 갖고 있는 `<IP; MAC; TTL>` 목록. TTL이 지나면 항목을 지운다 (보통 20분).

### 추적: A(137.196.7.23)가 B(137.196.7.14)에게 보내는데 table에 B가 없음

| 단계 | 누가 → 누구 | frame의 dest MAC | 내용 | A의 table |
| --- | --- | --- | --- | --- |
| 1. query | A → 전체 | `FF-FF-FF-FF-FF-FF` | "137.196.7.14 누구야?" + A의 IP·MAC | 비어 있음 |
| 2. reply | B → A | A의 MAC `71-65-F7-2B-08-53` | "내 MAC은 58-23-D7-FA-20-B0" | 비어 있음 |
| 3. 저장 | A | - | - | B 항목 추가 |

LAN의 모든 node가 query를 받지만, target IP가 자기인 B만 응답한다.

- query는 **broadcast**, reply는 **unicast**
- broadcast MAC은 `FF-FF-FF-FF-FF-FF`
- ARP는 같은 subnet 안에서만 동작한다

## 6. 다른 subnet으로 보내기 *(p.48~53)*

### 풀려는 질문
B가 router 건너편에 있으면, 주소는 어디에 뭘 적을까?

**핵심**: IP 주소는 끝까지 그대로고, **MAC 주소는 hop마다 새로 갈아 끼운다.** 택배 송장(IP)은 그대로인데, 구간마다 바깥 상자(frame)를 새로 씌우는 것이다.

```
A ───────── [110 | R | 220] ───────── B
111.111.111.111                222.222.222.222
74-29-...                      49-BD-...
          E6-E9-...  1A-23-...
```

A는 B의 IP, R의 IP, R의 MAC을 안다고 가정한다. R의 IP는 보통 DHCP로, R의 MAC은 ARP로 알아낸다.

| 단계 | MAC src | MAC dest | IP src → dest |
| --- | --- | --- | --- |
| A → R | A `74-29-9C-E8-FF-55` | **R(A쪽)** `E6-E9-00-17-BB-4B` | 111.111.111.111 → 222.222.222.222 |
| R → B | **R(B쪽)** `1A-23-F9-CD-06-9B` | B `49-BD-D2-C7-56-2A` | 111.111.111.111 → 222.222.222.222 |

1. A가 datagram을 만들고, R의 MAC을 목적지로 frame에 담아 보냄
2. R이 frame을 벗겨 datagram을 IP layer로 올림
3. R이 outgoing interface를 정하고 새 frame을 만듦
4. B가 frame을 벗겨 IP layer로 올림

### 시험 함정
- A가 보내는 첫 frame의 dest MAC은 **B가 아니라 R**이다.
- A는 B의 MAC을 알 필요도 없고, ARP로 알아낼 수도 없다 (다른 subnet).

---

## Self-study

- carrier sensing으로 channel이 조용한 걸 확인하고 보냈는데도 충돌이 났어. 왜 그럴 수 있어? 그리고 CSMA/CD는 이때 뭐가 달라?
