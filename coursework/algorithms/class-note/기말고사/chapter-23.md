# Chapter 23 수업노트: Minimum Spanning Trees

*정리 노트: `notes/기말고사/chapter-23.md` / 수업일: 2026-11-29*

**목표**: 가중치 그래프에서 Prim과 Kruskal로 MST를 직접 구한다. 두 알고리즘이 왜 맞는 답을 내는지 cut 정리로 설명할 수 있다.

## 0. 선수 개념 확인
- **트리의 간선 수**: 정점이 n개인 트리의 간선은 n − 1개다. 트리에 간선 하나를 더 넣으면 cycle이 생겨서 트리가 깨진다.
- **Greedy algorithm**: 매 순간 그 시점에 가장 좋아 보이는 선택을 하는 알고리즘. Prim과 Kruskal이 모두 이 방식이다.
- **Min-heap**: 부모가 항상 자식보다 작거나 같은 완전 이진 트리. 루트가 최솟값이다. 6장 max-heap의 반대다.
    - **EXTRACT-MIN** O(lg n): 루트를 꺼낸다 → 마지막 원소를 루트로 올린다 → 두 자식 중 더 작은 쪽과 바꾸며 내려보낸다(min 버전 heapify).
    - **key 감소(decrease-key)** O(lg n): key를 줄이면 부모보다 작아질 수 있다 → 부모와 비교해서 작으면 바꾸면서 위로 올린다(6장 INCREASE-KEY의 min 버전).
- **FIND-SET(x)**: x가 속한 집합의 대표 원소를 돌려준다. `FIND-SET(u) == FIND-SET(v)`이면 u와 v는 같은 집합이고, `≠`이면 다른 집합이다. Kruskal에서 쓴다.

## 예제 그래프 (장 전체에서 사용)
```
         8       7
     b ----- c ----- d
   4 |     2/ \      |\ 9
     |     i   \4  14| e
  11 |  7/ \6   \    |/ 10
   a |  /   \    \   |
   8 \ h --- g --- f
         1     2
```
간선: (a,b)4, (a,h)8, (b,c)8, (b,h)11, (c,d)7, (c,i)2, (c,f)4, (d,e)9, (d,f)14, (e,f)10, (f,g)2, (g,h)1, (g,i)6, (h,i)7

## 1. Weighted graph, Spanning tree, MST *(p.2~5)*
**Weighted undirected graph**: 모든 간선 (u, v)에 가중치 w(u, v)가 붙어 있는 무향 그래프. (p.2)

**Spanning tree**: 그래프의 모든 정점을 포함하고, 간선은 원래 그래프의 간선 중에서만 골라 만든 트리. (p.3~4)
- 같은 그래프에서도 spanning tree는 여러 개 나올 수 있다.
- 트리이므로 간선은 항상 |V| − 1개다. 예제에서는 8개.

**Minimum spanning tree (MST)**: spanning tree 중에서 간선 가중치 합이 가장 작은 트리. (p.5)
```
w(T) = Σ w(u, v)    ((u, v) ∈ T)
```
- 슬라이드의 "T is acyclic and connects all of the vertices → a tree"는 다음 뜻이다. 모든 정점을 잇는 간선 집합 중 비용이 최소인 것을 찾으면 그것은 자동으로 cycle이 없는 트리가 된다. 가중치가 양수라면 cycle에서 간선 하나를 빼도 연결은 유지되고 비용은 줄기 때문이다.

## 2. GENERIC-MST와 safe edge *(p.6)*
```
GENERIC-MST(G, w)
1 A = Ø
2 while A does not form a spanning tree
3     do find an edge (u, v) that is safe for A
4     A = A ∪ {(u, v)}
5 return A
```
- MST를 간선 하나씩 붙이며 키우는 틀이다. Prim과 Kruskal 둘 다 이 틀을 따르고, 차이는 3번 줄에서 safe edge를 어떻게 찾느냐뿐이다.

**Safe edge**: A에 추가해도 A ∪ {(u, v)}가 여전히 어떤 MST의 부분집합으로 남게 해 주는 간선.

- 항상 유지되는 조건: **"A는 언제나 어떤 MST의 부분집합이다."**
    - 시작할 때 A = Ø는 모든 MST의 부분집합이므로 성립한다.
    - safe edge만 붙이므로 매 단계 계속 유지된다.
- 이런 조건을 **loop invariant**라고 한다. 구조는 수학적 귀납법과 같다.
    - 초기: A = Ø일 때 성립하는가 → base case
    - 유지: safe edge를 하나 붙여도 성립하는가 → 귀납 단계

**루프가 끝난 A가 MST인 이유**
- "계속 추가하면 MST가 된다"는 그 자체가 증명해야 할 결론이므로 근거가 될 수 없다. invariant가 주는 것은 "A ⊆ 어떤 MST T"까지이고, 부분집합이지 같다는 것은 아니다.
- 루프가 끝났다는 것은 A가 spanning tree라는 뜻이다 → 간선 |V| − 1개.
- A를 포함하는 MST T도 트리이므로 간선 |V| − 1개.
- 간선 수가 같은데 A ⊆ T이면 A = T다. 따라서 A는 MST다.

## 3. Prim's algorithm — 배열 예제 *(p.7~22)*
**Prim's algorithm**: 시작 정점 하나에서 트리를 하나만 키우는데, 매번 트리 밖의 정점 중 트리와 가장 싼 간선으로 연결된 정점을 골라 붙이는 알고리즘.

- **cost[v]**: v를 지금 트리에 연결하는 간선 중 가장 싼 것의 가중치
- **pre[v]**: 그 간선의 트리 쪽 끝 정점. MST 간선은 (pre[v], v)로 읽는다.

한 단계의 동작:
1. 트리 밖 정점 중 cost가 최소인 u를 트리에 넣는다.
2. u의 이웃 v 중 아직 트리 밖에 있는 것에 대해, `w(u,v) < cost[v]`이면 cost[v] = w(u,v), pre[v] = u로 갱신한다.

초기 상태 (p.7), 시작 정점 a:
```
       a  b  c  d  e  f  g  h  i
cost   0  ∞  ∞  ∞  ∞  ∞  ∞  ∞  ∞
pre    a
```

| 단계 | 선택 | 갱신 |
|---|---|---|
| 1 | a | b=4(a), h=8(a) |
| 2 | b (4) | c=8(b). h는 w(b,h)=11 > 8이라서 안 바뀜 |
| 3 | c (8) | d=7(c), f=4(c), i=2(c) |
| 4 | i (2) | g=6(i), h=7(i) |
| 5 | f (4) | e=10(f), g=2(f) |
| 6 | g (2) | h=1(g) |
| 7 | h (1) | 없음 |
| 8 | d (7) | e=9(d) |
| 9 | e (9) | 끝 |

```
       a  b  c  d  e  f  g  h  i
cost   0  4  8  7  9  4  2  1  2
pre    a  a  b  c  d  c  f  g  c
```
- MST 간선: (a,b), (b,c), (c,d), (d,e), (c,f), (f,g), (g,h), (c,i). 합 **37**.
- 3단계에서 c와 h가 둘 다 8로 동점이었고, 슬라이드는 c를 골랐다. 동점이면 아무거나 골라도 둘 다 cost가 최소이므로 MST가 나온다. 다만 동점을 다르게 깨면 다른 MST가 나올 수 있다. MST가 유일하다는 보장은 없다.

## 4. Prim's algorithm — min-heap 버전 *(p.23~83)*
배열 버전은 매 단계마다 cost가 최소인 정점을 찾으려고 표 전체를 훑어야 한다. 이 부분을 min-heap으로 바꾼 것이 heap 버전이다. key가 cost, π가 pre 역할을 한다.

| 배열 버전 | heap 버전 |
|---|---|
| 표에서 cost 최소 찾기 | EXTRACT-MIN |
| cost 갱신 | key 감소 → heap에서 위로 올리기 |

a를 꺼내는 단계:

초기 heap (p.23):
```
            a,0
         /       \
      b,∞         c,∞
     /   \       /   \
   d,∞   e,∞   f,∞   g,∞
   / \
 h,∞ i,∞
```
- **EXTRACT-MIN → a** (p.24~25): 루트 a를 꺼내고 마지막 원소 i를 루트로 올린다. 전부 ∞라서 heapify 후에도 그대로다.
```
            i,∞
         /       \
      b,∞         c,∞
     /   \       /   \
   d,∞   e,∞   f,∞   g,∞
   /
 h,∞
```
- **b.key = 4, π = a** (p.26~28): 부모 i(∞)보다 작아서 자리를 바꾸고, b가 루트가 된다.
- **h.key = 8, π = a** (p.29~32): h ↔ d, h ↔ i 순서로 올라간다. 부모 b(4)보다는 크므로 멈춘다.
```
            b,4
         /       \
      h,8         c,∞
     /   \       /   \
   i,∞   e,∞   f,∞   g,∞
   /
 d,∞
```
- 나머지도 같은 패턴이다. 꺼내지는 순서는 배열 버전과 같은 a → b → c → i → f → g → h → d → e이고 (p.33~83), 최종 π도 배열 버전의 pre와 같다.

## 5. MST-PRIM 의사코드 *(p.84)*
```
MST-PRIM(G, w, r)
1  for each u ∈ G.V
2      u.key = ∞
3      u.π = NIL
4  r.key = 0
5  Q = G.V
6  while Q ≠ Ø
7      u = EXTRACT-MIN(Q)
8      for each v ∈ G.Adj[u]
9          if v ∈ Q and w(u, v) < v.key
10             v.π = u
11             v.key = w(u, v)
```
- 1~5번 줄: 초기화. 루트 r만 key가 0이고, 모든 정점을 Q(min-heap)에 넣는다.
- 7번 줄: Q에서 빠진 정점이 곧 트리에 들어간 정점이다.
- 9~11번 줄: 배열 버전의 갱신 규칙과 같다. 11번 줄에서 key를 줄일 때 heap에서는 위로 올리는 작업이 함께 일어난다.

**`v ∈ Q` 조건을 빼면?**
- 이미 트리에 들어간 정점의 π와 key까지 바뀌어서 트리가 망가진다.
- 예: 4단계에 i를 꺼낼 때, c는 이미 트리 안에 있다(c.key = 8, c.π = b). w(i,c) = 2 < 8이므로 조건 없이는 **c.π = i, c.key = 2**로 바뀐다.
    - (b,c) 간선이 사라지고, i.π = c이면서 c.π = i가 되어 둘 다 같은 간선 (c,i)를 가리킨다.
    - {a, b}와 {c, i, ...}를 잇는 간선이 없어져서 spanning tree가 안 된다. heap에 없는 원소의 key를 줄이려는 구현상 문제도 생긴다.
- 정리하면, 트리 안의 정점은 연결이 이미 확정된 것이라 손대면 안 된다. 갱신은 트리 밖 정점에만 한다.

## 6. Cut, crossing, respects, light edge *(p.85~86)*
**Cut (S, V − S)**: 정점 집합 V를 S와 나머지 V − S, 두 덩어리로 나눈 것.

**Crosses the cut**: 간선 (u, v)의 한쪽 끝은 S에, 다른 끝은 V − S에 있으면 그 간선은 cut을 가로지른다.

**Respects A**: 간선 집합 A의 어떤 간선도 cut을 가로지르지 않으면, 그 cut은 A를 respect한다. A의 간선이 모두 한쪽 덩어리 안에만 있다는 뜻이다.

**Light edge**: cut을 가로지르는 간선 중 가중치가 최소인 간선. 동점이면 여러 개일 수 있다.

예시 (슬라이드의 cut): S = {a, b, d, e}, V − S = {c, f, g, h, i}
- 가로지르는 간선: (a,h)8, (b,h)11, (b,c)8, (c,d)7, (d,f)14, (e,f)10
- light edge: **(c,d) 7**
- A = {(a,b), (d,e), (g,h), (c,i)}이면 모두 한쪽 덩어리 안에 있으므로 이 cut은 A를 respect한다.

연습 (학생 풀이, 정답): S = {a, b, h}
- 가로지르는 간선: (b,c)8, (h,i)7, (h,g)1 → light edge **(h,g) 1**
- A = {(a,b), (g,h)}이면 (g,h)가 cut을 넘으므로 respect하지 않는다.

## 7. Theorem 23.1 *(p.87~91)*
**Theorem 23.1**: A가 어떤 MST의 부분집합이고 cut이 A를 respect하면, 그 cut을 가로지르는 light edge는 A에 대해 safe하다.

- GENERIC-MST의 3번 줄 "safe edge를 찾아라"를 실제로 할 수 있게 해 주는 정리다. A를 respect하는 cut을 하나 잡고 거기서 제일 싼 간선을 고르면 그것이 safe edge다.

**증명 전략** (p.87): 교환(exchange) 논법.
- A를 포함하는 MST T를 잡는다.
- light edge (u, v)가 이미 T에 있으면 끝이다. T에 없는 경우만 보면 된다.
- T에서 간선 하나를 빼고 (u, v)를 넣어서, A ∪ {(u, v)}를 포함하는 또 다른 MST T′를 만들어 보인다.

**Step 1. cycle을 찾고 바꿔 낄 간선 정하기** (p.88)
```
     S        |      V − S
              |
       u -----|----- v        ← (u,v): light edge, T에는 없음
       :      |      :
       :  x --|-- y  :        ← (x,y): T의 경로 p 위에서 cut을 넘는 간선
       :......|......:
              |
```
- T는 트리이므로 u에서 v로 가는 경로 p가 딱 하나 있다. 여기에 (u, v)를 더하면 cycle이 생긴다.
- u는 S, v는 V − S에 있으므로 경로 p도 어딘가에서 cut을 넘어야 한다. 그 간선을 **(x, y)**라 한다.

**Step 2. 바꿔 끼우기** (p.89)
- **(x, y) ∉ A**: cut이 A를 respect하므로 cut을 넘는 (x, y)는 A의 간선일 수 없다.
- T에서 (x, y)를 빼면 트리가 두 덩어리로 갈라진다. (x, y)가 u-v를 잇는 유일한 경로 위에 있기 때문이다.
- (u, v)를 넣으면 다시 이어진다 → `T′ = T − {(x, y)} ∪ {(u, v)}`도 spanning tree다.

**Step 3. T′도 MST** (p.90)
- (u, v)는 light edge이고 (x, y)도 같은 cut을 넘으므로 w(u, v) ≤ w(x, y).
```
w(T′) = w(T) − w(x, y) + w(u, v) ≤ w(T)
```
- T가 MST이므로 w(T) ≤ w(T′). 두 부등식을 합치면 w(T′) = w(T)이고, T′도 MST다.

**Step 4. (u, v)는 safe** (p.91)
- A ⊆ T이고, 뺀 간선 (x, y)는 A에 없었다 → A ⊆ T′ → A ∪ {(u, v)} ⊆ T′.
- T′가 MST이므로 (u, v)는 A에 대해 safe하다.

**respect 조건은 어디서 쓰는가** → Step 2의 "(x, y) ∉ A"에서 쓴다.
- 조건이 없으면 경로 위에서 cut을 넘는 (x, y)가 A의 간선일 수 있다.
- 그러면 T′를 만들 때 A의 간선 하나가 빠진다. T′가 MST인 건 여전히 맞지만 **A ⊆ T′가 깨지므로** safe라는 결론이 나오지 않는다.
- 반례: 세 간선 가중치가 모두 1인 삼각형 p, q, r
```
      p
   1 / \ 1
    q---r
      1
```
- A = {(p,q), (q,r)}는 그 자체로 MST다.
- cut S = {p}를 잡으면 (p,q)와 (p,r)이 가로지른다. (p,q)가 A에 있으므로 이 cut은 A를 respect하지 않는다.
- light edge 중 하나인 (p,r)을 넣으면 **cycle**이 생긴다 → safe하지 않다.

## 8. Corollary 23.2 *(p.92~93)*
Theorem 23.1은 "A를 respect하는 cut을 잡아라"라고만 하고, 어떻게 잡는지는 말하지 않는다. Corollary 23.2가 그 방법을 준다.

**Corollary 23.2**: forest G_A = (V, A)의 한 component(트리) C를 다른 component와 잇는 간선 중 가장 싼 간선은 A에 대해 safe하다.

- 설정: A는 어떤 MST의 부분집합이다. G_A = (V, A)는 정점은 전부, 간선은 A만 가진 그래프다. A가 MST의 부분집합이므로 cycle이 없어서 forest가 된다. C = (V_C, E_C)는 그중 트리 하나다.
- 증명 (p.93): cut을 **(V_C, V − V_C)**로 잡는다.
    - A의 간선은 모두 어떤 component 안에 있다. C 안에 있거나 C 밖에 있지, C의 경계를 넘지 않는다 → 이 cut은 A를 respect한다.
    - (u, v)는 이 cut의 light edge → Theorem 23.1에 의해 safe.
- 정리하면 "트리 하나를 통째로 S로 잡으면 cut이 자동으로 A를 respect한다"는 것이다.

**component의 일부만 S로 잡으면?**
- 그 component 안에 있는 A의 간선 일부가 cut을 넘게 된다 → respect하지 않음 → Theorem 23.1을 쓸 수 없고, light edge가 safe하다는 보장이 사라진다.
- 삼각형 반례가 바로 이 경우다. A = {(p,q), (q,r)}의 component는 {p, q, r} 하나다. 그 일부인 S = {p}를 잡으면 (p,q)가 cut을 넘고, light edge (p,r)을 넣으면 cycle이 생긴다.

## 9. Prim이 맞는 이유 *(p.94)*
- Prim의 A는 항상 **트리 하나**다. root r에서 시작해 모든 정점을 덮을 때까지 자란다.
- G_A는 "Prim이 키우는 트리 C"와 "아직 안 붙은 고립 정점들"로 이루어진다.
- Prim은 매 단계 C와 바깥 정점을 잇는 가장 싼 간선을 붙인다. 이것은 정확히 cut (C, V − C)의 light edge다.
- Corollary 23.2에 의해 safe하다 → 종료 시 A는 MST.
- `v ∈ Q`와 연결하면: Q 바깥 정점이 C, Q 안 정점이 V − C다. Prim은 이 cut을 넘는 간선만 보며 key를 관리한다.

## 10. Kruskal의 아이디어와 맞는 이유 *(p.95)*
**Kruskal's algorithm**: 간선을 가중치가 작은 것부터 보면서, 서로 다른 트리를 잇는 간선이면 채택하고 같은 트리 안의 간선이면 버리는 알고리즘.

| | Prim | Kruskal |
|---|---|---|
| A의 모양 | 항상 트리 하나 | 여러 트리로 된 forest. 트리끼리 합쳐지면서 자람 |
| 다음 간선 | 지금 트리와 바깥을 잇는 가장 싼 간선 | 전체에서 아직 안 본 가장 싼 간선 중 서로 다른 두 트리를 잇는 것 |

**맞는 이유**
- 채택한 간선 (u, v)가 트리 C1과 C2를 잇는다고 하자.
- 오름차순으로 보고 있으므로, C1을 다른 트리와 잇는 간선 중 (u, v)보다 싼 건 없다. 그런 간선이 있었다면 더 먼저 검사됐을 것이다. 그때 서로 다른 트리를 이었다면 이미 채택됐을 것이고, 같은 트리 안이었다면 버려졌을 것이다. 트리는 합쳐지기만 하고 쪼개지지 않으므로, 그때 같은 트리 안이었던 간선은 지금도 C1 안쪽에 있다.
- 따라서 (u, v)는 C1을 다른 component와 잇는 light edge다 → Corollary 23.2에서 C = C1로 놓으면 safe하다.

**"서로 다른 트리인가?" 판단**: 각 트리를 disjoint set 하나로 관리한다. `FIND-SET(u) ≠ FIND-SET(v)`이면 서로 다른 트리다. 채택하면 `UNION(u, v)`로 합친다.

## 11. Kruskal 예제 *(p.96~110)*
처음엔 정점 9개가 각자 자기 집합이다 (p.96). 간선 오름차순 (동점은 슬라이드 순서):
```
(h,g)1  (i,c)2  (g,f)2  (a,b)4  (c,f)4  (i,g)6  (c,d)7
(h,i)7  (a,h)8  (b,c)8  (d,e)9  (e,f)10 (b,h)11 (d,f)14
```

| 단계 | 간선 | 판정 | 판정 이후 집합 / 거부한 이유 |
|---|---|---|---|
| (a) p.97 | (h,g)1 | 채택 | {g,h} |
| (b) p.98 | (i,c)2 | 채택 | {g,h}, {c,i} |
| (c) p.99 | (g,f)2 | 채택 | {f,g,h}, {c,i} |
| (d) p.100 | (a,b)4 | 채택 | {a,b}, {f,g,h}, {c,i} |
| (e) p.101 | (c,f)4 | 채택 | {a,b}, **{c,f,g,h,i}** |
| (f) p.102 | (i,g)6 | **거부** | i와 g가 이미 {c,f,g,h,i} 안에 있음 |
| (g) p.103 | (c,d)7 | 채택 | {a,b}, {c,d,f,g,h,i} |
| (h) p.104 | (h,i)7 | **거부** | 같은 집합 |
| (i) p.105 | (a,h)8 | 채택 | {a,b,c,d,f,g,h,i}, {e} |
| (j) p.106 | (b,c)8 | **거부** | 같은 집합 |
| (k) p.107 | (d,e)9 | 채택 | 9개 정점이 모두 한 집합. 간선 8개 = \|V\| − 1 |
| (l)~(n) p.108~110 | (e,f)10, (b,h)11, (d,f)14 | **거부** | 전부 같은 집합 |

- 총 가중치: 1 + 2 + 2 + 4 + 4 + 7 + 8 + 9 = **37**. Prim과 같다.
- Prim과 다른 간선: Prim은 **(b,c)8**, Kruskal은 **(a,h)8**을 골랐다. 둘 다 가중치가 8이라 어느 쪽이든 MST다. "동점이면 MST가 여러 개일 수 있다"가 실제로 나온 경우다.
- 슬라이드 오른쪽 그림은 21장의 disjoint-set forest다. union by rank와 path compression이 적용되어 있다. 예: (f)에서 FIND-SET(g) 후 g가 루트 i 바로 밑으로 붙는다.

## 12. MST-KRUSKAL 의사코드 *(p.111)*
```
MST-KRUSKAL(G, w)
1 A = Ø
2 for each vertex v ∈ G.V
3     MAKE-SET(v)
4 sort the edges of G.E into nondecreasing order by weight w
5 for each edge (u, v) ∈ G.E, taken in nondecreasing order by weight
6     if FIND-SET(u) ≠ FIND-SET(v)
7         A = A ∪ {(u, v)}
8         UNION(u, v)
9 return A
```
- 2~3번 줄: 처음엔 정점 하나하나가 각자 트리다.
- 4번 줄: 간선을 오름차순으로 정렬한다.
- 6번 줄: 서로 다른 트리인지 확인한다. 같은 트리 안의 간선은 cycle을 만들므로 거부한다.
- 7~8번 줄: 채택하고 두 트리를 합친다.

## 13. 종료 점검 (답 제공, 미통과)
**Prim과 Kruskal이 둘 다 MST를 만드는 이유**
- 둘 다 GENERIC-MST의 틀을 따른다. **safe edge**만 붙이면 "A ⊆ 어떤 MST"가 계속 유지되고, 끝났을 때 A는 간선 |V| − 1개짜리 spanning tree이므로 그 MST 자체다.
- safe edge를 찾는 근거는 Theorem 23.1이다. **A를 respect하는 cut**(A의 간선이 하나도 넘지 않는 cut)을 잡으면, 그 cut을 넘는 **light edge**는 safe하다. 증명은 MST T의 cycle에서 cut을 넘는 (x, y)를 (u, v)로 바꿔 끼우는 교환 논법이다.
- respect하는 cut은 Corollary 23.2로 얻는다. forest G_A의 component 하나를 통째로 S로 잡으면 자동으로 respect한다.
- **cut 잡는 방법의 차이**
    - **Prim**: S = 지금까지 키운 트리 하나. 트리와 바깥을 잇는 가장 싼 간선 = light edge.
    - **Kruskal**: S = 채택한 간선이 잇는 두 트리 중 하나(C1). 오름차순이라 C1에서 나가는 간선 중 이것보다 싼 게 없으므로 light edge.

## Self-study
- 9번 줄에서 `v ∈ Q` 조건을 빼 버리면 어떤 문제가 생길까? 예제의 한 순간을 골라서 구체적으로 말해 봐.
- Theorem 23.1의 증명은 "cut이 A를 respect한다"는 조건을 딱 한 군데서 쓴다. 어디서 쓰는지 찾아 보고, 그 조건이 없으면 증명이 어떻게 무너지는지 말해 봐.
- Corollary 23.2에서 C를 "component 하나 통째로"가 아니라 component의 일부 정점만 S로 잡으면 어떻게 될까?
- Kruskal 예제에서 (g,f)2부터 (d,f)14까지 남은 간선 12개를 하나씩 채택/거부로 판정해 봐. 거부한 간선은 그 시점에 어떤 집합 안에 있었는지도 써. 다 끝나면 최종 MST의 총 가중치와, Prim 결과와 다른 간선이 뭔지도 말해 봐.
- Prim과 Kruskal이 둘 다 MST를 만든다는 걸 네 말로 설명해 봐. safe edge, cut이 A를 respect한다, light edge, 두 알고리즘이 각각 cut을 어떻게 잡는지를 모두 넣어서.
