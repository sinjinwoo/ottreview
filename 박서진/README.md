# 세션 인증과 토큰 인증
🗓️ 2025-07-14

### 사용자 인증 기능 구현 방법

**1. 세션 사용**
- 개념
    - 사용자가 로그인하면 서버가 세션 ID를 생성하고 해당 세션 정보를 서버 메로리나 세션 저장소에 저장
    - 서버는 세션 ID를 클라이언트의 쿠키에 저장해 응답하고 이후 클라이언트는 매 요청마다 이 세션 ID를 쿠키에 담아 서버로 보냄
- 특징
    - MPA(Multiple Page Application)
    - Server Side Rendering
    - 서버 메모리, 클라이언트 쿠키
    - 성능, 보안을 위해 대규모 시스템 구축에 전략적으로 사용
    - 전통적인 PHP, JSP, ASP
- 장점
    - 서버 특 사용자 인증 확인이 분명하고 쉬움
    - 서버 측에서 세션 정보를 관리
    - 클라이언트에 의한 변조가 어려움
    - 부가 정보가 적어 Server/Client 송수신 데이터가 상대적으로 적음
- 단점
    - 대규모 서비스로 Scacle-Up 시 메모리 성능 부하 문제
    - Redis, Memcached 등 별도 메모리 관리 시스템 염두
    - 쿠키는 단일 도메인 및 서브 도메인에서만 동작하므로 여러 도메인 사용시 관리의 부담




**2. 토큰 인증**
- 개념
    - 로그인 성공 시 서버는 사용자 정보를 기반으로 토큰(JWT)을 생성하고 클라이언트에게 전달
    - 보통 헤더에 포함하여 서버로 전송
    - 서버는 이 토큰을 검증하여 사용자 인증을 수행, 인증 정보를 별도로 저장하지 않고 토큰 자체로 인증
- 특징
    - SPA(Single Page Application)
    - 비교적 최신 트렌드
    - 사용자 경험이 중요한 복잡한 Front-end 구현에 적합
    - Vue, React, Angular 등
    - 웹 브라우저 외 모바일, IoT 등 다양한 플랫폼 및 디바이스의 클라이언트를 하나의 Back-end 서비스 API로 대응 가능
- 장점
    - 멀티 플랫폼 서비스 대응에 유리
    - 토큰 정보를 클라이언트가 보유
    - 서버의 Scale-Up 부담이 상대적으로 낮음
    - 클라이언트 세션 관리에 대한 서버 메모리 부담 감소
    - 다양한 도메인 대응 부담 감소
- 단점
    - 클라이언트 토큰 정보 탈취로 보완적인 부분의 상대적 취약 가능성
    - 토큰에 Signature와 같은 부가 정보가 있어, 세션 기반 인증에 비해 Server-Client간 주고 받는 데이터 양 증가
    - 토큰 인증을 위한 Database 조회 발생으로 DB 성능 부하의 가능성


# 프로그래머스 코딩 테스트 문제 풀이
### [PCCP 기출문제] 1번 / 붕대 감기
🗓️ 2025-07-15

```java
class Solution {
    public int solution(int[] bandage, int health, int[][] attacks) {
        int answer = 0;
        int attackIdx = 0; // attack을 인덱스로 관리
        int curHealth = health;
        int conSuccess = 0;
        int time = 1;

        while (time <= attacks[attacks.length - 1][0]) {
            // 현 시간에 공격이 있는지 확인
            if (attacks[attackIdx][0] == time) {
                // 체력 줄이고 연속성공 초기화
                curHealth -= attacks[attackIdx][1];
                if (curHealth <= 0) {
                    return -1;
                }
                conSuccess = 0;
                attackIdx++;
            } else {
                // 공격 시간 아니면 회복
                if (curHealth < health) {
                    curHealth += bandage[1]; // 일반 회복량
                    conSuccess++;
                    if (conSuccess == bandage[0]) {
                        curHealth += bandage[2]; // 연속 성공 회복량
                        conSuccess = 0;
                    }
                    // 체력 상한선 넘지 않도록
                    if (curHealth > health) {
                        curHealth = health;
                    }
                } else {
                    conSuccess++;
                }
            }
            time++;
        }

        answer = curHealth;
        return answer;
    }
}
```

# Webhook에 대하여
🗓️ 2025-07-16
### Webhook

- 웹훅(Webhook)은 **홈페이지나 웹앱에서 발생하는 특정 이벤트를 외부 시스템에 알려주는 역방향 API 방식**이다.
- 일반적인 API는 **클라이언트 → 서버**로 호출하지만, 웹훅은 **서버 → 클라이언트(우리 서버)**로 이벤트 정보를 푸시함.
- 즉, **"이벤트가 발생했을 때 자동으로 서버로 알려주는 방식"**이다.

### Webhook endpoint

- 이벤트 발생 시 **어디로 전달할지를 나타내는 URL**
- Webhook 설정에서 이 URL을 등록해야 해당 서버가 GitHub로부터 요청을 받을 수 있다.

### 장점

1. 실시간성
2. 효율적 자원 사용, 유연한 확장성
3. 자동화에 적합

### 단점

1. 보안(외부 요청이기 때문에 악의적인 요청에 취약)
2. 응답 시간 제한(깃허브의 경우 10초 이내로 응답을 받아야 함)
3. 상태 동기화를 위해 API 병행 필요

---

## github Webhook

- GitHub에서 특정 이벤트(예: `commit`, `pull_request`, `review`)가 발생하면,
    
    설정된 Webhook endpoint로 **HTTP POST 요청**을 보낸다.
    
- 이 요청에는 **이벤트 정보가 JSON 형태(Payload)**로 담겨 있다.

**깃허브 웹후크 사용 설명서**

➡️ https://docs.github.com/ko/webhooks

### Webhook 설정하기

1. GitHub에서 Repository → Settings → Webhooks
2. "Add Webhook" 클릭

![image.png](attachment:85685e86-b551-49f6-92a5-f305ea714516:image.png)

- **Payload URL**
    - Payload URL은 webhook POST request를 받을 서버 URL이다.
- **Content type**
    - application/json: Webhook을 JSON payload로 받음
    - application/x-www-form-urlencoded: Webhook을 payload라고 불리는 form parameter로 JSON payload를 보냄
- **Secret**
    - secret을 설정하면 payload URL로 전송된 POST 요청이 GitHub Enterprise Server에서 전송되었는지 확인할 수 있다.
    - 암호를 설정하면 Webhook POST 요청에 X-Hub-Signature 헤더가 표시된다.
    - signature header와 함께 암호를 사용하면 webhook payload를 보호하는 방법: [Securing your webhooks](https://docs.github.com/en/enterprise-server@2.22/developers/webhooks-and-events/securing-your-webhooks)

### Webhook 예시 payload(push)

```jsx
{
  "ref": "refs/heads/main",
  "head_commit": {
    "id": "abc123",
    "message": "Fix typo in README",
    "timestamp": "2025-07-16T10:10:00Z",
    "author": {
      "name": "seo-jin",
      "email": "seojin@example.com"
    }
  },
  "repository": {
    "name": "code-review",
    "full_name": "team/code-review"
  }
}
```

### 언제 사용?

**GitHub → 서버 (Webhook 수신)**

GitHub에서 무언가 "일어났을 때", 우리 서버가 **받아들이는** 흐름

👉 Webhook 역할

| GitHub 이벤트 | 우리 서버에서 하는 일 |
| --- | --- |
| `push` | 커밋 내용 저장, 리뷰 UI 준비 |
| `pull_request` | PR 생성 알림, DB 저장 |
| `pull_request_review` | 리뷰 코멘트/승인 등 반영 |
| `pull_request` closed + merged | 머지 완료 → DB 상태 업데이트 |

# 지라(Jira)
🗓️ 2025-07-17

## ✅ Jira란?
Jira는 Atlassian에서 개발한 이슈 및 프로젝트 관리 도구로,
주로 소프트웨어 개발팀이 업무 계획, 추적, 릴리즈 관리를 위해 사용합니다.
초기에는 버그 트래커로 시작했지만, 현재는 애자일 개발 및 다양한 업무에 활용됩니다.

## 🔧 주요 기능

| 기능           | 설명                                                                 |
|----------------|----------------------------------------------------------------------|
| 이슈 트래킹     | 버그, 태스크, 기능 추가 등의 이슈를 등록하고 추적                           |
| 워크플로우      | TO DO → IN PROGRESS → DONE 등 업무 흐름 관리                        |
| 보드(Board)    | 스크럼, 칸반 보드 형태로 시각적인 업무 추적                              |
| 스프린트 관리   | 일정 기간(2~3주) 동안 작업할 이슈를 계획하고 관리                          |
| 백로그 관리     | 향후 처리할 작업 목록을 우선순위에 따라 정리                              |
| 보고서/리포트   | 번다운 차트, 속도 차트 등을 통해 프로젝트 진행 상황 시각화                   |
| 권한 관리       | 사용자/역할/그룹 기반의 세부 접근 권한 설정 가능                           |
| 외부 연동       | GitHub, Confluence, Slack, Jenkins 등 다양한 툴과 통합 가능               |


## 🗂️ 핵심 용어 정리
| 용어            | 설명                                                  |
|-----------------|-------------------------------------------------------|
| Issue           | 작업 단위 (버그, 태스크, 스토리 등)                  |
| Project         | 이슈들을 묶는 단위 (예: 앱 개발 프로젝트)             |
| Epic            | 여러 스토리를 포함하는 대규모 기능                    |
| Story           | 사용자 관점의 요구사항을 정의한 이슈                  |
| Task/Sub-task   | 개발자가 수행하는 세부 업무                          |
| Sprint          | 일정 기간 내 처리할 작업 세트                         |
| Workflow        | 이슈가 이동하는 단계 흐름                            |
| Backlog         | 우선순위가 지정된 대기 작업 목록                     |
| Board           | 이슈를 시각적으로 확인하는 칸반/스크럼 보드          |


## 🧪 사용 예시 (스크럼 기반)
| 단계                  | 설명                                                                 |
|-----------------------|----------------------------------------------------------------------|
| 백로그 작성            | → 사용자 스토리, 버그, 개선사항 등을 백로그에 등록                         |
| 스프린트 계획          | → 기간 설정 후 스프린트에 이슈를 할당                                    |
| 데일리 스탠드업 미팅   | → 보드 상태를 보며 현재 상황 공유                                        |
| 작업 진행              | → 이슈 상태를 To Do → In Progress → Done으로 이동                       |
| 스프린트 리뷰 및 회고  | → 리포트를 기반으로 회고 및 개선 논의                                     |


## 💡 Jira의 장점
팀 간 협업 가시성 향상

애자일(Scrum, Kanban) 방식 지원

강력한 JQL (Jira Query Language) 지원

다양한 외부 툴 연동성

사용자 맞춤형 자동화 규칙 설정 가능

# REST API
🗓️ 2025-07-18
## 1. REST의 구성
REST는 자원(URI), 행위(HTTP Method), 표현으로 구성됨
## 2. REST의 기본적인 특징
| 특징            | 설명                                                  |
|-----------------|-------------------------------------------------------|
| Uniform           | URI로 지정한 리소스에 대한 조작을 통일하고 한정적인 인터페이스로 수해하는 아키텍처                 |
| Stateless         | 세션이나 쿠키 등의 상태 정보를 따로 저장하여 관리하지 않고 API 요청에 대한 처리만 수행             |
| Cacheable            | Last-Modified나 E-Tag를 이용한 캐싱 등 기본적으로  웹 HTTP 프로토콜이 가지는 캐싱 등 기본적으로 웹 HTTP 프로토콜이 가지는 캐싱 기능을 활용                    |
| Self-decriptiveness           | REST API의 규격과 메시지만으로 API의 동작을 쉽게 이해할 수 있는 자체 표현 구조로 되어있음                 |
| Client-Server  | REST API 서버는 API 제공, 클라이언트 사용자 인증, 컨텍스트등을 직접 관리하는 구조로 역할을 분리시켜 Client와 Server 간 상호 의존성을 줄임                         |
| 계층형 구조          | REST API 서버는 보안, 로드 밸런싱, 암호화 Proxy, API Gateway 등 추가적 계층을 구축하여 구조상 유연함을 높임                       |
## 3. REST API설계
REST는 자원의 사용을 위해 URI를 사용합니다. 자원에 대한 행위는 HTTP Method(GET, POST, PUT, DELETE)로 표현함
1. URI 설계
- 특성
    - URI는 자원을 표현함
    - URI는 소문자로 구성함
    - 긴 URI 대해서는 하이픈을 사용하며 밑줄은 사용하지 않음
2. HTTP 메소드
    - HTTP 메소드 별 용도

| 용어            | 설명                                                  |
|-----------------|-------------------------------------------------------|
| POST           | 리소스 생성                  |
| GET         | 리소스 조회             |
| PATCH            | 리소스 일부 속성을 수정                    |
| PUT           |  리소스 속성을 덮어쓰기 또는 일부 속성을 삭제                  |
| DELETE  | 리소스 삭제                        |
## 4. 쿼리 파라미터 설계
URI에 ? 또는 &를 붙여서 키-값 쌍으로 쿼리 파라미터를 추가할 수 있음.
#### 예시
/user?name=홍길동(GET)

=> 유저 이름이 홍길동이 유저 목록 조회 