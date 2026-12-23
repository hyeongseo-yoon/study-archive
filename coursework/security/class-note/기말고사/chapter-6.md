# Chapter 6: Malware (수업노트)

```dataviewjs
await dv.view("02.Area/archive/coursework/_nav")
```

슬라이드 번호는 PDF 페이지 기준(`p.N`).

## 1. Malware 정의 *(p.2)*

**Malware**: 피해자의 데이터·애플리케이션·OS의 **기밀성(C)·무결성(I)·가용성(A)** 을 해치거나 피해자를 괴롭힐 목적으로, 보통 **몰래(covertly)** 시스템에 삽입되는 프로그램.

### CIA (정보보안 3대 목표)

| 요소 | 뜻 | 지키는 수단 | 깨지면 |
|---|---|---|---|
| **기밀성 (Confidentiality)** | 허가된 사람만 정보에 접근 | 암호화, 접근통제 | 도청, 정보 유출 |
| **무결성 (Integrity)** | 허가 없이 변조되지 않고 정확·완전한 상태 유지 | 해시, 전자서명, MAC | 데이터 위·변조 |
| **가용성 (Availability)** | 허가된 사용자가 필요할 때 정보·시스템 사용 | 이중화, 백업 | DoS, 장애 |

## 2. Malware 관련 용어 *(p.3~6)*

| 용어 | 뜻 |
|---|---|
| **APT** (Advanced Persistent Threat) | 지능적이고(Advanced) 지속적인(Persistent) 공격(Threat)을 가하는 해킹 |
| **Adware** | 자동으로 광고를 보여주는 악성코드 |
| **Attack kit** | 다양한 공격을 자동화해서 간편하게 실행하게 해주는 툴킷 |
| **Auto rooter** | 원격으로 자동으로 루트 권한을 얻는 도구 |
| **Back door (trap door)** | 보안 체크를 우회하는 비밀 출입구 |
| **Downloader** | 다른 악성코드를 내려받아(& 실행하는) 도구 |
| **Drive-by-download** | 악성 웹사이트에 코드를 심어두고, 취약한 브라우저가 **방문만 해도** 자동 감염되게 하는 공격 |
| **Exploit** | 취약점을 이용해 공격하는 코드 |
| **Flooder (DoS client)** | 타겟에 연결·데이터를 폭주시키는 프로그램 |
| **Keylogger** | 키 입력을 기록(& 해커에게 전송) |
| **Logic bomb** | **특정 조건**이 만족되면 동작하는 코드 |
| **Macro virus** | 오피스 매크로 스크립트로 문서 파일 안에 들어 있는 악성코드 |
| **Mobile code** | 여러 플랫폼에서 그대로 실행되는 코드 (system independent) |
| **Rootkit** | 해킹 툴셋 (back door + logic bomb + keylogger + auto rooter …) |
| **Spammer program** | 스팸메일 전송 프로그램 |
| **Spyware** | 사용자 활동을 몰래 수집 (키로거 포함 가능) |
| **Trojan horse** | 정상 프로그램처럼 보이지만 몰래 악성 행동을 하는 프로그램 |
| **Virus** | **숙주 프로그램에 기생**해서 전파 |
| **Internet worm** | 인터넷으로 다른 사이트의 **취약점을 exploit**해서 스스로 전파 |
| **Zombie, bot** | PC에 상주하며 **Botnet**에 연결돼 있다가 지령을 받으면 행동 |

## 3. Malware 분류 *(p.7~9)*

분류 기준 두 가지: ① **어떻게 퍼지는가(propagation)** ② **도착해서 무엇을 하는가(payload)**

| 기준 | 분류 |
|---|---|
| Host 의존성 | 숙주 필요(parasitic: **virus**) / 독립 실행(**worm, trojan, bot**) |
| 자기 복제성 | 복제 안 함(**trojan, spam**) / 복제함(**virus, worm**) |

- 전파 방식: 감염된 콘텐츠(virus), 취약점 exploit(worm, drive-by-download), 사회공학(trojan, phishing)
- Payload: 시스템/데이터 파괴, 좀비화(botnet), 정보 탈취(keylogging), 은닉(stealthing)

## 4. Attack Kit *(p.10)*

**Attack kit (crimeware)**: 전파 메커니즘과 payload 모듈을 묶어서 **초보자도** 악성코드를 만들고 배포할 수 있게 한 툴킷. 변종을 쉽게 찍어내서 방어가 어렵다.
- 예: **Zeus, Blackhole, Sakura, Phoenix**

## 5. APT *(p.11~13)*

**APT**: 특정 대상을 골라, 다양한 침입 기술로 오랜 기간 지속적으로 공격하는 조직적·고자원 공격.
- **Advanced**: 맞춤형 악성코드까지 동원. 개별 기술이 꼭 고급일 필요는 없고 **타겟에 맞게 신중히 선택**한 것
- **Persistent**: 성공할 때까지 **장기간** 여러 공격을 순차 적용
- **Threat**: 자동화 툴이 아니라 **사람이 직접 개입**하는 조직적 위협
- 사례: **Aurora, RSA, APT1, Stuxnet**
- 기법: 사회공학, **Spear-phishing**(표적 피싱 메일), 타겟 직원이 방문할 사이트를 감염시킨 drive-by-download
- 목적: 지적재산 탈취 ~ 인프라 물리적 파괴

## 6. Propagation(전파) *(p.14)*

| 전파 방식 | 대표 |
|---|---|
| Infected content | **Virus** |
| Vulnerability exploit | **Worm** |
| Social engineering | **Spam, e-mail, Trojan** |

## 7. Virus *(p.15~21)*

**Virus**: 다른 프로그램을 감염시켜 **자기 복사본을 끼워 넣고**, 숙주가 실행될 때 몰래 실행되며 퍼지는 코드. 숙주 프로그램이 가진 권한으로 뭐든 할 수 있고, OS·하드웨어에 특화되어 있다.

### 바이러스 구성요소 *(p.16)*
- **Infection mechanism (infection vector)**: 퍼지는 수단
- **Trigger**: payload가 언제 발동할지 정하는 조건 (= **logic bomb**)
- **Payload**: 전파 외에 실제로 하는 일 (파괴 or 무해하지만 눈에 띄는 행동)

### 바이러스 생명주기 *(p.17)*
1. **Dormant phase**: 잠복. 이벤트로 깨어남 (없는 바이러스도 있음)
2. **Propagation phase**: 다른 프로그램/디스크 영역에 자기 복사본을 넣음 (복사본이 원본과 다를 수 있음)
3. **Triggering phase**: 조건 만족 시 활성화
4. **Execution phase**: payload 수행

### Compression virus *(p.18~19)*
- 감염할 파일을 **압축**해서 원래 크기와 같게 맞추고 앞에 바이러스를 붙임 → **파일 크기 변화로 탐지되는 것을 피함**
- 실행 시 원본을 풀어서 실행해주므로 사용자는 눈치채기 어려움
- 첫 줄의 `1234567` 같은 **마커**로 이미 감염된 파일인지 확인

### Virus 분류 *(p.20)*

| 대상(target) 기준 | 설명 |
|---|---|
| **Boot sector infector** | MBR/부트 레코드 감염, 부팅 시 전파 |
| **File infector** | 실행 파일 감염 |
| **Macro virus** | 애플리케이션이 해석하는 매크로/스크립트 감염 |
| **Multipartite virus** | 여러 방식으로 감염 |

| 은닉(concealment) 기준 | 설명 |
|---|---|
| **Encrypted virus** | 일부가 랜덤 키를 만들어 나머지를 암호화 |
| **Stealth virus** | 안티바이러스 탐지를 피하도록 설계 |
| **Polymorphic virus** | 감염할 때마다 **모양(코드)이 변함** |
| **Metamorphic virus** | 매번 **자기 자신을 완전히 재작성**, 모양뿐 아니라 **행동까지** 바뀔 수 있음 |

### Macro / Scripting virus *(p.21)*
- 90년대 중반 유행. **플랫폼 독립적**, 실행파일이 아닌 **문서**를 감염, 쉽게 퍼짐
- MS Office 매크로 기능 악용. 지금은 보호 기능이 생겨 주류는 아님

## 8. Worm *(p.22~28)*

**Worm**: 감염시킬 다른 머신을 **능동적으로 찾아다니며**, 감염된 머신이 또 다른 공격의 발판이 되는 독립 프로그램. 숙주 없이 취약점을 exploit해서 네트워크로 퍼진다.
- 공유 매체(USB 등), 이메일 첨부, 메신저로도 퍼짐
- 최초 구현: 1980년대 초 **Xerox Palo Alto**

### Worm 복제 방법 *(p.23)*
이메일/메신저, 파일 공유(이동식 매체), 원격 실행, 원격 파일 전송, 원격 로그인

### Target Discovery (Scanning) *(p.24)*

**Scanning (fingerprinting)**: 네트워크 웜의 전파 단계 첫 기능. 감염시킬 다른 시스템을 탐색.

| 전략 | 특징 |
|---|---|
| **Random** | 감염 호스트마다 다른 seed로 랜덤 IP 탐색 → 트래픽 폭증 |
| **Hit-list** | 취약 머신 목록을 미리 만들어 나눠줌 → 스캔 기간이 매우 짧아 **탐지 어려움** |
| **Topological** | 감염된 머신 안의 정보로 다음 대상 탐색 |
| **Local subnet** | 방화벽 안쪽 호스트 하나를 감염시킨 뒤 **내부망**을 탐색 → 방화벽 우회 |

### Worm Propagation Model *(p.25)*
감염 비율이 S자 곡선: **Slow start → Fast spread → Slow finish**

### 주요 웜 *(p.26~27)*
- **Morris Worm (1988)**: 최초의 대규모 웜. UNIX 대상. 패스워드 파일 크래킹, **finger 프로토콜 버그**, sendmail 디버그 옵션의 trapdoor 이용
- **Melissa (1998)**: 이메일 웜, virus·worm·trojan을 한 패키지로
- **Code Red (2001)**: MS IIS 버그, 랜덤 IP 탐색
- **Code Red II**: IIS 대상 + 백도어 설치
- **Nimda (2001)**: worm·virus·mobile code 특성 모두
- **SQL Slammer (2003)**: SQL server **버퍼 오버플로우**, 매우 빠르게 확산
- **Sobig.F (2003)**: open proxy 악용해 감염 머신을 스팸 엔진화
- **Mydoom (2004)**: 대량 메일 웜 + 백도어
- **Warezov (2006)**: 보안 제품 비활성화
- **Conficker (2008)**: Windows 버퍼 오버플로우, Slammer 이후 최대 감염
- **Stuxnet (2010)**: 탐지 피하려고 **확산 속도를 제한**, **산업제어시스템** 표적

### Worm 기술 동향 *(p.28)*
Multiplatform, Multi-exploit, Ultrafast spreading, Polymorphic, Metamorphic

## 9. Mobile Code / Drive-by-download / Clickjacking *(p.29~31)*

**Mobile code**: 원격 시스템에서 전송돼 로컬에서 그대로 실행되는 프로그램. virus·worm·trojan의 운반 수단. 예: **Java applet, ActiveX, JavaScript, VBScript**

**Drive-by-download**: 공격자가 통제하는 웹 페이지를 **보기만 해도** 브라우저 취약점으로 악성코드가 설치됨. 스스로 퍼지지 않고 **사용자가 방문할 때** 퍼짐.

**Clickjacking (UI redress attack)**: 투명/불투명 레이어를 겹쳐서 사용자가 의도한 버튼이 아닌 **다른 페이지의 버튼을 클릭**하게 만드는 공격. 클릭을 가로채서 다른 페이지로 라우팅한다.
- 같은 방식으로 **키 입력도 가로챌 수 있음** (보이지 않는 프레임에 비밀번호 입력하게 함)

## 10. Payload *(p.32~39)*

Payload 분류: **System corruption / Attack agent(Zombie, Bot) / Information theft(Keylogger, Phishing, Spyware) / Stealthing(Backdoor, Rootkit)**

### System Corruption *(p.32, 34)*
- **Chernobyl virus (1998)**: 트리거 날짜에 파일 시스템 전체 파괴, **BIOS 코드 덮어쓰기**
- **Klez**: 대량 메일 웜, 트리거 날짜에 파일을 비움
- **Ransomware**: 사용자 데이터를 **암호화**하고 복구 키 대가로 돈 요구 (PC Cyborg Trojan 1989, Gpcode Trojan 2006)
- **Real-world damage**: 물리 장비 파괴 (Stuxnet → 산업제어시스템)
- **Logic bomb**: 조건이 만족되면 "폭발"하도록 심어진 코드

### Attack Agent: Bot *(p.35~36)*

**Bot (zombie)**: 인터넷에 연결된 다른 컴퓨터를 장악해서 공격을 실행·관리하는 데 쓰는 프로그램.

**Botnet**: 조직적으로 함께 행동할 수 있는 bot들의 집합.
- 용도: **DDoS**, 스팸, 스니핑, 키로깅, 새 악성코드 확산, 광고 애드온/BHO 설치, IRC 공격, 온라인 투표/게임 조작
- **Bot vs Worm**: worm은 **스스로 전파·활성화**, bot은 **중앙에서 원격 제어**됨
- 원격 제어(**C&C**) 방식: **IRC 서버** 채널 → **HTTP** 같은 은닉 채널 → **P2P** 분산 제어(단일 실패 지점 제거)

### Information Theft *(p.37)*
- **Keylogger**: 키 입력을 캡처, 보통 "login", "password" 같은 키워드 근처만 필터링
- **Spyware**: 브라우징 기록/내용 감시, 특정 요청을 **가짜 사이트로 리다이렉트**, 브라우저-사이트 간 데이터 동적 변조

### Stealthing *(p.38~39)*

**Backdoor (trapdoor)**: 보안 접근 절차를 우회해 접근하게 해주는 프로그램의 **비밀 진입점**.
- **Maintenance hook**: 프로그래머가 디버그/테스트용으로 만든 백도어

**Rootkit**: 시스템에 대한 은밀한 접근을 유지하려고 설치하는 **숨겨진 프로그램 집합**. 프로세스·파일·레지스트리를 감시/보고하는 메커니즘을 **조작해서 숨고**, 공격자에게 **root 권한**을 준다.

## 11. Botnet 분석 사례: BlackEnergy *(p.40~81)*

**BlackEnergy**: 러시아에서 만든 **DDoS bot** 툴. 구성은 **C&C 서버**(PHP/MySQL 웹) + **Bot builder**.
- 실습 흐름: C&C 서버(APM) 설치 → builder로 bot 생성(`stat.php` 주소 지정) → Zombie 감염 → Victim에서 **UDP flooding** 확인 *(p.47~50)*
- **virustotal** 진단: 기본 39개 중 33개 탐지 → **암호화/anti-reverse 옵션** 시 26개 탐지 → **암호화로 백신 우회 가능** *(p.52)*
- **Packing**: 실행 파일을 압축/암호화해 분석을 방해. 여기선 **Stalin** 패커 사용 (PEiD로 판별 불가, 용량도 절반으로 줄임, IDA·OllyDbg·ImportREC로 수동 언패킹) *(p.53, 81)*

### 사용 API로 행위 유추 *(p.54~55)*

| 행위 | API |
|---|---|
| 파일 생성/삭제 | `CreateFileA`, `CopyFileA` / `DeleteFileA` |
| 프로세스 강제종료 | `TerminateProcess` |
| **중복 실행 방지** | `CreateMutexA` |
| **DLL/Code Injection** | `WriteProcessMemory` 등 |
| 레지스트리 조작 | `RegCreateKeyA`, `RegSetValueExA` |
| 인터넷 연결 | `InternetOpenUrlA`, `InternetOpenA` |
| DNS 쿼리 | `DnsQuery_A` |
| **Anti-debug** | `NtQuerySystemInformation` |

### 동작 분석 핵심 *(p.56~80)*
- 감염 후 C&C 도메인으로 **DNS 쿼리** → `stat.php`로 주기적 요청 *(p.56)*
- 레지스트리에 `msupdate` 서비스 등록, `DisableRawSecurity = 1`로 **소켓 오픈 시 관리자 권한 검사 해제** *(p.57)*
- `system32\mssrv32.exe`로 자기 복사 (시스템 파일처럼 위장) 후 원본 삭제 *(p.58, 62, 76)*
- 문자열은 **Base64**로 인코딩해 숨김 *(p.59)*
- **Mutex**로 중복 감염 방지: `GetLastError`가 `ERROR_ALREADY_EXISTS(0xB7)`이면 이미 실행 중 *(p.60~62)*
- **Code Injection**: `svchost.exe`를 자식 프로세스로 만들고 `ReadProcessMemory`/`WriteProcessMemory`로 bot 코드를 그 메모리에 씀 → `GetThreadContext`/`SetThreadContext`로 EIP 설정 → `ResumeThread`로 실행 *(p.65~69)*
  - svchost.exe는 원래 서비스 DLL들의 **부모** 역할인데 **bot의 자식**으로 뜬 것 자체가 비정상
- **Rootkit 부분**: `SeDebugPrivilege` 확인 → `AdjustTokenPrivileges` → `ZwQuerySystemInformation`으로 프로세스 목록 확인 → **`_EPROCESS` 연결리스트에서 자기 노드를 끊어서** 작업관리자에서 숨김 *(p.71~75)*
- PC 이름 + Build ID를 파라미터로 C&C의 `stat.php`에 **HTTP POST** → `InternetReadFile`로 명령 받기, 지정 시간 Sleep 후 반복 *(p.77~80)*

## 12. Summary *(p.82)*

- Malware 종류, APT
- Propagation: infected content(virus), vulnerability exploit(worm), social engineering(spam, e-mail, trojan)
- Payload: system corruption, attack agent(zombie/bot), information theft(keylogger, phishing, spyware), stealthing
- Malware 분석 예시: BlackEnergy
