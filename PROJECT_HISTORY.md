# Safe Town (Townmaker) — 현대차 Pleos Connect 앱 공모전

- 활동 ID: ACT-012
- 분류: 차량용 앱 공모전 팀 프로젝트
- 기간: 2026-11-12 ~ 2026-11-15 (노트북·Git)
- 상태: 구현·에뮬레이터 검증·제출용 README 확인, 실제 제출·수상 미확인
- 본인 역할·공동 작업: 팀 저장소 main 전체 이력 5개 본인 명의 확인. 노트북 Pleos SDK/API 인벤토리, Android 초기 프로젝트, Compose UI와 SDK 연결·제출용 README의 사용자/AI 협업 기록 확보. 디자인·팀원 세부 담당은 추가 확인.
- 기술 스택: Kotlin, Jetpack Compose, Android Automotive, Vehicle SDK 2.3.2, NaviHelper SDK 3.0.5, CarUxRestrictionsManager, Android SDK 빌드 API 37, Pleos v2.1.0(런타임 API34), Gradle/Java25

## 문제와 프로젝트 목적

차량 출발 전 상태 확인부터 주행·도착 후 기록과 마을 성장 보상까지 연결해 운전자의 안전한 이동 경험을 지원하는 차량용 앱 구현.

## 의사결정과 작업 흐름

1. 11/12 공식 SDK 목록과 접근 권한을 조사해 API 인벤토리 작성. Vehicle State, Navigation을 우선 후보로 선정하고 Vehicle Control, TTS/STT, FusedLocation 등의 준비/권한 조건은 확인 항목으로 남김. 문서상 가능 API와 에뮬레이터에서 실제 호출 가능한 API를 구분.
2. 11/14 팀 앱 초기 설정 1946260. Figma 차량 UI를 Kotlin/Compose로 구현. 실제 차량 상태와 내비게이션을 기반 기능으로 연결하고 앱 자체 지도·안전 점수·마을 보상은 시연 범위로 유지.
3. 11/15 Compose UI 및 Pleos 통합 7371459. Vehicle SDK로 배터리·벨트·도어·경고·누적거리, NaviHelper로 현재 위치·최근 목적지·경로 요청·다음 회전 안내. 값을 받을 수 없는 차량 항목은 확인 불가로 표시.
4. Android Automotive CarUxRestrictionsManager로 주행 제한 상태를 감지해 정차 안내. 차량용 환경의 조작 안전 제약을 UI에 반영.
5. 동일 에뮬레이터에서 배터리/도어 값 반영, 누적거리 10→12km에서 기록 2km 표시, 목적지 선택→기본 내비 경로, 주행 제한 안내 확인. 공모전 제출용 README 1996c39 후 프로젝트명 Safe Town 변경 810692e, 디자인 스크린샷 f06390d.

## 결과와 증빙 범위

차량 8항목 출발점검, 내비 연동, 주행 기록/마을 성장 시연, 조작 제한 기능. 문서·일부 실제 SDK 런타임 검증과 제출용 README 증거 확보. 외부 제출 여부 및 심사 결과 미확인.

## 미확인 및 다음 검증

공모전 제출일·참가확인·팀 규모·수상, 에뮬레이터와 실제 차량 간 차이, 기타 경고/오일 API 확인, 원 발표 자료.

## 코드·원본 기록

- 새 아카이브: [safe-town-archive](https://github.com/b-jongwon/safe-town-archive)
- [Townmaker/Safe-Town](https://github.com/Townmaker/Safe-Town) → `team/`, 기준 커밋 `f06390d29dfeaf30dd0524d5e9d60e9bf4705452` (2026-11-15)
- [b-jongwon/townmaker](https://github.com/b-jongwon/townmaker) → `personal/`, 기준 커밋 `7371459495e13f0378d429a64cb20002449f9a5b` (2026-11-15)


## 2026-12-29 · 추가 확인
## 2026-12-29 · 데스크톱 대조

### 차량 상태와 시연 화면 구분

개인 앱 폴더가 Townmaker의 개인 원격 기준 7371459를 가리킨다. 팀 전달본 f06390d와 역할이 달라 둘 다 남겼다. Pleos 진행 기록에는 배터리 100%→79% 변경과 D단 25km/h에서 정차 안내를 확인한 뒤 Park·0km/h와 배터리 100%로 복구한 과정이 있다. Compose 테스트는 좁은 세로·낮은 가로 화면에서 주행 진입, 팝업 닫기, 히스토리와 설정 접근을 검사한다. 지도와 보상 등 데모 기능과 SDK에서 읽은 상태를 분리했다.
