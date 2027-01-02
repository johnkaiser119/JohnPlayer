# JohnPlayer

macOS · Windows · Android를 지원하는 오프라인 로컬 비디오 플레이어 및 자막 번역기입니다.

## 최신 다운로드

전체 릴리스 이력은 [Releases](https://github.com/johnkaiser119/JohnPlayer/releases) 페이지에서 확인할 수 있습니다.

| 플랫폼 | 최신 버전 | 다운로드 파일 | 용량 | 릴리스 노트 |
|---|---|---|---|---|
| **macOS** (Apple Silicon / arm64) | `v0.5.0` | [JohnPlayer-v0.5.0-macos-arm64.dmg](https://github.com/johnkaiser119/JohnPlayer/releases/download/v0.5.0/JohnPlayer-v0.5.0-macos-arm64.dmg) | 44.5 MB | [v0.5.0](https://github.com/johnkaiser119/JohnPlayer/releases/tag/v0.5.0) |
| **Windows** (x64 Portable) | `v0.5.0` | [JohnPlayer-v0.5.0-windows-x64.zip](https://github.com/johnkaiser119/JohnPlayer/releases/download/v0.5.0/JohnPlayer-v0.5.0-windows-x64.zip) | 33.60 MB | [v0.5.0](https://github.com/johnkaiser119/JohnPlayer/releases/tag/v0.5.0) |
| **Android** (arm64-v8a) | `v0.4.1` | [JohnPlayer-v0.4.1-android-arm64.apk](https://github.com/johnkaiser119/JohnPlayer/releases/download/v0.4.1/JohnPlayer-v0.4.1-android-arm64.apk) | 78.1 MB | [v0.4.1](https://github.com/johnkaiser119/JohnPlayer/releases/tag/v0.4.1) |

## 플랫폼별 기능 지원 비교

| 기능 | Desktop (`macOS` / `Windows` `v0.5.0`) | Android (`v0.4.1`) |
|---|---|---|
| 로컬 영상 재생 (`media_kit`) | 지원 (영상 이어보기 Resume 연동 포함) | 지원 (영상 이어보기 Resume Playback 포함) |
| 동일 폴더 `.srt` / `.ko.srt` 자동 매칭 및 수동 로드 | 지원 | 지원 |
| 자막 표시 설정 (싱크, 표시 전환 등) | 지원 (자막 ON/OFF, 싱크·크기 조절) | 지원 (+ 2단 계층화 컨트롤 바, 자막 켜기/끄기 토글, 자막 크기 조절 `14pt~36pt`) |
| 오프라인 자막 번역 | **NLLB-200** 로컬 사이드카 (자동 번역 지원) | **Google ML Kit 온디바이스 번역** (일·중·영 → 한 `.ko.srt` 및 내장 자막 실시간 온디바이스 번역·이중 자막·300문장 LRU 캐시, 최초 언어팩 ~30 MB 다운로드 후 완전 오프라인 동작) |
| 오프라인 음성인식 (STT) | **Faster-Whisper** (`🎤 STT` 원클릭) | **온디바이스 AI 자막 생성** (`MediaCodec` 오디오 추출 + `sherpa-onnx` SenseVoice Small int8 + Silero VAD 온디맨드 모델 + ML Kit 한국어 자동 번역 · 장시간 백그라운드 Foreground Service(`dataSync`) 및 실시간 진행률/취소 알림·완료 시 원탭 복귀 지원) |
| 내장 자막 지원 (`ffmpeg` / 트랙 선택) | 지원 (추출 + 내장 자막 트랙 전환) | **MKV/MP4 내장 자막 트랙 선택·토글 및 실시간 온디바이스 번역** *(이미지 자막 안내)* |
| 플랫폼 전용 UX | 드래그 앤 드롭, 창 제어(항상 위/단축키), 탐색기 정렬(영상 폴더 우선·자연 정렬·용량·수정일)·보기 모드 3종(`간단히`·`목록`·`크게`), 마우스 호버 슬림 오버레이·시크바 실시간 프레임 미리보기·무지연 재생, `JohnPlayerLogo` 통일, GitHub Releases OS별 업데이트 확인 | microSD·전체 파일 접근(`MANAGE_EXTERNAL_STORAGE`·3중 볼륨 탐지), 영상 폴더 우선·자연 정렬(이름·용량·수정일), 보기 모드 3종(`간단히`·`목록`·`크게`) 및 네이티브 영상 썸네일·재생시간 배지, 가로 드래그 미니멀 탐색 HUD·무지연 재생 재개, 개편된 탭 오버레이 UI(상단 원형 퀵 버튼 + 하단 1행 슬림 컨트롤 바), 인앱 자동 업데이트(SHA-256 검증), Android 12+ 스플래시·공용 로고 통일 |

> **참고:** Android 버전의 온디바이스 AI 자막 생성(STT) 및 번역 모델은 앱 내 최초 사용 시 1회 다운로드 후 완전 오프라인으로 동작합니다.

## 플랫폼별 설치 및 최초 실행 안내

### macOS (Apple Silicon / arm64)
1. `JohnPlayer-v0.5.0-macos-arm64.dmg`를 마운트한 뒤 `JohnPlayer.app`을 `Applications` 폴더로 복사합니다.
2. Apple 공증(Notarization)이 적용되지 않은 로컬 빌드이므로 Gatekeeper 경고가 표시되면 아래 방법 중 하나로 허용 후 실행합니다.
   - 터미널에서 `xattr -cr /Applications/JohnPlayer.app` 실행
   - 또는 **시스템 설정 → 개인정보 보호 및 보안 → '확인 없이 열기'** 선택

### Windows (x64 Portable)
1. `JohnPlayer-v0.5.0-windows-x64.zip`의 압축을 원하는 폴더에 해제한 뒤 `JohnPlayer.exe`를 실행합니다.
2. Windows Defender SmartScreen 경고가 표시되면 **'추가 정보' → '실행'**을 선택합니다.

### Android (arm64-v8a 로컬 사이드로딩)
1. `JohnPlayer-v0.4.1-android-arm64.apk`를 다운로드하여 설치합니다. *(최초 1회 '출처를 알 수 없는 앱 설치 허용' 필요)*
2. 앱 최초 실행 시 표시되는 안내에 따라 **'모든 파일 접근 권한'**을 허용합니다. *(로컬 폴더 스캔 및 `.srt` / `.ko.srt` 자막 자동 매칭에 필수)*
3. 온디바이스 자막 번역을 처음 사용할 때 언어팩 다운로드(언어당 약 30 MB)를 위해 1회 네트워크 연결이 필요하며, 다운로드 완료 후에는 완전 오프라인으로 동작합니다.

## 데스크톱 오프라인 STT · 번역 런타임 안내

- 기본 영상 재생 및 자막 보기는 추가 설치 없이 바로 동작합니다.
- 데스크톱에서 오프라인 STT/번역 기능을 사용하려면 로컬 환경에 `Python (.venv)`, `ffmpeg`, `NLLB-200` 및 `Faster-Whisper` 모델이 필요하며, 앱 내 **자막 · 번역 설정** 화면에서 경로를 자동 탐색하거나 직접 지정할 수 있습니다.
  - **macOS 기본 탐색 경로**: `~/Library/Application Support/JohnPlayer/`
  - **Windows 기본 탐색 경로**: `%LOCALAPPDATA%\JohnPlayer\`

## 무결성 검증

각 릴리스 페이지에 함께 제공되는 `SHA256SUMS.txt`로 다운로드 파일의 무결성을 검증할 수 있습니다.

- `v0.5.0` (macOS / Windows): [SHA256SUMS.txt](https://github.com/johnkaiser119/JohnPlayer/releases/download/v0.5.0/SHA256SUMS.txt)
- `v0.4.1` (Android): [SHA256SUMS.txt](https://github.com/johnkaiser119/JohnPlayer/releases/download/v0.4.1/SHA256SUMS.txt)

## 라이선스

[MIT License](./LICENSE)
