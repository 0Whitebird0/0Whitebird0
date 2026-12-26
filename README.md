# 신한석 <sub>Android Developer</sub>

**메일** &nbsp; [sshhss031227@gmail.com](mailto:sshhss031227@gmail.com)<br>
**학력** &nbsp; 한성대학교 컴퓨터공학부 · 2027년 2월 졸업 예정<br>
**활동** &nbsp; UMC 9기·10기 Android 파트<br>
**자격** &nbsp; 정보처리기사<br>
**수상** &nbsp; 2026 의성 로컬 아이디어톤(시니어 돌봄) 대상 · 2026 GNU-SDGs/ESG 공모전 우수상

## 프로젝트

<a href="https://github.com/SeniorON/SeniorON_AOS"><img align="left" src="./assets/senioron.webp" width="78" height="78" alt="SeniorON 팀 저장소"></a>

**[SeniorON](https://github.com/SeniorON/SeniorON_AOS)** &nbsp; Android 팀장<br>
<sub>2026.06 ~ 현재 · 출시 준비 중</sub><br>
보호자가 시니어의 스마트폰 홈 화면과 복약·병원 일정을 관리하는 가족 돌봄 앱<br clear="left">

`Kotlin` `Jetpack Compose` `StateFlow` `FCM` `Geofencing API`

<details>
<summary><strong>주요 담당 업무 및 구현 기능 보기</strong> · 14개 항목</summary>

- **시니어 런처** · 자주 쓰는 앱을 큰 버튼으로 실행하는 Android 기본 홈 화면 구현
- **홈 화면 동기화** · 저장된 버튼 배치와 글자 크기를 먼저 표시하고 재연결 시 보호자가 바꾼 설정 반영
- **복약·병원 일정** · 알림을 누른 약의 강조 표시와 복용 완료 처리, 병원 일정 API 연동
- **긴급 알림** · SOS 요청에 현재 위치를 첨부하고 위치를 얻지 못하면 좌표 없이 요청하도록 처리
- **안전 감지** · 외출·귀가와 장시간 무활동을 감지하고 공유 설정에 따라 알림 처리
- **기기 상태** · 런처가 닫힌 뒤에도 배터리 잔량과 충전 상태를 갱신하도록 백그라운드 작업 예약
- **가족 사진** · 시니어가 사진을 신고하거나 숨길 수 있도록 구현하고 같은 사진의 중복 신고 처리
- **건강정보 동의** · 시니어가 건강정보 제공에 동의하거나 동의를 철회하는 기능 구현
- **인증·세션** · 소셜 로그인과 토큰 자동 갱신을 연동하고 계정 전환 시 이전 세션의 응답 차단
- **가족 연결** · 역할별 가입 화면을 공동 개발하고 가족 연결·해제 후 진입 화면 분기
- **문의 안정화** · 중복 제출을 막고 응답이 끊기면 초안을 유지하도록 구현한 뒤 단위 테스트 작성
- **앱 구조** · 화면과 데이터 처리 코드를 구분하고 API 호출을 담당하는 데이터 계층 재구성
- **디자인 시스템** · 색상·글자 스타일을 디자인 토큰으로 정의하고 공통 UI 컴포넌트 구현
- **Android 팀 운영** · 역할 분담, 서버 팀과 API 규격 협의, 보호자·시니어 모드 QA 진행

</details>

---

<a href="https://github.com/0Whitebird0/Pace_android"><img align="left" src="./assets/pace.svg" width="78" height="78" alt="Pace 개인 저장소"></a>

**[Pace](https://github.com/0Whitebird0/Pace_android)** &nbsp; Android 팀장<br>
<sub>2026.01 ~ 2026.07 · 미출시</sub><br>
약속 장소까지의 경로를 찾고 일정에 맞춰 출발 알림을 설정하는 캘린더 앱<br clear="left">

`Kotlin` `ViewBinding` `Google Maps SDK` `Room` `WorkManager`

<details>
<summary><strong>주요 담당 업무 및 구현 기능 보기</strong> · 14개 항목</summary>

- **캘린더** · 월간·주간 달력과 일별 일정 목록을 연동하고 홈과 일정 탭의 선택 날짜를 분리
- **화면 전환** · 바텀시트 높이에 맞춰 달력이 접히고 펼쳐지는 애니메이션 구현
- **일정 배치** · 여러 날에 걸친 일정은 같은 줄에 유지하고 기간이 겹치는 일정은 다른 줄에 배치
- **일정 관리** · 일반 일정과 이동 경로가 포함된 일정의 등록·수정·삭제 기능 구현
- **반복 일정** · 반복 규칙을 적용하고 전체 일정과 선택한 한 회차의 수정·삭제 범위 구분
- **데이터 통합** · 기기 캘린더와 서버의 일정을 Room에 모아 날짜별 목록으로 표시
- **장소 검색** · 장소 사진 유무에 따라 상세 화면을 구성하고 추가 조회 실패 시 기존 검색 정보 표시
- **지도** · 현재 위치와 지도 중심을 기준으로 검색하고 상세 화면에서 돌아오면 검색 결과와 마커 복원
- **경로 관리** · 경로 상세 화면을 일정 등록과 연결하고 도착 예정 시각이 약속보다 늦으면 재검색 안내
- **출발·일정 알림** · 두 알림을 구분해 예약하고 경로가 바뀌면 기존 예약을 취소한 뒤 새 시각으로 갱신
- **일정 변환** · 도착 예정 시각 이후 기기에 저장한 일반 일정을 Room에서 확인한 뒤 서버에 원본 삭제 요청
- **로그인** · 카카오 로그인을 연동하고 인증 상태에 따라 온보딩과 홈 화면으로 분기
- **사용자 설정** · 표시할 캘린더를 선택하고 알림·도착 여유 시간 설정의 서버 동기화 실패 시 재시도
- **Android 팀 운영** · 팀원별 역할 분담, 서버 팀과 API 규격 협의 및 일정·경로 기능 QA 진행

</details>

## 기술 스택

<img src="./assets/code.svg" width="21" height="21" align="center" alt=""> &nbsp; **언어** &nbsp; Kotlin · Java

<img src="./assets/phone.svg" width="21" height="21" align="center" alt=""> &nbsp; **UI** &nbsp; Jetpack Compose · XML · ViewBinding

<img src="./assets/puzzle-piece.svg" width="21" height="21" align="center" alt=""> &nbsp; **아키텍처** &nbsp; MVVM · Repository Pattern · ViewModel

<img src="./assets/arrow-sync.svg" width="21" height="21" align="center" alt=""> &nbsp; **비동기** &nbsp; Coroutines · Flow · StateFlow

<img src="./assets/database.svg" width="21" height="21" align="center" alt=""> &nbsp; **데이터** &nbsp; Retrofit · OkHttp · Room

<img src="./assets/alert.svg" width="21" height="21" align="center" alt=""> &nbsp; **Android** &nbsp; WorkManager · AlarmManager · FCM

<img src="./assets/checkmark-circle.svg" width="21" height="21" align="center" alt=""> &nbsp; **테스트** &nbsp; JUnit · kotlinx-coroutines-test
