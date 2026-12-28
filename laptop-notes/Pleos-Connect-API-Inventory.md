# Pleos Connect 차량용 앱 개발 공모전 API 인벤토리

공개 공식 문서 확인일 2026-11-12 (한국 시간). 개발 범위 결정용입니다. 원본 Android 프로젝트의 코드는 수정하지 않았습니다.

## 공모전에서 먼저 확인할 것

공유받은 현대차 저널은 9월 30일에 대상이 발표된 **앱 아이디어 공모전** 결과 기사입니다. 현재 개발 중인 앱으로 지원할 대회는 **현대자동차그룹 차량용 앱 개발 공모전**으로 보고 아래를 조사했습니다. 1차 접수 마감은 **2026-11-15**이며 기획서는 필수, 프로토타입·시연 영상·소스 코드 및 APK는 선택 가산점입니다. 2차 PT는 12월 3~4일이며 동작 가능한 앱을 시연해야 합니다. [아이디어 공모전 결과](https://www.hyundaimotorgroup.com/ko/story/hyundai-motor-company-pleos-connect-app-idea-contest) · [모집 공고](https://appdevchallenge.auto-hmg.io/notice/c0a1a000-2026-4923-8000-000000000001) · [제출 방법](https://appdevchallenge.auto-hmg.io/guide/submission) · [2차 시연 요건](https://appdevchallenge.auto-hmg.io/notice/c0a1a000-2026-4923-8000-000000000006)

| 기능 | 공모전 개발 범위 판단 | 프로젝트 사용 신청 문서의 상태 |
|---|---|---|
| Vehicle State | 도어, 착좌, 주행 상태, 에너지 등 상태 조회·구독이 필요한 기능의 우선 후보 | 사용 가능. 차종·퍼미션·에뮬레이터에서 API별 확인 |
| NaviHelper | 목적지·경유지 요청, 경로 안내 연동, 내비 이벤트의 우선 후보 | 사용 가능. 기본 내비게이션이 있는 환경에서 확인 |
| Vehicle Control | 도어 잠금, 좌석 이동, 조명, 공조, 창문, EV 충전 등 제어 후보 | 준비 중. 참가 프로젝트에서 호출과 권한을 검증한 항목을 범위에 반영 |
| TextToSpeech | 텍스트를 차량 오디오로 읽기 | 준비 중. SDK는 온디바이스와 서버 모드를 문서화 |
| SpeechToText | 음성 입력을 텍스트로 변환 | 준비 중. SDK는 온디바이스와 서버 모드를 문서화 |
| FusedLocation | 위치 조회·갱신·근접 알림 | 준비 중. 실행 환경의 `isSupported()`와 권한 확인 |
| AAOS 표준 API | 차량 속도·기어 등 Pleos SDK 밖의 표준 속성이 필요한 경우 | 속성별 권한, 차종, 이미지, 앱 설치 방식에 따라 달라짐 |
| Gleo Interface | 시스템 음성 비서가 앱 기능 호출 | 앱 스키마 검토 후 승인. 공모전 FAQ의 SDK 5종 밖의 별도 연동 |

위 표의 “준비 중”은 공개 Playground 사용 신청 문서 기준입니다. 계정의 실제 활성 상태, 공모전 특별 제공 범위, 온디바이스·에뮬레이터에서의 개별 호출은 검증하지 않았습니다. 일반 배포에서 Pleos 권한은 App Market이 사전 협의·승인한 범위를 따라야 합니다. [공모전 FAQ](https://appdevchallenge.auto-hmg.io/faq) · [프로젝트 생성 및 SDK 사용 신청](https://document.pleos.ai/docs/pleos-only/create-my-project) · [SDK 및 앱 심사 정책](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/) · [API 가용성](https://document.pleos.ai/docs/pleos-only/vehicle-app-planning-guide/api-compatibility-availability)

- 한국어 릴리스 노트 기준 Vehicle **2.3.2**, NaviHelper **3.0.5**, TTS·STT **3.3.1**, FusedLocation **1.1.3**입니다. 일부 영문·빠른 시작 페이지는 Vehicle 2.3.1과 FusedLocation 1.1.2를 표시합니다. 실제 적용할 Gradle 의존성, 에뮬레이터 이미지, 서비스 버전을 함께 기록하세요. [한국어 릴리스 노트](https://document.pleos.ai/docs/pleos-only/release-note/sdk-release-note) · [빠른 시작](https://document.pleos.ai/en/docs/pleos-only/getting-started)
- Android Studio의 `Tools → SDK Manager → SDK Update Sites`에서 Windows/Linux용 Pleos 공식 이미지 저장소 `https://nexus-playground.pleos.ai/repository/raw-releases/connect-avd/2.x/crp-sys-img.xml`를 등록합니다. Virtual Console은 실행 중인 Pleos AVD에 `adb forward tcp:8088 tcp:8088` 후 브라우저에서 `https://example.invalid:8088/`로 접속합니다. 시뮬레이터에서 값을 바꿀 수 있는 항목은 앱이 그 값을 읽거나 제어할 수 있는 권한과 별도로 확인해야 합니다. [에뮬레이터 설치](https://document.pleos.ai/en/docs/connect/guide/getting-started/application-development/setup-connect-sdk-emulator) · [Virtual Console](https://document.pleos.ai/en/docs/connect/guide/getting-started/application-development/use-vehicle-emulator)
- 검증 순서는 대상 메서드의 퍼미션 확인 → Pleos AVD에서 권한 부여 → `check…Capabilities` → 첫 조회/구독 또는 내비게이션 콜백 확인입니다. 차량 속성은 필요 시 AAOS `CarPropertyManager.getPropertyList()`와 실제 값 수신까지 확인합니다. 주행 중 화면·상호작용 범위는 `CarUxRestrictions`로 확인합니다. [Vehicle 권한](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/Vehicle/vehicle-permission) · [AAOS CarPropertyManager](https://developer.android.com/reference/android/car/hardware/property/CarPropertyManager) · [주행 규제](https://document.pleos.ai/docs/pleos-only/vehicle-app-developer-guide/driving-restriction-development-guide)

## Vehicle SDK 공개 도메인 함수

19개 도메인에서 메서드 **458개**, `Vehicle` 클래스에서 진입점 **22개**(생성자 1개 포함)를 한국어 공개 API Reference의 목차에서 확인했습니다. 같은 이름의 오버로드는 한 번만 세었습니다. `check`는 지원 여부·영역·허용 범위 확인, `get`과 `has`는 조회, `register`와 `unregister`는 구독·해제, `set`과 `move` 등은 제어입니다. 아래 권한은 **대표 조회 권한**이며 각 함수의 퍼미션 선언을 우선합니다. 공개 가이드의 도메인 개요와 세부 레퍼런스가 다를 때 아래 목록은 세부 레퍼런스를 따릅니다. [Vehicle API Reference](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/Vehicle/entry) · [Vehicle 권한](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/Vehicle/vehicle-permission)

| 도메인 | 메서드 수 | 확인된 데이터·제어 | 대표 조회 권한 |
|---|---:|---|---|
| Brake | 4 | 브레이크 페달 상태 | `CAR_DRIVE` |
| CarInfo | 4 | CRN과 VIN 조회. 제조사·연식·치수는 AAOS 속성도 확인 | `CAR_INFO` |
| Display | 4 | 표시 온도 단위 조회·구독 | `CAR_INFO` |
| Door | 15 | 도어 위치, 도어 잠금, 글로브박스 잠금 | `CAR_DOORS` |
| DrivingMode | 12 | 드라이브 모드, 크루즈 상태·설정 속도 | `CAR_DRIVE` |
| EvBattery | 30 | 배터리 충전율, 전비, 충전 전류 한도, 충전 스위치, 충전 목표치·포트 제어 | `CAR_ENERGY` |
| Fuel | 20 | 연료 잔량 %, 현재·순간·누적 및 보충 이후 연비 관련 값 | `CAR_ENERGY` |
| HVAC | 67 | 현재·설정 온도, 송풍 방향·세기, 전원, 냉방, 자동 공조, 내기순환, 제상, 공기청정 | `CAR_CLIMATE` |
| Light | 71 | 앰비언트 밝기·색상·드라이브 모드 연동, 실내·독서등·전후방 안개등·상향등·하향등·미등 | `CAR_LIGHTS` |
| Odometer | 35 | 누적 주행거리, 트립 거리·시간, 보충 후 거리·시간, 주행가능거리 설정 함수 | `CAR_DRIVE` |
| Safety | 37 | 경고등, 브레이크액·엔진오일·변속기오일 상태, 워셔액 경고, 출력 저하 경고, 에어백·벨트 경고 | `CAR_SAFETY` |
| Seat | 97 | 좌석 점유, 벨트 체결, 좌석·등받이·헤드레스트·요추 지지 위치 및 움직임, 메모리, 열선·통풍 | `CAR_SEATS` |
| SideMirror | 5 | 사이드미러 열선 상태·제어 | `CAR_MIRRORS` |
| SteeringWheel | 9 | 스티어링 휠 각도, 열선 상태·제어 | `함수별 확인` |
| Tire | 3 | 휠 영역과 저압 관련 조회. `getLowTirePressure`의 반환값 의미는 공개 목차에서 확인되지 않음. 실측 압력은 AAOS `TIRE_PRESSURE` 별도 확인 | `CAR_SAFETY` |
| Toll | 5 | ETCS(하이패스) 음성 안내 볼륨 | `CAR_TOLL` |
| TurnSignal | 4 | 방향지시등 상태 | `CAR_LIGHTS` |
| Window | 29 | 창문 위치·잠금, 블라인드 위치·이동, 스마트 글라스 설정·투과 단계·영역 | `CAR_WINDOWS` |
| Wiper | 7 | 와이퍼 상태와 스위치 상태·제어 | `CAR_WINDOWS` |

### Brake (4)

[Brake 공식 메서드 목차](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/Vehicle/vehicle/ai.pleos.playground.vehicle.api/brake/entry)

| 이름 | 용도 |
|---|---|
| `checkBrakePedalStatusCapabilities` | 지원 확인 |
| `getCurrentBrakePedalStatus` | 조회 |
| `registerBrakePedalStatus` | 구독 |
| `unregisterBrakePedalStatus` | 구독 해제 |

### CarInfo (4)

[CarInfo 공식 메서드 목차](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/Vehicle/vehicle/ai.pleos.playground.vehicle.api/car-info/entry)

| 이름 | 용도 |
|---|---|
| `checkCRNInfoCapabilities` | 지원 확인 |
| `checkVINInfoCapabilities` | 지원 확인 |
| `getCRNInfo` | 조회 |
| `getVINInfo` | 조회 |

### Display (4)

[Display 공식 메서드 목차](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/Vehicle/vehicle/ai.pleos.playground.vehicle.api/display/entry)

| 이름 | 용도 |
|---|---|
| `checkTemperatureDisplayUnitCapabilities` | 지원 확인 |
| `getCurrentTemperatureDisplayUnit` | 조회 |
| `registerTemperatureDisplayUnit` | 구독 |
| `unregisterTemperatureDisplayUnit` | 구독 해제 |

### Door (15)

[Door 공식 메서드 목차](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/Vehicle/vehicle/ai.pleos.playground.vehicle.api/door/entry)

| 이름 | 용도 |
|---|---|
| `checkDoorLockCapabilities` | 지원 확인 |
| `checkDoorPositionCapabilities` | 지원 확인 |
| `checkGloveBoxLockCapabilities` | 지원 확인 |
| `getCurrentDoorPosition` | 조회 |
| `getCurrentGloveBoxLockState` | 조회 |
| `getDoorLockState` | 조회 |
| `registerDoorLockState` | 구독 |
| `registerDoorPosition` | 구독 |
| `registerGloveBoxLockState` | 구독 |
| `setDoorLock` | 제어 |
| `setDoorPosition` | 제어 |
| `setGloveBoxLock` | 제어 |
| `unregisterDoorLockState` | 구독 해제 |
| `unregisterDoorPosition` | 구독 해제 |
| `unregisterGloveBoxLockState` | 구독 해제 |

### DrivingMode (12)

[DrivingMode 공식 메서드 목차](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/Vehicle/vehicle/ai.pleos.playground.vehicle.api/driving-mode/entry)

| 이름 | 용도 |
|---|---|
| `checkCruiseControlStateCapabilities` | 지원 확인 |
| `checkCruiseControlTargetSpeedCapabilities` | 지원 확인 |
| `checkDrivingModeStateCapabilities` | 지원 확인 |
| `getCruiseControlState` | 조회 |
| `getCruiseControlTargetSpeed` | 조회 |
| `getCurrentDrivingModeState` | 조회 |
| `registerCruiseControlState` | 구독 |
| `registerCruiseControlTargetSpeed` | 구독 |
| `registerDrivingModeState` | 구독 |
| `unregisterCruiseControlState` | 구독 해제 |
| `unregisterCruiseControlTargetSpeed` | 구독 해제 |
| `unregisterDrivingModeState` | 구독 해제 |

### EvBattery (30)

[EvBattery 공식 메서드 목차](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/Vehicle/vehicle/ai.pleos.playground.vehicle.api/ev-battery/entry)

| 이름 | 용도 |
|---|---|
| `checkCumulativeEvEfficiencyCapabilities` | 지원 확인 |
| `checkCurrentEvEfficiencyCapabilities` | 지원 확인 |
| `checkEvBatteryStateOfChargeCapabilities` | 지원 확인 |
| `checkEvChargeCurrentDrawLimitCapabilities` | 지원 확인 |
| `checkEvChargePercentLimitCapabilities` | 지원 확인 |
| `checkEvChargePortOpenCapabilities` | 지원 확인 |
| `checkEvChargeSwitchCapabilities` | 지원 확인 |
| `checkInstantaneousEvEfficiencyCapabilities` | 지원 확인 |
| `checkSinceChargeEvEfficiencyCapabilities` | 지원 확인 |
| `getCumulativeEvEfficiency` | 조회 |
| `getCurrentEvEfficiency` | 조회 |
| `getEvBatteryStateOfCharge` | 조회 |
| `getEvChargeCurrentDrawLimit` | 조회 |
| `getEvChargeSwitchState` | 조회 |
| `getInstantaneousEvEfficiency` | 조회 |
| `getSinceChargeEvEfficiency` | 조회 |
| `registerCumulativeEvEfficiency` | 구독 |
| `registerCurrentEvEfficiency` | 구독 |
| `registerEvBatteryStateOfCharge` | 구독 |
| `registerInstantaneousEvEfficiency` | 구독 |
| `registerSinceChargeEvEfficiency` | 구독 |
| `setEvChargeCurrentDrawLimit` | 제어 |
| `setEvChargePercentLimit` | 제어 |
| `setEvChargePortOpen` | 제어 |
| `setEvChargeSwitch` | 제어 |
| `unregisterCumulativeEvEfficiency` | 구독 해제 |
| `unregisterCurrentEvEfficiency` | 구독 해제 |
| `unregisterEvBatteryStateOfCharge` | 구독 해제 |
| `unregisterInstantaneousEvEfficiency` | 구독 해제 |
| `unregisterSinceChargeEvEfficiency` | 구독 해제 |

### Fuel (20)

[Fuel 공식 메서드 목차](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/Vehicle/vehicle/ai.pleos.playground.vehicle.api/fuel/entry)

| 이름 | 용도 |
|---|---|
| `checkCumulativeFuelEconomyCapabilities` | 지원 확인 |
| `checkCurrentFuelEconomyCapabilities` | 지원 확인 |
| `checkFuelPercentCapabilities` | 지원 확인 |
| `checkInstantaneousFuelEconomyCapabilities` | 지원 확인 |
| `checkSinceChargeFuelEconomyCapabilities` | 지원 확인 |
| `getCumulativeFuelEconomy` | 조회 |
| `getCurrentFuelEconomy` | 조회 |
| `getFuelPercent` | 조회 |
| `getInstantaneousFuelEconomy` | 조회 |
| `getSinceChargeFuelEconomy` | 조회 |
| `registerCumulativeFuelEconomy` | 구독 |
| `registerCurrentFuelEconomy` | 구독 |
| `registerFuelPercent` | 구독 |
| `registerInstantaneousFuelEconomy` | 구독 |
| `registerSinceChargeFuelEconomy` | 구독 |
| `unregisterCumulativeFuelEconomy` | 구독 해제 |
| `unregisterCurrentFuelEconomy` | 구독 해제 |
| `unregisterFuelPercent` | 구독 해제 |
| `unregisterInstantaneousFuelEconomy` | 구독 해제 |
| `unregisterSinceChargeFuelEconomy` | 구독 해제 |

### HVAC (67)

[HVAC 공식 메서드 목차](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/Vehicle/vehicle/ai.pleos.playground.vehicle.api/h-v-a-c/entry)

| 이름 | 용도 |
|---|---|
| `checkHvacAcCapabilities` | 지원 확인 |
| `checkHvacAirCleanerCapabilities` | 지원 확인 |
| `checkHvacAutoCapabilities` | 지원 확인 |
| `checkHvacAutoRecirculationCapabilities` | 지원 확인 |
| `checkHvacDefrosterCapabilities` | 지원 확인 |
| `checkHvacDualCapabilities` | 지원 확인 |
| `checkHvacFanDirectionCapabilities` | 지원 확인 |
| `checkHvacFanSpeedCapabilities` | 지원 확인 |
| `checkHvacMaxAcCapabilities` | 지원 확인 |
| `checkHvacMaxDefrostCapabilities` | 지원 확인 |
| `checkHvacPowerCapabilities` | 지원 확인 |
| `checkHvacRecirculationCapabilities` | 지원 확인 |
| `checkHvacTemperatureCapabilities` | 지원 확인 |
| `checkHvacTemperatureCurrentCapabilities` | 지원 확인 |
| `getHvacAcState` | 조회 |
| `getHvacAirCleanerState` | 조회 |
| `getHvacAutoRecirculationState` | 조회 |
| `getHvacAutoState` | 조회 |
| `getHvacDefrosterState` | 조회 |
| `getHvacDualState` | 조회 |
| `getHvacFanDirection` | 조회 |
| `getHvacFanSpeed` | 조회 |
| `getHvacMaxAcState` | 조회 |
| `getHvacMaxDefrostState` | 조회 |
| `getHvacPowerState` | 조회 |
| `getHvacRecirculationState` | 조회 |
| `getHvacTemperatureCurrent` | 조회 |
| `getHvacTemperature` | 조회 |
| `registerHvacAcState` | 구독 |
| `registerHvacAirCleanerState` | 구독 |
| `registerHvacAutoRecirculationState` | 구독 |
| `registerHvacAutoState` | 구독 |
| `registerHvacDefrosterState` | 구독 |
| `registerHvacDualState` | 구독 |
| `registerHvacFanSpeed` | 구독 |
| `registerHvacMaxAcState` | 구독 |
| `registerHvacMaxDefrostState` | 구독 |
| `registerHvacPowerState` | 구독 |
| `registerHvacRecirculationState` | 구독 |
| `registerHvacTemperatureCurrent` | 구독 |
| `registerHvacTemperature` | 구독 |
| `setHvacAc` | 제어 |
| `setHvacAirCleaner` | 제어 |
| `setHvacAutoRecirculation` | 제어 |
| `setHvacAuto` | 제어 |
| `setHvacDefroster` | 제어 |
| `setHvacDual` | 제어 |
| `setHvacFanDirection` | 제어 |
| `setHvacFanSpeed` | 제어 |
| `setHvacMaxAc` | 제어 |
| `setHvacMaxDefrost` | 제어 |
| `setHvacPower` | 제어 |
| `setHvacRecirculation` | 제어 |
| `setHvacTemperature` | 제어 |
| `unregisterHvacAcState` | 구독 해제 |
| `unregisterHvacAirCleanerState` | 구독 해제 |
| `unregisterHvacAutoRecirculationState` | 구독 해제 |
| `unregisterHvacAutoState` | 구독 해제 |
| `unregisterHvacDefrosterState` | 구독 해제 |
| `unregisterHvacDualState` | 구독 해제 |
| `unregisterHvacFanSpeed` | 구독 해제 |
| `unregisterHvacMaxAcState` | 구독 해제 |
| `unregisterHvacMaxDefrostState` | 구독 해제 |
| `unregisterHvacPowerState` | 구독 해제 |
| `unregisterHvacRecirculationState` | 구독 해제 |
| `unregisterHvacTemperatureCurrent` | 구독 해제 |
| `unregisterHvacTemperature` | 구독 해제 |

### Light (71)

[Light 공식 메서드 목차](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/Vehicle/vehicle/ai.pleos.playground.vehicle.api/light/entry)

| 이름 | 용도 |
|---|---|
| `checkAmbientColorAutoByDriveModeEnabledCapabilities` | 지원 확인 |
| `checkAmbientLightBrightnessCapabilities` | 지원 확인 |
| `checkAmbientLightBrightnessColorCapabilities` | 지원 확인 |
| `checkAmbientLightStateCapabilities` | 지원 확인 |
| `checkAmbientLightSwitchCapabilities` | 지원 확인 |
| `checkCabinLightStateCapabilities` | 지원 확인 |
| `checkCabinLightSwitchCapabilities` | 지원 확인 |
| `checkFrontFogLightStateCapabilities` | 지원 확인 |
| `checkFrontFogLightSwitchCapabilities` | 지원 확인 |
| `checkHighBeamLightStateCapabilities` | 지원 확인 |
| `checkHighBeamLightSwitchCapabilities` | 지원 확인 |
| `checkLowBeamLightStateCapabilities` | 지원 확인 |
| `checkLowBeamLightSwitchCapabilities` | 지원 확인 |
| `checkReadingLightStateCapabilities` | 지원 확인 |
| `checkReadingLightSwitchCapabilities` | 지원 확인 |
| `checkRearFogLightStateCapabilities` | 지원 확인 |
| `checkRearFogLightSwitchCapabilities` | 지원 확인 |
| `checkTailLampLightStateCapabilities` | 지원 확인 |
| `checkTailLampLightSwitchCapabilities` | 지원 확인 |
| `getAmbientColorAutoByDriveModeEnabled` | 조회 |
| `getAmbientLightBrightnessColor` | 조회 |
| `getAmbientLightBrightness` | 조회 |
| `getAmbientLightState` | 조회 |
| `getAmbientLightSwitch` | 조회 |
| `getCabinLightSwitch` | 조회 |
| `getCurrentCabinLightState` | 조회 |
| `getCurrentFrontFogLightState` | 조회 |
| `getCurrentHighBeamLightState` | 조회 |
| `getCurrentLowBeamLightState` | 조회 |
| `getCurrentReadingLightState` | 조회 |
| `getCurrentRearFogLightState` | 조회 |
| `getCurrentTailLampLightState` | 조회 |
| `getFrontFogLightSwitch` | 조회 |
| `getHighBeamLightSwitch` | 조회 |
| `getLowBeamLightSwitch` | 조회 |
| `getReadingLightSwitch` | 조회 |
| `getRearFogLightSwitch` | 조회 |
| `getTailLampLightSwitch` | 조회 |
| `registerAmbientColorAutoByDriveModeEnabled` | 구독 |
| `registerAmbientLightBrightnessColorListener` | 구독 |
| `registerAmbientLightBrightnessListener` | 구독 |
| `registerAmbientLightStateListener` | 구독 |
| `registerCabinLightState` | 구독 |
| `registerFrontFogLightState` | 구독 |
| `registerHighBeamLightState` | 구독 |
| `registerLowBeamLightState` | 구독 |
| `registerReadingLightState` | 구독 |
| `registerRearFogLightState` | 구독 |
| `registerTailLampLightState` | 구독 |
| `setAmbientColorAutoByDriveModeEnabled` | 제어 |
| `setAmbientLightBrightnessColor` | 제어 |
| `setAmbientLightBrightness` | 제어 |
| `setAmbientLightSwitch` | 제어 |
| `setCabinLightSwitch` | 제어 |
| `setFrontFogLightSwitch` | 제어 |
| `setHighBeamLightSwitch` | 제어 |
| `setLowBeamLightSwitch` | 제어 |
| `setReadingLightSwitch` | 제어 |
| `setRearFogLightSwitch` | 제어 |
| `setTailLampLightSwitch` | 제어 |
| `unregisterAmbientColorAutoByDriveModeEnabled` | 구독 해제 |
| `unregisterAmbientLightBrightnessColorListener` | 구독 해제 |
| `unregisterAmbientLightBrightnessListener` | 구독 해제 |
| `unregisterAmbientLightStateListener` | 구독 해제 |
| `unregisterCabinLightState` | 구독 해제 |
| `unregisterFrontFogLightState` | 구독 해제 |
| `unregisterHighBeamLightState` | 구독 해제 |
| `unregisterLowBeamLightState` | 구독 해제 |
| `unregisterReadingLightState` | 구독 해제 |
| `unregisterRearFogLightState` | 구독 해제 |
| `unregisterTailLampLightState` | 구독 해제 |

### Odometer (35)

[Odometer 공식 메서드 목차](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/Vehicle/vehicle/ai.pleos.playground.vehicle.api/odometer/entry)

| 이름 | 용도 |
|---|---|
| `checkCurrentDistanceDrivenCapabilities` | 지원 확인 |
| `checkTripCumulativeDrivingDistanceCapabilities` | 지원 확인 |
| `checkTripCumulativeDrivingTimeCapabilities` | 지원 확인 |
| `checkTripCurrentDrivingDistanceCapabilities` | 지원 확인 |
| `checkTripCurrentDrivingTimeCapabilities` | 지원 확인 |
| `checkTripDrivingDistanceCapabilities` | 지원 확인 |
| `checkTripDrivingTimeCapabilities` | 지원 확인 |
| `checkTripInstantaneousDrivingDistanceCapabilities` | 지원 확인 |
| `checkTripSinceRefillDrivingDistanceCapabilities` | 지원 확인 |
| `checkTripSinceRefillDrivingTimeCapabilities` | 지원 확인 |
| `getCurrentDistanceDriven` | 조회 |
| `getTripCumulativeDrivingDistance` | 조회 |
| `getTripCumulativeDrivingTime` | 조회 |
| `getTripCurrentDrivingDistance` | 조회 |
| `getTripCurrentDrivingTime` | 조회 |
| `getTripInstantaneousDrivingDistance` | 조회 |
| `getTripSinceRefillDrivingDistance` | 조회 |
| `getTripSinceRefillDrivingTime` | 조회 |
| `registerDistanceDriven` | 구독 |
| `registerTripCumulativeDrivingDistance` | 구독 |
| `registerTripCumulativeDrivingTime` | 구독 |
| `registerTripCurrentDrivingDistance` | 구독 |
| `registerTripCurrentDrivingTime` | 구독 |
| `registerTripInstantaneousDrivingDistance` | 구독 |
| `registerTripSinceRefillDrivingDistance` | 구독 |
| `registerTripSinceRefillDrivingTime` | 구독 |
| `setRangeRemainingDistance` | 제어 |
| `unregisterDistanceDriven` | 구독 해제 |
| `unregisterTripCumulativeDrivingDistance` | 구독 해제 |
| `unregisterTripCumulativeDrivingTime` | 구독 해제 |
| `unregisterTripCurrentDrivingDistance` | 구독 해제 |
| `unregisterTripCurrentDrivingTime` | 구독 해제 |
| `unregisterTripInstantaneousDrivingDistance` | 구독 해제 |
| `unregisterTripSinceRefillDrivingDistance` | 구독 해제 |
| `unregisterTripSinceRefillDrivingTime` | 구독 해제 |

### Safety (37)

[Safety 공식 메서드 목차](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/Vehicle/vehicle/ai.pleos.playground.vehicle.api/safety/entry)

| 이름 | 용도 |
|---|---|
| `checkAirbagCapabilities` | 지원 확인 |
| `checkAirbagDeployedCapabilities` | 지원 확인 |
| `checkBrakeFluidLevelStateCapabilities` | 지원 확인 |
| `checkEngineOilLevelStateCapabilities` | 지원 확인 |
| `checkLowWasherFluidWarningStateCapabilities` | 지원 확인 |
| `checkPowerDownWarningIndicatorCapabilities` | 지원 확인 |
| `checkSeatBuckledCapabilities` | 지원 확인 |
| `checkSeatNotBuckledWarningCapabilities` | 지원 확인 |
| `checkTelltalesCapabilities` | 지원 확인 |
| `checkTransmissionOilLevelStateCapabilities` | 지원 확인 |
| `getBrakeFluidLevelState` | 조회 |
| `getEngineOilLevelState` | 조회 |
| `getTelltalesInfo` | 조회 |
| `getTransmissionOilLevelState` | 조회 |
| `hasLowWasherFluidWarning` | 조회 |
| `hasPowerDownWarningIndicator` | 조회 |
| `hasSeatAirbagBeenDeployed` | 조회 |
| `hasSeatAirbagEnabled` | 조회 |
| `hasSeatBeltNotBuckledWarning` | 조회 |
| `registerBrakeFluidLevelState` | 구독 |
| `registerEngineOilLevelState` | 구독 |
| `registerLowWasherFluidWaringState` | 구독 |
| `registerPowerDownWarningIndicator` | 구독 |
| `registerSeatAirbagDeployed` | 구독 |
| `registerSeatAirbagEnabled` | 구독 |
| `registerSeatBeltNotBuckledWarning` | 구독 |
| `registerTelltales` | 구독 |
| `registerTransmissionOilLevelState` | 구독 |
| `unregisterBrakeFluidLevelState` | 구독 해제 |
| `unregisterEngineOilLevelState` | 구독 해제 |
| `unregisterLowWasherFluidWaringState` | 구독 해제 |
| `unregisterPowerDownWarningIndicator` | 구독 해제 |
| `unregisterSeatAirbagDeployed` | 구독 해제 |
| `unregisterSeatAirbagEnabled` | 구독 해제 |
| `unregisterSeatBeltNotBuckledWarning` | 구독 해제 |
| `unregisterTelltales` | 구독 해제 |
| `unregisterTransmissionOilLevelState` | 구독 해제 |

### Seat (97)

[Seat 공식 메서드 목차](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/Vehicle/vehicle/ai.pleos.playground.vehicle.api/seat/entry)

| 이름 | 용도 |
|---|---|
| `checkMoveSeatBackrestAngleCapabilities` | 지원 확인 |
| `checkMoveSeatBeltHeightCapabilities` | 지원 확인 |
| `checkMoveSeatDepthCapabilities` | 지원 확인 |
| `checkMoveSeatForeAftCapabilities` | 지원 확인 |
| `checkMoveSeatHeadrestAngleCapabilities` | 지원 확인 |
| `checkMoveSeatHeadrestForeAftCapabilities` | 지원 확인 |
| `checkMoveSeatHeadrestHeightCapabilities` | 지원 확인 |
| `checkMoveSeatHeightCapabilities` | 지원 확인 |
| `checkMoveSeatLumbarForeAftCapabilities` | 지원 확인 |
| `checkMoveSeatLumbarSideSupportCapabilities` | 지원 확인 |
| `checkMoveSeatTiltCapabilities` | 지원 확인 |
| `checkSeatBackrestAngleCapabilities` | 지원 확인 |
| `checkSeatBackrestAnglePositionCapabilities` | 지원 확인 |
| `checkSeatBeltBuckledCapabilities` | 지원 확인 |
| `checkSeatBeltHeightCapabilities` | 지원 확인 |
| `checkSeatBeltHeightPositionCapabilities` | 지원 확인 |
| `checkSeatDepthCapabilities` | 지원 확인 |
| `checkSeatDepthPositionCapabilities` | 지원 확인 |
| `checkSeatForeAftCapabilities` | 지원 확인 |
| `checkSeatForeAftPositionCapabilities` | 지원 확인 |
| `checkSeatHeadrestAngleCapabilities` | 지원 확인 |
| `checkSeatHeadrestAnglePositionCapabilities` | 지원 확인 |
| `checkSeatHeadrestForeAftCapabilities` | 지원 확인 |
| `checkSeatHeadrestForeAftPositionCapabilities` | 지원 확인 |
| `checkSeatHeadrestHeightCapabilities` | 지원 확인 |
| `checkSeatHeadrestHeightPositionCapabilities` | 지원 확인 |
| `checkSeatHeightCapabilities` | 지원 확인 |
| `checkSeatHeightPositionCapabilities` | 지원 확인 |
| `checkSeatLumbarForeAftCapabilities` | 지원 확인 |
| `checkSeatLumbarForeAftPositionCapabilities` | 지원 확인 |
| `checkSeatLumbarSideSupportCapabilities` | 지원 확인 |
| `checkSeatLumbarSideSupportPositionCapabilities` | 지원 확인 |
| `checkSeatMemoryCapabilities` | 지원 확인 |
| `checkSeatOccupancyCapabilities` | 지원 확인 |
| `checkSeatTemperatureCapabilities` | 지원 확인 |
| `checkSeatTiltCapabilities` | 지원 확인 |
| `checkSeatTiltPositionCapabilities` | 지원 확인 |
| `checkSeatVentilationCapabilities` | 지원 확인 |
| `getCurrentSeatBackrestAnglePosition` | 조회 |
| `getCurrentSeatBeltBuckledState` | 조회 |
| `getCurrentSeatBeltHeightPosition` | 조회 |
| `getCurrentSeatDepthPosition` | 조회 |
| `getCurrentSeatForeAftPosition` | 조회 |
| `getCurrentSeatHeadrestAnglePosition` | 조회 |
| `getCurrentSeatHeadrestForeAftPosition` | 조회 |
| `getCurrentSeatHeadrestHeightAftPosition` | 조회 |
| `getCurrentSeatHeightPosition` | 조회 |
| `getCurrentSeatLumbarForeAftPosition` | 조회 |
| `getCurrentSeatLumbarSideSupportPosition` | 조회 |
| `getCurrentSeatOccupancy` | 조회 |
| `getCurrentSeatTiltPosition` | 조회 |
| `getHvacSeatTemperature` | 조회 |
| `getHvacSeatVentilationState` | 조회 |
| `moveSeatBackrestAngle` | 제어 |
| `moveSeatBeltHeight` | 제어 |
| `moveSeatDepth` | 제어 |
| `moveSeatForeAft` | 제어 |
| `moveSeatHeadrestAngle` | 제어 |
| `moveSeatHeadrestForeAft` | 제어 |
| `moveSeatHeadrestHeight` | 제어 |
| `moveSeatHeight` | 제어 |
| `moveSeatLumbarForeAft` | 제어 |
| `moveSeatLumbarSideSupport` | 제어 |
| `moveSeatTilt` | 제어 |
| `registerHvacSeatTemperature` | 구독 |
| `registerHvacSeatVentilation` | 구독 |
| `registerSeatBackrestAnglePosition` | 구독 |
| `registerSeatBeltBuckledState` | 구독 |
| `registerSeatBeltHeightPosition` | 구독 |
| `registerSeatDepthPosition` | 구독 |
| `registerSeatForeAftPosition` | 구독 |
| `registerSeatHeadrestAnglePosition` | 구독 |
| `registerSeatHeadrestForeAftPosition` | 구독 |
| `registerSeatHeadrestHeightAftPosition` | 구독 |
| `registerSeatHeightPosition` | 구독 |
| `registerSeatLumbarForeAftPosition` | 구독 |
| `registerSeatLumbarSideSupportPosition` | 구독 |
| `registerSeatOccupancy` | 구독 |
| `registerSeatTiltPosition` | 구독 |
| `selectSeatMemory` | 제어 |
| `setHvacSeatTemperature` | 제어 |
| `setHvacSeatVentilation` | 제어 |
| `unregisterHvacSeatTemperature` | 구독 해제 |
| `unregisterHvacSeatVentilation` | 구독 해제 |
| `unregisterSeatBackrestAnglePosition` | 구독 해제 |
| `unregisterSeatBeltBuckledState` | 구독 해제 |
| `unregisterSeatBeltHeightPosition` | 구독 해제 |
| `unregisterSeatDepthPosition` | 구독 해제 |
| `unregisterSeatForeAftPosition` | 구독 해제 |
| `unregisterSeatHeadrestAnglePosition` | 구독 해제 |
| `unregisterSeatHeadrestForeAftPosition` | 구독 해제 |
| `unregisterSeatHeadrestHeightAftPosition` | 구독 해제 |
| `unregisterSeatHeightPosition` | 구독 해제 |
| `unregisterSeatLumbarForeAftPosition` | 구독 해제 |
| `unregisterSeatLumbarSideSupportPosition` | 구독 해제 |
| `unregisterSeatOccupancy` | 구독 해제 |
| `unregisterSeatTiltPosition` | 구독 해제 |

### SideMirror (5)

[SideMirror 공식 메서드 목차](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/Vehicle/vehicle/ai.pleos.playground.vehicle.api/side-mirror/entry)

| 이름 | 용도 |
|---|---|
| `checkHvacSideMirrorHeatCapabilities` | 지원 확인 |
| `getHvacSideMirrorHeatState` | 조회 |
| `registerHvacSideMirrorHeatState` | 구독 |
| `setHvacSideMirrorHeat` | 제어 |
| `unregisterHvacSideMirrorHeatState` | 구독 해제 |

### SteeringWheel (9)

[SteeringWheel 공식 메서드 목차](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/Vehicle/vehicle/ai.pleos.playground.vehicle.api/steering-wheel/entry)

| 이름 | 용도 |
|---|---|
| `checkHvacSteeringWheelHeatCapabilities` | 지원 확인 |
| `checkSteeringWheelAngleCapabilities` | 지원 확인 |
| `getCurrentSteeringWheelAngle` | 조회 |
| `getHvacSteeringWheelHeatState` | 조회 |
| `registerHvacSteeringWheelHeatState` | 구독 |
| `registerSteeringWheelAngle` | 구독 |
| `setHvacSteeringWheelHeat` | 제어 |
| `unregisterHvacSteeringWheelHeatState` | 구독 해제 |
| `unregisterSteeringWheelAngle` | 구독 해제 |

### Tire (3)

[Tire 공식 메서드 목차](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/Vehicle/vehicle/ai.pleos.playground.vehicle.api/tire/entry)

| 이름 | 용도 |
|---|---|
| `checkLowTirePressureCapabilities` | 지원 확인 |
| `checkWheelAreaCapabilities` | 지원 확인 |
| `getLowTirePressure` | 조회 |

### Toll (5)

[Toll 공식 메서드 목차](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/Vehicle/vehicle/ai.pleos.playground.vehicle.api/toll/entry)

| 이름 | 용도 |
|---|---|
| `checkEtcsVoiceGuidanceVolumeCapabilities` | 지원 확인 |
| `getCurrentEtcsVoiceGuidanceVolume` | 조회 |
| `registerEtcsVoiceGuidanceVolume` | 구독 |
| `setEtcsVoiceGuidanceVolume` | 제어 |
| `unregisterEtcsVoiceGuidanceVolume` | 구독 해제 |

### TurnSignal (4)

[TurnSignal 공식 메서드 목차](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/Vehicle/vehicle/ai.pleos.playground.vehicle.api/turn-signal/entry)

| 이름 | 용도 |
|---|---|
| `checkTurnSignalStateCapabilities` | 지원 확인 |
| `getCurrentTurnSignalState` | 조회 |
| `registerTurnSignalState` | 구독 |
| `unregisterTurnSignalState` | 구독 해제 |

### Window (29)

[Window 공식 메서드 목차](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/Vehicle/vehicle/ai.pleos.playground.vehicle.api/window/entry)

| 이름 | 용도 |
|---|---|
| `checkMoveWindowBlindCapabilities` | 지원 확인 |
| `checkSmartGlassLevelCapabilities` | 지원 확인 |
| `checkSmartGlassStateCapabilities` | 지원 확인 |
| `checkSmartGlassZoneStateCapabilities` | 지원 확인 |
| `checkWindowBlindPositionCapabilities` | 지원 확인 |
| `checkWindowLockCapabilities` | 지원 확인 |
| `checkWindowPositionCapabilities` | 지원 확인 |
| `getCurrentSmartGlassLevel` | 조회 |
| `getCurrentSmartGlassState` | 조회 |
| `getCurrentWindowBlindPosition` | 조회 |
| `getCurrentWindowLockState` | 조회 |
| `getCurrentWindowPosition` | 조회 |
| `getSmartGlassConfig` | 조회 |
| `moveWindowBlind` | 제어 |
| `registerSmartGlassLevel` | 구독 |
| `registerSmartGlassState` | 구독 |
| `registerWindowBlindPosition` | 구독 |
| `registerWindowLockState` | 구독 |
| `registerWindowPosition` | 구독 |
| `setSmartGlassLevel` | 제어 |
| `setSmartGlassState` | 제어 |
| `setSmartGlassZoneState` | 제어 |
| `setWindowLock` | 제어 |
| `setWindowPosition` | 제어 |
| `unregisterSmartGlassLevel` | 구독 해제 |
| `unregisterSmartGlassState` | 구독 해제 |
| `unregisterWindowBlindPosition` | 구독 해제 |
| `unregisterWindowLockState` | 구독 해제 |
| `unregisterWindowPosition` | 구독 해제 |

### Wiper (7)

[Wiper 공식 메서드 목차](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/Vehicle/vehicle/ai.pleos.playground.vehicle.api/wiper/entry)

| 이름 | 용도 |
|---|---|
| `checkWiperStateCapabilities` | 지원 확인 |
| `checkWiperSwitchCapabilities` | 지원 확인 |
| `getCurrentWiperState` | 조회 |
| `getCurrentWiperSwitch` | 조회 |
| `registerWiperState` | 구독 |
| `setWiperSwitch` | 제어 |
| `unregisterWiperState` | 구독 해제 |

### Vehicle (22)

[Vehicle 공식 메서드 목차](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/Vehicle/vehicle/ai.pleos.playground.vehicle/vehicle/entry)

| 이름 | 용도 |
|---|---|
| `Constructor` | 초기화·수명주기 |
| `getBrake` | 도메인 획득 |
| `getCarInfo` | 도메인 획득 |
| `getDisplay` | 도메인 획득 |
| `getDoor` | 도메인 획득 |
| `getDrivingMode` | 도메인 획득 |
| `getEvBattery` | 도메인 획득 |
| `getFuel` | 도메인 획득 |
| `getHVAC` | 도메인 획득 |
| `getLight` | 도메인 획득 |
| `getOdometer` | 도메인 획득 |
| `getSafety` | 도메인 획득 |
| `getSeat` | 도메인 획득 |
| `getSideMirror` | 도메인 획득 |
| `getSteeringWheel` | 도메인 획득 |
| `getTire` | 도메인 획득 |
| `getToll` | 도메인 획득 |
| `getTurnSignal` | 도메인 획득 |
| `getWindow` | 도메인 획득 |
| `getWiper` | 도메인 획득 |
| `initialize` | 초기화·수명주기 |
| `release` | 초기화·수명주기 |

### Vehicle 데이터 모델·상수·리스너 타입

- **api.model.area** · `Area`, `DoorArea`, `MirrorArea`, `SeatArea`, `TurnSignalArea`, `WheelArea`, `WindowArea`. [타입 목록](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/Vehicle/vehicle/ai.pleos.playground.vehicle.api.model.area/entry)
- **api.model.capability** · `AccessType`, `AreaBounds`, `CapabilityConfig`, `HvacTemperatureConfigArray`, `SmartGlassConfig`. [타입 목록](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/Vehicle/vehicle/ai.pleos.playground.vehicle.api.model.capability/entry)
- **api.model.common** · `TripStatistics`. [타입 목록](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/Vehicle/vehicle/ai.pleos.playground.vehicle.api.model.common/entry)
- **api.model.telltale** · `TelltaleData`, `Telltales`. [타입 목록](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/Vehicle/vehicle/ai.pleos.playground.vehicle.api.model.telltale/entry)
- **callback.exception** · `VehicleException`. [타입 목록](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/Vehicle/vehicle/ai.pleos.playground.vehicle.callback.exception/entry)
- **constant** · `ErrorCode`, `PleosPermission`. [타입 목록](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/Vehicle/vehicle/ai.pleos.playground.vehicle.constant/entry)
- **constant.area** · `AreaValue`, `DoorValue`, `MirrorValue`, `SeatValue`, `TurnSignalValue`, `WheelValue`, `WindowValue`. [타입 목록](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/Vehicle/vehicle/ai.pleos.playground.vehicle.constant.area/entry)
- **constant.control** · `CruiseControl`, `DrivingModeType`, `EvChargeState`, `EvConnectorType`, `EvRegenerativeBrakingState`, `FanDirectionType`, `FuelType`, `GsrComplianceType`, `LightState`, `LightSwitch`, `MoveControl`, `OilLevelState`, `PortLocationType`, `SmartGlassZoneCommand`, `SteeringControl`, `TripStatisticType`, `WiperState`, `WiperSwitch`. [타입 목록](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/Vehicle/vehicle/ai.pleos.playground.vehicle.constant.control/entry)
- **constant.telltale** · `TelltaleColor`, `TelltaleState`, `TelltaleType`. [타입 목록](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/Vehicle/vehicle/ai.pleos.playground.vehicle.constant.telltale/entry)
- **constant.unit** · `DistanceDisplayUnit`, `EvBatteryDisplayUnit`, `SpeedDisplayUnit`, `TemperatureUnit`. [타입 목록](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/Vehicle/vehicle/ai.pleos.playground.vehicle.constant.unit/entry)
- **listener** · `AmbientColorAutoByDriveModeEnabledListener`, `AmbientLightBrightnessColorListener`, `AmbientLightBrightnessListener`, `BrakePedalStatusListener`, `CruiseControlStateListener`, `CruiseControlTargetSpeedListener`, `DistanceDrivenListener`, `DoorLockStateListener`, `DoorPositionListener`, `DrivingModeStateListener`, `DrivingTimeListener`, `EtcsVoiceGuidanceVolumeListener`, `EvBatteryEfficiencyListener`, `EvBatteryStateOfChargeListener`, `FuelEconomyListener`, `FuelPercentListener`, `GloveBoxLockStateListener`, `HvacAcStateListener`, `HvacAirCleanerStateListener`, `HvacAutoStateListener`, `HvacDefrosterStateListener`, `HvacDualStateListener`, `HvacFanSpeedListener`, `HvacMaxAcStateListener`, `HvacMaxDefrostStateListener`, `HvacPowerStateListener`, `HvacRecirculationStateListener`, `HvacSeatTemperatureListener`, `HvacSeatVentilationListener`, `HvacSideMirrorHeatStateListener`, `HvacSteeringWheelHeatStateListener`, `HvacTemperatureListener`, `HvacTemperatureValueListener`, `LightStateListener`, `LowWasherFluidWaringListener`, `OilLevelStateListener`, `PowerDownWarningIndicatorListener`, `SeatAirbagDeployedListener`, `SeatAirbagEnabledListener`, `SeatBackrestAnglePositionListener`, `SeatBeltBuckledStateListener`, `SeatBeltHeightPositionListener`, `SeatBeltNotBuckledWarningListener`, `SeatDepthPositionListener`, `SeatForeAftPositionListener`, `SeatHeadrestAnglePositionListener`, `SeatHeadrestForeAftPositionListener`, `SeatHeadrestHeightAftPositionListener`, `SeatHeightPositionListener`, `SeatLumbarForeAftPositionListener`, `SeatLumbarSideSupportPositionListener`, `SeatOccupancyListener`, `SeatTiltPositionListener`, `SmartGlassLevelListener`, `SmartGlassStateListener`, `SteeringWheelAngleListener`, `TelltaleInfoListener`, `TemperatureDisplayUnitListener`, `TripDrivingDistanceListener`, `TripDrivingTimeListener`, `TripEvEfficiencyListener`, `TripFuelEconomyListener`, `TurnSignalStateListener`, `VehicleListener`, `WindowLockStateListener`, `WindowPositionListener`, `WiperStateListener`. [타입 목록](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/Vehicle/vehicle/ai.pleos.playground.vehicle.listener/entry)

## NaviHelper 3.0.5

기본 내비게이션의 목적지·경유지·경로 요청, 경로 옵션, 장소·내비 정보와 이벤트를 제공합니다. `onCurrentRoadSpeedLimit()`는 도로 제한속도 이벤트입니다. 실제 차량 속도는 AAOS `PERF_VEHICLE_SPEED`를 별도 확인하세요. 내비게이션 구현과 안내 상태에 따라 수신 이벤트가 달라집니다. [NaviHelper 개요](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/NaviHelper/intro) · [권한](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/NaviHelper/declaring-permissions)

| 이름 | 권한 (접두사 `pleos.car.permission.`) |
|---|---|
| `Constructor` | 수명주기·리스너 |
| `addListener` | 수명주기·리스너 |
| `addWaypoint` | NAVI_ROUTE_SEARCH |
| `cancelRoute` | NAVI_ROUTE_SEARCH |
| `changeRouteOption` | NAVI_ROUTE_SEARCH |
| `getBookmarkInfo` | NAVI_ROUTE |
| `getChargerOperatorInfo` | NAVI_ROUTE |
| `getCurrentLocationInfo` | NAVI_ROUTE |
| `getDestinationInfo` | NAVI_ROUTE |
| `getRecentDestinationInfo` | NAVI_ROUTE |
| `getRouteStateInfo` | NAVI_ROUTE |
| `getTBTInfo` | NAVI_ROUTE |
| `getWaypointInfo` | NAVI_ROUTE |
| `initialize` | 수명주기·리스너 |
| `release` | 수명주기·리스너 |
| `removeListener` | 수명주기·리스너 |
| `removeWaypoint` | NAVI_ROUTE_SEARCH |
| `requestNavigationScreen` | NAVI_CUSTOM_MAP |
| `requestReRoute` | NAVI_ROUTE_SEARCH |
| `requestRouteWithWaypoints` | NAVI_ROUTE_SEARCH |
| `requestRoute` | NAVI_ROUTE_SEARCH |
| `requestTrip` | NAVI_ROUTE |

[클래스 레퍼런스](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/NaviHelper/navi-helper/ai.pleos.playground.navi.helper/navi-helper/entry)

### 내비게이션 이벤트

| 분류 | 가이드에 열거된 콜백 |
|---|---|
| 경로 탐색 | `onRouteStarted()`, `onRoutingCompleted()`, `onRouteCancelled()`, `onReRouteEnded()`, `onRouteOptionChanged()` |
| 목적지와 경유지 | `onDestinationChanged()`, `onDestinationArrived()`, `onWaypointChanged()`, `onWayPointArrived()` |
| 정보 조회 | `onBookmarkInfo()`, `onBookMarkChanged()`, `onRecentDestinationInfo()`, `onCurrentLocationInfo()`, `onDestinationInfo()`, `onWayPointInfo()`, `onRouteStateInfo()`, `onTBTInfo()`, `onChargerOperatorInfo()`, `onTripInfo()`, `onNavigationStatus()`, `onDrivingInfo()`, `onCurrentRoadSpeedLimit()`, `onCameraAlert()`, `onCautionPointInfo()` |
| 오류 | `onError()` |

[이벤트 리스너 가이드](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/NaviHelper/event-listeners)

### 내비게이션 데이터·상수 타입

- `BookmarkInfo`, `CameraAlert`, `CautionPoint`, `ChargerOperator`, `ChargingPlan`, `CurrentLocationInfo`, `DestinationArrivedInfo`, `DestinationInfo`, `DrivingInfo`, `DrivingState`, `NavigationScreenRequest`, `RecentDestinationInfo`, `RequestWaypointInfo`, `RouteInfo`, `RouteOverviewShowInfo`, `RoutePointInfo`, `RouteStartInfo`, `RouteStateInfo`, `RouteWithWaypointsRequest`, `TBTInfo`, `TrafficCongestionInfo`, `TrafficCongestionSummary`, `TrafficEventInfo`, `TrafficInfo`, `TrafficStatus`, `TripInfo`, `TripRequest`, `TripSummary`, `WaypointArrivedInfo`, `WaypointChangedInfo`, `WaypointInfo`. [공식 타입 목록](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/NaviHelper/navi-helper/ai.pleos.playground.navi.data/entry)
- `BookmarkType`, `CameraType`, `CautionPointType`, `NaviErrorCode`, `NavigationStatus`, `NaviMode`, `RouteOption`, `RoutePointPoiType`, `RoutePointSettingType`, `RoutePointType`, `TrafficCongestionType`, `TrafficEventType`, `TurnType`, `WaypointCmdType`, `WaypointIndex`. [공식 타입 목록](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/NaviHelper/navi-helper/ai.pleos.playground.navi.constants/entry)
- `NaviHelperEventListener`. [공식 타입 목록](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/NaviHelper/navi-helper/ai.pleos.playground.navi.helper.listener/entry)

## TextToSpeech 3.3.1

`pleos.car.permission.TTS_SERVICE`. `ON_DEVICE`는 앱 등록 없이 사용하는 모드로 문서화되어 있습니다. `SERVER` 및 기본값 `HYBRID`는 앱 등록과 서버 연결을 사용합니다. `TextToSpeech.version`도 릴리스 노트에 공개되어 있습니다. [사용 모드](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/TextToSpeech/intro) · [TextToSpeech 권한](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/TextToSpeech/declaring-permissions)

| 이름 | 구분 |
|---|---|
| `Constructor` | 생성자 |
| `addEventListener` | 공개 메서드 |
| `initialize` | 공개 메서드 |
| `registerApp` | 공개 메서드 |
| `release` | 공개 메서드 |
| `removeEventListener` | 공개 메서드 |
| `setAudioAttributes` | 공개 메서드 |
| `setAudioZoneId` | 공개 메서드 |
| `setLocale` | 공개 메서드 |
| `setSpeakerType` | 공개 메서드 |
| `speak` | 공개 메서드 |
| `stop` | 공개 메서드 |

[클래스 레퍼런스](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/TextToSpeech/text-to-speech/ai.pleos.playground.tts/text-to-speech/entry)

- `ErrorType`, `Mode`. [공식 타입 목록](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/TextToSpeech/text-to-speech/ai.pleos.playground.tts.constant/entry)
- `EventListener`, `OnInitializeListener`, `OnServerConnectionListener`. [공식 타입 목록](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/TextToSpeech/text-to-speech/ai.pleos.playground.tts.listener/entry)

## SpeechToText 3.3.1

`pleos.car.permission.STT_SERVICE`. 음성 입력을 텍스트로 반환합니다. 문서화된 `ON_DEVICE`, `SERVER`, `HYBRID` 모드가 있고, 서버 사용 시 앱 등록이 필요합니다. `SpeechToText.version`과 `InferenceSource`가 릴리스 노트에 명시돼 있습니다. [사용 모드](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/SpeechToText/intro) · [SpeechToText 권한](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/SpeechToText/declaring-permissions)

| 이름 | 구분 |
|---|---|
| `Constructor` | 생성자 |
| `addListener` | 공개 메서드 |
| `completeAudioSend` | 공개 메서드 |
| `initialize` | 공개 메서드 |
| `registerApp` | 공개 메서드 |
| `release` | 공개 메서드 |
| `removeListener` | 공개 메서드 |
| `request` | 공개 메서드 |
| `sendAudio` | 공개 메서드 |
| `setLocale` | 공개 메서드 |
| `stop` | 공개 메서드 |

[클래스 레퍼런스](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/SpeechToText/speech-to-text/ai.pleos.playground.stt/speech-to-text/entry)

- `ErrorType`, `Mode`. [공식 타입 목록](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/SpeechToText/speech-to-text/ai.pleos.playground.stt.constant/entry)
- `InferenceSource`. [공식 타입 목록](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/SpeechToText/speech-to-text/ai.pleos.playground.stt.data/entry)
- `OnInitializeListener`, `OnServerConnectionListener`, `ResultListener`. [공식 타입 목록](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/SpeechToText/speech-to-text/ai.pleos.playground.stt.listener/entry)

## FusedLocation 1.1.3

`LocationData`에는 위도·경도·고도·진행 방향·신뢰도·타임스탬프가 포함됩니다. 문서에는 마지막 위치, 갱신 구독, 근접 알림이 있습니다. `pleos.car.permission.FUSED_LOCATION`은 위험 권한으로 문서화되어 있습니다. `isSupported()`, 권한, 차량 위치 설정에 따라 결과가 달라지며 콜백 값은 `null`일 수 있습니다. [위치 SDK 개요](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/FusedLocation/intro) · [위치 권한](https://document.pleos.ai/en/docs/pleos-only/connect-sdk-pleos/FusedLocation/declaring-permissions)

| 이름 | 구분 |
|---|---|
| `Constructor` | 생성자 |
| `addProximityAlert` | 공개 메서드 |
| `getLastKnownLocation` | 공개 메서드 |
| `initialize` | 공개 메서드 |
| `isSupported` | 공개 메서드 |
| `registerFusedLocationCallback` | 공개 메서드 |
| `release` | 공개 메서드 |
| `removeProximityAlert` | 공개 메서드 |
| `showLocationAccessBlockedPopup` | 공개 메서드 |
| `unregisterFusedLocationCallback` | 공개 메서드 |

[클래스 레퍼런스](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/FusedLocation/fused-location/ai.pleos.playground.location.fused/fused-location/entry)

- `FusedLocationListener`, `ProximityAlertListener`. [공식 타입 목록](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/FusedLocation/fused-location/ai.pleos.playground.location.fused.listener/entry)
- `LocationData`, `ProximityAlertEvent`, `ProximityAlertRequest`, `ProximityTransition`. [공식 타입 목록](https://document.pleos.ai/docs/pleos-only/connect-sdk-pleos/FusedLocation/fused-location/ai.pleos.playground.location.fused.model/entry)

## AAOS 표준 차량 속성

Google Android Automotive OS 공개 `VehiclePropertyIds` 상수 표 **250개**입니다. 최신 Android API 문서의 후보 목록이며 Pleos Android 14 이미지나 실차에서 개별 지원 여부와 앱 권한을 확인해야 합니다. SDK에 없는 특수 차량 속성은 공식 Pleos 문서에서 기술 지원 검토를 요청하도록 안내합니다. [AAOS 속성 원본](https://developer.android.com/reference/android/car/VehiclePropertyIds) · [Pleos 호환성 및 가용성](https://document.pleos.ai/docs/pleos-only/vehicle-app-planning-guide/api-compatibility-availability)

개발 범위에 영향이 큰 예로 실제 차량 속도 `PERF_VEHICLE_SPEED`, 기어 `GEAR_SELECTION`·`CURRENT_GEAR`, 타이어 실측 압력 `TIRE_PRESSURE`, 주행가능거리 `RANGE_REMAINING`, 계기판 밝기 `DISPLAY_BRIGHTNESS`, 주차 브레이크 `PARKING_BRAKE_ON`가 있습니다. 아래 각 링크의 Android 버전과 읽기·쓰기 권한을 먼저 확인하세요.

- [`ABS_ACTIVE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#ABS_ACTIVE)
- [`ACCELERATOR_PEDAL_COMPRESSION_PERCENTAGE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#ACCELERATOR_PEDAL_COMPRESSION_PERCENTAGE)
- [`ADAPTIVE_CRUISE_CONTROL_LEAD_VEHICLE_MEASURED_DISTANCE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#ADAPTIVE_CRUISE_CONTROL_LEAD_VEHICLE_MEASURED_DISTANCE)
- [`ADAPTIVE_CRUISE_CONTROL_TARGET_TIME_GAP`](https://developer.android.com/reference/android/car/VehiclePropertyIds#ADAPTIVE_CRUISE_CONTROL_TARGET_TIME_GAP)
- [`AP_POWER_BOOTUP_REASON`](https://developer.android.com/reference/android/car/VehiclePropertyIds#AP_POWER_BOOTUP_REASON)
- [`AP_POWER_STATE_REPORT`](https://developer.android.com/reference/android/car/VehiclePropertyIds#AP_POWER_STATE_REPORT)
- [`AP_POWER_STATE_REQ`](https://developer.android.com/reference/android/car/VehiclePropertyIds#AP_POWER_STATE_REQ)
- [`AUTOMATIC_EMERGENCY_BRAKING_ENABLED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#AUTOMATIC_EMERGENCY_BRAKING_ENABLED)
- [`AUTOMATIC_EMERGENCY_BRAKING_STATE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#AUTOMATIC_EMERGENCY_BRAKING_STATE)
- [`BLIND_SPOT_WARNING_ENABLED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#BLIND_SPOT_WARNING_ENABLED)
- [`BLIND_SPOT_WARNING_STATE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#BLIND_SPOT_WARNING_STATE)
- [`BRAKE_FLUID_LEVEL_LOW`](https://developer.android.com/reference/android/car/VehiclePropertyIds#BRAKE_FLUID_LEVEL_LOW)
- [`BRAKE_PAD_WEAR_PERCENTAGE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#BRAKE_PAD_WEAR_PERCENTAGE)
- [`BRAKE_PEDAL_COMPRESSION_PERCENTAGE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#BRAKE_PEDAL_COMPRESSION_PERCENTAGE)
- [`CABIN_LIGHTS_STATE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#CABIN_LIGHTS_STATE)
- [`CABIN_LIGHTS_SWITCH`](https://developer.android.com/reference/android/car/VehiclePropertyIds#CABIN_LIGHTS_SWITCH)
- [`CRITICALLY_LOW_TIRE_PRESSURE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#CRITICALLY_LOW_TIRE_PRESSURE)
- [`CROSS_TRAFFIC_MONITORING_ENABLED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#CROSS_TRAFFIC_MONITORING_ENABLED)
- [`CROSS_TRAFFIC_MONITORING_WARNING_STATE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#CROSS_TRAFFIC_MONITORING_WARNING_STATE)
- [`CRUISE_CONTROL_COMMAND`](https://developer.android.com/reference/android/car/VehiclePropertyIds#CRUISE_CONTROL_COMMAND)
- [`CRUISE_CONTROL_ENABLED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#CRUISE_CONTROL_ENABLED)
- [`CRUISE_CONTROL_STATE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#CRUISE_CONTROL_STATE)
- [`CRUISE_CONTROL_TARGET_SPEED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#CRUISE_CONTROL_TARGET_SPEED)
- [`CRUISE_CONTROL_TYPE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#CRUISE_CONTROL_TYPE)
- [`CURRENT_GEAR`](https://developer.android.com/reference/android/car/VehiclePropertyIds#CURRENT_GEAR)
- [`DISPLAY_BRIGHTNESS`](https://developer.android.com/reference/android/car/VehiclePropertyIds#DISPLAY_BRIGHTNESS)
- [`DISTANCE_DISPLAY_UNITS`](https://developer.android.com/reference/android/car/VehiclePropertyIds#DISTANCE_DISPLAY_UNITS)
- [`DOOR_CHILD_LOCK_ENABLED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#DOOR_CHILD_LOCK_ENABLED)
- [`DOOR_LOCK`](https://developer.android.com/reference/android/car/VehiclePropertyIds#DOOR_LOCK)
- [`DOOR_MOVE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#DOOR_MOVE)
- [`DOOR_POS`](https://developer.android.com/reference/android/car/VehiclePropertyIds#DOOR_POS)
- [`DRIVER_DISTRACTION_STATE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#DRIVER_DISTRACTION_STATE)
- [`DRIVER_DISTRACTION_SYSTEM_ENABLED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#DRIVER_DISTRACTION_SYSTEM_ENABLED)
- [`DRIVER_DISTRACTION_WARNING`](https://developer.android.com/reference/android/car/VehiclePropertyIds#DRIVER_DISTRACTION_WARNING)
- [`DRIVER_DISTRACTION_WARNING_ENABLED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#DRIVER_DISTRACTION_WARNING_ENABLED)
- [`DRIVER_DROWSINESS_ATTENTION_STATE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#DRIVER_DROWSINESS_ATTENTION_STATE)
- [`DRIVER_DROWSINESS_ATTENTION_SYSTEM_ENABLED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#DRIVER_DROWSINESS_ATTENTION_SYSTEM_ENABLED)
- [`DRIVER_DROWSINESS_ATTENTION_WARNING`](https://developer.android.com/reference/android/car/VehiclePropertyIds#DRIVER_DROWSINESS_ATTENTION_WARNING)
- [`DRIVER_DROWSINESS_ATTENTION_WARNING_ENABLED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#DRIVER_DROWSINESS_ATTENTION_WARNING_ENABLED)
- [`ELECTRONIC_STABILITY_CONTROL_ENABLED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#ELECTRONIC_STABILITY_CONTROL_ENABLED)
- [`ELECTRONIC_STABILITY_CONTROL_STATE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#ELECTRONIC_STABILITY_CONTROL_STATE)
- [`ELECTRONIC_TOLL_COLLECTION_CARD_STATUS`](https://developer.android.com/reference/android/car/VehiclePropertyIds#ELECTRONIC_TOLL_COLLECTION_CARD_STATUS)
- [`ELECTRONIC_TOLL_COLLECTION_CARD_TYPE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#ELECTRONIC_TOLL_COLLECTION_CARD_TYPE)
- [`EMERGENCY_LANE_KEEP_ASSIST_ENABLED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#EMERGENCY_LANE_KEEP_ASSIST_ENABLED)
- [`EMERGENCY_LANE_KEEP_ASSIST_STATE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#EMERGENCY_LANE_KEEP_ASSIST_STATE)
- [`ENGINE_COOLANT_TEMP`](https://developer.android.com/reference/android/car/VehiclePropertyIds#ENGINE_COOLANT_TEMP)
- [`ENGINE_IDLE_AUTO_STOP_ENABLED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#ENGINE_IDLE_AUTO_STOP_ENABLED)
- [`ENGINE_OIL_LEVEL`](https://developer.android.com/reference/android/car/VehiclePropertyIds#ENGINE_OIL_LEVEL)
- [`ENGINE_OIL_TEMP`](https://developer.android.com/reference/android/car/VehiclePropertyIds#ENGINE_OIL_TEMP)
- [`ENGINE_RPM`](https://developer.android.com/reference/android/car/VehiclePropertyIds#ENGINE_RPM)
- [`ENV_OUTSIDE_TEMPERATURE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#ENV_OUTSIDE_TEMPERATURE)
- [`EPOCH_TIME`](https://developer.android.com/reference/android/car/VehiclePropertyIds#EPOCH_TIME)
- [`EV_BATTERY_AVERAGE_TEMPERATURE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#EV_BATTERY_AVERAGE_TEMPERATURE)
- [`EV_BATTERY_DISPLAY_UNITS`](https://developer.android.com/reference/android/car/VehiclePropertyIds#EV_BATTERY_DISPLAY_UNITS)
- [`EV_BATTERY_INSTANTANEOUS_CHARGE_RATE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#EV_BATTERY_INSTANTANEOUS_CHARGE_RATE)
- [`EV_BATTERY_LEVEL`](https://developer.android.com/reference/android/car/VehiclePropertyIds#EV_BATTERY_LEVEL)
- [`EV_BRAKE_REGENERATION_LEVEL`](https://developer.android.com/reference/android/car/VehiclePropertyIds#EV_BRAKE_REGENERATION_LEVEL)
- [`EV_CHARGE_CURRENT_DRAW_LIMIT`](https://developer.android.com/reference/android/car/VehiclePropertyIds#EV_CHARGE_CURRENT_DRAW_LIMIT)
- [`EV_CHARGE_PERCENT_LIMIT`](https://developer.android.com/reference/android/car/VehiclePropertyIds#EV_CHARGE_PERCENT_LIMIT)
- [`EV_CHARGE_PORT_CONNECTED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#EV_CHARGE_PORT_CONNECTED)
- [`EV_CHARGE_PORT_OPEN`](https://developer.android.com/reference/android/car/VehiclePropertyIds#EV_CHARGE_PORT_OPEN)
- [`EV_CHARGE_STATE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#EV_CHARGE_STATE)
- [`EV_CHARGE_SWITCH`](https://developer.android.com/reference/android/car/VehiclePropertyIds#EV_CHARGE_SWITCH)
- [`EV_CHARGE_TIME_REMAINING`](https://developer.android.com/reference/android/car/VehiclePropertyIds#EV_CHARGE_TIME_REMAINING)
- [`EV_CURRENT_BATTERY_CAPACITY`](https://developer.android.com/reference/android/car/VehiclePropertyIds#EV_CURRENT_BATTERY_CAPACITY)
- [`EV_REGENERATIVE_BRAKING_STATE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#EV_REGENERATIVE_BRAKING_STATE)
- [`EV_STOPPING_MODE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#EV_STOPPING_MODE)
- [`FOG_LIGHTS_STATE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#FOG_LIGHTS_STATE)
- [`FOG_LIGHTS_SWITCH`](https://developer.android.com/reference/android/car/VehiclePropertyIds#FOG_LIGHTS_SWITCH)
- [`FORWARD_COLLISION_WARNING_ENABLED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#FORWARD_COLLISION_WARNING_ENABLED)
- [`FORWARD_COLLISION_WARNING_STATE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#FORWARD_COLLISION_WARNING_STATE)
- [`FRONT_FOG_LIGHTS_STATE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#FRONT_FOG_LIGHTS_STATE)
- [`FRONT_FOG_LIGHTS_SWITCH`](https://developer.android.com/reference/android/car/VehiclePropertyIds#FRONT_FOG_LIGHTS_SWITCH)
- [`FUEL_CONSUMPTION_UNITS_DISTANCE_OVER_VOLUME`](https://developer.android.com/reference/android/car/VehiclePropertyIds#FUEL_CONSUMPTION_UNITS_DISTANCE_OVER_VOLUME)
- [`FUEL_DOOR_OPEN`](https://developer.android.com/reference/android/car/VehiclePropertyIds#FUEL_DOOR_OPEN)
- [`FUEL_LEVEL`](https://developer.android.com/reference/android/car/VehiclePropertyIds#FUEL_LEVEL)
- [`FUEL_LEVEL_LOW`](https://developer.android.com/reference/android/car/VehiclePropertyIds#FUEL_LEVEL_LOW)
- [`FUEL_VOLUME_DISPLAY_UNITS`](https://developer.android.com/reference/android/car/VehiclePropertyIds#FUEL_VOLUME_DISPLAY_UNITS)
- [`GEAR_SELECTION`](https://developer.android.com/reference/android/car/VehiclePropertyIds#GEAR_SELECTION)
- [`GENERAL_SAFETY_REGULATION_COMPLIANCE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#GENERAL_SAFETY_REGULATION_COMPLIANCE)
- [`GLOVE_BOX_DOOR_POS`](https://developer.android.com/reference/android/car/VehiclePropertyIds#GLOVE_BOX_DOOR_POS)
- [`GLOVE_BOX_LOCKED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#GLOVE_BOX_LOCKED)
- [`HANDS_ON_DETECTION_DRIVER_STATE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#HANDS_ON_DETECTION_DRIVER_STATE)
- [`HANDS_ON_DETECTION_ENABLED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#HANDS_ON_DETECTION_ENABLED)
- [`HANDS_ON_DETECTION_WARNING`](https://developer.android.com/reference/android/car/VehiclePropertyIds#HANDS_ON_DETECTION_WARNING)
- [`HAZARD_LIGHTS_STATE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#HAZARD_LIGHTS_STATE)
- [`HAZARD_LIGHTS_SWITCH`](https://developer.android.com/reference/android/car/VehiclePropertyIds#HAZARD_LIGHTS_SWITCH)
- [`HEADLIGHTS_STATE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#HEADLIGHTS_STATE)
- [`HEADLIGHTS_SWITCH`](https://developer.android.com/reference/android/car/VehiclePropertyIds#HEADLIGHTS_SWITCH)
- [`HEAD_UP_DISPLAY_ENABLED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#HEAD_UP_DISPLAY_ENABLED)
- [`HIGH_BEAM_LIGHTS_STATE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#HIGH_BEAM_LIGHTS_STATE)
- [`HIGH_BEAM_LIGHTS_SWITCH`](https://developer.android.com/reference/android/car/VehiclePropertyIds#HIGH_BEAM_LIGHTS_SWITCH)
- [`HVAC_ACTUAL_FAN_SPEED_RPM`](https://developer.android.com/reference/android/car/VehiclePropertyIds#HVAC_ACTUAL_FAN_SPEED_RPM)
- [`HVAC_AC_ON`](https://developer.android.com/reference/android/car/VehiclePropertyIds#HVAC_AC_ON)
- [`HVAC_AUTO_ON`](https://developer.android.com/reference/android/car/VehiclePropertyIds#HVAC_AUTO_ON)
- [`HVAC_AUTO_RECIRC_ON`](https://developer.android.com/reference/android/car/VehiclePropertyIds#HVAC_AUTO_RECIRC_ON)
- [`HVAC_DEFROSTER`](https://developer.android.com/reference/android/car/VehiclePropertyIds#HVAC_DEFROSTER)
- [`HVAC_DUAL_ON`](https://developer.android.com/reference/android/car/VehiclePropertyIds#HVAC_DUAL_ON)
- [`HVAC_ELECTRIC_DEFROSTER_ON`](https://developer.android.com/reference/android/car/VehiclePropertyIds#HVAC_ELECTRIC_DEFROSTER_ON)
- [`HVAC_FAN_DIRECTION`](https://developer.android.com/reference/android/car/VehiclePropertyIds#HVAC_FAN_DIRECTION)
- [`HVAC_FAN_DIRECTION_AVAILABLE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#HVAC_FAN_DIRECTION_AVAILABLE)
- [`HVAC_FAN_SPEED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#HVAC_FAN_SPEED)
- [`HVAC_MAX_AC_ON`](https://developer.android.com/reference/android/car/VehiclePropertyIds#HVAC_MAX_AC_ON)
- [`HVAC_MAX_DEFROST_ON`](https://developer.android.com/reference/android/car/VehiclePropertyIds#HVAC_MAX_DEFROST_ON)
- [`HVAC_POWER_ON`](https://developer.android.com/reference/android/car/VehiclePropertyIds#HVAC_POWER_ON)
- [`HVAC_RECIRC_ON`](https://developer.android.com/reference/android/car/VehiclePropertyIds#HVAC_RECIRC_ON)
- [`HVAC_SEAT_TEMPERATURE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#HVAC_SEAT_TEMPERATURE)
- [`HVAC_SEAT_VENTILATION`](https://developer.android.com/reference/android/car/VehiclePropertyIds#HVAC_SEAT_VENTILATION)
- [`HVAC_SIDE_MIRROR_HEAT`](https://developer.android.com/reference/android/car/VehiclePropertyIds#HVAC_SIDE_MIRROR_HEAT)
- [`HVAC_STEERING_WHEEL_HEAT`](https://developer.android.com/reference/android/car/VehiclePropertyIds#HVAC_STEERING_WHEEL_HEAT)
- [`HVAC_TEMPERATURE_CURRENT`](https://developer.android.com/reference/android/car/VehiclePropertyIds#HVAC_TEMPERATURE_CURRENT)
- [`HVAC_TEMPERATURE_DISPLAY_UNITS`](https://developer.android.com/reference/android/car/VehiclePropertyIds#HVAC_TEMPERATURE_DISPLAY_UNITS)
- [`HVAC_TEMPERATURE_SET`](https://developer.android.com/reference/android/car/VehiclePropertyIds#HVAC_TEMPERATURE_SET)
- [`HVAC_TEMPERATURE_VALUE_SUGGESTION`](https://developer.android.com/reference/android/car/VehiclePropertyIds#HVAC_TEMPERATURE_VALUE_SUGGESTION)
- [`HW_KEY_INPUT`](https://developer.android.com/reference/android/car/VehiclePropertyIds#HW_KEY_INPUT)
- [`IGNITION_STATE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#IGNITION_STATE)
- [`IMPACT_DETECTED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#IMPACT_DETECTED)
- [`INFO_DRIVER_SEAT`](https://developer.android.com/reference/android/car/VehiclePropertyIds#INFO_DRIVER_SEAT)
- [`INFO_EV_BATTERY_CAPACITY`](https://developer.android.com/reference/android/car/VehiclePropertyIds#INFO_EV_BATTERY_CAPACITY)
- [`INFO_EV_CONNECTOR_TYPE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#INFO_EV_CONNECTOR_TYPE)
- [`INFO_EV_PORT_LOCATION`](https://developer.android.com/reference/android/car/VehiclePropertyIds#INFO_EV_PORT_LOCATION)
- [`INFO_EXTERIOR_DIMENSIONS`](https://developer.android.com/reference/android/car/VehiclePropertyIds#INFO_EXTERIOR_DIMENSIONS)
- [`INFO_FUEL_CAPACITY`](https://developer.android.com/reference/android/car/VehiclePropertyIds#INFO_FUEL_CAPACITY)
- [`INFO_FUEL_DOOR_LOCATION`](https://developer.android.com/reference/android/car/VehiclePropertyIds#INFO_FUEL_DOOR_LOCATION)
- [`INFO_FUEL_TYPE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#INFO_FUEL_TYPE)
- [`INFO_MAKE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#INFO_MAKE)
- [`INFO_MODEL`](https://developer.android.com/reference/android/car/VehiclePropertyIds#INFO_MODEL)
- [`INFO_MODEL_TRIM`](https://developer.android.com/reference/android/car/VehiclePropertyIds#INFO_MODEL_TRIM)
- [`INFO_MODEL_YEAR`](https://developer.android.com/reference/android/car/VehiclePropertyIds#INFO_MODEL_YEAR)
- [`INFO_MULTI_EV_PORT_LOCATIONS`](https://developer.android.com/reference/android/car/VehiclePropertyIds#INFO_MULTI_EV_PORT_LOCATIONS)
- [`INFO_VEHICLE_SIZE_CLASS`](https://developer.android.com/reference/android/car/VehiclePropertyIds#INFO_VEHICLE_SIZE_CLASS)
- [`INFO_VIN`](https://developer.android.com/reference/android/car/VehiclePropertyIds#INFO_VIN)
- [`INSTANTANEOUS_EV_EFFICIENCY`](https://developer.android.com/reference/android/car/VehiclePropertyIds#INSTANTANEOUS_EV_EFFICIENCY)
- [`INSTANTANEOUS_FUEL_ECONOMY`](https://developer.android.com/reference/android/car/VehiclePropertyIds#INSTANTANEOUS_FUEL_ECONOMY)
- [`INVALID`](https://developer.android.com/reference/android/car/VehiclePropertyIds#INVALID)
- [`LANE_CENTERING_ASSIST_COMMAND`](https://developer.android.com/reference/android/car/VehiclePropertyIds#LANE_CENTERING_ASSIST_COMMAND)
- [`LANE_CENTERING_ASSIST_ENABLED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#LANE_CENTERING_ASSIST_ENABLED)
- [`LANE_CENTERING_ASSIST_STATE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#LANE_CENTERING_ASSIST_STATE)
- [`LANE_DEPARTURE_WARNING_ENABLED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#LANE_DEPARTURE_WARNING_ENABLED)
- [`LANE_DEPARTURE_WARNING_STATE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#LANE_DEPARTURE_WARNING_STATE)
- [`LANE_KEEP_ASSIST_ENABLED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#LANE_KEEP_ASSIST_ENABLED)
- [`LANE_KEEP_ASSIST_STATE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#LANE_KEEP_ASSIST_STATE)
- [`LOCATION_CHARACTERIZATION`](https://developer.android.com/reference/android/car/VehiclePropertyIds#LOCATION_CHARACTERIZATION)
- [`LOW_SPEED_AUTOMATIC_EMERGENCY_BRAKING_ENABLED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#LOW_SPEED_AUTOMATIC_EMERGENCY_BRAKING_ENABLED)
- [`LOW_SPEED_AUTOMATIC_EMERGENCY_BRAKING_STATE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#LOW_SPEED_AUTOMATIC_EMERGENCY_BRAKING_STATE)
- [`LOW_SPEED_COLLISION_WARNING_ENABLED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#LOW_SPEED_COLLISION_WARNING_ENABLED)
- [`LOW_SPEED_COLLISION_WARNING_STATE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#LOW_SPEED_COLLISION_WARNING_STATE)
- [`MIRROR_AUTO_FOLD_ENABLED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#MIRROR_AUTO_FOLD_ENABLED)
- [`MIRROR_AUTO_TILT_ENABLED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#MIRROR_AUTO_TILT_ENABLED)
- [`MIRROR_FOLD`](https://developer.android.com/reference/android/car/VehiclePropertyIds#MIRROR_FOLD)
- [`MIRROR_LOCK`](https://developer.android.com/reference/android/car/VehiclePropertyIds#MIRROR_LOCK)
- [`MIRROR_Y_MOVE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#MIRROR_Y_MOVE)
- [`MIRROR_Y_POS`](https://developer.android.com/reference/android/car/VehiclePropertyIds#MIRROR_Y_POS)
- [`MIRROR_Z_MOVE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#MIRROR_Z_MOVE)
- [`MIRROR_Z_POS`](https://developer.android.com/reference/android/car/VehiclePropertyIds#MIRROR_Z_POS)
- [`NIGHT_MODE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#NIGHT_MODE)
- [`OBD2_FREEZE_FRAME`](https://developer.android.com/reference/android/car/VehiclePropertyIds#OBD2_FREEZE_FRAME)
- [`OBD2_FREEZE_FRAME_CLEAR`](https://developer.android.com/reference/android/car/VehiclePropertyIds#OBD2_FREEZE_FRAME_CLEAR)
- [`OBD2_FREEZE_FRAME_INFO`](https://developer.android.com/reference/android/car/VehiclePropertyIds#OBD2_FREEZE_FRAME_INFO)
- [`OBD2_LIVE_FRAME`](https://developer.android.com/reference/android/car/VehiclePropertyIds#OBD2_LIVE_FRAME)
- [`PARKING_BRAKE_AUTO_APPLY`](https://developer.android.com/reference/android/car/VehiclePropertyIds#PARKING_BRAKE_AUTO_APPLY)
- [`PARKING_BRAKE_ON`](https://developer.android.com/reference/android/car/VehiclePropertyIds#PARKING_BRAKE_ON)
- [`PERF_ODOMETER`](https://developer.android.com/reference/android/car/VehiclePropertyIds#PERF_ODOMETER)
- [`PERF_REAR_STEERING_ANGLE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#PERF_REAR_STEERING_ANGLE)
- [`PERF_STEERING_ANGLE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#PERF_STEERING_ANGLE)
- [`PERF_VEHICLE_SPEED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#PERF_VEHICLE_SPEED)
- [`PERF_VEHICLE_SPEED_DISPLAY`](https://developer.android.com/reference/android/car/VehiclePropertyIds#PERF_VEHICLE_SPEED_DISPLAY)
- [`PER_DISPLAY_BRIGHTNESS`](https://developer.android.com/reference/android/car/VehiclePropertyIds#PER_DISPLAY_BRIGHTNESS)
- [`RANGE_REMAINING`](https://developer.android.com/reference/android/car/VehiclePropertyIds#RANGE_REMAINING)
- [`READING_LIGHTS_STATE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#READING_LIGHTS_STATE)
- [`READING_LIGHTS_SWITCH`](https://developer.android.com/reference/android/car/VehiclePropertyIds#READING_LIGHTS_SWITCH)
- [`REAR_FOG_LIGHTS_STATE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#REAR_FOG_LIGHTS_STATE)
- [`REAR_FOG_LIGHTS_SWITCH`](https://developer.android.com/reference/android/car/VehiclePropertyIds#REAR_FOG_LIGHTS_SWITCH)
- [`SEAT_AIRBAGS_DEPLOYED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_AIRBAGS_DEPLOYED)
- [`SEAT_AIRBAG_ENABLED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_AIRBAG_ENABLED)
- [`SEAT_BACKREST_ANGLE_1_MOVE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_BACKREST_ANGLE_1_MOVE)
- [`SEAT_BACKREST_ANGLE_1_POS`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_BACKREST_ANGLE_1_POS)
- [`SEAT_BACKREST_ANGLE_2_MOVE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_BACKREST_ANGLE_2_MOVE)
- [`SEAT_BACKREST_ANGLE_2_POS`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_BACKREST_ANGLE_2_POS)
- [`SEAT_BELT_BUCKLED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_BELT_BUCKLED)
- [`SEAT_BELT_HEIGHT_MOVE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_BELT_HEIGHT_MOVE)
- [`SEAT_BELT_HEIGHT_POS`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_BELT_HEIGHT_POS)
- [`SEAT_BELT_PRETENSIONER_DEPLOYED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_BELT_PRETENSIONER_DEPLOYED)
- [`SEAT_CUSHION_SIDE_SUPPORT_MOVE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_CUSHION_SIDE_SUPPORT_MOVE)
- [`SEAT_CUSHION_SIDE_SUPPORT_POS`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_CUSHION_SIDE_SUPPORT_POS)
- [`SEAT_DEPTH_MOVE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_DEPTH_MOVE)
- [`SEAT_DEPTH_POS`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_DEPTH_POS)
- [`SEAT_EASY_ACCESS_ENABLED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_EASY_ACCESS_ENABLED)
- [`SEAT_FOOTWELL_LIGHTS_STATE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_FOOTWELL_LIGHTS_STATE)
- [`SEAT_FOOTWELL_LIGHTS_SWITCH`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_FOOTWELL_LIGHTS_SWITCH)
- [`SEAT_FORE_AFT_MOVE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_FORE_AFT_MOVE)
- [`SEAT_FORE_AFT_POS`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_FORE_AFT_POS)
- [`SEAT_HEADREST_ANGLE_MOVE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_HEADREST_ANGLE_MOVE)
- [`SEAT_HEADREST_ANGLE_POS`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_HEADREST_ANGLE_POS)
- [`SEAT_HEADREST_FORE_AFT_MOVE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_HEADREST_FORE_AFT_MOVE)
- [`SEAT_HEADREST_FORE_AFT_POS`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_HEADREST_FORE_AFT_POS)
- [`SEAT_HEADREST_HEIGHT_MOVE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_HEADREST_HEIGHT_MOVE)
- [`SEAT_HEADREST_HEIGHT_POS`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_HEADREST_HEIGHT_POS)
- [`SEAT_HEADREST_HEIGHT_POS_V2`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_HEADREST_HEIGHT_POS_V2)
- [`SEAT_HEIGHT_MOVE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_HEIGHT_MOVE)
- [`SEAT_HEIGHT_POS`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_HEIGHT_POS)
- [`SEAT_LUMBAR_FORE_AFT_MOVE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_LUMBAR_FORE_AFT_MOVE)
- [`SEAT_LUMBAR_FORE_AFT_POS`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_LUMBAR_FORE_AFT_POS)
- [`SEAT_LUMBAR_SIDE_SUPPORT_MOVE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_LUMBAR_SIDE_SUPPORT_MOVE)
- [`SEAT_LUMBAR_SIDE_SUPPORT_POS`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_LUMBAR_SIDE_SUPPORT_POS)
- [`SEAT_LUMBAR_VERTICAL_MOVE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_LUMBAR_VERTICAL_MOVE)
- [`SEAT_LUMBAR_VERTICAL_POS`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_LUMBAR_VERTICAL_POS)
- [`SEAT_MEMORY_SELECT`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_MEMORY_SELECT)
- [`SEAT_MEMORY_SET`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_MEMORY_SET)
- [`SEAT_OCCUPANCY`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_OCCUPANCY)
- [`SEAT_TILT_MOVE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_TILT_MOVE)
- [`SEAT_TILT_POS`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_TILT_POS)
- [`SEAT_WALK_IN_POS`](https://developer.android.com/reference/android/car/VehiclePropertyIds#SEAT_WALK_IN_POS)
- [`STEERING_WHEEL_DEPTH_MOVE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#STEERING_WHEEL_DEPTH_MOVE)
- [`STEERING_WHEEL_DEPTH_POS`](https://developer.android.com/reference/android/car/VehiclePropertyIds#STEERING_WHEEL_DEPTH_POS)
- [`STEERING_WHEEL_EASY_ACCESS_ENABLED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#STEERING_WHEEL_EASY_ACCESS_ENABLED)
- [`STEERING_WHEEL_HEIGHT_MOVE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#STEERING_WHEEL_HEIGHT_MOVE)
- [`STEERING_WHEEL_HEIGHT_POS`](https://developer.android.com/reference/android/car/VehiclePropertyIds#STEERING_WHEEL_HEIGHT_POS)
- [`STEERING_WHEEL_LIGHTS_STATE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#STEERING_WHEEL_LIGHTS_STATE)
- [`STEERING_WHEEL_LIGHTS_SWITCH`](https://developer.android.com/reference/android/car/VehiclePropertyIds#STEERING_WHEEL_LIGHTS_SWITCH)
- [`STEERING_WHEEL_LOCKED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#STEERING_WHEEL_LOCKED)
- [`STEERING_WHEEL_THEFT_LOCK_ENABLED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#STEERING_WHEEL_THEFT_LOCK_ENABLED)
- [`TIRE_PRESSURE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#TIRE_PRESSURE)
- [`TIRE_PRESSURE_DISPLAY_UNITS`](https://developer.android.com/reference/android/car/VehiclePropertyIds#TIRE_PRESSURE_DISPLAY_UNITS)
- [`TRACTION_CONTROL_ACTIVE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#TRACTION_CONTROL_ACTIVE)
- [`TRAILER_PRESENT`](https://developer.android.com/reference/android/car/VehiclePropertyIds#TRAILER_PRESENT)
- [`TURN_SIGNAL_LIGHT_STATE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#TURN_SIGNAL_LIGHT_STATE)
- [`TURN_SIGNAL_STATE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#TURN_SIGNAL_STATE)
- [`TURN_SIGNAL_SWITCH`](https://developer.android.com/reference/android/car/VehiclePropertyIds#TURN_SIGNAL_SWITCH)
- [`ULTRASONICS_SENSOR_DETECTION_RANGE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#ULTRASONICS_SENSOR_DETECTION_RANGE)
- [`ULTRASONICS_SENSOR_FIELD_OF_VIEW`](https://developer.android.com/reference/android/car/VehiclePropertyIds#ULTRASONICS_SENSOR_FIELD_OF_VIEW)
- [`ULTRASONICS_SENSOR_MEASURED_DISTANCE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#ULTRASONICS_SENSOR_MEASURED_DISTANCE)
- [`ULTRASONICS_SENSOR_ORIENTATION`](https://developer.android.com/reference/android/car/VehiclePropertyIds#ULTRASONICS_SENSOR_ORIENTATION)
- [`ULTRASONICS_SENSOR_POSITION`](https://developer.android.com/reference/android/car/VehiclePropertyIds#ULTRASONICS_SENSOR_POSITION)
- [`ULTRASONICS_SENSOR_SUPPORTED_RANGES`](https://developer.android.com/reference/android/car/VehiclePropertyIds#ULTRASONICS_SENSOR_SUPPORTED_RANGES)
- [`VALET_MODE_ENABLED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#VALET_MODE_ENABLED)
- [`VEHICLE_CURB_WEIGHT`](https://developer.android.com/reference/android/car/VehiclePropertyIds#VEHICLE_CURB_WEIGHT)
- [`VEHICLE_DRIVING_AUTOMATION_CURRENT_LEVEL`](https://developer.android.com/reference/android/car/VehiclePropertyIds#VEHICLE_DRIVING_AUTOMATION_CURRENT_LEVEL)
- [`VEHICLE_DRIVING_AUTOMATION_TARGET_LEVEL`](https://developer.android.com/reference/android/car/VehiclePropertyIds#VEHICLE_DRIVING_AUTOMATION_TARGET_LEVEL)
- [`VEHICLE_HORN_ENGAGED`](https://developer.android.com/reference/android/car/VehiclePropertyIds#VEHICLE_HORN_ENGAGED)
- [`VEHICLE_MAP_SERVICE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#VEHICLE_MAP_SERVICE)
- [`VEHICLE_PASSIVE_SUSPENSION_HEIGHT`](https://developer.android.com/reference/android/car/VehiclePropertyIds#VEHICLE_PASSIVE_SUSPENSION_HEIGHT)
- [`VEHICLE_SPEED_DISPLAY_UNITS`](https://developer.android.com/reference/android/car/VehiclePropertyIds#VEHICLE_SPEED_DISPLAY_UNITS)
- [`WHEEL_TICK`](https://developer.android.com/reference/android/car/VehiclePropertyIds#WHEEL_TICK)
- [`WINDOW_LOCK`](https://developer.android.com/reference/android/car/VehiclePropertyIds#WINDOW_LOCK)
- [`WINDOW_MOVE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#WINDOW_MOVE)
- [`WINDOW_POS`](https://developer.android.com/reference/android/car/VehiclePropertyIds#WINDOW_POS)
- [`WINDSHIELD_WIPERS_PERIOD`](https://developer.android.com/reference/android/car/VehiclePropertyIds#WINDSHIELD_WIPERS_PERIOD)
- [`WINDSHIELD_WIPERS_STATE`](https://developer.android.com/reference/android/car/VehiclePropertyIds#WINDSHIELD_WIPERS_STATE)
- [`WINDSHIELD_WIPERS_SWITCH`](https://developer.android.com/reference/android/car/VehiclePropertyIds#WINDSHIELD_WIPERS_SWITCH)

## 별도 통합 경로

- **Gleo Interface**는 앱의 함수를 `assets/schema.json`으로 선언하고, Android Intent로 Gleo Action을 받아 Callback을 반환합니다. 스키마 검토 후 연동이 활성화됩니다. LLM SDK는 릴리스 노트에서 지원 종료로 안내합니다. 현재 공모전 FAQ의 5종을 기준으로 범위를 잡으세요. [Gleo 개요](https://document.pleos.ai/docs/pleos-only/app-integration-guide/guide/core-concepts) · [스키마 전달](https://document.pleos.ai/docs/pleos-only/app-integration-guide/guide/deliver-schema) · [에뮬레이터 릴리스 노트](https://document.pleos.ai/en/docs/pleos-only/release-note/emulator-release-note)
- **Vehicle Data API**는 차량 계정에 연결되는 클라우드 REST API입니다. OAuth 2.0 인증과 계정·이용자 구분별 절차가 적용됩니다. 공식 개요의 차량 데이터 엔드포인트는 공통 경로 `/v1/vehicles/{vin}` 아래 `/batteries`, `/powertrains`, `/locations`, `/driving`, `/status`, `/freezer`, `/powertrains/data`, `/speed`, `/driving/data`, `/status/data`입니다. 공모전 계정에 이 API의 접근이 포함된다는 근거는 확인하지 못했습니다. [REST 데이터 API](https://document.pleos.ai/en/api-reference/vehicle-data-api/intro) · [사업자 접근 신청](https://document.pleos.ai/en/api-reference/vehicle-data-api/getting-started/for-business-users/api-access-request)
- **Fleet API**는 차량 관제·운행·이벤트용 REST 및 Webhook 제품입니다. Fleet의 자격·인증·차량 등록 절차가 따로 적용됩니다. [Fleet API](https://document.pleos.ai/en/api-reference/fleet-api/intro) · [REST 가이드](https://document.pleos.ai/en/api-reference/fleet-api/fleet-rest-api/rest-api-overview)
- **표준 Android 및 외부 API**는 개발 후보입니다. 위치, 마이크, 오디오, 네트워크 등은 Android 버전·권한과 Pleos 하드웨어 정책이 적용됩니다. 네트워크 기반 외부 서비스는 서비스 이용조건과 주행 중 연결 상태를 고려해 개별 검증합니다. [Pleos 하드웨어 정책](https://document.pleos.ai/docs/pleos-only/vehicle-app-planning-guide/platform-api-architecture)

## 확인 범위

함수·타입 이름은 공개 레퍼런스 목차에서 확인했고, NaviHelper 이벤트는 공식 프로그래밍 가이드를 사용했습니다. 타입별 모든 필드·enum 값, 오버로드별 시그니처, 개별 함수의 전체 퍼미션 매핑은 이 목록의 집계에 포함하지 않았습니다. 일부 생성된 참조 페이지는 공개 웹 본문에서 클래스 이름만 표시되었습니다. 실제 APK, 에뮬레이터, 참가 계정, 실차에서의 호출 결과는 검증하지 않았습니다. 문서에 보이는 함수, 계정 접근, 실제 기기 가용성은 각각 확인해야 합니다.
