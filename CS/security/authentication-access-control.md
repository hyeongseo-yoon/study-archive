---
created: 2026-12-30
tags:
  - review
---

# 인증과 접근 제어

관련 노트: [[02.Area/archive/CS/security/cryptography-basics]]

## 정의

- **인증 (Authentication)**: 누구인지 확인하는 것
- **인가 (Authorization, access control)**: 확인된 주체가 무엇을 할 수 있는지 정하고 통제하는 것

# 인증

## 네 가지 수단

| 근거 | 예 |
|---|---|
| 아는 것 | 비밀번호, PIN |
| 가진 것 | 토큰, 스마트카드 |
| 자신의 신체 (static biometrics) | 지문, 망막 |
| 자신의 행동 (dynamic biometrics) | 목소리, 서명 |

## 비밀번호 저장

비밀번호 대신 `salt`와 `hash(salt, password)`를 저장함. 로그인할 때 같은 계산을 해서 비교함.

| 공격 | 방법 | 대응 |
|---|---|---|
| Dictionary attack | 흔한 단어를 해시해서 하나씩 비교 | 추측하기 어려운 비밀번호 강제, 느린 해시(반복 횟수 증가) |
| Rainbow table | 해시 값을 미리 계산해둔 표 사용 | 큰 salt (salt마다 표를 따로 만들어야 해서 불가능해짐) |

- 해시 파일 자체도 숨김: 권한 있는 사용자만 읽는 shadow password file

**Bloom filter로 약한 비밀번호 거르기**: 알려진 비밀번호를 k개의 해시로 비트 표에 기록하고, 새 비밀번호의 k개 비트가 모두 1이면 거부함.

- 표에 있는 비밀번호는 반드시 걸러짐. 없는데 걸러지는 경우(false positive)는 있을 수 있음

## 생체 인증

- Verification: 본인이 맞는지 1:1 비교 / Identification: 누구인지 1:N 비교
- 매번 측정값이 달라서 threshold로 판정함 → 엄격하면 본인을 거부(false nonmatch), 느슨하면 타인을 허용(false match)

## 원격 인증

네트워크에서는 도청과 재전송(replay) 위협이 추가됨 → 비밀번호를 직접 보내지 않고 challenge-response를 씀.

- **Nonce**: 한 번만 쓰는 값. 예전 메시지를 다시 보내는 replay를 막음
- **KDC**: 각 사용자와 키를 공유하는 중앙 서버. 두 사용자가 쓸 세션키를 나눠줌
- **Needham-Schroeder**: KDC로 세션키를 받고 nonce로 서로 확인하는 프로토콜
- **Kerberos**: Needham-Schroeder 기반의 중앙 집중식 인증 시스템. 중앙 서버만 신뢰하면 네트워크의 여러 서비스를 쓸 수 있음

# 접근 제어

구성 요소: **subject**(접근하는 주체) · **object**(접근 대상) · **access right**(read, write, execute 등)

## 정책 비교

| 정책 | 기준 | 특징 |
|---|---|---|
| DAC | 소유자가 정한 권한 | 유연함. 전체 보안 위배를 확인하기 어려움 |
| MAC | 보안 등급(label, clearance) 비교 | 강력하고 단순함. 유연하지 않음 |
| RBAC | 역할(role) | 사용자 → 역할 → 권한. 역할 계층과 제약 추가 가능 |
| ABAC | 주체·대상·환경의 속성 | 표현력이 가장 높음. 매번 평가해야 해서 성능 부담 |

## DAC — Access matrix

행이 subject, 열이 object인 권한 표. 저장 방식이 두 가지임.

- **ACL**: object마다 "누가 무엇을 할 수 있는지" 저장 (열 단위)
- **Capability list**: subject마다 "무엇에 무엇을 할 수 있는지" 저장 (행 단위)

## MAC — BLP와 Biba

| | Bell-LaPadula | Biba |
|---|---|---|
| 목적 | 기밀성 | 무결성 |
| 읽기 | No read up | No read down |
| 쓰기 | No write down | No write up |
| 보장 못 하는 것 | 무결성 | 기밀성 |

- BLP: 높은 등급의 정보가 아래로 새지 않게 함
- Biba: 신뢰도 낮은 정보가 위를 오염시키지 않게 함
- Clark-Wilson: 업무 분리 + 정해진 트랜잭션으로만 데이터 접근 (무결성)
- Chinese Wall: 이익 충돌 방지

## UNIX 접근 제어

- 권한 정보는 파일의 **inode**에 저장됨: owner ID, group ID, protection bit 12개
    - 9개: owner/group/other × rwx
    - 3개: setuid, setgid, sticky bit
- 프로세스는 **real uid**(실행한 사용자)와 **effective uid**(권한 검사에 쓰이는 ID)를 가짐
- **setuid**: 실행하는 동안 파일 소유자의 권한을 씀. 일반 사용자가 권한 있는 프로그램을 통해 제한된 자원에 접근하게 함
- **sticky bit**: 디렉토리에 걸면 그 안의 파일을 소유자만 삭제/이름 변경 가능
- superuser는 일반적인 접근 제어 검사를 받지 않음
- 확장 ACL(`setfacl`): owner/group/other 외에 특정 사용자나 그룹에 권한을 따로 줄 수 있음
