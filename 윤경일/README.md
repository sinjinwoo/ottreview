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

# 7/17일 학습

- 요구사항 명세서 정리 및 설문조사에 따른 기능 조사 
- github API로 가능한 기능 정리 

##  Github API 조사 
- # 1. 개요

- **조사 대상**: Github API
- **목적**: 프로젝트에서 Github 연동 기능 구현을 위한 기술 분석

## 2. 주요 기능 및 제공 API

- https://docs.github.com/ko/rest/pulls/pulls?apiVersion=2022-11-28#get-a-pull-request : github API 참고 링
- 리포지토리 조회
- github OAuth2 login
- 리포지토리에 따른 폴더 리스트 및 파일
- PR 생성 및 조회
- merge
- commit 생성

## 3. 사용 예시 (간단 코드)

- 레포지토리 API (Repositories API)
    
    **레포지토리 관련 API**를 통해 새 레포지토리 생성, 레포지토리 정보 조회/수정/삭제 등의 작업을 수행할 수 있습니다[docs.github.com](https://docs.github.com/en/rest/repos/repos#:~:text=Use%20the%20REST%20API%20to,manage%20repositories%20on%20GitHub). 주요 엔드포인트는 다음과 같습니다:
    
    | HTTP 메서드 | 엔드포인트 URL | 설명 | 인증 필요 여부 | 문서 링크 |
    | --- | --- | --- | --- | --- |
    | GET | `/repositories` | 모든 **공개 레포지토리** 목록 조회 (생성 순)[docs.github.com](https://docs.github.com/en/rest/repos/repos#:~:text=List%20public%20repositories) | 🔓 공개 | GitHub Docs[docs.github.com](https://docs.github.com/en/rest/repos/repos#:~:text=List%20public%20repositories) |
    | GET | `/user/repos` | 현재 **인증된 사용자**의 레포지토리 목록 조회 (본인 소유 및 협업 레포지토리) | 🔒 인증 필요 | GitHub Docs |
    | GET | `/users/{username}/repos` | 지정 **사용자**의 레포지토리 목록 조회 (공개 저장소만) | 🔓 공개 | GitHub Docs |
    | GET | `/orgs/{org}/repos` | 지정 **조직**의 레포지토리 목록 조회 (해당 조직의 공개 레포지토리)[docs.github.com](https://docs.github.com/en/rest/repos/repos#:~:text=List%20organization%20repositories) | 🔓 공개 | GitHub Docs[docs.github.com](https://docs.github.com/en/rest/repos/repos#:~:text=Use%20the%20REST%20API%20to,manage%20repositories%20on%20GitHub) |
    | GET | `/repos/{owner}/{repo}` | 특정 **레포지토리** 정보 조회 (자세한 레포지토리 메타데이터) | 🔓 공개 | GitHub Docs |
    | POST | `/user/repos` | 인증된 사용자 계정에 새 레포지토리 **생성** | 🔒 인증 필요 | GitHub Docs |
    | POST | `/orgs/{org}/repos` | 지정 조직에 새 레포지토리 **생성** (조직 관리자 권한 필요) | 🔒 인증 필요 | GitHub Docs |
    | PATCH | `/repos/{owner}/{repo}` | 특정 레포지토리 **정보 수정** (설명, 기본 브랜치 등 변경) | 🔒 인증 필요 | GitHub Docs |
    | DELETE | `/repos/{owner}/{repo}` | 특정 레포지토리 **삭제** (소유자 권한 필요) | 🔒 인증 필요 | GitHub Docs |
- pull request 및 merge
    - 상태코드 특징
        - 200 : 성공
        - 304 : 수정된 내역이 없음
        - 422: valtidation failed
    - PR 전체 조회( 레포지토리내)
    
    ```jsx
    # List pull requests
    GET , /repos/{owner}/{repo}/pulls 
    	// Octokit.js
    	// https://github.com/octokit/core.js#readme
    	const octokit = new Octokit({
    	  auth: 'YOUR-TOKEN'
    	})
    	
    	await octokit.request('GET /repos/{owner}/{repo}/pulls', {
    	  owner: 'OWNER',
    	  repo: 'REPO',
    	  headers: {
    	    'X-GitHub-Api-Version': '2022-11-28'
    	  }
    	})
    	
    	
    	
    	//request 목록이 너무 길어서 생략
    ```
    
    - Create a pull request
        
        ![image.png](attachment:604f380c-39d6-4b5b-899c-d106ea65be52:image.png)
        
        ```jsx
        // Octokit.js
        // https://github.com/octokit/core.js#readme
        const octokit = new Octokit({
          auth: 'YOUR-TOKEN'
        })
        
        await octokit.request('POST /repos/{owner}/{repo}/pulls', {
          owner: 'OWNER',
          repo: 'REPO',
          title: 'Amazing new feature',
          body: 'Please pull these awesome changes in!',
          head: 'octocat:new-feature',
          base: 'master',
          headers: {
            'X-GitHub-Api-Version': '2022-11-28'
          }
        })
        ```
        
    - Get a pull request
        
        ![image.png](attachment:95c62b69-05d8-4866-9468-0b7d8b6abdab:image.png)
        
        ```jsx
        // Octokit.js
        // https://github.com/octokit/core.js#readme
        const octokit = new Octokit({
          auth: 'YOUR-TOKEN'
        })
        
        await octokit.request('GET /repos/{owner}/{repo}/pulls/{pull_number}', {
          owner: 'OWNER',
          repo: 'REPO',
          pull_number: 'PULL_NUMBER',
          headers: {
            'X-GitHub-Api-Version': '2022-11-28'
          }
        })
        ```
        
    - Update a pull request
        
        ![image.png](attachment:f0dbf713-1df0-4aad-8ac9-9af742d09f76:image.png)
        
        ```jsx
        // Octokit.js
        // https://github.com/octokit/core.js#readme
        const octokit = new Octokit({
          auth: 'YOUR-TOKEN'
        })
        
        await octokit.request('PATCH /repos/{owner}/{repo}/pulls/{pull_number}', {
          owner: 'OWNER',
          repo: 'REPO',
          pull_number: 'PULL_NUMBER',
          title: 'new title',
          body: 'updated body',
          state: 'open',
          base: 'master',
          headers: {
            'X-GitHub-Api-Version': '2022-11-28'
          }
        })
        ```
        
    - [**Check if a pull request has been merged**](https://docs.github.com/ko/rest/pulls/pulls?apiVersion=2022-11-28#check-if-a-pull-request-has-been-merged)
    - [**Merge a pull request**](https://docs.github.com/ko/rest/pulls/pulls?apiVersion=2022-11-28#merge-a-pull-request)
        
        
    - [**Update a pull request branch**](https://docs.github.com/ko/rest/pulls/pulls?apiVersion=2022-11-28#update-a-pull-request-branch)
    - 
- 이슈 API (Issues API)
    
    **이슈 관련 API**를 통해 레포지토리의 GitHub 이슈를 조회, 생성, 편집할 수 있습니다[docs.github.com](https://docs.github.com/en/rest/issues#:~:text=REST%20API%20endpoints%20for%20issues). (GitHub에서는 Pull Request도 내부적으로 이슈로 취급되므로, 이슈 API를 호출할 때 Pull Request가 함께 반환될 수 있습니다[docs.github.com](https://docs.github.com/en/rest/issues/issues#list-issues-assigned-to-the-authenticated-user#:~:text=Note).) 주요 엔드포인트는 다음과 같습니다:
    
    | HTTP 메서드 | 엔드포인트 URL | 설명 | 인증 필요 여부 | 문서 링크 |
    | --- | --- | --- | --- | --- |
    | GET | `/repos/{owner}/{repo}/issues` | 특정 레포지토리의 **이슈 목록** 조회 (기본적으로 열려있는 오픈 이슈 목록)[docs.github.com](https://docs.github.com/en/rest/issues/issues#list-issues-assigned-to-the-authenticated-user#:~:text=List%20repository%20issues) | 🔓 공개 | GitHub Docs[docs.github.com](https://docs.github.com/en/rest/issues/issues#list-issues-assigned-to-the-authenticated-user#:~:text=List%20repository%20issues) |
    | POST | `/repos/{owner}/{repo}/issues` | 특정 레포지토리에 새로운 **이슈 생성** | 🔒 인증 필요 | GitHub Docs |
    | GET | `/repos/{owner}/{repo}/issues/{issue_number}` | 특정 이슈 **상세 조회** (제목, 내용, 상태 등) | 🔓 공개 | GitHub Docs |
    | PATCH | `/repos/{owner}/{repo}/issues/{issue_number}` | 특정 이슈 **편집** (제목 또는 본문 등 수정) | 🔒 인증 필요 | GitHub Docs |
- 조직 API (Organizations API)
    
    **조직(Organization) 관련 API**를 통해 GitHub 조직 정보를 조회하고 조직의 레포지토리나 멤버를 관리할 수 있습니다[docs.github.com](https://docs.github.com/en/rest/orgs/orgs#list-organizations#:~:text=REST%20API%20endpoints%20for%20organizations). 주요 엔드포인트는 다음과 같습니다:
    
    | HTTP 메서드 | 엔드포인트 URL | 설명 | 인증 필요 여부 | 문서 링크 |
    | --- | --- | --- | --- | --- |
    | GET | `/organizations` | **모든 조직** 목록 조회 (생성된 순서대로 나열)[docs.github.com](https://docs.github.com/en/rest/orgs/orgs#list-organizations#:~:text=List%20organizations) | 🔓 공개 | GitHub Docs[docs.github.com](https://docs.github.com/en/rest/orgs/orgs#list-organizations#:~:text=List%20organizations) |
    | GET | `/orgs/{org}` | 특정 **조직 정보** 조회 (조직 프로필 및 설정 정보) | 🔓 공개 | GitHub Docs |
    | PATCH | `/orgs/{org}` | 특정 조직 정보 **수정** (프로필 편집 등, 조직 소유자 권한 필요) | 🔒 인증 필요 | GitHub Docs |
    | GET | `/user/orgs` | 현재 **인증된 사용자**가 소속된 조직 목록 조회 (내 조직 목록) | 🔒 인증 필요 | GitHub Docs |
    | GET | `/users/{username}/orgs` | 지정 사용자가 소속된 **공개 조직** 목록 조회 (해당 사용자의 공개 조직 멤버십)[docs.github.com](https://docs.github.com/en/rest/orgs/orgs#list-organizations#:~:text=List%20organizations%20for%20a%20user) | 🔓 공개 | GitHub Docs[docs.github.com](https://docs.github.com/en/rest/orgs/orgs#list-organizations#:~:text=List%20organizations%20for%20a%20user) |
    | GET | `/orgs/{org}/members` | 특정 조직의 **모든 멤버 목록** 조회 (비공개 멤버 포함, 조직원 권한 필요)[docs.github.com](https://docs.github.com/en/enterprise-server@3.16/rest/orgs/members#:~:text=List%20organization%20members) | 🔒 인증 필요 | GitHub Docs[docs.github.com](https://docs.github.com/en/enterprise-server@3.16/rest/orgs/members#:~:text=List%20organization%20members) |
    | GET | `/orgs/{org}/public_members` | 특정 조직의 **공개 멤버 목록** 조회 (공개 프로필로 공개된 멤버들) | 🔓 공개 | GitHub Docs |

## 4. 요약

- pull request, merge , 레포지토리 관련 api 존재
- 사용방식은 Github api 기본 url 로 권한이 필요한 api는 token을 끼고 호출하면 값을 가져 올 수 있다.

# 7/18일 학습 내용

- 와이어프레임을 다시 작성하면서 우리 프로젝트에서 필요한 기능별로 정리하였다.
- backend 팀이 해당 와이어프레임으로 세부로직 구현 방법 생각해오기로 함

## SSH 와 Docker 가 설치되어있는 VM (컨테이너) 사용하기

- Docker Engine을 이용해서 Jenkins를 깔고 docker안에 또다른 도커를 설치후 ssh 도 그 안에 설치한다.
    1. War 파일을 SSH를 이용해서 복사한다(서버2로)
    2. (서버2)에서 Dockerfile + *.war → Docker Image 빌드
    3. Docker Image → 컨테이너 생성 
- 다운 받은 이미지
    - ssh 서버가 담긴 docker image를 다운받았다.
    
    ```jsx
    docker run --privileged --name docker-server -itd -p 10022:22 -p 8081:8080 -e container=docker -v /sys/fs/cgorup:/sys/fs/cgroup edowon0623/docker-server:m1 /usr/sbin/init
    ```
    
    - 중간에 8081로 설정한 이유는 현재 jenkins가 8080, tomcat이 8088을 사용하고 있기에 8081로 설정해놓았다.
    - Ssh 접속은 10022로 하고 다운받은 docker images의 ssh root 계정 비밀번호를 입력하고 들어간다
    
    ```bash
    //도커 명령어 현재 도커 활성 상태 확인
    systemctl status docker
    
    //도커 실행시키기 위한 명령어 순서
    systemctl enable docker
    systemctl start docker
    ```