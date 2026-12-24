# LUME · ROME 다운로드

로그인이나 회원가입 없이 사용할 수 있습니다. 필요한 프로그램을 골라 사용 중인 컴퓨터에 맞는 링크를 누르세요.

| 프로그램 | Windows 64비트 | Mac · Apple Silicon |
|---|---|---|
| **LUME** 사진 정리·앨범 제작 | [LUME.exe 다운로드](https://github.com/JVkimJH/LUME-Downloads/releases/download/windows-x64/LUME.exe) | [LUME.app.zip 다운로드](https://github.com/JVkimJH/LUME-Downloads/releases/download/macos-arm64/LUME.app.zip) |
| **ROME** 사진 뷰어·셀렉 | [ROME.exe 다운로드](https://github.com/JVkimJH/ROME-Downloads/releases/download/windows-x64/ROME.exe) | [ROME.app.zip 다운로드](https://github.com/JVkimJH/ROME-Downloads/releases/download/macos-arm64/ROME.app.zip) |

## 처음 실행할 때

- **Windows**에서는 내려받은 EXE를 앱별 폴더에 저장하고 두 번 클릭하세요. 기존 ROME 설정과 별점을 이어 쓰려면 기존 data 폴더 옆에 ROME.exe를 두세요.
- **Mac**에서는 ZIP을 두 번 클릭해 압축을 풀고, 앱을 응용 프로그램 폴더로 옮겨 여세요. Apple 메뉴에서 ‘이 Mac에 관하여’를 눌러 칩이 Apple M 시리즈인지 확인할 수 있습니다. Intel Mac은 지원하지 않습니다.

Apple 공증 및 Windows 배포용 인증서 서명 전이라 운영체제가 실행을 차단할 수 있습니다. 출처가 불분명한 파일은 실행하지 마세요.

## 업데이트

이전 버전을 쓰고 계셔도 위 링크에서 한 번 새로 받아 주세요. 이후 앱을 열 때 최신 버전을 확인하고 서명이 유효한 업데이트를 자동으로 적용합니다. 연결되지 않으면 기존 버전으로 열립니다.

GitHub CLI와 터미널 명령은 필요 없습니다. 상단의 Code 메뉴나 릴리스의 Source code, update.json은 받지 않으셔도 됩니다.

## 📋 패치 내역

### 2026-12-24

**LUME — JPG · RAW 매칭**
- JPG와 RAW 매칭 결과를 **확정 · 확인 필요 · 미매칭** 3단계로 나누어 보여 줍니다. 파일명이나 경로로 검색하고, 후보와 판정 사유를 복사할 수 있습니다.
- 소니 · 니콘 · 캐논의 8자리 사진 키를 파일명과 폴더명에서 찾아냅니다. 파일 이름의 앞뒤 순번이 달라도 이름으로 먼저 찾고, 중복되거나 매칭되지 않는 사진은 촬영 시각 · 바디 모델과 시리얼 · 조리개 · 셔터 · ISO를 대조합니다.
- 촬영 시각의 소수 초를 밀리초 단위까지 정확히 비교합니다. (`5`는 500ms, `05`는 50ms)
- 연사 촬영이거나 정보가 빠진 사진은 JPG와 RAW의 내장 미리보기 그림을 비교해 짝을 찾습니다. 차이가 적어 구분하기 어려운 사진은 검토 목록에 남깁니다.
- 확인이 필요한 RAW는 복사하지 않으며, 폴더를 지정해 작업하다 문제가 생기면 순서 적용을 멈추고 이미 복사한 파일은 그대로 둡니다.
- 먼저 선택한 RAW가 후보에서 빠져 다음 연사 사진이 잘못 확정되던 문제와, Mac에서 TIFF 사진의 촬영 정보를 잘못 읽던 문제를 고쳤습니다.

**ROME — 사진 보기 · 편집**
- 그리드에서 **Ctrl + 휠**(Mac은 **⌘ + 휠**)로 한 줄 사진 수를 조절하고 기억합니다. 최소 2장까지 줄일 수 있습니다.
- JPE, JFIF, HEIC, HEIF, AVIF, GIF 파일의 첫 화면을 볼 수 있습니다. (RAW는 제외)
- 사진 정보에 촬영자가 표시되며, 항목을 클릭하거나 여러 항목을 선택해 **Ctrl/⌘ + C**로 복사할 수 있습니다.
- 별점 색상에 빨강 · 노랑 · 민트를 추가했고, JPEG · PNG · WebP · 일반 TIFF 파일에는 새 별점과 해제가 자동으로 기록됩니다.
- 한 장 보기에서 **Alt/Option + 휠**로 수평을 맞추고 **Enter**로 적용하며 **Esc**로 취소합니다.
- 그리드에서 **V** 키로 선택한 사진을 90°씩 한꺼번에 회전합니다.

**공통**
- GitHub 로그인 없이 서명이 확인된 업데이트만 자동으로 받습니다.
- Intel Mac 지원을 종료했습니다. Apple Silicon Mac과 Windows 64비트만 지원합니다.
