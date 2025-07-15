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