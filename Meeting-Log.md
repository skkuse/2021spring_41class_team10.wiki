## [210324] Google Meet
  
### 팀프로젝트 주제 선정

1. 대리 제출, 처리 시스템 
* 대리제출 희망자에게 포인트, advantage지급
* 사용자에게 advantage를 주지 않으면 구현 어려워짐

2. 학교 시설(학식, 카페, 문구점, 디도 로봇커피) 이용 point 쌓아서 쿠폰 지급
* 학교 승인 문제, 돈 문제, 학교가 이윤을 남길 수 있는 이유
* point 통합

3. 학교 활동을 관심 분야에 맞게 추천해 주는 시스템(공모전, 동아리 등등)
* 게시판 온라인화
* 자신의 관심분야 선택해서 그에 맞는 추천 활동 들을 추천해 준다.

4. 교수님과의 비대면 면담 예약 서비스
* 대체 방안: 메일?
* 교수님 개인 시간 입력 문제? -> 정해진 office 시간 안에서 예약 가능하게 함.

5. 스터디, 팀원 모집, 구글 meet 연동 + 같은 수업 듣는 사람들 단체 채팅방 만들어주는 어플 
* 학업 증진, 효율 증진
* 대면일 경우 도서관 스터디 예약 연동
* 오픈 채팅방 만드는 문제 필요한가?
* 3번이랑 통합 가능성

6. icampus + team meeting + webex 통합 시스템
* 주제 많이 채택될 것 같음?
* 가장 필요한 서비스

7. 온라인 출석 관리 시스템
* 실시간+그냥 수업
* 한 눈에 체크할 수 있는 시스템
* 관리자 입장에서 webex는 관리 가능?
* 학생 입장에서 중심

**8. 비대면 시험 관리, 감독 방식 + 캠 연동 -> 시험, 감독, 채점 통합**

9. 시험감독 할 때 눈 위치 감지, face recognition
* main idea?? 골라야 할 필요가 있다.

10. 기숙사 community 어플 (당근마켓 같이 물건 공유하는 플랫폼, 건의방)
* 기존 어플
* 배달일 경우 공유할 수 있는 community
* 긱식 공유ㅋㅋ
* 다른 기능 추가

***
## [210329] Google Meet
  
### 팀프로젝트 주제 재선정

1. 스터디, 팀원 모집, 구글 meet 연동 + 같은 수업 듣는 사람들 단체 채팅방 만들어주는 어플 

**2. 학내 카페 실시간 대기 현황, 자동결제 어플**
* 카페 실시간 대기 현황 + 학교 내 식당(학교밖)
* 식당: 메뉴 수량, 자리 있는지 여부?
* 인사캠, 자과캠 구분
* 쉬는시간을 활용해보자 (15분 짧은 시간)
* 스타벅스 앱 주문, 비트커피 앱 확장 버전 (자동결제, 실시간 대기), 배달 어플 같은 통합 결제 (, , , ,)
* 학교 학식 통합, 자동 결제, 포인트제도

### 어플리케이션 제안서 역할 분담

1. 주제 선정 배경, 관련 시장 조사 : 김찬호 
2. 목적, 기대 효과 :  이준성
3. 기술 배경 - 개발 ui, openAPI, flowchart : 소예림
4. 개발 계획 - prototype : 유지수
5. 개발 계획 - 역할분담, 일정, 제품 평가 기준 : 박강인
6. reference

***
## [210419] Google Meet
  
### 요구사항 명세서 역할 분담

IEEE Std 830-1998 p.11-20 참고

1. Introduction : 김찬호
2. Overall Description - Product perspective, Product functions, User characteristics : 유지수
3. Overall Description - Constraints, Assumptions and dependencies, Apportioning of requirements : 이준성
4. Specific requirements - External interface requirements, Software system attributes : 박강인
5. Specific requirements - Functional requirements, Performance requirements : 소예림
6. Specific requirements - Logical database requirements, Design Constraints : 배수영
7. Supporting Information

***
## [210421] Google Meet

### 요구사항 명세서 중간점검

* 용어 통일
> - "KIN COFFEE" -> "KINGO COFFEE"
> - "cafe status" -> "ordering status"
* actor 정리
> - User: Skku 학생이 아닌 외부인 포함 가능
> - Map API: Google Map API 사용
> - 결제 API: Kakao Pay API 사용하지만 추후에 통합결제 확장 필요성 제기
* 기능 정리
> - Register & Login & Logout: Skku 통합 아이디 로그인이 아닌 회원가입 과정부터 필요, 자동 로그인 기능 추가
> - Map View: 지도에서도 카페별 대기시간 표시 가능하도록
> - Recommendation: 추천 기능의 효용성 의문 ex) A카페: 이동 5분 + 대기 5분, B카페: 이동 3분 + 대기 7분 => ?
> - Waiting Status
> - Ordering: reliability 때문에 무조건 선불 계산 필요
> - Ordering Status: 주문 취소 기능 추가
> - Point: 통합 포인트가 아닌 카페별 포인트로 변경
> - Profile: 프로필에서 로그아웃 기능 추가
* 기타 의문
> - query를 data type으로 봐야 할까?

***
## [210505] Google Meet
  
### 디자인 명세서 역할 분담

https://github.com/skkuse/2020spring_41class_team1/blob/master/docs/SDD_TEAM1.pdf 참고

1. Preface, Introduction, System Architecture - Overall : 배수영
2. System Architecture - Frontend : 김찬호
3. System Architecture - Backend : 소예림
4. Protocol Design : 유지수
5. Database Design : 이준성
6. Testing Plan, Development Plan : 박강인
7. Supporting Information