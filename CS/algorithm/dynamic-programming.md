---
created: 2026-12-30
tags:
  - review
---

# 동적 계획법 (Dynamic Programming)

관련 노트: [[02.Area/archive/CS/algorithm/shortest-path]]

## 정의

**동적 계획법**: 큰 문제의 최적해를 작은 부분 문제의 최적해로 표현하고, 부분 문제의 답을 표에 저장해 한 번씩만 계산하는 기법.

## 푸는 순서

1. Brute force의 경우의 수 확인 (보통 지수적)
2. **Optimal substructure** 찾기: 마지막 선택(또는 첫 선택)을 하나 정하면 남는 게 같은 형태의 작은 문제인가
3. 점화식 세우기
4. 작은 문제부터 표 채우기 (bottom-up)
5. 어떤 선택을 했는지 별도 표에 기록해 해 복원

시간 = 부분 문제 수 × 부분 문제 하나의 선택지 수

## 문제별 정리

| 문제 | 고르는 것 | 부분 문제 수 | 선택지 | 공간 | 시간 |
|---|---|---|---|---|---|
| Assembly-line | 직전 station의 라인 | 2n | 2 | Θ(n) | Θ(n) |
| Rod cutting | 첫 조각의 길이 | n | 최대 n | Θ(n) | Θ(n²) |
| LCS | 마지막 글자를 어떻게 처리할지 | mn | 최대 2 | Θ(mn) | Θ(mn) |
| Matrix-chain | 마지막에 곱하는 분할점 k | n² | 최대 n | Θ(n²) | Θ(n³) |

### Rod cutting

$$r_n = \max_{1 \le i \le n}(p_i + r_{n-i})$$

첫 조각의 길이 i를 정하고, 나머지는 이미 구한 최적해를 씀.

```
EXTENDED-BOTTOM-UP-CUT-ROD(p, n)
    r[0] = 0
    for j = 1 to n
        q = -∞
        for i = 1 to j
            if q < p[i] + r[j-i]
                q = p[i] + r[j-i]
                s[j] = i              // 첫 조각의 길이 기록
        r[j] = q
    return r and s
```

복원: `s[n]`을 출력하고 `n = n - s[n]`을 반복.

### LCS (Longest Common Subsequence)

Subsequence는 순서만 유지하면 되고 연속일 필요 없음. 연속이어야 하는 건 substring.

`c[i][j]` = X의 앞 i글자와 Y의 앞 j글자의 LCS 길이

| 조건 | 값 |
|---|---|
| i = 0 또는 j = 0 | 0 |
| x_i = y_j | c[i-1][j-1] + 1 |
| x_i ≠ y_j | max(c[i-1][j], c[i][j-1]) |

- 길이만 필요하면 바로 윗 행만 있으면 됨 → 공간 Θ(min(m, n)). 대신 LCS 자체는 복원 못 함

### Matrix-chain multiplication

p×q 행렬과 q×s 행렬의 곱은 스칼라 곱셈 pqs번. 결과는 같아도 괄호 순서에 따라 비용이 크게 달라짐.

```
A1: 10×100, A2: 100×5, A3: 5×50
(A1 A2) A3 = 5,000 + 2,500   = 7,500
A1 (A2 A3) = 25,000 + 50,000 = 75,000
```

$$m[i][j] = \min_{i \le k < j}\left(m[i][k] + m[k+1][j] + p_{i-1}p_k p_j\right)$$

- 사슬 길이가 짧은 것부터 채워야 함. i, j 순서로 채우면 아직 안 구한 칸을 참조하게 됨

## 공간 줄이기

점화식이 **어디까지 참조하는지**로 판단함.

- Assembly-line, LCS: 직전 열/행만 참조 → 값만 필요하면 줄일 수 있음
- Rod cutting: r[0..j-1]을 전부 참조 → 줄이기 어려움
- 선택을 기록한 표까지 없애면 해는 복원할 수 없음
