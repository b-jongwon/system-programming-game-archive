# Stealth Adventure 시스템 프로그래밍 게임

개인 활동 정리를 위한 2026-12-28 코드 스냅샷입니다. 팀 프로젝트는 기존 출처 및 기여를 그대로 존중합니다.

[프로젝트 목적·개발 흐름·기술 선택·평가 근거](PROJECT_HISTORY.md)

## 원본 소스 및 기준 커밋

- `game/` — [Sys-12Team/Game_SysPrograming_12team](https://github.com/Sys-12Team/Game_SysPrograming_12team), `b6c961b24449` (2025-12-21)

## 이어서 작업하기

- 각 하위 폴더의 기존 README 및 소스/테스트를 먼저 확인합니다. `SOURCES.json`에 기준 저장소와 커밋이 있습니다.
- 원본 저장소 이력, 인증정보, 실제 사용자/건강 데이터, 데이터셋·모델 가중치, 오디오/영상, 빌드 캐시를 복제하지 않았습니다. 필요한 자료는 원래 사용 권한을 확인한 후 별도로 확보합니다.
- 기존 자동 배포 워크플로는 `archived-ci/`에 보관했습니다. 새 저장소 생성이나 push로 팀 서비스에 배포되지 않도록 했습니다.
- Jupyter 실행 출력·첨부 이미지는 제거하고 코드/마크다운 셀을 보존했습니다.
- 실제 구동 테스트는 이 아카이브 생성 시 새로 수행하지 않았습니다. 기존 문서에 있는 평가 결과와 검증 상태를 확인하세요.
- 새 PC에서 발견한 파일은 원래 출처 ID와 커밋을 대조하고 변경분을 별도 커밋으로 기록하세요.

## 사본 준비 결과

- game: excluded / generated/cache/model/data directory — 20개
- game: excluded / image assets excluded pending reuse rights and personal-image review — 61개
- game: excluded / invalid path or Windows alternate stream — 1개
- game: excluded / large artifact; refer to original repository — 1개
- game: excluded / local/private configuration or runtime records — 1개
- game: included / snapshot — 38개


## 2026-12-29 · 개발 기록 보완
[검증 결과와 보관 범위](DESKTOP.md) · [출처](DESKTOP_SOURCES.json)


## 데스크톱에서 확인한 내용

검색 알고리즘은 최단 거리뿐 아니라 길이 없는 목적지를 다뤄야 한다. 한 입력으로 게임을 다시 시작했을 때 이전 스테이지의 이벤트와 입력 상태가 남는지도 확인할 항목이다.
