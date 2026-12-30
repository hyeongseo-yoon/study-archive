---
created: 2026-12-30
tags:
  - review
---

# 분할상환 분석 (Amortized Analysis)

관련 노트: [[02.Area/archive/CS/data-structure/dynamic-array]] · [[02.Area/archive/CS/algorithm/disjoint-set]]

## 정의

**Amortized cost**: n개 연산 sequence의 worst-case 총 비용을 n으로 나눈, 연산 하나당 평균 비용.

- 확률적 평균이 아님. worst case에서도 성립하는 보장임
- 개별 연산 하나는 비쌀 수 있음. 비싼 연산이 자주 일어날 수 없다는 게 핵심

## 세 가지 방법

| 방법 | 원리 | 조건 |
|---|---|---|
| Aggregate | 총 비용 T(n)을 직접 구해 n으로 나눔 | - |
| Accounting | 연산마다 금액을 매기고(charge), 실제 비용과의 차액을 객체에 credit으로 저축 | credit이 항상 0 이상 |
| Potential | 저축분을 자료구조 전체의 함수 Φ(D)로 관리 | 모든 i에 대해 Φ(D_i) ≥ Φ(D_0) |

Potential method 식:

$$\hat{c}_i = c_i + \Phi(D_i) - \Phi(D_{i-1})$$

- 전부 더하면 중간 항이 소거됨: $\sum \hat{c}_i = \sum c_i + \Phi(D_n) - \Phi(D_0)$
- 그래서 조건만 지키면 총 amortized cost가 총 실제 비용의 상한이 됨

## 예제 1 — MULTIPOP이 있는 스택

`MULTIPOP(S, k)`: 위에서 k개를 꺼냄. 한 번에 O(n)이 될 수 있어서 단순 분석은 총 O(n²).

- **Aggregate**: 꺼내려면 먼저 넣어야 함 → pop 횟수 ≤ push 횟수 ≤ n → 총 비용 ≤ 2n
- **Accounting**: PUSH 2, POP 0, MULTIPOP 0. push할 때 나중에 꺼내질 비용 1을 미리 냄
- **Potential**: Φ = 스택의 원소 수
- 결과: 연산당 O(1)

## 예제 2 — 이진 카운터

INCREMENT 비용 = 뒤집히는 비트 수. 단순 분석은 k비트 × n번 = O(nk).

- **Aggregate**: `A[i]`는 2^i번에 한 번만 뒤집힘 → n + n/2 + n/4 + ... < 2n
- **Accounting**: 0→1에 2, 1→0에 0. 1인 비트마다 credit 1이 붙어 있음
- **Potential**: Φ = 1의 개수. t개를 0으로 바꾸면 실제 비용 ≤ t+1, Φ 변화 ≤ 1−t → 합이 2 이하
- 결과: 연산당 O(1)

## 예제 3 — Dynamic Table

### 삽입

가득 차면 크기를 2배로 늘림. 확장 비용은 1, 2, 4, 8, ... 등비수열이라 합이 2n 미만.

- 총 비용 < n + 2n = 3n → amortized 3
- Accounting의 3 = 자기 삽입 1 + 나중에 자기가 옮겨질 비용 1 + 이미 옮겨진 다른 항목을 옮길 비용 1
- Φ = 2·num − size. 확장 직후 0, 가득 차면 num이 되어 확장 비용을 정확히 냄

### 삭제 — 축소 기준을 1/2로 잡으면 안 되는 이유

절반 밑으로 떨어질 때 바로 절반으로 줄이면, 경계에서 삽입/삭제를 번갈아 할 때 확장과 축소가 반복됨.

```
가득 참 → insert (확장 Θ(n)) → delete, delete (축소 Θ(n)) → insert, insert (확장 Θ(n)) → ...
```

- 연산 2개마다 Θ(n) → 총 Θ(n²)

해결: **load factor(num/size)가 1/4 밑으로 떨어질 때 절반으로 축소**.

- 축소 직후 테이블이 절반 정도 차 있어서, 다음 확장이나 축소까지 여유가 생김
- Φ = 2·num − size (load factor ≥ 1/2), size/2 − num (load factor < 1/2)
- insert ≤ 3, delete ≤ 2 → n개 연산 총 O(n)

| 전략 | 확장 | 축소 | n개 연산 |
|---|---|---|---|
| 단순 | 가득 차면 2배 | 1/2 미만이면 절반 | Θ(n²) |
| 개선 | 가득 차면 2배 | 1/4 미만이면 절반 | O(n) |
