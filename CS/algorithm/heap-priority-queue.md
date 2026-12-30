---
created: 2026-12-30
tags:
  - review
---

# 힙과 우선순위 큐 (Heap, Priority Queue)

관련 노트: [[02.Area/archive/CS/algorithm/minimum-spanning-tree]] · [[02.Area/archive/CS/algorithm/shortest-path]]

## 정의

**Heap**: 부모와 자식 사이에 대소 관계(heap property)가 유지되는 nearly complete binary tree. 배열로 저장함.

**Priority queue**: 각 원소가 key를 갖고, key가 가장 큰(또는 작은) 원소를 빠르게 꺼내는 자료구조. heap으로 구현함.

| 종류 | 성질 | root |
|---|---|---|
| max-heap | 부모 ≥ 자식 | 최댓값 |
| min-heap | 부모 ≤ 자식 | 최솟값 |

형제끼리는 순서가 없음. 정렬된 배열이 아님.

## 배열 표현 (인덱스 1부터)

```
PARENT(i) = ⌊i/2⌋
LEFT(i)   = 2i
RIGHT(i)  = 2i + 1
```

- 높이 = ⌊lg n⌋
- ⌊n/2⌋+1번부터 끝까지는 전부 leaf

## MAX-HEAPIFY — O(lg n)

전제: 왼쪽, 오른쪽 subtree는 이미 max-heap이고 자기 자신만 규칙을 어김.

동작: 자신과 두 자식 중 최댓값을 골라 교환하고, 내려간 위치에서 반복.

```
i=2의 값 4가 위반
[16, 4, 10, 14, 7, 9, 3, 2, 8, 1]
[16, 14, 10, 4, 7, 9, 3, 2, 8, 1]   4 ↔ 14
[16, 14, 10, 8, 7, 9, 3, 2, 4, 1]   4 ↔ 8
```

## BUILD-MAX-HEAP — O(n)

```
BUILD-MAX-HEAP(A)
    A.heap-size = A.length
    for i = ⌊A.length/2⌋ downto 1
        MAX-HEAPIFY(A, i)
```

- 뒤에서부터 올라가는 이유: i를 처리할 때 두 subtree가 이미 max-heap이어야 MAX-HEAPIFY의 전제가 맞음
- O(n lg n)이 아니라 O(n)인 이유: 대부분의 노드는 leaf 근처라 높이가 낮음. 높이 h인 노드는 최대 ⌈n/2^(h+1)⌉개, 비용은 O(h) → $\sum h/2^h = 2$로 수렴해서 O(n)

## Heapsort — O(n lg n), in-place

```
HEAPSORT(A)
    BUILD-MAX-HEAP(A)
    for i = A.length downto 2
        exchange A[1] with A[i]
        A.heap-size = A.heap-size - 1
        MAX-HEAPIFY(A, 1)
```

최댓값(root)을 맨 뒤로 보내고 heap을 1칸 줄이는 걸 반복함.

## 우선순위 큐 연산

| 연산 | 방법 | 시간 |
|---|---|---|
| MAXIMUM | root 읽기 | O(1) |
| EXTRACT-MAX | root를 빼고 마지막 원소를 root로 올린 뒤 MAX-HEAPIFY | O(lg n) |
| INCREASE-KEY | key를 키우고 부모와 비교하며 위로 이동 | O(lg n) |
| INSERT | 맨 끝에 −∞로 넣고 INCREASE-KEY | O(lg n) |

- 값이 규칙보다 작으면 아래로(heapify), 커졌으면 위로(increase-key)
- Prim, Dijkstra에서는 min-heap의 EXTRACT-MIN과 DECREASE-KEY를 씀
