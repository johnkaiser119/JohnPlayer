# JohnPlayer

오프라인 음성인식(Faster-Whisper) 및 로컬 다국어 번역(NLLB-200)을 지원하는 크로스플랫폼 데스크톱 비디오 플레이어입니다.

## 주요 기능

- **비디오 재생 & 자막 매칭**: `media_kit` 기반 로컬 영상 재생, 동일 파일명 외부 자막(`.srt`) 및 한국어 자막(`.ko.srt`) 자동 탐색·로드
- **오프라인 자막 자동 번역**: 외국어 자막(영어/일본어)만 존재할 경우 로컬 NLLB-200 모델로 `.ko.srt` 자동 생성
- **오프라인 음성인식(STT) 파이프라인**: 우측 상단 `🎤 STT` 버튼으로 `ffmpeg` 오디오 추출 → Faster-Whisper 음성인식 → NLLB-200 한국어 번역까지 원클릭 처리
- **단독 실행 번들링**: 사이드카 스크립트(`stt_sidecar.py`, `translator_sidecar.py`) 앱 내부 포함 및 OS 표준 데이터 경로 자동 탐색 지원

## 다운로드

최신 버전은 [Releases](https://github.com/johnkaiser119/JohnPlayer/releases) 페이지에서 다운로드할 수 있습니다.

- **macOS (Apple Silicon / arm64)**: `JohnPlayer-v0.1.0-macos-arm64.dmg`
- **Windows (x64 Portable)**: `JohnPlayer-v0.1.0-windows-x64.zip`
- **무결성 검증**: `SHA256SUMS.txt`

## 오프라인 STT · 번역 런타임 안내

- 기본 영상 재생 및 자막 보기는 추가 설치 없이 바로 동작합니다.
- 오프라인 STT/번역 기능을 사용하려면 로컬 환경에 `Python (.venv)`, `ffmpeg`, `NLLB-200` 및 `Faster-Whisper` 모델이 필요하며, 앱 내 **자막 · 번역 설정** 화면에서 경로를 자동 탐색하거나 직접 지정할 수 있습니다.
  - **macOS 기본 탐색 경로**: `~/Library/Application Support/JohnPlayer/`
  - **Windows 기본 탐색 경로**: `%LOCALAPPDATA%\JohnPlayer\`

## 라이선스

[MIT License](./LICENSE)
