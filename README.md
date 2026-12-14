# Piano2MIDI

피아노 녹음이나 영상에서 음표를 추출하고, 오른손과 왼손을 나눠 MIDI로 저장하는 Windows 64비트 프로그램입니다.

## [Windows용 ZIP 다운로드 · v1.7 (355 MB)](https://github.com/jun34317388-rgb/Piano2MIDI-Releases/releases/download/v1.7/Piano2MIDI-Windows-1.7.zip)

1. 내려받은 ZIP을 우클릭하고 **모두 압축 풀기**를 선택하세요.
2. 압축을 푼 폴더에서 **Piano2MIDI.exe**를 더블클릭하세요. 옆의 `_internal` 폴더도 함께 두세요.
3. 로컬 파일을 선택하거나 사용 권한이 있는 YouTube 영상 주소를 입력하세요.
4. **MIDI로 변환하기**를 누르고 미리 들어본 뒤 **MIDI 저장**을 선택하세요.

Python 설치나 PowerShell 명령 입력은 필요 없습니다. YouTube 영상은 인터넷 연결이 필요합니다. 기본 저장 위치는 다운로드 폴더입니다.

[릴리스 목록](https://github.com/jun34317388-rgb/Piano2MIDI-Releases/releases)에서 **Piano2MIDI-Windows-1.7.zip**을 선택하세요. GitHub의 자동 생성 Source code 압축 파일에는 프로그램이 들어 있지 않습니다.

## 1.7에서 달라진 점

- 낙하 노트가 없는 연주에서 페달과 주변 타건을 분석해 음표 종료 시점을 추정합니다. 길게 유지한 화음이 짧게 들리면 **가볍게 정리**를 선택하세요.
- 좌우 채널을 합치면 소리가 거의 사라지는 녹음은 왼쪽 채널로 다시 분석합니다.
- 변환을 연속으로 진행할 때 AI 모델을 재사용합니다. 튜닝 추정이 안정적이면 A4 주파수를 표시합니다.
- 잔향이 강하면 반복음이 남을 수 있습니다. 낙하 노트가 보이는 영상은 영상 보조를 자동으로 설정하세요.

[이전 버전 1.6](https://github.com/jun34317388-rgb/Piano2MIDI-Releases/releases/tag/v1.6) · [이전 버전 1.3](https://github.com/jun34317388-rgb/Piano2MIDI-Releases/releases/tag/v1.3)

## 구성 요소

모델 출처와 이용 조건은 ZIP의 `_internal/models/NOTICE.txt`, Node.js 고지는 `_internal/runtime/LICENSE`, 기타 고지는 `licenses`에 있습니다.

- [Qt 6.8.3 및 Qt for Python 소스](https://download.qt.io/archive/qt/6.8/6.8.3/submodules/) · [LGPL 3](https://www.gnu.org/licenses/lgpl-3.0.html) · [GPL 3](https://www.gnu.org/licenses/gpl-3.0.html)
- [FFmpeg 소스](https://ffmpeg.org/releases/) · [imageio-ffmpeg](https://github.com/imageio/imageio-ffmpeg)

SHA-256 `FD20D879D0D028ED121D7DA9ABEEABE4A3895C91D0EF08FFD7C196CEC0BCEB85`
