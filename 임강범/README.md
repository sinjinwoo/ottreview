# 7월 14일 월

## 오늘 할 일
- 아이디어 생각하기  
- 아이디어 자료조사 하기
- Spring 예외 처리 공부하기

## 공부 내용

### Spring 기본 예외 처리

Spring Boot는 기본적인 예외 처리를 위해 **BasicErrorController**를 제공한다.

예외나 오류가 발생하여 WAS에 전파될 경우 기본적으로 `/error` 경로로 요청을 다시 전달하도록 WAS 설정이 되어있고, 이 요청을 BasicErrorController에서 받아 처리해준다. (에러 응답을 만들어 반환)

BasicErrorController의 특징은 다음과 같다.

1. 별도의 설정 없이도 Spring Boot에서는 자동으로 활성화 되어있다.
2. 클라이언트의 Accept 헤더가 text/html 요청이면 `errorHtml()` 메서드가 호출되어 오류 페이지를 반환하고 application/json 등 API 요청이면 `error()` 메서드가 호출되어 JSON 형태의 에러 정보를 반환한다.

아무런 설정 없이 Spring Boot에서 예외가 발생하면 아래와 같은 기본 JSON 에러 메세지가 반환된다.

```json
{
  "timestamp": "2022-06-05T07:32:47.936+00:00",
  "status": 500,
  "error": "Internal Server Error",
  "exception": "java.lang.RuntimeException",
  "message": "잘못된 사용자",
  "path": "/api/members/ex"
}
```

**BasicErrorController**는  **DefaultErrorAttributes** 클래스로부터 에러 속성을 받아 응답 메세지를 만든다.

설정을 통해 BasicErrorController가 응답하는 에러 메세지를 커스터마이징 할 수 있다.

### Spring 다양한 예외처리 방법

---

Spring에서는 **예외 처리**라는 공통 관심사를 메인 로직으로부터 분리하는 방식을 고안했고, 예외 처리 전략을 추상화한 `HandlerExceptionReslover` 인터페이스를 만들었다.

HandlerExceptionResolver는 발생한 예외를 catch하고 HTTP 상태나 응답 메세지를 세팅한다. 따라서 WAS 입장에서는 해당 요청이 예외인 것을 알 수 없고(예외가 was까지 전파가 안됨) 정상적인 응답인 것으로 인식되며, BasicErrorController를 거치치 않는다. (`ResponseStatusExceptionResolver`는 HTTP 상태 코드만 수정하고 예외를 WAS에 전파) 

Spring에서 예외가 발생하면 HandlerExceptionResolver 구현체들을 순차적으로 실행하여 예외를 처리한다. 

`HandlerExceptionResolver` 구현체로는 3개가 있다.

1. ExceptionHandlerExceptionResolver 
2. ResponseStatusExceptionResolver
3. DefaultHandlerExceptionResolver

→ **각 구현체는 순서대로 실행되며, 먼저 예외를 처리한 Resolver가 응답을 담당한다.**

# 7월 15일 화
## 오늘 할 일
- [x] 노션 팀 페이지 만들기
- [x] jira 스프린트 생성 및 일정 추가해보기
- [x] Spring Exception 적용해보기
- [x] 코드 리뷰 아이디어 구체화 후 유저 플로우 정리하기기

# 7월 16일 수
## 오늘 할 일
- [x] 노션 팀 페이지 정리
- [x] 기획안 작성
- [x] 주차별 계획 세우기
- [x] JGit 기술 서치하기

## 📌 JGit란?

**JGit**은 Git을 Java로 구현한 오픈소스 라이브러리로, 로컬 또는 원격 Git 저장소를 직접 Java 코드로 조작할 수 있게 해줍니다.

- **Git CLI 없이** Git 기능 사용 가능
- **서버 사이드**에서 Git을 다뤄야 하는 경우에 매우 유용
- **Spring Boot + Git 서비스 백엔드** 구현에 적합

| 기능 | 사용 메서드 | CLI 대체 |
| --- | --- | --- |
| Git 저장소 열기 | `Git.open(...)` | `cd repo` |
| 브랜치 목록 | `git.branchList()` | `git branch` |
| 커밋 로그 | `git.log()` | `git log` |
| Diff | `git.diff()` | `git diff HEAD~1` |
| Merge | `git.merge()` | `git merge branch` |
| 충돌 감지 | `result.getConflicts()` | conflict marker 확인 |
| Blame | `git.blame()` | `git blame` |
| Commit | `git.commit()` | `git commit` |

## 4. 장점 👍

- 간단한 REST/GraphQL 인터페이스
- 풍부한 공식 SDK/라이브러리 지원
- 커뮤니티·문서가 잘 갖춰져 있음

## 5. 단점 👎

- API 호출 쿼터(레이트 리밋) 제한
- 엔터프라이즈 기능은 유료 플랜 필요
- GitLab/GitHub 간 API 차이 존재

# 7월 17일 화
## 오늘 할 일
- [x] 설문조사 정리하고 기능 리스트 정리하기
- [x] 요구사항 명세서 작성하기
- [x] 기능 명세서 작성하기

### 요구 사항 명세서
| ID | 요구사항 내용 | 우선순위 | 도메인 | 비고 |
| --- | --- | --- | --- | --- |
| REQ-001 | 사용자는 GitHub OAuth로 로그인할 수 있어야 한다. | 상 | 로그인 | 메인 페이지 |
| REQ-002 | 사용자는 협업할 Repository를 Import할 수 있다. | 상 | 레포 | Git APP으로 가져올 수 있는 방안 알아보기 |
| REQ-003 | 코드 커밋 시 AI가 커밋 메시지와 브랜치명을 피드백해준다. | 중 |  |  |
| REQ-004 | PR 작성 시 코드 블록마다 텍스트/음성 설명을 첨부할 수 있다. | 상 | PR 생성 |  |
| REQ-005 | 설정된 컨벤션에 따라 AI가 PR에 피드백을 제공한다. | 상 | PR 생성 |  |
| REQ-006 | PR 작성 시 관련 코드를 트래킹 라인으로 표시한다. | 중 | PR 생성 |  |
| REQ-007 | AI가 과거 기여도/이력을 기반으로 리뷰어를 추천한다. | 중 | PR 생성 |  |
| REQ-008 | 작성자는 텍스트/음성으로 코드 설명을 작성할 수 있다. | 중 | PR 생성 |  |
|  | 리뷰어는 텍스트/음성으로 리뷰를 작성할 수 있다. | 상 | 코드 리뷰 |  |
| REQ-009 | AI가 레포 전반을 고려하여 코드 리뷰를 제공한다. | 중 | 코드 리뷰 |  |
| REQ-010 | Merge 전 충돌 리스트를 파일별로 제공한다. | 상 | 머지 |  |
| REQ-011 | 각 충돌마다 AI가 원인, 해결 방안을 토글로 제안한다. | 상 | 머지 | Merge **vs** Rebase |
| REQ-012 | 실시간 화상 채팅방을 통해 팀원과 충돌을 해결할 수 있다. | 중 | 머지 | 채팅+음성+화이트보드 |
| REQ-013 | 웹 IDE에서 공동 편집 후 push 및 merge를 지원한다. | 중 | 머지 |  |
| REQ-014 | AI가 간단한 충돌은 자동 해결하고 복잡한 경우 가이드한다. | 중 | 머지 |  |
| REQ-015 | 사용자는 현재 팀원의 접속 여부를 확인할 수 있다. | 중 | PR 생성 |  |
| REQ-016 | AI가 코드리뷰 우선순위를 판단 및 제공할 수 있다. | 중 | PR 생성 | Commit단위로 판단 |
| REQ-017 | AI가 비판적인 리뷰를 판단 후 쿠션어로 변경하여 제공할 수 있다. | 하 | 코드 리뷰 |  |
| REQ-018 | 사용자는 전체 과정(PR 생성-코드 리뷰 - 머지)에 대한 시뮬레이션을 수행할 수 있다. | 하 | 튜토리얼 |  |
| REQ-019 | AI는 사용자가 PR 생성시 코드(기능)가 어떤 역할인지 분석하여 제공한다. | 중 | PR 생성 | 커밋 단위로 할 지, 파일 단위로 할 지 정해야 함. |
| REQ-020 | 사용자는 리뷰를 하면 리워드를 얻을 수 있다. | 하 | 멤버 |  |
| REQ-021 | 사용자는 리워드를 기준으로 등급을 가질 수 있다. | 하 | 멤버 |  |
| REQ-022 | 관리자는 레퍼지토리 토큰을 암호화 해야된다. | 상 |  |  |
|  | AI는 음성을 텍스트로 바꿀 수 있다. |  |  |  |
|  | AI는 코드 리뷰 전반을 요약해서 제공할 수 있다. |  |  |  |
|  | AI는 오류 가능성 체크할 때 전체 파일의 맥락을 고려하여 체크한다. |  |  |  |
|  | 코드 리뷰 작성 시 최신 코드만 볼 수 있고 마우스 포커스온 시 과거 코드를 추가로 볼 수 있다. |  |  |  |
