# JARVIS Android — Release Binaries

JARVIS Android APK 공개 배포 전용 저장소입니다 (binary releases only — `.apk`).
소스 코드는 비공개 저장소에 있으며 이 저장소에는 포함되지 않습니다 (source code is private and not published here).
`Releases` 탭의 APK 를 내려받아 설치하면 됩니다.
앱의 `새 버전 확인` 기능도 이 저장소의 최신 Release 를 읽기 전용으로 조회합니다.

## 최신 정식 버전 — v1.0.2 (`jarvis-release-v1.0.2.apk`)

- **`v1.0.2`(versionCode 55) — Gemini Live `setup` 패킷 다이어트 + 자동 재연결**: `setup` JSON `6,248B → ≤ 3,850B`(실측 3,849B · `⚠ 4096B 초과` 경고 0건 · 도구 15개·파라미터 이름/타입/required 유지) + `setupComplete` 미수신 시 죽은 소켓 폐기 후 **자동 재연결 1회**(보류 오디오 유지 → 재연결 `setupComplete` 즉시 flush → 1/1 실패 시 `"구글 음성 서버 응답이 없습니다, sir. 다시 불러 주세요."` 안내 후 종료). **`v1.0.1` 위에 그대로 덮어쓰기(인앱 자동업데이트)** — 같은 정식 Release 서명키(`f8675ed6…01b4c`).
- APK: `jarvis-release-v1.0.2.apk` · 49,346,931 bytes · SHA-256 `4484c8a4164685887b626852b32c73f8a9fa8075c2e0333bc6cf5f07267e91d4`
- 릴리즈: https://github.com/ghw170918-beep/jarvis-releases/releases/tag/v1.0.2

## 이전 정식 버전 — v1.0.1 (`jarvis-release-v1.0.1.apk`)

- **`v1.0.1`(versionCode 54) — 긴급 실기기 핫픽스**: 음성 3중 과억제 해소(`VOICE_RECOGNITION` 복원 · 하드웨어 NS OFF · `MicNoiseFilter` 0.35x 소프트 감쇠) + 매 발화 턴 성문 체크(TV·노래·타인 목소리 무시, `내 목소리 등록` ON·성문 1개 이상일 때만) + 유튜브 뮤직 `GUARD_BLOCK` 2회 반복 회피 힌트. **`v1.0.0` 위에 그대로 덮어쓰기(인앱 자동업데이트)** — 같은 정식 Release 서명키(`f8675ed6…01b4c`).
- APK: `jarvis-release-v1.0.1.apk` · 49,346,931 bytes · SHA-256 `8e5b3e660d5cd02fdd302894a015db9e59ddcee68d2009f5789942fd7c7a2fcc`
- 릴리즈: https://github.com/ghw170918-beep/jarvis-releases/releases/tag/v1.0.1

## 이전 정식 버전 — v1.0.0 (`jarvis-release-v1.0.0.apk`)

- `v1.0.0`(versionCode 53)부터는 **정식 Release 빌드**(`debuggable=false` · R8 최적화 · 전용 Release 서명키)이며 자산 이름이 `jarvis-release-vX.Y.Z.apk` 입니다. 이전 `v0.9.x` 는 `jarvis-debug-vX.Y.Z.apk`(디버그 서명)였습니다.
- **서명키가 디버그 키에서 전용 Release 키로 바뀌었으므로, `v0.9.9` 이하에서 `v1.0.0` 으로는 덮어쓰기 설치가 되지 않습니다. 최초 1회 아래 순서로 옮겨 주세요:**
  1. 지금 쓰는 `v0.9.9` 앱 → `관리` 탭 → `📦 데이터 백업 · 복원 (v1.0 전환 준비)` → `백업 저장` (`jarvis-backup-YYYYMMDD.json`).
  2. 기존 `자비스 (Jarvis)` 앱 삭제.
  3. `v1.0.0` 릴리즈의 `jarvis-release-v1.0.0.apk` 를 내려받아 새로 설치.
  4. 앱 실행 → `관리` 탭 → `백업 불러오기` → 저장해 둔 백업 JSON 선택.
  5. API 키 1회 재입력 (보안상 API 키는 백업에 포함되지 않습니다).
- 이후 `v1.0.x` 업데이트는 같은 Release 키로 서명되므로 인앱 업데이트가 그대로 이어집니다.
