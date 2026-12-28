# JARVIS Android — Release Binaries

JARVIS Android APK 공개 배포 전용 저장소입니다 (binary releases only — `.apk`).
소스 코드는 비공개 저장소에 있으며 이 저장소에는 포함되지 않습니다 (source code is private and not published here).
`Releases` 탭의 APK 를 내려받아 설치하면 됩니다.
앱의 `새 버전 확인` 기능도 이 저장소의 최신 Release 를 읽기 전용으로 조회합니다.

## 최신 정식 버전 — v1.2.3 (`jarvis-release-v1.2.3.apk`)

- **`v1.2.3`(versionCode 67) — 🔊 병렬 TTS · 🧠 자기 학습 · 🌅 기상 루틴 · 🚨 호출어 오감지 · 🔍 웹 검색 보강 (v1.2.1~v1.2.3 통합)**: ① **문장 단위 병렬 TTS (`SentenceTtsPipeline`)** — 답변을 문장 단위로 나눠 문장 1을 재생하는 동안 백그라운드 코루틴이 문장 2를 미리 합성(**1-ahead prefetch**) → 문장 1이 끝나는 **0ms 직후** 문장 2 재생 · `ShortPhraseCache` 64 LRU · `trimAndTightenPcm16` · 120ms 무음 꼬리 · Barge-in 즉시 취소 유지 · 취소/에폭 변경 시 prefetch 큐 즉시 비우고 누수 0건 ② **경량 자기 학습 엔진 (`JarvisLearningEngine`)** — `noBackupFilesDir/learning_records.json` **100건 롤링** · `LogRedactor` 마스킹(원문 마이크 오디오 미저장) · 같은 명령/앱 실패 **2회 이상** → `avoidanceHintFor(actionKey)` 회피 힌트(화면 제어 첫 계획 주입) · 성공 시 `successCount++` · `관리` 탭 **`🧠 자기 학습 기록`** 요약 + 초기화 ③ **🌅 기상 루틴 (`MorningRoutine`)** — `"일어나 자비스"` · `"굿모닝 자비스"` → `ChatEngine` 최상단에서 0~11초 내장 테마(`res/raw/morning_theme.mp3` 133,139B · 44.1 kHz 모노) 볼륨 0.85 재생 → 정확히 **3,000ms** 뒤 0.35 덕킹 + `SupertonicTtsEngine`(my-voice_3000) **`"Good morning, sir."`**(미준비 시 Android TTS 폴백) → 말 끝나면 볼륨 복구 → **11,000ms** 종료·release · `그만`/`멈춰`/`대기해`/Barge-in/앱 종료 즉시 정지 · 채팅 버블 `"Good morning, sir."` · `GroqVoiceRelay` 음성 중에도 동일 ④ **`"일어나 자비스"` 원샷 호출** — `WakeWordService` 직전 **2.5초(40,000 샘플) 링 버퍼**를 "자비스" 호출어 감지 시 Groq `whisper-large-v3-turbo` 로 **최대 1,200ms** 1회 확인 → `"일어나"`·`"굿모닝"`·`"기상"`·`"good morning"` 이면 `"Yes, sir."` 생략하고 즉시 기상 루틴(실패·타임아웃·미매칭·오프라인은 `"Yes, sir."` 폴백) ⑤ **호출어 오감지(`wake_false_positive`)** — `"너 안 불렀어"`·`"안 불렀어"`·`"너 안 찾았어"`·`"안 찾았어"`·`"부른 적 없어"`·`"잘못 들었어"` 로 대기 전환 시 **60초 이내**면 `FailureLogStore`(`WAKE_FALSE_POSITIVE`) + 비공개 `jarvis-log` 이슈(15분 쿨다운) + `JarvisLearningEngine`(오감지 카운트·최대 점수·권장 임계값)에 **숫자·모델명·경과시간만** 기록(원시 오디오·대화 본문 없음) ⑥ **웹 검색 보강** — `기사`·`공습`·`전쟁`·`알아와`·`찾아와`·`검색해`·`팩트체크`·`떴어` 트리거 + `"니가 검색해봐"`·`"기사 떴어 알아와"` 메타 지시어만 남으면 **직전 사용자 질문 주제 승계** · **포함(v1.2.1~v1.2.2)**: 🩺 비공개 `jarvis-log` 자동 오류 업로드 + 무료 AI 오류 회의 댓글 + `$0` 폰 단독 말 끊기(Barge-In) · ⚡ 핸즈프리 화면 제어 모드 + 초고속 화면 제어(동적 settle · 1,800ms 레이싱 · Cerebras 1순위) + ChatEngine 경량화 + OkHttp 타임아웃 버킷 재사용 · **새 권한 0건(권한 diff 0줄 · 17줄 동일)** · 정식 Release 서명키(`f8675ed6…01b4c` · v2 true) · `isMinifyEnabled=false` · `debuggable=false` · **JVM 단위 테스트 1071/1071 통과(101 스위트)** · 150문항 하네스 v1.2.2 와 **150/150행 동일(회귀 0건)**
- APK: `jarvis-release-v1.2.3.apk` · 40,693,363 bytes · SHA-256 `ef2ff9ce05a5d5ad9710b6cb88dcffc8c447a5879056a41ee312305921ed03c2`
- 릴리즈: https://github.com/ghw170918-beep/jarvis-releases/releases/tag/v1.2.3

## 이전 정식 버전 — v1.2.2 (`jarvis-release-v1.2.2.apk`)

- **`v1.2.2`(versionCode 66) — ⚡ 핸즈프리 화면 제어 모드 + 초고속 화면 제어 + ChatEngine 경량화 + OkHttp 재사용**: `"핸즈프리"` → ON(모든 실행 명령 `ScreenAgent` 직행 · `"완료, sir."` · 상단 배지/관리 탭 카드) · `DynamicSettleTracker`(250→325→400ms · 최대 1,100ms) · 레이싱 인내심 1,800ms · 기본 라우트 Cerebras 우선 · 라벨 탭 패스트패스(검색창/재생/다음/첫 번째) · `RespondSetup`/`OnlineRespondSetup` 분리(로컬 명령 키·네트워크 0회) · `InstalledAppCatalog.promptList()` 60초 TTL 캐시 · `OnlineTurnContext` 턴당 1회 빌드 · `OkHttpBuckets` 타임아웃 버킷 공유. (비공개 `jarvis-android` 코드 `c2b121c` · 공개 릴리즈 생략)

## 이전 정식 버전 — v1.2.1 (`jarvis-release-v1.2.1.apk`)

- **`v1.2.1`(versionCode 65) — 🩺 비공개 GitHub `jarvis-log` 자동 오류 업로드 + 무료 AI 오류 회의 댓글 + `$0` 폰 단독 말 끊기(Barge-In)**: `LogRedactor` 강제 마스킹 · 15분 쿨다운(`AutoLogCooldownPolicy`) · `GitHubLogUploader` 이슈 POST · `ErrorRoundtable`(Groq/Cerebras/Gemini/OpenRouter/Mistral 합의 댓글) · `CrashLogHandler` · `BargeInPolicy`/`BargeInMonitor`(350ms 가드 · 연속 3프레임 · `SupertonicTtsEngine.stop` 즉시 정지) · `관리` 탭 자동 오류 보고·말 끊기 카드. (비공개 `jarvis-android` 코드 `00982fc` · 공개 릴리즈 생략)

## 이전 정식 버전 — v1.2.0 (`jarvis-release-v1.2.0.apk`)

- **`v1.2.0`(versionCode 64) — 🧩 OpenUltron 11종 전면 이식 (화면 제어 6종 + 음성·호출 5종)**: ① **병렬 AI 레이싱 + 승자 고정** — 첫 AI가 3,500ms 안에 답이 없으면 `Groq → Cerebras → Gemini` 를 병렬 출발, 먼저 성공한 응답 채택·승자를 맨 앞으로 승격(sticky winner)·2라운드 재시도 ② **고유 이름 버튼 번호 숨김 + 이름 클릭** — 라벨이 유일한 버튼/스위치는 번호를 빼고 `{"action":"tap","label":"설정"}` 으로 지시, 번호 오류는 명확한 피드백 ③ **AI 숫자 환각 적발** — `done` 요약의 `= 숫자`/`결과 숫자` 가 화면에 없으면 1회 재확인 + 미검증 경고 ④ **삼성 시계 타이머 → 알람 자동 우회** — `ACTION_SET_TIMER` 미지원 시 60~86,000초 타이머를 1분 단위 올림 알람으로 폴백 ⑤ **미디어 재생 1.5초 후 실확인** — `KEYCODE_MEDIA_PLAY/PAUSE/NEXT/PREVIOUS` 후 1,500ms 뒤 `isMusicActive` 확인, 안 바뀌면 정직 안내 ⑥ **Teach a Task (작업 가르치기 — Zero-AI 재생)** — `noBackupFilesDir/lessons.json`, 비밀번호·OTP·카드 절대 기록 금지, 카운트만 변경 허용·시간·번호 엄격 대조, `"이 작업 기억해"`·`"작업 재생"`·`"작업 목록"`·`"작업 삭제"`·관리 탭 목록/삭제 ⑦ **트리밍 여유 30ms / 200ms** · 캐시 `v=6` ⑧ **단골 멘트 64개 메모리 LRU 캐시** (60자 이하 PCM16 · 0ms 즉시 재생) ⑨ **짧은 발화(0.8초 미만) 성문 검사 통과** (`"응"`·`"멈춰"`·`"그만"`) ⑩ **Android 13+ `EXTRA_BIASING_STRINGS`** ⑪ **고장 난 TTS 보이스 블랙리스트 + 60초 네트워크 보이스 쿨다운** · **새 권한 0건(권한 diff 0줄 · 19줄 동일)** · `NOTICE`(`codeWithNitish01/OpenUltron`, Apache 2.0) · **JVM 단위 테스트 1022/1022 통과(97 스위트)** · 150문항 하네스 v1.1.5 와 동일(회귀 0건)
- APK: `jarvis-release-v1.2.0.apk` · 40,464,383 bytes · SHA-256 `8ccf11c98000f67afdafb8a2b36f025617f55551f1b312a1da4ce395b3ce7b2d`
- 릴리즈: https://github.com/ghw170918-beep/jarvis-releases/releases/tag/v1.2.0

## 이전 정식 버전 — v1.1.5 (`jarvis-release-v1.1.5.apk`)

- **`v1.1.5`(versionCode 63) — 🔊 초미니 패치: 말끝 끊김 해소 + `클릭` 화면 조작 오분류 수정**: ① **말끝 보존 강화** — `trimAndTightenPcm16()` 앞 여유 **25ms** · 뒤 여유 **120ms**(기존 앞뒤 20ms) · 무음 임계값 **`max(peak * 0.008, 120)`**(peak/2 상한 유지 · 기존 `max(peak*0.015, 300)`) → `-다.`·`-요.`·`sir.` 의 약한 자음·모음 감쇠(진폭 120~300) 보존 · `WakeAckCachePolicy.VERSION = 5`(기존 `v=4` 캐시 자동 재생성) · `trimMarginMs` 인자 호환 유지. ② **AudioTrack 120ms 무음 꼬리** — `SupertonicTtsEngine.speak()` 세그먼트 루프 종료 후 `waitForDrain(...)` 직전에 120ms 분량의 0(무음) PCM16(44.1 kHz 기준 10,584 B)을 `track.write(...)` 로 밀어 넣고 `bytesWritten` 에 더한 뒤 드레인 → 갤럭시 하드웨어 오디오 버퍼가 마지막 음절을 잘라 `pause/flush/stop` 하는 것 원천 차단. ③ **실기기 로그 `02:26:36` 오분류 수정** — `"클릭하고 오늘 날씨 쳐봐."` 가 화면 제어 대신 `webSearch`(브라우저 검색)로 빠지던 문제 → `클릭`·`누르`·`터치`·`쳐봐`·`입력해`·`검색창에` 등 **화면 조작 동사가 있으면 `WebSearchIntent` 보다 `ScreenAgentIntent` 우선** · `WebSearchIntent.route/isExplicitBrowserOpen/shouldAnswerInChat` 도 화면 조작 요청이면 `NONE` · 기존 명시적 브라우저 요청(`크롬으로 고양이 검색해줘`·`크롬으로 검색창 열어줘`·`브라우저 열어줘`)과 채팅 웹 검색(`찾아보고 말해`·성능 비교·최신 뉴스·추천)은 그대로. 기존 `v1.1.4` 기능·커스텀 보이스(`my-voice_3000` · `assets/tts/custom_voice.bin` 51,760 B · `sid 0` · 44.1 kHz · 기본 속도 1.15/최대 1.35 · `"Yes sir."` 캐시 `v=5` incl. wake-ack) 전부 유지 · 권한 **diff 0줄(19줄 동일)** · 비-R8(`isMinifyEnabled=false`) · `debuggable=false` · `useLegacyPackaging=true`(40MB대) · 같은 정식 Release 서명키(`f8675ed6…01b4c` · v2 true) · **`v1.1.4` 위에 그대로 덮어쓰기(인앱 자동업데이트)**. JVM 단위 테스트 **1001/1001 통과(96개 스위트)** · `HotfixV115Test` 8건 신규 · 150문항 JVM 하네스 재실행 v1.1.4 와 동일.
- APK: `jarvis-release-v1.1.5.apk` · 40,419,863 bytes · SHA-256 `4bfc22761b01d7575c8574388fdb36070553731e101ae82d2901d0bf98304168`
- 릴리즈: https://github.com/ghw170918-beep/jarvis-releases/releases/tag/v1.1.5

## 이전 정식 버전 — v1.1.4 (`jarvis-release-v1.1.4.apk`)

- **`v1.1.4`(versionCode 62) — 150문항 대수술(P0 프라이버시 + P1 결정론 전면 수정) + 긴급 TTS 속도·공백 3종**: 주민등록번호 앞자리(6자리 문맥)·출입 비밀번호(`4826#`) 마스킹·로컬 우선·history 마스킹 · 수정 발화(`아니 7시`·`말고 5분`) · 대기 표현 확장 · 손전등 `setTorchMode`·블루투스/와이파이/밝기/회전/무음 바로가기 · 앱 이름 정규화 · `…라고 기억해` 저장+회수 · 날씨 8패턴+요일/가장 더운 날+미세먼지 정직 안내 · 타이머/알람 자연어+평일·월요일 `EXTRA_DAYS` · 문자 `에` 제거·이름 문자 · 웹 검색 추천/대명사 · `QuickCalculator` · `SpeechSegmentSplitter` sir 병합 · 일반 대화 세그먼트 `trimAndTightenPcm16`(55ms) · 속도 기본 1.15/최대 1.35(`v114_speed_migrated`) · 캐시 `v=4` · 150문항 ✅76 → **125/150(83.3%)**. JVM 단위 테스트 993/993 통과(95개 스위트). 권한 diff 0줄(19줄 동일) · 비-R8 · `debuggable=false` · `useLegacyPackaging=true` · 같은 정식 Release 서명키(`f8675ed6…01b4c` · v2 true) · `v1.1.3` 위에 덮어쓰기.
- APK: `jarvis-release-v1.1.4.apk` · 40,419,571 bytes · SHA-256 `52a3a86b8ca80a9e4eefafe4d08bede0a0a14e9eebf9cb182188efe49a829d88`
- 릴리즈: https://github.com/ghw170918-beep/jarvis-releases/releases/tag/v1.1.4

## 이전 정식 버전 — v1.1.3 (`jarvis-release-v1.1.3.apk`)

- **`v1.1.3`(versionCode 61) — 🛡️ 안정화 6종(음성 폴백 Gemini Live 1회 재시도 · 채팅 3단 타임아웃 예산 분리 · history 마스킹 · 호출어 캐시 경합 차단 · Groq 전송 고지 · 지연 요약 로그)**: ① **음성 폴백 버그 수정** — `Groq 음성 우선`(기본 ON)에서 Groq STT 실패 시 곧바로 오프라인으로 직행하던 문제를 고쳐, **Gemini API 키가 있고 · 이번 호출에서 아직 Gemini Live 를 안 거쳤고(`geminiLiveTriedThisCall` 1회 가드) · 3분 쿨다운 중이 아닐 때** 오프라인 최종 폴백 전에 **Gemini Live 를 딱 1회 시도**(`VoiceFallbackPolicy.shouldTryGeminiAfterGroqFailure` · 그 시도도 실패하면 오프라인 · 무한 루프 없음). ② **채팅 3단 타임아웃 예산 분리** — 전체 20초를 **Groq 최대 6,000ms → Cerebras 최대 6,000ms → Gemini 나머지(최소 8,000ms)** 로 나눠(`ChatTimeoutBudgetPolicy.stageBudgetMs`) 각 단계가 자기 상한/남은 예산만 쓰고, 단계 타임아웃이어도 다음 제공자가 이어받는다(`TIMEOUT` · `FALLBACK_GROQ_TO_CEREBRAS` · `FALLBACK_CEREBRAS_TO_GEMINI`, 웹 검색 요약 경로도 동일). ③ **history 개인정보 마스킹** — 외부 LLM(Groq·Cerebras·Gemini) 요청의 이전 대화 각 메시지 본문에 `PrivacyMask.mask()` 일괄 적용(로컬 저장 원본·원본 history 는 불변, 외부 전송 페이로드 복사본만 마스킹 · 마스킹 후 12턴/2000자 제한 · 112·119 공공번호 보존). ④ **호출어 캐시 작업 경합 차단** — 고유 `jobId`(세대 번호) 비교(`if (currentJobId == myJobId) job = null`) + 단일 `Mutex` 직렬화 + 작업별 `<name>.<jobId>.part` 임시 파일명으로 취소된 옛 작업의 `finally` 가 새 작업 참조를 지우거나 같은 `.part` 에 동시에 쓰지 못하게 차단(`WakeAckCacheJobPolicy`). ⑤ `관리` 탭 `Groq 음성 우선` 스위치 설명에 **`마이크 음성이 Groq로 전송됩니다`** 고지 1줄. ⑥ Groq 음성 실행 기록에 **`지연 요약 · STT 380ms · LLM 740ms · TTS시작 1120ms`** 구간별 시간 로그 1줄(`VoiceLatencySummary`). 기존 `v1.1.2` 기능·커스텀 보이스(`my-voice_3000` · `assets/tts/custom_voice.bin` 51,760 B · `sid 0` · 44.1 kHz · 속도 1.05 · `"Yes sir."` 캐시 `v=3`)·권한 **diff 0줄(17줄 동일)** 유지 · 비-R8(`isMinifyEnabled=false`) · `debuggable=false` · `useLegacyPackaging=true`(40MB대) · 같은 정식 Release 서명키(`f8675ed6…01b4c` · v2 true) · **`v1.1.2` 위에 그대로 덮어쓰기(인앱 자동업데이트)**. JVM 단위 테스트 **972/972 통과(94개 스위트)** · `StabilityV113Test` 12건 신규.
- APK: `jarvis-release-v1.1.3.apk` · 40,396,139 bytes · SHA-256 `17396e322458cd90452ed0d743cd42845f3fc767997b427b83d6c2c6adee5fd3`
- 릴리즈: https://github.com/ghw170918-beep/jarvis-releases/releases/tag/v1.1.3

## 이전 정식 버전 — v1.1.2 (`jarvis-release-v1.1.2.apk`)

- **`v1.1.2`(versionCode 60) — ⚡ 폴리시 4종 + Groq 음성 우선(기본 ON) + Cerebras 2순위 폴백(`Groq → Cerebras → Gemini`)**: ① 목소리 기본 속도 **0.94 → 1.05**(`v112_speed_migrated` 로 구 기본값 0.94 만 1회 자동 상향 · 사용자 지정 값 보존). ② 호출어 응답 캐시 **`v=3`**(`v=3;custom=1;sid=0;speed=1.05`) · 합성 문구 **`"Yes sir."`**(쉼표 제거 → pause 축소) · 순수 Kotlin **`trimAndTightenPcm16()`**(앞뒤 무음 20ms 여유 트리밍 · 90ms 초과 내부 무음 65ms 압축 · 임계값 peak 대비 1.5% 또는 절대 300 · peak/2 상한). ③ Gemini Live `END_SETUP_FAILED` 뒤 **`geminiLiveCooldownUntilMs` 180,000ms(3분) 쿨다운** — 그 사이 호출은 4+4초 8초 헛기다림 없이 **즉시 `GroqVoiceRelay` 시작**(로그 `Gemini Live 쿨다운 중 → Groq 음성 즉시 시작`), 3분 뒤 자동 Gemini Live 재시도(기존 setup 4초 타임아웃·자동 재연결 1/1 유지). ④ `ScreenActionGuard` 2회 반복 회피 힌트 강화 — **`repeatRecoveryHint(actionKey)`** 로 직전 2회 동일 `actionKey` 명시 금지 + 다른 요소(제목/썸네일/재생 버튼) · 스크롤(scroll) · 뒤로(back) · 잠시 대기(wait) 중 하나 선택 지시(**3회 연속 차단 `REPEAT_ACTION_LIMIT = 3` 은 그대로 유지**). ⑤ **`Groq 음성 우선`(`prefer_groq_voice`, 기본 ON)** — `관리` 탭 `🎙️ 통합 남성 음성 (Supertonic 3)` 카드 스위치. `preferGroqVoiceNow() == true` + Groq 키 + 온라인이면 Gemini Live 4+4초 시도 없이 **즉시 `GroqVoiceRelay`**(로그 `음성 우선 · Groq 음성 직행`), OFF/키 없음이면 기존 Gemini Live → 실패 시 3분 쿨다운 → Groq 폴백. ⑥ **Cerebras 2순위 폴백** — 회의실에 저장된 Cerebras 키·모델 재사용(`https://api.cerebras.ai/v1/chat/completions` · 기본 `qwen-3.8-27b` · 폴백 `gpt-oss-120b` → `inkling-2-small` · `reasoning_effort: "none"` · OpenAI 호환 `tool_calls`, 도구 HTTP 400 시 도구 없이 1회 재시도 후 실패 시 Gemini 폴백 · 웹 검색 요약도 같은 순서 · 키 없으면 자동 스킵 · 실패 로그 `FALLBACK_GROQ_TO_CEREBRAS` · `FALLBACK_CEREBRAS_TO_GEMINI`). 기존 `v1.1.1` 기능·커스텀 보이스(`my-voice_3000` · `assets/tts/custom_voice.bin` 51,760 B · `sid 0`)·권한 **diff 0줄(17줄 동일)** 유지 · 비-R8(`isMinifyEnabled=false`) · `debuggable=false` · `useLegacyPackaging=true`(40MB대) · 같은 정식 Release 서명키(`f8675ed6…01b4c` · v2 true) · **`v1.1.1` 위에 그대로 덮어쓰기(인앱 자동업데이트)**. JVM 단위 테스트 **960/960 통과(93개 스위트)** · `PolishV112Test` 10건 신규.
- APK: `jarvis-release-v1.1.2.apk` · 40,390,051 bytes · SHA-256 `8d99577cf7222bd7db71618ae447a22ff4c0b6ea2fab996ca5443151c36e0168`
- 릴리즈: https://github.com/ghw170918-beep/jarvis-releases/releases/tag/v1.1.2

## 이전 정식 버전 — v1.1.1 (`jarvis-release-v1.1.1.apk`)

- **`v1.1.1`(versionCode 59) — ⚡ 긴급 핫픽스: Supertonic 3 실제 샘플레이트(44.1 kHz) 반영 + 호출어 캐시 v=2 자동 재생성**: `v1.1.0` 이 `SAMPLE_RATE = 24_000` 을 하드코딩해 실제 `tts.json`(**44,100 Hz**) 출력을 **0.54배속 슬로우모션**(`"예에에스으으 써어어월"`)으로 재생하고 Groq TTS 타임아웃을 유발하던 문제를 고쳤습니다. `sherpa-onnx` `OfflineTts.sampleRate()` 실제값을 `ensureLoaded()` 에서 읽어 `LoadedEngine.sampleRate` 에 보관(비정상 범위면 44,100 Hz 기본)하고 `speak()` 의 `AudioTrack` 생성·`waitForDrain()` · `generateWavBytesBlocking()` 의 WAV 헤더 · `playPcm16Async()` 모두 실제 샘플레이트를 사용합니다. 호출어 응답 캐시 키는 **`v=2;custom=1;sid=0;speed=0.94`** 로 올려 폰에 남아 있던 24 kHz 슬로우모션 `wake_ack_yes_sir.wav` 를 업데이트 직후 자동 재생성하고, `extractSampleRate()` 로 WAV 헤더의 실제 sampleRate 를 읽어 재생하며 24 kHz(구버전 버그 값)·비정상 헤더 캐시는 무시·재생성합니다. `GroqVoiceRelay` TTS 안전 상한은 `base 8,000→15,000 ms` · `max 30,000→45,000 ms`(31자 ≈ 19.6초)로 늘려 Supertonic 3 첫 로드 + 합성 여유를 확보했습니다. 기존 `v1.1.0` 기능·커스텀 보이스(`my-voice_3000` · `assets/tts/custom_voice.bin` 51,760 B · `sid 0`)·권한 **diff 0줄(19줄 동일)** 그대로 유지 · 비-R8(`isMinifyEnabled=false`) · `debuggable=false` · `useLegacyPackaging=true`(40MB대) · 같은 정식 Release 서명키(`f8675ed6…01b4c` · v2 true) · **`v1.1.0` 위에 그대로 덮어쓰기(인앱 자동업데이트)**. JVM 단위 테스트 **950/950 통과(92개 스위트)** · `SupertonicVoiceV110Test` 34건(신규 4건 회귀 방지).
- APK: `jarvis-release-v1.1.1.apk` · 40,382,327 bytes · SHA-256 `327065daf94a4aabcad0635c305f1bcda979c5e11d9ab2efbd03351e10a6fba4`
- 릴리즈: https://github.com/ghw170918-beep/jarvis-releases/releases/tag/v1.1.1

## 이전 정식 버전 — v1.1.0 (`jarvis-release-v1.1.0.apk`)

- **`v1.1.0`(versionCode 58) — 🎙️ 온디바이스 통합 남성 음성 Supertonic 3 + 하원님 커스텀 보이스 `my-voice_3000` 기본 탑재 + 3개 음성 경로 통합**: `sherpa-onnx` 기반 **Supertonic 3(INT8 · 24 kHz)** 온디바이스 음성을 앱에 통합하고, 하원님의 커스텀 보이스 **`my-voice_3000`**(검증된 `assets/tts/custom_voice.bin` · **51,760 B** · 헤더 `(1,50,256,1,8,16)` int64 LE · ttl→dp float32 LE · NaN/Inf 0건 · SHA-256 `4c83fd02…37f7`)을 **기본 목소리 `⭐ 내 목소리 (기본)`**(sid 0 고정)로 탑재했습니다. `관리` 탭 `🎙️ 통합 남성 음성 (Supertonic 3)` 카드에서 `⭐ 내 목소리 (기본)` ↔ 기존 **M1~M5 (sid 5~9)** 프리셋을 고를 수 있고, 속도 0.85~1.15(기본 0.94) · 미리 듣기 · 통합 음성 토글(기본 ON). 모델이 준비되면 실시간 Gemini Live·OpenAI Realtime 은 **`responseModalities=["TEXT"]`**로 응답받아 이 음성으로 문장 단위 재생하고 Groq 이어받기·오프라인도 같은 음성을 씁니다(실패 시 기존 Android TTS 폴백). 호출어 응답 `"Yes, sir."` 캐시 키 `v=1;custom=1;sid=0;speed=0.94` — 커스텀 ↔ M1~M5 전환 시 자동 재생성. **최초 1회 모델 다운로드 필요**(공식 아카이브 `sherpa-onnx-supertonic-3-tts-int8-2026-05-11.tar.bz2` **128,774,318 B ≈ 122.8 MiB** · SHA-256 검증 · 해제 후 145,295,768 B · Wi-Fi 권장 · 앱 내부 `filesDir/tts/supertonic-3/`에만 저장 · 삭제 버튼으로 언제든 삭제). 비-R8 빠른 배포 승인(`isMinifyEnabled=false` · `debuggable=false`) · 네이티브 라이브러리 압축 패키징(`useLegacyPackaging=true` · `extractNativeLibs=true`) · **새 권한 0건(19줄 동일)** · 같은 정식 Release 서명키(`f8675ed6…01b4c` · v2 true) · **`v1.0.4` 위에 그대로 덮어쓰기(인앱 자동업데이트)**. JVM 단위 테스트 **946/946 통과(92개 스위트)**.
- APK: `jarvis-release-v1.1.0.apk` · 40,381,303 bytes · SHA-256 `8b42bede95921555b164a7a5ab7e64012dcf76776c66a78f6fabefce588c2442`
- 릴리즈: https://github.com/ghw170918-beep/jarvis-releases/releases/tag/v1.1.0

## 이전 정식 버전 — v1.0.4 (`jarvis-release-v1.0.4.apk`)

- **`v1.0.4`(versionCode 57) — 영화 자비스 폴리시 + 커서AI 안정화**: `"자비스"` 호출어 감지 즉시 세션 전 **`"Yes, sir."`** 응답(최대 900ms 완료 대기 · 초과 시 stop · **150ms 에코 버퍼** · 실패 시 `"네, sir."` 폴백 · 설정 `호출 응답음` 기본 ON) + 라이브 `- 도구:` 보강(**`'틀어/재생해/눌러'=controlScreen(goal)`** · `유튜브=openYoutubeSearch(검색만)` · setup UTF-8 최악 3,892B ≤ 3,900B) + **한국어 남성 TTS 보이스 우선 선택**(`TtsVoiceSelector` — 여성 힌트 먼저 배제, `male/man/m0/krm/kob/koc/kod/koda/kor-man/남성` 패턴, 남성 보이스 있으면 `pitch=0.95`, 없으면 기존 기본 + `pitch 0.88`) + **`standDown` 정상 대기 전환**(`"알겠습니다, sir. 대기하겠습니다."` · 거절 로그 제거) + **standDown 직후 3초 자동 재호출 방지 쿨다운**(수동 `지금 부르기` 우회) + **커서AI**: 상단 상태 캡슐(`■ 정지`) 오클릭 `GUARD_BLOCK` **1회 안전 복구**(캡슐 영역 계획 제외 + 힌트 재계획 · 차단은 유지) · 사용자 표시 완료 요약에서 경계 문구·`<<<UNTRUSTED_SCREEN_DATA>>>` 마커 제거(`formatDoneForUser`, AI 내부 경계는 유지). **`v1.0.3` 위에 그대로 덮어쓰기(인앱 자동업데이트)** — 같은 정식 Release 서명키(`f8675ed6…01b4c`).
- APK: `jarvis-release-v1.0.4.apk` · 49,379,695 bytes · SHA-256 `8c70484463a42e7aa1689dd48421168c8d92b52cf5c9aa26defb70b369ea8c7a`
- 릴리즈: https://github.com/ghw170918-beep/jarvis-releases/releases/tag/v1.0.4

## 이전 정식 버전 — v1.0.3 (`jarvis-release-v1.0.3.apk`)

- **`v1.0.3`(versionCode 56) — Gemini Live 먹통 시 Groq 음성 이어받기**: 구글 `gemini-live-1` 이 `END_SETUP_FAILED`(`setupComplete` 미수신 + 자동 재연결 1/1 실패)일 때 하원님 요청 `"groq 가 이어받게 안돼?"` 로 자동 전환 — `whisper-large-v3-turbo` STT(16 kHz WAV · 10초 타임아웃 · `MBC`·`자막`·`시청해주셔서` 환각 필터) → 기존 `ChatEngine`(도구 15개 · 기억 · 화면 제어) → 저음 자비스 TTS(pitch 0.88) · **최대 3턴** 자동 재듣기 · `"대기해"`/`"꺼져"`/`"그만"` 즉시 대기 복귀 · 성문 게이트(조건부) · Groq 키·전사 원문 비노출. `"구글 음성이 지연돼 Groq로 이어받습니다, sir."` 1회 안내 후 바로 듣기, Groq 키가 없거나 Groq STT 실패(429/네트워크) 시에만 기존 오프라인 모드 최종 폴백. **`v1.0.2` 위에 그대로 덮어쓰기(인앱 자동업데이트)** — 같은 정식 Release 서명키(`f8675ed6…01b4c`).
- APK: `jarvis-release-v1.0.3.apk` · 49,363,311 bytes · SHA-256 `e087fc9ed9b164214b2be54ceeb7718a5713d5b30eff055ebcfc7bd78ac945a4`
- 릴리즈: https://github.com/ghw170918-beep/jarvis-releases/releases/tag/v1.0.3

## 이전 정식 버전 — v1.0.2 (`jarvis-release-v1.0.2.apk`)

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
