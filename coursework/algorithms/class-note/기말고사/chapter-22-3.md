# Chapter 22-3 수업노트: Elementary Graph Algorithms — Topological sort

*정리 노트: `notes/기말고사/chapter-22-3.md` / 수업일: 2026-11-29*

**목표**: DAG가 주어지면 세 가지 방법(indegree 스캔, indegree + 스택, DFS)으로 위상 정렬을 직접 돌린다. 각 방법의 시간 복잡도와 DFS 방법이 맞는 이유를 설명할 수 있다.

## 0. 선수 개념 확인
- **DAG (Directed Acyclic Graph)**: 방향이 있는 간선으로 이루어져 있고 사이클이 하나도 없는 그래프다.
    - Directed: 간선에 방향이 있다 (u → v).
    - Acyclic: 어느 정점에서 출발해도 간선 방향을 따라 자기 자신으로 돌아올 수 없다.
    - 위상 정렬은 DAG에서만 할 수 있다.
- **Indegree / Outdegree**: 정점으로 들어오는 간선의 수 / 정점에서 나가는 간선의 수.
- **u.f (finishing time)**: u의 인접 리스트를 **전부 확인한 순간** u를 black으로 칠하면서 찍는다. 더 갈 수 있는 새 정점이 없을 때다.
- **gray 정점과 back edge**
    - gray 정점은 아직 finish되지 않은 정점, 즉 **재귀 스택에 올라가 있는 정점**이다.
    - 그래서 gray 정점들은 root부터 지금 탐색 중인 u까지 **한 줄로 이어진 경로**를 이룬다. u는 그 경로의 맨 끝이다.
    - u가 간선 (u, v)를 볼 때 v가 gray이면 v는 u의 **ancestor**이고, (u, v)는 **back edge**다.
    - tree path v ⇝ u에 간선 u → v가 붙으면 **사이클**이 된다.
- **Stack**: A, B, C 순서로 push하고 pop하면 C가 나온다 (LIFO).

## 1. 정의 + 예제 그래프 *(p.148~150)*
**Topological sort (위상 정렬)**: DAG의 모든 정점을 한 줄로 나열하되, **모든 간선이 왼쪽에서 오른쪽으로만 향하게** 나열하는 것.

- 이름 풀이: *topological* = 연결 구조(위상)에 따른, *sort* = 정렬. 값 크기로 줄 세우는 게 아니라 **"누가 누구보다 먼저여야 하나"라는 선후 관계**로 줄 세운다.

### 예제: 옷 입는 순서 *(p.149)*
간선 u → v는 **u를 입어야 v를 입을 수 있다**는 뜻이다.
```
under shorts → pants          socks → shoes
under shorts → shoes          shirt → belt
pants → shoes                 shirt → tie
pants → belt                  belt  → jacket
                              tie   → jacket
watch (간선 없음)
```
슬라이드의 정렬 결과:
```
socks  under shorts  pants  shoes  watch  shirt  belt  tie  jacket
```
- 간선을 아무거나 골라 확인해 보면 된다. pants → belt를 보면 pants가 belt보다 왼쪽에 있다. 모든 간선이 이렇게 성립한다.
- **답은 하나가 아니다.** watch는 간선이 없으니 어디에 둬도 되고, socks와 under shorts의 순서를 바꿔도 된다.

### Indegree Array *(p.150)*
| socks | under shorts | pants | shoes | watch | shirt | belt | tie | jacket |
|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 1 | 3 | 0 | 0 | 2 | 1 | 2 |

### 왜 DAG에서만 가능한가
- 사이클(예: a → b → c → a)이 있는 정점들을 일렬로 세우면, 앞쪽으로 돌아가는 간선이 반드시 하나 생긴다.
- 사이클 안에서 맨 왼쪽에 세운 정점을 보면, 그 정점으로 **들어오는 간선**이 사이클 안에 반드시 있다. 그 간선은 오른쪽에서 왼쪽으로 향할 수밖에 없다.

## 2. 방법 1: Indegree 배열 스캔 *(p.151~196)*
**아이디어**: indegree가 0인 정점은 선행 조건이 하나도 없으니 맨 왼쪽에 와도 된다.

### 절차
1. indegree 배열을 **처음부터 스캔**해서 값이 0인 정점을 찾는다.
2. 그 정점을 결과 리스트의 왼쪽부터 붙이고, 배열 값을 **-1**로 바꾼다. 이미 출력했다는 표시다. 0으로 그냥 두면 다음 스캔 때 또 뽑힌다.
3. 그 정점에서 **나가는 간선**을 따라가서, 도착 정점의 indegree를 1씩 줄인다. 선행 조건 하나가 해결된 것이다.
4. 모든 정점이 출력될 때까지 1~3을 반복한다.

### 진행 *(p.151~195)*
배열 순서: socks, under shorts, pants, shoes, watch, shirt, belt, tie, jacket

**Round 1**: 처음 나오는 0은 socks다. socks를 출력하고 -1로 바꾼다. socks → shoes이므로 shoes 3 → 2.
```
socks  u.shorts  pants  shoes  watch  shirt  belt  tie  jacket
 -1       0        1      2      0      0      2     1     2
출력: socks
```
**Round 2**: 처음부터 다시 스캔하면 under shorts가 0이다. under shorts를 출력하고 -1로 바꾼다. pants 1 → 0, shoes 2 → 1.
```
socks  u.shorts  pants  shoes  watch  shirt  belt  tie  jacket
 -1      -1        0      1      0      0      2     1     2
출력: socks, under shorts
```
**Round 3~**: 반드시 **처음부터** 스캔한다. 그래서 Round 3에서 처음 만나는 0은 **pants**다. (watch부터 뽑으면 절차를 어긴 것이다.)
```
R3: pants 출력      → shoes 1→0, belt 2→1
R4: shoes 출력      → (나가는 간선 없음)
R5: watch 출력      → (나가는 간선 없음)
R6: shirt 출력      → belt 1→0, tie 1→0
R7: belt 출력       → jacket 2→1
R8: tie 출력        → jacket 1→0
R9: jacket 출력
```
**최종 출력**: socks, under shorts, pants, shoes, watch, shirt, belt, tie, jacket

### 시간 복잡도: O(V²) *(p.196)*
- 라운드는 정점 수만큼, 즉 **V번** 돈다.
- 라운드마다 0을 찾으려고 배열을 **처음부터 스캔**하니까 최대 **V칸**을 본다.
- V × V = **O(V²)**.
- indegree를 줄이는 작업은 전체를 통틀어 간선마다 한 번이라 O(E)인데, E ≤ V²라서 O(V²)에 묻힌다.
- 느린 이유는 딱 하나다. **0인 정점을 찾으려고 매번 처음부터 다시 훑는 것.**

## 3. 방법 2: Indegree + 스택 *(p.197~231)*
**아이디어**: indegree가 0이 되는 순간은 **줄이는 그 순간**에 바로 알 수 있다. 그때 바로 스택에 넣어 두면 다시 훑을 필요가 없다.

### 절차
1. 처음에 배열을 **딱 한 번** 스캔해서 indegree가 0인 정점을 전부 스택에 push한다.
2. 스택에서 pop한 정점을 출력하고, 나가는 간선을 따라 indegree를 줄인다. **줄였더니 0이 되면 그 자리에서 바로 push한다.**
3. 스택이 빌 때까지 반복한다.

### 진행 *(p.198~230)*
초기 스택 *(p.198)*:
```
top → socks
      under shorts
      watch
      shirt
```
```
pop socks         → shoes 3→2
pop under shorts  → pants 1→0 (push), shoes 2→1
pop pants         → shoes 1→0 (push), belt 2→1
pop shoes
pop watch
pop shirt         → belt 1→0 (push), tie 1→0 (push)
pop belt          → jacket 2→1
pop tie           → jacket 1→0 (push)
pop jacket
```
결과: socks, under shorts, pants, shoes, watch, shirt, belt, tie, jacket

### 시간 복잡도: O(V+E) *(p.231)*
- 초기 스캔: V
- 각 정점은 push 1번, pop 1번: V
- 각 간선은 출발 정점이 pop될 때 1번만 확인: E
- 합계 **O(V+E)**

### 스택 대신 큐를 써도 된다
0인 정점을 모아 두는 바구니일 뿐이라 꺼내는 순서는 상관없다. 순서에 따라 결과만 달라지고, 결과는 여전히 올바른 위상 정렬이다.

큐 버전으로 돌린 예:
```
초기 큐: socks, under shorts, watch, shirt   (배열 순서대로 넣음)
socks 꺼냄         → shoes 3→2
under shorts 꺼냄  → pants 0 (넣음), shoes 2→1      큐: watch, shirt, pants
watch 꺼냄
shirt 꺼냄         → belt 2→1, tie 0 (넣음)         큐: pants, tie
pants 꺼냄         → shoes 0, belt 0 (넣음)         큐: tie, shoes, belt
tie 꺼냄           → jacket 2→1
shoes 꺼냄
belt 꺼냄          → jacket 0 (넣음)
jacket 꺼냄
```
→ socks, under shorts, watch, shirt, pants, tie, shoes, belt, jacket

### 사이클이 있으면?
```
s → a → b → c → a      (a, b, c가 사이클)
indegree: s=0, a=2, b=1, c=1
```
- 처음 스택에는 s만 들어간다.
- s를 pop하면 a는 2 → 1이 되고, push되는 정점은 없다.
- 스택이 비었을 때 출력된 정점은 1개뿐이다 (전체는 4개).
- 사이클 안의 정점들은 **서로가 서로를 기다리고 있어서** indegree가 끝까지 0이 안 된다. 그래서 스택에 영영 못 들어간다.
- 스택이 비었을 때 **출력된 정점 수 < V**이면 사이클이 있다. 방법 2는 정렬하면서 DAG 판별까지 같이 해 준다.

## 4. 방법 3: DFS finishing time *(p.232)*
**finishing time(f)이 큰 순서대로 나열하면 위상 정렬이 된다.**

- 구현할 때는 정점이 finish될 때마다(black으로 칠할 때마다) 리스트의 **맨 앞에 끼워 넣는다.** 그러면 DFS가 끝나는 순간 정렬도 끝나 있다.
- 추가 비용이 없으니 DFS와 같은 **Θ(V+E)**다.

### 예제 결과 *(p.232)*
DFS를 shirt → watch → under shorts → socks 순서로 시작했을 때:

| 정점 | shirt | tie | jacket | belt | watch | under shorts | pants | shoes | socks |
|---|---|---|---|---|---|---|---|---|---|
| d/f | 1/8 | 2/5 | 3/4 | 6/7 | 9/10 | 11/16 | 12/15 | 13/14 | 17/18 |

흐름:
- shirt(1)에서 tie(2), jacket(3)까지 내려간다. jacket finish(4), tie finish(5).
- shirt에서 belt(6)로 간다. belt → jacket인데 jacket은 이미 black이다. belt finish(7), shirt finish(8).
- watch(9/10)
- under shorts(11) → pants(12) → shoes(13/14), pants finish(15), under shorts finish(16)
- socks(17). socks → shoes인데 shoes는 이미 black이다. socks finish(18).

f 내림차순:
```
socks(18) under shorts(16) pants(15) shoes(14) watch(10) shirt(8) belt(7) tie(5) jacket(4)
```
- 이 예제에서는 세 방법이 우연히 전부 같은 결과를 냈다.
- 오름차순(jacket, tie, belt, …)으로 뽑더라도 **오른쪽부터** 채우면 같은 결과다. p.234의 "finishing time 증가 순서대로 오른쪽부터 배치"가 이 말이다.

### 가장 먼저 finish되는 정점의 성질
- 답은 **outdegree 0**이다. jacket(f=4)에서는 나가는 간선이 하나도 없다. 그래서 맨 오른쪽에 둬도 jacket에서 왼쪽으로 돌아가는 간선이 생기지 않는다.
- "DFS 트리의 leaf"로는 부족하다. belt(6/7)도 leaf지만 belt → jacket 간선이 있어서, 맨 오른쪽에 두면 그 간선이 왼쪽으로 향하게 된다.
- DAG에서는 **가장 먼저 finish되는 정점이 항상 outdegree 0**이다. 나가는 간선이 하나라도 있으면 그 끝 정점이 먼저 finish됐어야 하는데, 그러면 "가장 먼저"라는 말과 모순이다.
- 이게 p.234의 "**오른쪽부터 out-degree 0인 정점 배치**" 아이디어다. 방법 1·2를 거울에 비춘 버전이다.

## 5. Correctness *(p.233)*
### Lemma
**Directed graph G가 acyclic이다 ⇔ G의 DFS 결과에 back edge가 없다.**
- **(⇒) 대우로 증명: back edge가 있으면 사이클이 있다.**
  back edge (u, v)가 있으면 v는 u의 ancestor다. tree path v ⇝ u에 간선 u → v를 붙이면 사이클이 된다.
- **(⇐) 대우로 증명: 사이클이 있으면 back edge가 있다.**
  사이클에서 DFS가 **가장 먼저 발견하는 정점**을 v라고 하자. v.d 시점에 사이클의 나머지 정점은 전부 white이고, v에서 사이클을 따라 white 정점만 밟아서 갈 수 있다. 그래서 전부 v의 descendant가 된다. 사이클에서 v 바로 앞의 정점을 u라고 하면, u는 v의 descendant인데 간선 u → v가 있으니 (u, v)는 **back edge**다.

### 핵심 정리
**DAG에서 간선 u → v가 있으면 v.f < u.f다.**

DFS가 u에서 간선 (u, v)를 처음 볼 때 v의 색으로 나눈다.

| v의 색 | 결과 |
|---|---|
| gray | back edge → 사이클 → DAG에서 불가능 |
| white | v가 u의 descendant가 되어 먼저 finish → v.f < u.f |
| black | v는 이미 finish되어 v.f가 찍혀 있다. u는 지금 인접 리스트를 보는 중이라 gray이고, u.f는 앞으로 찍힌다. 시간은 계속 증가하니 v.f < u.f |

모든 간선 u → v에서 u의 f가 더 크다. 그래서 f 내림차순으로 세우면 u가 항상 v보다 왼쪽에 오고, 모든 간선이 왼쪽 → 오른쪽을 향한다.

## 6. Main ideas 정리 *(p.234)*
1. **왼쪽부터** indegree 0인 정점을 차례로 배치한다 (방법 1, 2).
2. **오른쪽부터** outdegree 0인 정점을 차례로 배치한다 (1번을 거울에 비춘 버전).
3. DFS를 돌리고 **finishing time 증가 순서대로 오른쪽부터** 배치한다 (= f 내림차순, 방법 3).

방법 2, 3은 **Θ(V+E)**이고, 방법 1(매번 스캔)만 O(V²)다.

## 7. Self-study / 과제 안내 *(p.235~236)*
- Self-study: Exercise 22.4-2 (s→t simple path 개수, linear time), 22.4-3 (undirected graph의 cycle detection), 22.4-5 (다른 위상 정렬 알고리즘)
- Programming Assignment: DFS 응용 과제 3개(#1 edge classification을 포함한 DFS, #2 connected component, #3 DAG 판별을 포함한 topological sort). 수업에서는 다루지 않았다.

## 8. 종료 점검 (학생 설명)
- **위상 정렬**: 정점을 일렬로 나열하고 간선은 전부 오른쪽 방향으로 가게 하는 것. 사이클이 있으면 구조적으로 불가능하다. (통과)
- **방법 1 vs 방법 2**: 방법 1은 배치할 때마다 정점을 다 훑어서 V²인데, 스택이 있으면 이 과정을 안 해도 된다. (통과)
    - 보충: 스택 버전은 indegree가 0이 되는 순간을 **줄이는 그 자리에서 바로 잡아낸다.** 그래서 각 정점은 한 번씩, 각 간선도 한 번씩만 처리한다.
- **f 내림차순이 위상 정렬인 이유**: f가 작은 정점에서 f가 큰 정점으로 가는 간선이 없기 때문이다. (통과)
    - 정확한 문장: **DAG의 모든 간선 u → v에서 v.f < u.f**다. gray(back edge)가 불가능하기 때문에 성립한다.

## Self-study
- 방법 1(indegree 배열 스캔)을 Round 3부터 끝까지 절차대로 돌려봐. 라운드마다 뽑힌 정점과 indegree가 바뀐 정점을 적어.
- 입력에 사이클이 있으면 방법 2를 그대로 돌릴 때 스택이 언젠가 비면서 끝난다. 그 시점에 무슨 일이 생겨 있을까? 이걸 보고 사이클이 있다는 걸 어떻게 알아챌 수 있을까?
- DFS에서 가장 먼저 finish되는 정점(f가 가장 작은 정점)은 어떤 성질을 갖고 있을까? 그래서 맨 오른쪽에 와도 괜찮은 이유가 뭘까? (belt도 leaf인데 왜 안 되는지와 함께)
- DAG의 간선 u → v에서 DFS가 (u, v)를 볼 때 v가 black이면, 왜 v.f < u.f라고 할 수 있을까?
