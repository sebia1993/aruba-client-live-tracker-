# Aruba Client Live Tracker v0.3.9

장시간 데모 검증 중 창을 닫으면 수집 대상 변경과 조기 종료를 구분합니다. 종료 처리 도중 타이머가 실행되거나 Qt 이벤트 루프가 먼저 끝나도 종료 코드 9와 `SOAK_INTERRUPTED`를 기록합니다.

## 검증 범위

- 최초 서버 키 저장이 지연되는 경우와 연결 후 프롬프트가 달라진 경우를 각각 모의합니다.
- 연결 복구 시험은 의도적으로 응답을 멈춘 모의 MD 명령에만 0.5초를 적용합니다. 제품 SSH 시간 제한, 서버 키 정책, 수집 명령과 파서는 유지합니다.
- 배포 검증에는 Ubuntu·Windows 자동 시험과 Windows EXE의 단일·10대 합성 데모가 포함됩니다. 실제 장비와 장시간 현장 운용은 별도 확인 대상입니다. 이전 v0.3.8의 8시간 시험은 해당 버전의 기록입니다.

## Windows x64 실행

1. `ArubaClientLiveTracker_v0.3.9_windows_x64.zip`을 받고 함께 제공한 `.sha256` 값과 비교합니다.
2. ZIP 전체를 새 폴더에 풀고 `ArubaClientLiveTracker/ArubaClientLiveTracker.exe`를 실행합니다. 코드 서명은 포함하지 않습니다.
3. `_internal` 폴더와 문서를 유지합니다. LGPL 대응 소스는 `ArubaClientLiveTracker_v0.3.9_third_party_sources.zip`과 같은 이름의 체크섬 파일로 제공합니다.

[자동 검증 기록](https://github.com/sebia1993/aruba-client-live-tracker-/actions/workflows/ci.yml)
