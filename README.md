# JARVIS Android — Release Binaries

JARVIS Android APK 공개 배포 전용 저장소입니다 (binary releases only — `.apk`).
소스 코드는 비공개 저장소에 있으며 이 저장소에는 포함되지 않습니다 (source code is private and not published here).
`Releases` 탭의 APK 를 내려받아 설치하면 됩니다.
앱의 `새 버전 확인` 기능도 이 저장소의 최신 Release 를 읽기 전용으로 조회합니다.

## 최신 정식 버전 — v1.0.0 (`jarvis-release-v1.0.0.apk`)

- `v1.0.0`(versionCode 53)부터는 **정식 Release 빌드**(`debuggable=false` · R8 최적화 · 전용 Release 서명키)이며 자산 이름이 `jarvis-release-vX.Y.Z.apk` 입니다. 이전 `v0.9.x` 는 `jarvis-debug-vX.Y.Z.apk`(디버그 서명)였습니다.
- **서명키가 디버그 키에서 전용 Release 키로 바뀌었으므로, `v0.9.9` 이하에서 `v1.0.0` 으로는 덮어쓰기 설치가 되지 않습니다. 최초 1회 아래 순서로 옮겨 주세요:**
  1. 지금 쓰는 `v0.9.9` 앱 → `관리` 탭 → `📦 데이터 백업 · 복원 (v1.0 전환 준비)` → `백업 저장` (`jarvis-backup-YYYYMMDD.json`).
  2. 기존 `자비스 (Jarvis)` 앱 삭제.
  3. `v1.0.0` 릴리즈의 `jarvis-release-v1.0.0.apk` 를 내려받아 새로 설치.
  4. 앱 실행 → `관리` 탭 → `백업 불러오기` → 저장해 둔 백업 JSON 선택.
  5. API 키 1회 재입력 (보안상 API 키는 백업에 포함되지 않습니다).
- 이후 `v1.0.x` 업데이트는 같은 Release 키로 서명되므로 인앱 업데이트가 그대로 이어집니다.
