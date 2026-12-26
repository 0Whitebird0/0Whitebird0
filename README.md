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

- **시니어 런처** · 자주 쓰는 앱을 큰 버튼으로 실행할 수 있는 Android 기본 홈 화면 구현
- **홈 화면 동기화** · 저장된 버튼 배치와 글자 크기를 먼저 표시하고 재연결 시 최신 설정 반영
- **복약 관리** · 알림을 누르면 해당 약을 강조 표시하고 복용 완료를 기록할 수 있는 화면 구현
- **안전 알림** · SOS 요청 기능과 외출·귀가 및 장시간 무활동 감지 기능 개발

---

<a href="https://github.com/0Whitebird0/Pace_android"><img align="left" src="./assets/pace.svg" width="78" height="78" alt="Pace 개인 저장소"></a>

**[Pace](https://github.com/0Whitebird0/Pace_android)** &nbsp; Android 팀장<br>
<sub>2026.01 ~ 2026.07 · 미출시</sub><br>
약속 장소까지의 경로를 찾고 일정에 맞춰 출발 알림을 설정하는 캘린더 앱<br clear="left">

`Kotlin` `ViewBinding` `Google Maps SDK` `Room` `WorkManager`

- **캘린더** · 월간·주간 달력과 일별 일정 목록을 연동하고 홈과 일정 탭의 선택 날짜를 분리
- **장소 검색** · 장소 상세 화면에서 돌아오면 이전 검색 결과와 지도 마커 복원
- **출발 알림** · 경로를 수정하면 기존 알림을 취소하고 변경된 출발 시각에 맞춰 재예약
- **일정 변환** · 기기 캘린더에 저장한 일반 일정을 Room에서 확인한 뒤 서버에 원본 경로 일정 삭제 요청

## 기술 스택

<img src="./assets/code.svg" width="21" height="21" align="center" alt=""> &nbsp; **언어** &nbsp; Kotlin · Java

<img src="./assets/phone.svg" width="21" height="21" align="center" alt=""> &nbsp; **UI** &nbsp; Jetpack Compose · XML · ViewBinding

<img src="./assets/puzzle-piece.svg" width="21" height="21" align="center" alt=""> &nbsp; **아키텍처** &nbsp; MVVM · Repository Pattern · ViewModel

<img src="./assets/arrow-sync.svg" width="21" height="21" align="center" alt=""> &nbsp; **비동기** &nbsp; Coroutines · Flow · StateFlow

<img src="./assets/database.svg" width="21" height="21" align="center" alt=""> &nbsp; **데이터** &nbsp; Retrofit · OkHttp · Room

<img src="./assets/alert.svg" width="21" height="21" align="center" alt=""> &nbsp; **Android** &nbsp; WorkManager · AlarmManager · FCM

<img src="./assets/checkmark-circle.svg" width="21" height="21" align="center" alt=""> &nbsp; **테스트** &nbsp; JUnit · kotlinx-coroutines-test
