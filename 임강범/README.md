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
