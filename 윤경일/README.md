### 7/14일 학습 정리

- 쿠버네티스 정리
- Jenkins 공부

# 쿠버네티스 정리

## Kubernetes

- 수 많은 컨테이너들을 자동으로 관리하는 Container Orchestrator platform
- Kubernetes가 해결하는 문제
    - 컨테이너의 배포/확장/복구 자동화
    - 무중단 배포, 롤백
    - 서비스 디스커버리, 로드 밸렁싱
    - 리소스 최적화, 자동 스케일링, 셀프 힐

## Container

- 어디서든 동일하게 독립적이고 안전하고 빠르게 실행되게 하는 환경
- 애플리케이션 , Library, Config …

## Docker

- 컨테이너를 생성, 실행 , 관리하는 플랫폼
- 특징
    - 경량성 : Hot OS 공유, 짧은 시작 시간
    - 확장성 : 유연한 서비스 규모 조절
    - 재현성 : 동일한 컨테이너 무한 생성

## Dockerfile

- Docker 이미지 빌드 위한 청사진
- 내부 명령어
    - FROM : Base Image 정
    - Copy : 호스트> 컨테이너로 파일 복사
    - Run : 의존성 패키지 설치
    - Cmd: 컨테이너 시작시 실행될 명령어

## MONOLITHIC

- UI
- Bussiness logic
- Data Access

## MicroService

- UI
    - SVC
    - SVC
    - SVC
- 비즈니스 부분을 도메인 단위로 나눠서 데이터 베이스도 나눠버렸다.

## Jenkins

- 소프트웨어 개발 시 지속적으로 통합 서비스를 제공하는 툴이다. 이를 CI 툴이라고 표현한다.
- 원래는 개발이 다 끝난 심야 시간대에 빌드를 집중적으로 진행했었다.
- 이점
    - 자동화 테스트 수행
    - 프로젝트 표준 컴파일 환경에서의 컴파일 오류 검출
    - 정적 코드 분석에 의한 코딩 규약 준수여부 체크
    - 프로파일링 툴을 이용한 소스 변경에 따른 성능 변화 감시
    - 결합 테스트 환경에 대한 배포작업
- 젠킨스는 자바로 개발되었으며 서블릿 컨테이너 위에서 구동된다. 따라서 WAS인 Tomcat, jetty 등 서블릿 컨테이너를 설치하고 이 위에서 젠킨스 War파일로 구동한다.


# 7/15일 학습

날짜: 2025년 7월 15일

# DevOps와 CI/CD의 이해

- Waterfall vs Agile
    - waterfall : 요구사항정의 , 분석/설계 , 구현, 테스트, 운영 ⇒ 중간 과정을 멈추고 돌아가지 못한다.
    - Agile : 스프린트 과정을 반복하면서 단계별로 정의부터 테스트까지 규모를 정해서 진행한다.
- 클라우드 네이티브 아키텍쳐
    - 클라우드에서 비륻되고 클라우드 컴퓨팅 모델을 최대한 활용하는 워크로드를 디자인, 생성 및 운영하는 접근 방식이다.
    - cloud Native Application
        - 특징
            - CI/CD
                - CI(Continuous Integration)
                    - 패키징 하는 작업
                - CD(Continuous Delivery)
                    - 패키징 된것을 운영서버로 패포하는 것을 말한다.
                - 단계
                    - git과 같은 SCM tool을 사용해서 commit을 한후 jenkins로 build → test → package를 진행한 후 통과하면 pass, 실패하면 fail로 다시 개발자한테 돌아가게 된다.
            - DevOps
                - Development + Operations 가 합쳐진 합성어이고 개발과 운영 사이에서 개선 요구사항을 주고 수정을 하는것을 빠르게 하기 위해서 인프라 및 에자일 과 CI/CD를 사용해서 구조화한다.
                    
            - Microservices
                - 내부 아키택쳐와 외부 아키택쳐로 나뉘는데 내부 아키텐쳐에서 기능별로 서버를 나누는 것을 Microservices라고 한다.
            - Containers
                - 유지보스를 위해서 리소스를 많이 사용하지 않기 위해서 container 가상화 기술을 사용한다.
                    
                    
                
- CI/CD Flow
    - Jenkins로 build→test → package를 진행하고
    - 이를 deploy한것을 ANSIBLE을 이용한다 → Iac (infra as Code) , sciprt를 통해서 배포하는 미들웨어
    - Runtime 툴은 Kubernetes를 사용하면서 docker를 이용해서 구축한다.


# 7/16일 학습

- Jenkins Pipeline
    - Item 단위로 만드는 Jenkins를 Pipiline으로 만들어서 자동화를 한다.
    - DEV 단계에서는 Development Team → Version Control System → Build and Unit Test → Integration Tests
    - 이후에 이 과정까지 성공하면 User Acceptance tests를 진행한다.
    - 유저 테스트까지 완성을 하면 Release를 하게 된다.

- Jenkins 환경설정
    - docker image로 생성한 이후에 docker로 해당 이미지를 실행 후 jenkins에 접속해서 jdk설정까지 완료함

- Jenkins Item 생성
    - Jenkins Item을 생성하면 여러가지 툴로 설정할 수 있다.
    - 이번 시간에는 pipeline이 아닌 freestyle로 만들어서 bash에 echo 명령어와 자바 버전을 쳐서 빌드가 어떤식으로 되는지 확인하는 법에 대해서 알았다.