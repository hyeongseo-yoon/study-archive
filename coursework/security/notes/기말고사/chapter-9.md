# Chapter 9: Firewalls and Intrusion Prevention Systems

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

슬라이드 번호는 PDF 페이지 기준(`p.N`).
흐름: 방화벽 정의 → 설계 원칙 → 특성(설계 목표·기법·능력·한계) → 방화벽 종류(Packet filter / Stateful / Application-level / Circuit-level) → 구성·토폴로지(Host-based, Screening router, Bastion, Screened host/subnet, Bastion inline/T, VPN, Distributed) → IPS

## 1. 방화벽(Firewall) 정의 *(p.3)*

- **Firewall**: WAN이나 인터넷을 통한 외부 접근은 허용하면서, 로컬 시스템이나 네트워크를 **네트워크 기반 보안 위협으로부터 보호**하는 효과적인 수단
- General model: **Internal (protected) network**(예: 기업망) ↔ **Firewall** ↔ **External (untrusted) network**(예: 인터넷)

## 2. 방화벽 설계 원칙 *(p.4)*

### Internet & firewalls
- 대부분의 조직에게 인터넷 연결은 더 이상 선택이 아니다
- 모든 workstation과 server에 강력한 보안 기능을 갖추는 건 **현실적이지 않다**
- 그래서 방화벽을 **구내망(premises network)과 인터넷 사이에 삽입**해 **통제된 링크(controlled link)**를 만든다

### 방화벽의 목표(Aims)
- 구내망을 인터넷 기반 공격으로부터 보호
- **single choke point** 제공 — 보안과 감사(audit)를 한 곳에서 적용할 수 있는 지점

## 3. 방화벽 특성 *(p.5~7)*

### 설계 목표(Design goals) *(p.5)*
1. 내부→외부, 외부→내부의 **모든 트래픽이 방화벽을 통과**해야 한다 (방화벽 외 경로로의 로컬 네트워크 접근은 물리적으로 차단)
2. 로컬 보안 정책이 정의한 **인가된 트래픽만** 통과시킨다
3. **방화벽 자체는 침투에 면역**이어야 한다 (secure OS를 가진 trusted system 사용)

### 일반 기법(General techniques) *(p.6)*

| 기법 | 설명 |
|---|---|
| **Service control** | 인바운드/아웃바운드로 접근 가능한 **인터넷 서비스 종류** 결정 (IP 주소 & 서비스 포트 번호로 필터링, 예: Web, email) |
| **Direction control** | 특정 서비스 요청이 방화벽을 통과할 수 있는 **방향** 결정 |
| **User control** | **어떤 사용자**가 접근하려 하는지에 따라 서비스 접근 통제 (로컬·외부 사용자 모두) |
| **Behavior control** | 특정 서비스가 **어떻게 사용되는지** 통제 (예: 스팸 제거용 이메일 필터링) |

### 방화벽 능력(capabilities) *(p.7)*
- **single choke point** 정의 — 보안 기능이 하나의 시스템에 집중됨
- 보안 관련 이벤트 **모니터링** 위치 제공 (auditing & alarming)
- 일부 인터넷 기능의 편리한 플랫폼 (주소 변환(NAT), 인터넷 사용 로깅, 대역폭 제어 등)
- **IPSec** 플랫폼 역할 가능 (**VPN** 구현에 사용)

### 방화벽 한계(limitations) *(p.7)*
- 방화벽을 **우회하는 공격**은 못 막음 (예: dial-up 접속)
- **내부 위협**은 못 막음 (예: 불만 품은 직원)
- **바이러스 감염 프로그램/파일 전송**은 못 막음 — 내부에 다양한 OS·애플리케이션이 있어서 들어오는 모든 파일·이메일을 검사하는 게 비현실적

## 4. 방화벽 종류 *(p.8~19)*

### 개요 *(p.8~9)*
- **Packet-filtering router**: 들어오고 나가는 각 IP 패킷에 규칙 집합을 적용해 **forward 또는 discard**
- **Application-level gateway**: **proxy server**라고도 부름. 애플리케이션 계층 트래픽의 **중계(relay)** 역할
- **Circuit-level gateway**: **TCP 연결 2개**를 설정 — 자신과 내부 호스트 TCP 사용자 사이 하나, 자신과 외부 호스트 TCP 사용자 사이 하나
- Figure 9.1 Types of Firewalls *(p.9)*
  - (a) General model
  - (b) Packet filtering firewall: Network access ~ Internet 계층에서 동작, end-to-end transport connection은 그대로 통과
  - (c) Stateful inspection firewall: (b) + **State info** 유지
  - (d) Application proxy firewall: 내부 transport connection과 외부 transport connection이 **Application 계층에서 분리**
  - (e) Circuit-level proxy firewall: 내부/외부 transport connection이 **Transport 계층에서 분리**

### 4-1. Packet-Filtering Firewall *(p.10~13)*

#### 규칙 기반 필터링 *(p.10)*
- 각 IP 패킷에 규칙 집합을 적용해 forward/discard (**양방향**)
- 규칙은 보통 **IP 헤더나 transport(TCP/UDP) 헤더 필드** 매칭 기반 목록
  - 매칭되는 규칙이 있으면 그 규칙 적용
  - 매칭되는 규칙이 없으면 **default policy** 적용
- Default policy

| 정책 | 의미 | tradeoff |
|---|---|---|
| **Discard** | 명시적으로 허용되지 않으면 버림 | 사용 편의성↓, 보안↑ |
| **Forward** | 명시적으로 금지되지 않으면 통과 | 사용 편의성↑, 보안↓ |

#### 규칙 예제 *(p.11~12)*

**Example A** *(p.11)*: 인바운드 메일은 허용하되 gateway 호스트로만. 단, 호스트 SPIGOT에서 오는 메일은 차단

| action | ourhost | port | theirhost | port | comment |
|---|---|---|---|---|---|
| block | * | * | SPIGOT | * | we don't trust these people |
| allow | OUR-GW | 25 | * | * | connection to our SMTP port |

**Example B** *(p.11)*: default policy의 명시적 표현

| action | ourhost | port | theirhost | port | comment |
|---|---|---|---|---|---|
| block | * | * | * | * | default |

**Example C** *(p.11)*: 모든 내부 호스트가 외부로 메일 보낼 수 있음. 문제점: **SMTP 수신에 25번 포트를 쓰는 건 기본값일 뿐**이다 (외부 호스트의 25번 포트에서 다른 서비스가 돌 수도 있고, 출발지 포트 무관하게 외부 25번으로 가는 모든 패킷이 허용됨)

| action | ourhost | port | theirhost | port | comment |
|---|---|---|---|---|---|
| allow | * | * | * | 25 | connection to their SMTP port |

**Example D** *(p.12)*: TCP 연결의 특성(**TCP 세그먼트의 ACK flag**)을 이용해 C에서 달성 못한 의도를 달성

| action | src | port | dest | port | flags | comment |
|---|---|---|---|---|---|---|
| allow | {our hosts} | * | * | 25 | | our packets to their SMTP port |
| allow | * | 25 | * | * | ACK | their replies |

**Example E** *(p.12)*: FTP처럼 **연결 2개**(control connection 포트, data connection 포트)를 쓰는 서비스를 다루는 방법. 3번째 규칙은 내부 머신의 **high-numbered 포트(서버가 아닌 쪽)**로 가는 패킷을 허용

| action | src | port | dest | port | flags | comment |
|---|---|---|---|---|---|---|
| allow | {our hosts} | * | * | * | | our outgoing calls |
| allow | * | * | * | * | ACK | replies to our calls |
| allow | * | * | * | >1024 | | traffic to nonservers |

#### 장단점 *(p.13)*
- 장점: **단순함(Simplicity)**, 사용자에게 **투명(Transparency)**, **고속(High speed)**
- 단점
  - 패킷 필터링 수준에서 **애플리케이션을 다루기 어려움**
  - 패킷 필터 규칙을 **올바르게 설정하기 어려움**
  - **인증 기능 부재(Lack of Authentication)**

### 4-2. Stateful Inspection Firewall *(p.14)*
- 전통적인 packet filter
  - **well-known 포트(1024 미만)**에 대해서는 필터 지정 가능
  - TCP 트래픽이 동작하려면 **high-numbered 포트(1024~65535) 전부를 허용**해야 함
- Stateful inspection packet filter
  - high-numbered 포트에 대해 **아웃바운드 TCP 연결 디렉터리(connection state table)**를 만들어 TCP 규칙을 강화
- 예: Stateful Firewall Connection State Table

| Source Address | Source Port | Destination Address | Destination Port | Connection State |
|---|---|---|---|---|
| 192.168.1.100 | 1030 | 210.9.88.29 | 80 | Established |
| 192.168.1.102 | 1031 | 216.32.42.123 | 80 | Established |
| 192.168.1.101 | 1033 | 173.66.32.122 | 25 | Established |
| 192.168.1.106 | 1035 | 177.231.32.12 | 79 | Established |
| 223.43.21.231 | 1990 | 192.168.1.6 | 80 | Established |
| 219.22.123.32 | 2112 | 192.168.1.6 | 80 | Established |
| 210.99.212.18 | 3321 | 192.168.1.6 | 80 | Established |
| 24.102.32.23 | 1025 | 192.168.1.6 | 80 | Established |
| 223.212.212 | 1046 | 192.168.1.6 | 80 | Established |

### 4-3. Application-Level Gateway *(p.15~16)*
- **proxy server**라고도 부름
  - 애플리케이션 계층 트래픽의 **중계(relay)**
  - 게이트웨이에 특정 애플리케이션용 **proxy code가 구현되어 있지 않으면 그 서비스는 지원 안 됨**
  - 애플리케이션의 **특정 기능만** 지원하도록 설정 가능
  - **인증**: 사용자에게 원격 호스트 이름, 유효한 user ID, 인증 정보를 요구
- 장점 *(p.16)*
  - packet filter보다 **더 안전**
  - 허용할 **몇 개의 애플리케이션만 면밀히 검사**하면 됨 (TCP/IP 수준에서 허용·금지할 수많은 조합을 다룰 필요 없음)
  - 애플리케이션 수준에서 들어오는 모든 트래픽을 **로깅·감사하기 쉬움**
- 단점 *(p.16)*
  - 연결마다 **추가 처리 오버헤드** (splice point로서 양방향 모든 트래픽을 검사하고 전달해야 함)

### 4-4. Circuit-Level Gateway *(p.17~19)*
- 내부 호스트 TCP 사용자와 자신 사이, 외부 호스트와 자신 사이에 **TCP 연결 2개** 설정 *(p.17)*
- 한 연결에서 다른 연결로 TCP 세그먼트를 **내용 검사 없이 중계**
- 보안 기능은 **어떤 연결을 허용할지 결정**하는 것
- 그림: Outside host ↔(Outside connection)↔ Circuit-level gateway(Out/In 쌍) ↔(Inside connection)↔ Inside host

#### 사용 상황 *(p.18)*
- 시스템 관리자가 **내부 사용자를 신뢰**하는 상황
- 게이트웨이 설정
  - **인바운드** 연결: application-level/proxy 서비스 → 들어오는 애플리케이션 데이터에서 금지 기능 검사 오버헤드 발생
  - **아웃바운드** 연결: circuit-level 기능 → 나가는 데이터에 오버헤드 없음

#### 구현 예: SOCKS *(p.19)*
- RFC 1928에 정의 (SOCKS version 5)
- 구성요소
  - **SOCKS server** (UNIX 기반 방화벽에서 실행)
  - **SOCKS client library** (내부 호스트에서 실행)
  - 여러 클라이언트(FTP, TELNET 등)의 **SOCKS-ified 버전**
- 절차
  1. 클라이언트가 SOCKS 서버의 **SOCKS 포트(TCP 1080)**로 TCP 연결을 연다
  2. 협상된 방법으로 **인증** 수행
  3. **relay 요청** 전송
  4. SOCKS 서버가 요청을 평가해 연결을 **수립하거나 거부**

## 5. 방화벽 구성/토폴로지 *(p.20~34)*

### 목록 *(p.20)*
- **Host-resident firewall**: 개인 방화벽 소프트웨어, 서버의 방화벽 소프트웨어
- **Screening router**: 내부·외부 네트워크 사이 단일 라우터, stateless 또는 full packet filtering
- **Screened Host Firewall, Single-Homed Bastion**
- **Screened Host Firewall, Dual-Homed Bastion**
- **Screened subnet**
- **Single bastion inline**: 내부·외부 네트워크 사이 단일 방화벽
- **Single bastion T**: bastion에 **세 번째 네트워크 인터페이스**를 두고 외부에 보이는 서버를 놓는 **DMZ**에 연결
- **Double bastion inline**: DMZ가 bastion 방화벽들 **사이에 끼어 있음**
- **Double bastion T**: DMZ가 bastion 방화벽의 **별도 네트워크 인터페이스**에 있음
- **Distributed firewall configuration**: 대기업·정부 기관에서 사용

### 5-1. Host-Based Firewall *(p.21)*
- 개별 호스트 보호용
- OS에 내장되거나 add-on 패키지로 제공
- 패킷 흐름을 필터링·제한
- 흔한 위치는 **서버**
- 장점
  - 필터링 규칙을 **호스트 환경에 맞춤** 가능
  - **토폴로지와 무관하게** 보호 제공
  - **추가 보호 계층** 제공

### 5-2. Personal Firewall (PC용 Host-based FW) *(p.22)*
- PC/workstation과 인터넷 또는 기업망 사이의 트래픽 통제
- 가정·기업 모두 사용
- 보통 PC의 **소프트웨어 모듈**
- 집의 모든 컴퓨터를 DSL·케이블 모뎀 등에 연결하는 **라우터에 탑재**될 수도 있음
- 서버 기반·독립형 방화벽보다 **훨씬 덜 복잡**
- 주 역할: **비인가 원격 접근 차단**
- 나가는 트래픽을 모니터링해 **웜·악성코드 활동 탐지·차단**도 가능

### 5-3. Screening Router *(p.23)*
- 내부·외부 네트워크 사이의 **단일 라우터**, stateless 또는 full packet filtering
- 그림: Internet — Packet-filtering router — Private Network (Security Perimeter 안)
- Packet filtering router가 general FW이면 **Single Bastion inline**이라 부름

### 5-4. Bastion Host (용어) *(p.24, p.26)*
- 보루, 요새라는 뜻
- 네트워크 접근을 위해 **유일하게 외부에 노출되는 호스트**
- 방화벽이 Bastion host 역할을 많이 함 — 통상 **application-level 또는 circuit-level gateway**
- 공통 특성 *(p.26)*
  - secure OS를 가진 **trusted system**
  - **필수 서비스만** 설치
  - proxy 서비스 접근에 **추가 인증** 요구
  - 각 proxy는 표준 애플리케이션 명령어 집합의 **일부만** 지원
  - 각 proxy는 **특정 호스트에만** 접근 허용
  - 각 proxy는 **상세한 감사 정보** 유지
  - 각 proxy 모듈은 네트워크 보안용으로 설계된 **매우 작은 SW 패키지**
  - 각 proxy는 다른 proxy와 **독립적**
  - proxy는 초기 설정 파일 읽기 외에는 **디스크 접근을 하지 않음**
  - 각 proxy는 private하고 안전한 디렉터리에서 **비특권 사용자(nonprivileged user)**로 실행

### 5-5. Screened Host Firewall, Single-Homed Bastion *(p.25, p.27)*
- **두 시스템**으로 구성
  - **Packet-filtering router**: bastion host로 오가는 패킷만 통과하도록 설정
  - **Bastion host**: 인증과 proxy 기능 수행
- 그림: Internet — Packet-filtering router — (하나의 내부 네트워크 선) — Bastion host, Information server, Private network hosts
- 장점 *(p.27)*
  - 단일 구성보다 **더 높은 보안**
    - **packet-level + application-level 필터링**을 모두 구현 (보안 정책 정의의 유연성)
    - 침입자는 보통 **두 개의 별도 시스템**을 뚫어야 함
  - **직접 인터넷 접근 제공의 유연성**: 공개 정보 서버(Web 서버 등)에 대해 라우터가 인터넷 직접 트래픽을 허용하도록 설정 가능
- 단점 *(p.27)*
  - **라우터가 완전히 장악되면** 트래픽이 라우터를 통해 인터넷과 사설망 사이를 직접 흐를 수 있음

### 5-6. Screened Host Firewall, Dual-Homed Bastion *(p.28)*
- 이전 구성(single-homed)의 보안 침해를 **물리적으로 방지**
  - 인터넷과 사설망의 다른 호스트 사이 트래픽이 **반드시 bastion host를 거쳐야** 함 (bastion이 두 네트워크 인터페이스로 라우터 쪽과 사설망 쪽을 분리)
  - 이전 구성의 장점도 그대로 가짐
- 그림: Internet — Packet-filtering router — Bastion host(+Information server) — Private network hosts

### 5-7. Screened Subnet Firewall *(p.29)*
- 앞의 두 구성보다 **더 안전**
  - **packet-filtering router 2개** 사용 (격리된 subnet 생성)
- 장점
  - 침입자를 막는 **3단계 방어** (outside router, bastion host, inside router)
  - **outside router**는 인터넷에 **screened subnet의 존재만** 광고 (내부 네트워크는 인터넷에서 보이지 않음)
  - **inside router**는 내부 네트워크에 **screened subnet의 존재만** 광고 (내부 시스템은 인터넷으로의 직접 경로를 만들 수 없음)
- 그림: Internet — Outside router — (Bastion host, Information server, Modem) — Inside router — Private network

### 5-8. Single bastion T *(p.30)*
- 그림: Internet — External firewall — LAN switch/router에 Service network(Web, mail, DNS 등)와 Internal network 연결, 곳곳에 Honeypot(1, 2, 3 위치)

### 5-9. Double bastion inline *(p.31, Figure 9.2)*
- Internet — Boundary router — **External firewall** — LAN switch — **Internal DMZ network**(Web server, Email server, DNS server) — **Internal firewall** — LAN switch — Internal protected network(Application and database servers, Workstations)

### 5-10. Double bastion T *(p.32)*
- Internet — external firewall — LAN switch/router에 **service network**(Web, Mail, DNS 등)가 별도로 연결, 그 뒤에 internal firewall + LAN switch로 **internal server and data resource networks**와 **workstation networks**를 각각 분리 (1~4 위치는 모니터링 지점)

### 5-11. VPN Security Scenario *(p.33, Figure 9.3)*
- 각 사이트의 Ethernet switch 뒤 호스트는 평문 **IP Header + IP Payload**로 통신
- **Firewall with IPSec**이 공용(Internet) 또는 사설 네트워크로 내보낼 때 **IP Header + IPSec Header + Secure IP Payload**로 변환
- **User system with IPSec**(원격 사용자)도 직접 IPSec 패킷으로 통신

### 5-12. Distributed Firewall Configuration *(p.34, Figure 9.4)*
- Internet — Boundary router — **External DMZ network**(Web servers) — External firewall — LAN switch — **Internal DMZ network**(Web, Email, DNS server) — Internal firewall — LAN switch — Internal protected network(Application and database servers, Workstations에 **host-resident firewall**)
- Remote users는 인터넷을 통해 접속

## 6. Intrusion Prevention Systems (IPS) *(p.35)*
- **IDPS(Intrusion Detection and Prevention System)**라고도 함
- 탐지된 악성 활동을 **차단·방지하려는 능력을 추가한 IDS의 확장**
- **host-based, network-based, distributed/hybrid** 가능
- **anomaly detection**으로 정상 사용자가 아닌 행위를 식별하거나, **signature/heuristic detection**으로 알려진 악성 행위를 식별
- 방화벽처럼 트래픽을 차단할 수 있지만, **언제 차단할지 결정하는 데 IDS용 알고리즘**을 사용

## 7. Summary *(p.36)*
- 방화벽의 필요성
- 방화벽 특성과 접근 정책
- 방화벽 종류: Packet filtering, Stateful inspection, Application-level gateway, Circuit-level gateway
- 방화벽 위치와 구성: DMZ, VPN, Distributed firewalls, 위치와 토폴로지
- IPS: Host-based, Network-based, Distributed/hybrid

## 수업에서 다룬 섹션

1. 선수 개념 (계층과 헤더, 포트 번호, TCP 3-way handshake와 flag, FTP 2연결, IDS vs 방화벽)
2. 방화벽 정의
3. 설계 원칙 (choke point)
4. 방화벽 특성 (설계 목표, 일반 기법 4가지, 능력, 한계)
5. 방화벽 종류 개요 (Figure 9.1)
6. Packet-Filtering Firewall (default policy, Example A~E, 장단점)
7. Stateful Inspection Firewall (connection state table)
8. Application-Level Gateway
9. Circuit-Level Gateway (사용 상황, SOCKS)
10. 구성/토폴로지 (Host-based, Personal, Screening router, Bastion host, Screened host single/dual-homed, Screened subnet, Single/Double bastion inline/T, VPN, Distributed)
11. IPS
12. Summary
