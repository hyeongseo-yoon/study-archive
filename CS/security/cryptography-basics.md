---
created: 2026-12-30
tags:
  - review
---

# 암호 기초 (Cryptography)

관련 노트: [[02.Area/archive/CS/security/authentication-access-control]]

## 무엇을 쓰는가

| 도구 | 키 | 제공하는 것 |
|---|---|---|
| 대칭키 암호 (AES) | 양쪽이 같은 키 | 기밀성 |
| 공개키 암호 (RSA) | 공개키 / 개인키 | 기밀성, 키 교환 |
| 해시 (SHA-256) | 없음 | 변경 탐지, 비밀번호 저장 |
| MAC (HMAC) | 양쪽이 같은 키 | 메시지 인증 |
| 디지털 서명 | 개인키로 서명, 공개키로 검증 | 인증 + 부인 방지 (제3자가 검증 가능) |

## "안전하다"의 정의

**안전한 암호화**: 공격자의 사전 정보가 무엇이든, 암호문이 평문에 대한 추가 정보를 누설하지 않는 것.

- "키를 못 알아낸다", "평문 전체를 못 알아낸다"로는 부족함. 일부 정보만 새도 문제임

| | Perfect secrecy | Computational secrecy |
|---|---|---|
| 공격자 | 계산 능력 무한 | 다항 시간(PPT) |
| 실패 확률 | 0 | 무시할 만큼 작음(negligible) |
| 대가 | 키가 메시지만큼 길어야 함 | 짧은 키로 실용적 |

공격자 모델 (약함 → 강함): ciphertext-only < known-plaintext < chosen-plaintext < chosen-ciphertext

### One-Time Pad

$$c = k \oplus m, \quad m = k \oplus c$$

- Perfect secrecy를 만족하고 키 길이도 최적임 (|K| ≥ |M|이 필수)
- **키를 두 번 쓰면 깨짐**: $c_1 \oplus c_2 = m_1 \oplus m_2$가 되어 키가 사라지고 평문 정보가 드러남

## 블록 암호

### AES

- 블록 128bit, 키 128/192/256bit, 라운드 10/12/14
- 라운드 구성: Byte substitution → Shift rows → Mix columns → Add round key (마지막 라운드는 Mix columns 생략)

### 운영 모드

긴 메시지를 여러 블록으로 처리하는 방법. 같은 AES라도 모드에 따라 안전성이 달라짐.

| | ECB | CTR |
|---|---|---|
| 방식 | 블록마다 독립적으로 암호화 | counter를 암호화한 값과 XOR |
| 식 | C_i = E(P_i) | C_i = P_i ⊕ E(Counter + i) |
| 특징 | 같은 평문 블록 → 같은 암호문 블록, 패턴 노출 | 병렬 처리, 임의 접근, 암호화 함수만 필요 |
| 주의 | 긴 메시지에 쓰면 안 됨 | counter가 블록마다 달라야 함 |

## 공개키 암호

대칭키의 문제: 키를 미리 안전하게 나눠 가져야 하고, 디지털 서명에 쓰기 어려움.

| 목적 | 암호화 키 | 복호화 키 |
|---|---|---|
| 기밀성 | 받는 사람의 공개키 | 받는 사람의 개인키 |
| 인증 (서명) | 보내는 사람의 개인키 | 보내는 사람의 공개키 |

**Trap-door one-way function**: 한 방향은 쉽고 역방향은 어렵지만, 비밀 정보를 알면 역방향도 쉬운 함수. 공개키 암호의 기반임.

### RSA

1. 소수 p, q 선택 → n = pq
2. Φ(n) = (p−1)(q−1)
3. Φ(n)과 서로소인 e 선택
4. ed ≡ 1 (mod Φ(n))인 d 계산
5. 공개키 {e, n}, 개인키 {d, n}

$$C = M^e \bmod n, \quad M = C^d \bmod n$$

```
p=17, q=11 → n=187, Φ(n)=160, e=7, d=23
암호화: 88^7 mod 187 = 11
복호화: 11^23 mod 187 = 88
```

- 안전성의 근거: n을 소인수분해하면 Φ(n)과 d를 구할 수 있는데, 큰 n의 소인수분해가 어려움

## 해시 함수

**One-way hash**: 임의 길이 입력을 고정 길이로 압축하고, 역으로 되돌리기 어려운 함수. 키가 없음.

| 성질 | 어려워야 하는 것 |
|---|---|
| One-way | h가 주어졌을 때 H(x) = h인 x 찾기 |
| Weak collision resistance | x가 주어졌을 때 H(y) = H(x)인 y 찾기 |
| Strong collision resistance | H(x) = H(y)인 아무 쌍 (x, y) 찾기 |

- **Birthday attack**: m비트 해시의 충돌은 2^m이 아니라 약 2^(m/2)번 시도로 찾음 → 64bit 해시는 부족함

## 디지털 서명

메시지 전체가 아니라 해시값에 서명함.

1. 보내는 쪽: H(M)을 개인키로 암호화 → 서명. M과 함께 전송
2. 받는 쪽: M을 직접 해시한 값과, 서명을 공개키로 푼 값을 비교
