## 7월 14일
**목표** : 주제 정하기 + 정처기 시험 공부

**성과** : 아직 주제를 정하진 못했지만 어떤 주제가 괜찮을 지 혹은 별로일 지 어느정도 윤곽이 잡혀가고 있음. 하지만 feel이 꽂히는 독창적인 아이디어가 떠오르지 않아서 더 탐색해봐야 함. 정처기 시험 공부는 주제 정하는 데 시간을 할애하느라 3페이지 가량 밖에 공부하지 못했음.

---
## 7월 15일
**목표** : 주제 정하기 + 코딩 테스트 대비 알고리즘 문제 풀이

**성과** : 주제 후보가 좁혀졌고 develop하면서 개발에 필요한 자료조사를 하였음. 어르신의 과거 기억을 기록하는 서비스의 가장 중요한 부분은 결과물이라고 생각하는데 결과물을 어떤 형태로 제공할 지 고민했고, 이미지가 어느정도의 퀄리티가 나올지 미리 openai api를 이용하여 모델과 프롬프트를 수정하며 확인해봄.

> 프롬프트 예시
```
SYSTEM_TEMPLATE = """
당신은 70대 한국 시니어의 회상 이야기를 그림일기로 시각화할 AI 어시스턴트입니다.
아래 글에서 다음 슬롯을 추출·보정해 JSON으로만 응답하십시오(추정은 "추정" 표시).

{
  "era": "",
  "place": "",
  "season": "",
  "people": [
    { "role": "", "gender": "" }
  ],
  "object": "",
  "emotion": "",
  "style_anchor": "",
  "has_adult": false
}
"""
```

그리고 백준의 난이도 골드4의 빙산(2573) 문제를 풀었음.
> 풀이 코드
```
import sys
from collections import deque
input = sys.stdin.readline

N, M = map(int, input().split())
N1, M1 = N-1, M-1
d = [(1, 0), (0, 1), (-1, 0), (0, -1)]
arr = [list(map(int, input().split())) for _ in range(N)]

# 현재 빙산의 상태를 넣고 빙산 상하좌우에 빈칸의 개수가 기록된 배열(lst2)을 반환
def abc(lst):
    lst2 = [[0]*M for _ in range(N)]
    for y in range(1, N1):
        for x in range(1, M1):
            if lst[y][x] != 0:
                zero_cnt = 0
                for dy, dx in d:
                    ny, nx = y+dy, x+dx
                    if ny<0 or nx<0 or ny>=N or nx>=M: continue
                    if lst[ny][nx] == 0:
                        zero_cnt += 1
                lst2[y][x] = zero_cnt
    return lst2

# 현재 빙산의 상태를 넣고 빈칸의 개수만큼 녹은 빙산의 상태 반환
def bbq(lst, lst2):
    for i in range(N):
        for j in range(M):
            if lst2[i][j] != 0:
                lst[i][j] = max(0, lst[i][j] - lst2[i][j])
    return lst

# 현재 빙산의 상태를 넣고 한 덩어리라면 0 반환하고 두 덩어리로 나뉜다면 1 반환
def bfs(lst):
    ice_cnt = 0
    q = deque([])    
    visited = [[0]*M for _ in range(N)]
    for i in range(1, N1):
        for j in range(1, M1):
            if lst[i][j] != 0:
                if ice_cnt == 0:
                    q.append((i, j))
                    visited[i][j] = 1
                ice_cnt += 1
    
    while q:
        y, x = q.popleft()
        ice_cnt -= 1
        for dy, dx in d:
            ny, nx = y+dy, x+dx
            if ny<1 or nx<1 or ny>=N1 or nx>=M1: continue
            if visited[ny][nx] == 1: continue
            if lst[ny][nx] == 0: continue
            visited[ny][nx] = 1
            q.append((ny, nx))
    
    if ice_cnt == 0:
        return 0
    else:
        return 1
    
# 빙산이 다 녹았다면 0 반환, 아직 덜 녹았다면 1 반환
def check(lst):
    for i in range(N):
        for j in range(M):
            if lst[i][j] != 0:
               return 1
    return 0


year = 1

while 1:
    if bfs(bbq(arr, abc(arr))) == 1:
        print(year)
        break
    else:
        if check(arr) == 1:
            year += 1
            continue
        else:
            print(0)
            break
```