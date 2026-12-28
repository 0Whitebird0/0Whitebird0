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

복약 여부를 기록하고 SOS를 보낼 수 있는 **시니어용 런처**를 개발했습니다.

`Kotlin` `Jetpack Compose` `StateFlow` `FCM` `Geofencing API`

<details>
<summary><strong>담당 기능과 구현 내용 보기</strong></summary>

**시니어 런처와 기기 상태**

- **기본 홈** · 자주 쓰는 앱을 큰 버튼으로 실행할 수 있는 Android 런처 구현
- **홈 설정 동기화** · 기기에 저장된 설정을 먼저 표시하고 재연결 시 보호자가 바꾼 버튼 배치와 글자 크기 반영
- **복약·병원 일정** · 복약 알림을 누르면 해당 약을 강조 표시하고, 복용 완료 기록과 병원 일정 조회 기능 구현
- **긴급 알림** · 위치 공유가 꺼져 있거나 위치를 찾지 못하면 좌표 없이 SOS 전송 시도
- **안전 감지** · 외출·귀가와 장시간 무활동을 감지하고 공유 설정에 따라 알림 처리
- **기기 상태** · 런처가 백그라운드로 전환되면 배터리 잔량과 충전 상태를 전송하는 작업 예약

**가족 연결과 계정 관리**

- **가족 연결** · 역할별 가입 화면을 공동 개발하고 가족 연결·해제에 따라 진입 화면 분기
- **가족 사진** · 시니어의 사진 신고·숨김 기능 구현과 중복 신고 처리
- **건강정보 동의** · 시니어의 건강정보 제공 동의·철회 기능 구현
- **인증·세션** · 소셜 로그인과 토큰 갱신을 연동하고 계정 전환 시 이전 세션의 응답 차단

**공통 기능과 협업**

- **문의 전송** · 연속 탭에 따른 중복 요청 방지와 응답 유실 시 초안 보존 로직을 구현하고 단위 테스트 작성
- **앱 구조** · 화면과 데이터 처리 코드를 분리하고 API 호출을 담당하는 데이터 계층 재구성
- **디자인 시스템** · 색상과 글자 스타일을 공통으로 정의하고 Compose 컴포넌트 구현
- **Android 팀 운영** · 역할 분담, 서버 팀과 API 규격 협의, 보호자·시니어 모드 QA 진행

</details>

---

<a href="https://github.com/0Whitebird0/Pace_android/tree/develop"><img align="left" src="./assets/pace.svg" width="78" height="78" alt="Pace 개인 저장소"></a>

**[Pace](https://github.com/0Whitebird0/Pace_android/tree/develop)** &nbsp; Android 팀장 &nbsp; [팀 README](https://github.com/UMCTeamPace/Pace_android/blob/develop/README.md) · [개인 포크 README](https://github.com/0Whitebird0/Pace_android/blob/develop/README.md)<br>
<sub>2026.01 ~ 2026.07 · 미출시</sub><br>
약속 장소까지의 경로를 찾고 일정에 맞춰 출발 알림을 설정하는 캘린더 앱<br clear="left">

**일정 탭** 개발을 주도하고, 홈 탭의 날짜 선택과 경로 탭의 지도·바텀시트 동작을 개선했습니다.

`Kotlin` `ViewBinding` `Google Maps SDK` `Room` `WorkManager`

<details>
<summary><strong>담당 기능과 구현 내용 보기</strong></summary>

**일정 탭 · 구현 주도**

- **날짜 연동** · 달력에서 날짜를 선택하거나 일별 목록(`ViewPager2`)을 넘기면 두 화면의 날짜를 함께 갱신
- **월간·주간 전환** · 하루 일정 패널을 열면 선택한 주를, 닫으면 해당 날짜가 속한 달을 표시
- **일정 배치** · 여러 날 이어지는 일정은 기간 전체에서 비어 있는 행을 찾아 같은 줄에 표시
- **일정 관리** · 일반 일정과 경로 일정의 등록·수정·삭제 로직 구현, 일부 UI는 팀원과 협업
- **반복 일정** · 한 회차만 수정할 때는 반복 원본에서 해당 날짜를 제외하고 변경한 내용을 별도 일정으로 저장

**홈·경로 탭 개선**

- **홈 화면** · 홈과 일정 탭의 선택 날짜를 각각 유지하고 날짜 전환 시 열린 스와이프 메뉴 초기화
- **지도와 바텀시트** · 경로 상세 패널의 높이에 맞춰 지도 하단 여백과 ‘내 위치’ 버튼 위치 조정
- **장소 상세** · 사진 유무에 따라 화면을 구성하고 추가 정보 조회에 실패하면 기존 검색 결과로 이름과 주소 표시
- **경로 검증** · 출발지와 도착지가 같은지 확인하고, 지각이 예상되거나 대기가 60분을 넘으면 재검색 안내

**데이터 관리와 협업**

- **데이터 통합** · 기기 캘린더 일정을 Room에 병합할 때 기존 고정 정보와 장소 정보를 유지
- **알림 예약** · 출발 알림과 일정 알림을 구분하고 경로가 바뀌면 이전 예약을 취소한 뒤 새 시각으로 재예약
- **일정 변환** · 경로 일정을 일반 일정으로 변환할 때 Room에서 저장 결과를 확인한 뒤 서버에 원본 삭제 요청
- **인증·설정** · 카카오 로그인 결과를 서버 인증과 연결하고 토큰 갱신과 사용자 설정 동기화 재시도 구현
- **Android 팀 운영** · 역할 분담, 서버 팀과 API 규격 협의, 일정·경로 기능 QA 진행

</details>

## 기술 스택

<img src="./assets/code.svg" width="21" height="21" align="center" alt=""> &nbsp; **언어** &nbsp; Kotlin · Java

<img src="./assets/phone.svg" width="21" height="21" align="center" alt=""> &nbsp; **UI** &nbsp; Jetpack Compose · XML · ViewBinding

<img src="./assets/puzzle-piece.svg" width="21" height="21" align="center" alt=""> &nbsp; **아키텍처** &nbsp; MVVM · Repository Pattern · ViewModel

<img src="./assets/arrow-sync.svg" width="21" height="21" align="center" alt=""> &nbsp; **비동기** &nbsp; Coroutines · Flow · StateFlow

<img src="./assets/database.svg" width="21" height="21" align="center" alt=""> &nbsp; **데이터** &nbsp; Retrofit · OkHttp · Room

<img src="./assets/alert.svg" width="21" height="21" align="center" alt=""> &nbsp; **Android** &nbsp; WorkManager · AlarmManager · FCM

<img src="./assets/checkmark-circle.svg" width="21" height="21" align="center" alt=""> &nbsp; **테스트** &nbsp; JUnit · kotlinx-coroutines-test
