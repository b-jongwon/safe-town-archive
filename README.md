# 현대 Pleos Connect Safe Town

개인 활동 정리를 위한 2026-12-28 코드 스냅샷입니다. 팀 프로젝트는 기존 출처 및 기여를 그대로 존중합니다.

[프로젝트 목적·개발 흐름·기술 선택·평가 근거](PROJECT_HISTORY.md)

## 원본 소스 및 기준 커밋

- `team/` — [Townmaker/Safe-Town](https://github.com/Townmaker/Safe-Town), `f06390d29dfe` (2026-11-15)
- `personal/` — [b-jongwon/townmaker](https://github.com/b-jongwon/townmaker), `7371459495e1` (2026-11-15)
- `laptop-starter/`에 초기 노트북 Android 프로젝트 코드를 저장했습니다. 로컬 SDK 설정·빌드 산출물 제외.
- `laptop-notes/`에 노트북에서 작성한 SDK/API 인벤토리를 보관했습니다.

## 이어서 작업하기

- 각 하위 폴더의 기존 README 및 소스/테스트를 먼저 확인합니다. `SOURCES.json`에 기준 저장소와 커밋이 있습니다.
- 원본 저장소 이력, 인증정보, 실제 사용자/건강 데이터, 데이터셋·모델 가중치, 오디오/영상, 빌드 캐시를 복제하지 않았습니다. 필요한 자료는 원래 사용 권한을 확인한 후 별도로 확보합니다.
- 기존 자동 배포 워크플로는 `archived-ci/`에 보관했습니다. 새 저장소 생성이나 push로 팀 서비스에 배포되지 않도록 했습니다.
- Jupyter 실행 출력·첨부 이미지는 제거하고 코드/마크다운 셀을 보존했습니다.
- 실제 구동 테스트는 이 아카이브 생성 시 새로 수행하지 않았습니다. 기존 문서에 있는 평가 결과와 검증 상태를 확인하세요.
- 새 PC에서 발견한 파일은 원래 출처 ID와 커밋을 대조하고 변경분을 별도 커밋으로 기록하세요.

## 사본 준비 결과

- laptop-notes: included / snapshot — 1개
- personal: excluded / non-source or unsupported asset — 15개
- personal: included / snapshot — 67개
- team: excluded / non-source or unsupported asset — 15개
- team: included / snapshot — 73개


## 2026-12-29 · 개발 기록 보완
[검증 결과와 보관 범위](DESKTOP.md) · [출처](DESKTOP_SOURCES.json)


## 데스크톱에서 확인한 내용

배터리 잔량을 변경한 시나리오와 주행 상태에서 조작이 제한되는 화면을 확인했다. 테스트가 끝난 뒤 차량 상태를 원래대로 돌리는 단계까지 포함했다. 에뮬레이터 검증 기록과 실제 주행 검증은 구분한다.
