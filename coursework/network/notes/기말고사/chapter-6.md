# Chapter 6: The Link Layer and LANs

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

*Computer Networking: A Top-Down Approach, 8th ed. (Kurose & Ross)*

아래 `p.N`은 슬라이드 우측 하단의 "Link Layer: 6-N" 쪽번호 N이다. 배포 자료는 발췌본이라 번호가 중간중간 건너뛴다.

## 1. Multiple access links, protocols *(p.17~20)*

### 로드맵 *(p.17)*
- introduction → error detection, correction → multiple access protocols → LANs(addressing·ARP, Ethernet, switches, VLANs) → link virtualization(MPLS) → data center networking → a day in the life of a web request

### link의 두 종류 *(p.18)*
- **point-to-point**: Ethernet switch와 host 사이 link, dial-up의 PPP
- **broadcast** (shared wire or medium): 옛날 Ethernet, cable access network의 upstream HFC, 802.11 wireless LAN, 4G·satellite
- 비유: 칵테일 파티에서 말하는 사람들(공기를 공유)

### Multiple access protocol *(p.19)*
- 하나의 shared broadcast channel에서 둘 이상의 node가 동시에 전송하면 interference
- **collision**: node가 동시에 두 개 이상의 signal을 받는 것
- **multiple access protocol**: node들이 channel을 어떻게 공유할지(언제 전송할지) 결정하는 distributed algorithm
- channel 공유에 관한 통신도 그 channel 자체를 써야 함 (조정용 out-of-band channel 없음)

### 이상적인 multiple access protocol *(p.20)*
rate R bps인 multiple access channel(MAC)이 주어졌을 때
1. 전송하려는 node가 하나면 rate R로 전송
2. M개면 각자 평균 R/M
3. 완전 분산: 조정하는 특별한 node 없음, clock·slot 동기화 없음
4. 단순함

## 2. MAC protocols *(p.21~24)*

### 분류 *(p.21)*
- **channel partitioning**: channel을 조각(time slot, frequency, code)으로 나눠 node에게 전용 할당
- **random access**: channel을 나누지 않고 collision을 허용, 발생하면 복구
- **taking turns**: 차례대로 전송하되 보낼 게 많은 node는 더 긴 차례를 가질 수 있음

### Random access protocols *(p.24)*
- 보낼 packet이 있으면 full channel rate R로 전송, node 간 사전 조정 없음
- 둘 이상이 전송하면 collision
- protocol이 정하는 것: collision 감지 방법, 복구 방법(예: 지연 후 재전송)
- 예: ALOHA, slotted ALOHA, CSMA, CSMA/CD, CSMA/CA

## 3. CSMA, CSMA/CD *(p.29~32)*

### CSMA (carrier sense multiple access) *(p.29)*
- 전송 전에 듣기: idle이면 frame 전체 전송, busy면 전송 연기
- 비유: 남의 말 끊지 않기

### CSMA/CD (collision detection) *(p.29)*
- collision을 짧은 시간 안에 감지하고, 충돌한 전송은 중단해 channel 낭비를 줄임
- 감지는 wired에서 쉽고 wireless에서 어려움
- 비유: 예의 바른 대화 상대

### CSMA의 collision *(p.30)*
- carrier sensing을 해도 collision은 발생: **propagation delay** 때문에 상대가 방금 시작한 전송을 못 들을 수 있음
- collision이 나면 packet transmission time 전체가 낭비
- 거리와 propagation delay가 collision 확률에 영향

### CSMA/CD의 효과 *(p.31)*
- collision 감지 시 전송을 중단 → collision으로 낭비되는 시간 감소

### Ethernet CSMA/CD algorithm *(p.32)*
1. network layer에서 datagram을 받아 frame 생성
2. channel sensing: idle이면 전송 시작, busy면 idle이 될 때까지 기다렸다 전송
3. collision 없이 frame 전체를 보내면 완료
4. 전송 중 다른 전송이 감지되면 중단하고 **jam signal** 전송
5. 중단 후 **binary (exponential) backoff**
    - m번째 collision 후 K를 {0, 1, 2, …, 2^m − 1}에서 random 선택
    - K·512 bit times 기다린 뒤 2번으로
    - collision이 많을수록 backoff 구간이 길어짐

## 4. MAC protocols 요약 *(p.39)*
- **channel partitioning**: Time Division, Frequency Division, code
- **random access** (dynamic): ALOHA, S-ALOHA, CSMA, CSMA/CD
    - carrier sensing은 wire에서는 쉽고 wireless에서는 어려움
    - CSMA/CD는 Ethernet, CSMA/CA는 802.11에서 사용
- **taking turns**: central site의 polling, token passing (Bluetooth, FDDI, token ring)

## 5. MAC address *(p.40~43)*

### IP address vs MAC address *(p.41)*
- **IP address**: 32-bit, interface의 network-layer address, layer 3 forwarding에 사용 (예: 128.119.40.136)
- **MAC (LAN, physical, Ethernet) address**: 물리적으로 연결된(IP 관점에서 같은 subnet) interface 사이에서 frame을 "local하게" 전달
    - 48-bit, NIC ROM에 새겨짐 (software 설정 가능한 경우도 있음)
    - 예: 1A-2F-BB-76-09-AD (hexadecimal, 숫자 하나가 4 bit)

### LAN의 interface *(p.42)*
- 각 interface는 고유한 48-bit MAC address와 locally unique한 32-bit IP address를 가짐
- 예: LAN 137.196.7/24의 interface들

### 할당과 portability *(p.43)*
- MAC address 할당은 IEEE가 관리, 제조사가 address space 일부를 구매(고유성 보장)
- 비유: MAC은 주민등록번호(SSN), IP는 우편 주소
- MAC은 flat address → portable: interface를 다른 LAN으로 옮길 수 있음
- IP address는 portable하지 않음: 붙어 있는 IP subnet에 의존

## 6. ARP (address resolution protocol) *(p.44~47)*

### ARP table *(p.44)*
- 질문: IP address를 알 때 그 interface의 MAC address를 어떻게 알아내는가
- LAN의 각 IP node(host, router)가 **ARP table**을 가짐
- 항목: <IP address; MAC address; TTL>, LAN의 일부 node에 대한 mapping
- **TTL**: mapping을 잊기까지의 시간 (보통 20분)

### 동작: A가 B에게 datagram 전송 *(p.45~47)*
A의 ARP table에 B의 MAC이 없는 상황
- A: 137.196.7.23 / 71-65-F7-2B-08-53, B: 137.196.7.14 / 58-23-D7-FA-20-B0

1. A가 B의 IP를 담은 **ARP query**를 broadcast
    - destination MAC = FF-FF-FF-FF-FF-FF, LAN의 모든 node가 수신
    - Source MAC: 71-65-F7-2B-08-53, Source IP: 137.196.7.23, Target IP: 137.196.7.14
2. B가 자기 MAC을 담은 **ARP response**를 A에게 보냄
    - frame 목적지: 71-65-F7-2B-08-53
    - Target IP address: 137.196.7.14, Target MAC address: 58-23-D7-FA-20-B0
3. A가 응답을 받아 ARP table에 B 항목 추가

## 7. 다른 subnet으로 routing *(p.48~53)*

### 상황 *(p.48)*
A에서 router R을 거쳐 B로 datagram 전송. A는 B의 IP, first hop router R의 IP와 MAC을 안다고 가정.

| interface | IP | MAC |
| --- | --- | --- |
| A | 111.111.111.111 | 74-29-9C-E8-FF-55 |
| R (A 쪽) | 111.111.111.110 | E6-E9-00-17-BB-4B |
| R (B 쪽) | 222.222.222.220 | 1A-23-F9-CD-06-9B |
| B | 222.222.222.222 | 49-BD-D2-C7-56-2A |

그림의 다른 host: 111.111.111.112 (CC-49-DE-D0-AB-7D), 222.222.222.221 (88-B2-2F-54-1A-0F)

### A → R *(p.49~50)*
- A가 IP source A, destination B인 datagram 생성
- 그 datagram을 담은 frame 생성, frame의 destination은 **R의 MAC**
- MAC src 74-29-9C-E8-FF-55, MAC dest E6-E9-00-17-BB-4B
- IP src 111.111.111.111, IP dest 222.222.222.222
- R이 frame을 받아 datagram을 꺼내 IP layer로 올림

### R → B *(p.51~52)*
- R이 outgoing interface를 정하고 datagram(source A, destination B)을 link layer로 넘김
- 새 frame 생성, destination은 **B의 MAC**, 전송
- MAC src 1A-23-F9-CD-06-9B, MAC dest 49-BD-D2-C7-56-2A
- IP src/dest는 그대로

### B 수신 *(p.53)*
- B가 frame에서 목적지가 B인 IP datagram을 꺼내 protocol stack 위의 IP로 올림

---

## 수업에서 다룬 섹션
1. Multiple access 문제와 MAC protocol 3분류
2. CSMA와 CSMA/CD
3. Ethernet CSMA/CD와 binary exponential backoff
4. MAC address vs IP address
5. ARP
6. 다른 subnet으로 보낼 때의 주소 변화
