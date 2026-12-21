<p align="center"><img src="assets/shelltidy.png" width="104" alt="ShellTidy 아이콘"></p>
<h1 align="center">ShellTidy</h1>
<p align="center"><b>연결 프로그램과 우클릭 메뉴에 남은 오래된 등록을 정리하세요.</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/VERSION-0.0.4-3975e8?style=flat&amp;labelColor=2f353a" alt="버전 0.0.4">
  <img src="https://img.shields.io/badge/PLATFORM-WINDOWS%2010%2F11%20X64-0078d4?style=flat&amp;labelColor=2f353a" alt="Windows 10/11 x64 대상">
  <a href="LICENSE"><img src="https://img.shields.io/badge/LICENSE-MIT-22a58a?style=flat&amp;labelColor=2f353a" alt="MIT 라이선스"></a>
  <img src="https://img.shields.io/badge/NATIVE-C%2B%2B20%20%2F%20WIN32-606a7b?style=flat&amp;labelColor=2f353a" alt="C++20 Win32">
</p>

<p align="center">
  <a href="https://github.com/deuxdoom/ShellTidy/releases/latest/download/ShellTidy.exe"><img src="https://img.shields.io/badge/DOWNLOAD-0.0.4%20EXE-3975e8?style=for-the-badge&amp;labelColor=2f353a" alt="ShellTidy 0.0.4 EXE 다운로드"></a>
  <a href="https://github.com/deuxdoom/ShellTidy/releases/tag/v0.0.4"><img src="https://img.shields.io/badge/RELEASE-0.0.4-606a7b?style=for-the-badge&amp;labelColor=2f353a" alt="0.0.4 릴리스 안내"></a>
</p>

<p align="center">
  <a href="#features">주요 기능</a> &nbsp;·&nbsp;
  <a href="#usage">사용 방법</a> &nbsp;·&nbsp;
  <a href="#build">직접 빌드</a> &nbsp;·&nbsp;
  <a href="#backup">백업과 복원</a> &nbsp;·&nbsp;
  <a href="#limits">지원 범위</a> &nbsp;·&nbsp;
  <a href="CHANGELOG.md">변경 내역</a> &nbsp;·&nbsp;
  <a href="index.html">소개 페이지 소스</a>
</p>

## 소개

**ShellTidy 0.0.4** · 2026-12-21 · Windows x64 · 703 KiB

폴더를 지운 앱이 **연결 프로그램**에 남았다면 0.0.4에서 이전 등록을 정리할 수 있습니다.
현재 기본 앱과 선택 기록은 그대로 유지합니다.

[실행 파일 다운로드](https://github.com/deuxdoom/ShellTidy/releases/download/v0.0.4/ShellTidy.exe) · [SHA-256 확인](https://github.com/deuxdoom/ShellTidy/releases/download/v0.0.4/SHA256SUMS.txt) · [변경 내역](CHANGELOG.md)

프로그램을 옮기거나 삭제한 뒤에도 Windows의 **연결 프로그램(Open With)** 과
**우클릭 메뉴**에 예전 항목이 남을 수 있습니다. ShellTidy는 실제 레지스트리 등록을
찾아 경로와 출처를 보여 주고, 사용자가 선택한 등록을 백업한 뒤 삭제하는 작은 Windows 앱입니다.
지우기 망설여지는 셸 메뉴와 셸 확장은 등록을 남긴 채 **사용 안 함**으로 바꾸고 다시 되돌릴 수 있습니다.
ShellExView·OpenWithView처럼 목록 중심으로 구성했으며, 겉모습은 Windows 11의 밝고 단순한 스타일을 따릅니다.

예를 들어 `Picvium.Image.jpg`와 `Picvium.Installed.Image.jpg`가 서로 다른 실행 경로를
가리킨다면 각각 확인할 수 있습니다. 이름만 같다고 합치지 않으며, 같은 명령을 가리키는
여러 확장자 참조는 함께 선택할 수 있도록 묶습니다.

**단일 EXE**로 실행하며 설치 과정이나 .NET·Python·VC++ 재배포 패키지가 필요하지 않습니다.
실행 파일에는 정적 MSVC 런타임과 아이콘이 들어 있습니다. Windows 기본 시스템 DLL은 사용합니다.

## 화면 미리보기

0.0.4의 우클릭 메뉴 목록을 **가상의 앱 이름·경로·등록으로 재구성한 예시 화면**입니다.

![메뉴 막대, 도구 모음, 목록, 하단 정보 창으로 구성한 ShellTidy 예시 화면](assets/screenshots/context-menus.png)

<a id="features"></a>

## 주요 기능

- **모든 확장자 검색:** HKCU FileExts, HKCU/HKLM Classes의 OpenWithList·OpenWithProgids,
  Applications 및 RegisteredApplications의 파일 연결 참조를 조사합니다.
- **일반 메뉴 검색:** 파일·폴더·폴더 배경·드라이브 및 ProgID의 정적 shell verb와
  COM ContextMenuHandlers를 구분합니다. SystemFileAssociations의 확장자·파일 종류별 메뉴도 검색합니다.
  **대상 / 확장자** 열에서 같은 이름의 메뉴가 나타나는 위치를 구별할 수 있습니다.
- **상태 구분:** 정상, 경로 없음, 등록 없음, 중복 의심, 확인 필요, 시스템 보호를 표시합니다.
  '등록 없음'은 참조하는 ProgID·Applications 키·CLSID 자체가 없는 경우입니다.
  연결되지 않은 드라이브나 네트워크 위치의 앱은 '경로 없음'이 아니라 확인 필요로 남깁니다.
  상태 표시는 삭제 권고가 아니며, 경로를 해석하지 못하면 확인 필요로 남깁니다.
- **기본 앱 보호:** UserChoice와 Windows 11의 UserChoiceLatest를 Windows가 알려 주는 실제 기본 앱
  (`AssocQueryString`)과 대조합니다. 현재 기본 앱과 웹 프로토콜 기본 앱을 보호하며 선택 기록은 수정하지 않습니다. 기본 앱 정보를 읽지 못하면
  해당 확장자와 관련된 항목만 보호합니다.
- **사용 안 함 / 사용:** 셸 메뉴는 verb 키의 `LegacyDisable` 값으로, 셸 확장과 패키지 COM 후보는
  `HKCU\...\Shell Extensions\Blocked`의 CLSID로 사용 안 함을 지정합니다. 등록은 지우지 않으며
  사용으로 되돌리면 이 값만 제거합니다. 셸 확장 차단은 같은 CLSID를 쓰는 모든 메뉴에 적용됩니다.
  `open`·`runas` 같은 핵심 동작과 보호된 메뉴는 차단할 수 없습니다. 보호된 셸 확장과
  같은 CLSID를 사용하는 다른 메뉴에서도 해당 CLSID의 차단 상태를 바꿀 수 없습니다.
- **실제 삭제:** 선택한 참조 값이나 개별 메뉴/앱 키를 삭제하고 OpenWithList의 MRUList를 정리합니다.
  선택 후 실행 명령이나 참조 대상이 바뀌거나 없던 파일이 돌아오면 변경을 중단합니다.
  다른 메뉴가 들어 있는 앱 키는 남겨 두고 개별 연결 참조를 구분합니다. 공유 ProgID와 CLSID 전체는 제거하지 않습니다.
- **자동 백업과 복원:** 삭제와 사용 안 함/사용 변경 모두 값 이름·유형·바이트를 보관하며,
  현재 값과 충돌하면 덮어쓰지 않습니다.
- **목록 중심 UI:** 메뉴 막대, Fluent 아이콘 도구 모음, 검색·유형·상태 필터, 가상 목록,
  하단 정보 창, 상태 표시줄로 구성했습니다. 정리 후보를 맨 위에 연한 붉은 배경으로 표시하며,
  보호 항목은 체크박스 없이 회색으로 표시합니다. 열에는 사용 여부, 확장자, 파일 설명·회사,
  레지스트리 키가 있으며, 모든 열을 가나다·ABC·자연수 기준으로 정렬할 수 있습니다.
- **조작:** 더블클릭·Alt+Enter 속성, 레지스트리 편집기에서 열기, 파일 위치 열기,
  선택 항목 보고서 저장(txt/csv), 항목 정보 복사를 제공합니다. 단축키는 F5 새로고침,
  Del 삭제, F7 사용 안 함, F8 사용, Space 체크, Ctrl+F 찾기, Ctrl+A 모두 선택, Ctrl+C 복사,
  Ctrl+S 저장입니다. 검색창에서는 Enter 또는 ↓로 목록으로 이동하고 Esc로 검색어를 지웁니다.
- **보기 옵션:** 보호 항목 숨기기, Microsoft 항목 숨기기, 패키지 COM 후보 표시, 하단 정보 창을
  메뉴에서 켜고 끌 수 있습니다.
- **선택적 탐색기 재시작:** 변경 성공 후 연결 변경을 통지합니다. 옵션 메뉴의 자동 재시작은
  **기본 체크 해제**이며, 체크한 작업에서만 재시작합니다.
- **가벼운 네이티브 UI:** 비동기 검색과 안전한 단계에서의 취소, 한글 경로,
  Windows UI 언어에 따른 한국어/영어 선택, DPI 배율 대응을 구현했습니다.
- **작은 창과 짧은 팝업:** 창은 모니터 작업 영역 중앙에 열립니다. 확인/결과 팝업은
  스크롤 없는 요약과 전체 내용 복사 버튼을 제공합니다. 같은 사용자·세션에서 다시 실행하면
  기존 창을 활성화합니다.

<a id="usage"></a>

## 사용 방법

### 폴더를 지운 앱이 ‘연결 프로그램’에 남을 때

유형을 **연결 프로그램**으로 바꾸고 **정리 후보만**을 켠 뒤 앱 이름이나 확장자를 검색합니다.
첫 화면에서 보호된 `open` 행을 찾았다면 그 행을 우클릭하고 **연결 프로그램 정리 후보 보기**를 선택하세요.
같은 실행 파일을 가리키는 정리 후보가 있을 때만 이 메뉴가 나타납니다.
실행 파일의 전체 경로를 큰따옴표로 감싸 검색하면 경로가 정확히 일치하는 항목만 표시합니다.
경로와 확장자를 확인하고 지울 행을 선택한 뒤 **삭제**를 누릅니다.

Windows가 알려 준 기본 앱이 최신 선택 기록과 일치하고 새 실행 파일이 있을 때,
이전 선택 기록에 남은 앱도 로컬 고정 디스크에서 실행 파일이 사라졌다면 사용자 연결 등록을 정리할 수 있습니다.
예를 들어 `.md`가 이전 앱의 `md_auto_file`을 가리키면 확인 창에 확장자의 이전 연결 값이 포함됐다고 표시합니다.
확장자 키와 공유 ProgID, URL 프로토콜은 남기므로 우클릭 메뉴 목록에는 보호된 `open` 행이 계속 보일 수 있습니다.
다른 확장자나 프로토콜의 기본 앱으로 사용 중이면 보호합니다.

### 일반적인 정리 순서

1. **우클릭 메뉴**에서 **정리 후보만**을 켭니다. 괄호 안 숫자는 현재 검색 범위의 후보 수입니다.
   연결 프로그램을 정리할 때는 유형을 **연결 프로그램**으로 바꾸세요.
2. 앱 이름이나 경로를 검색하고 **대상 / 확장자**와 하단의 등록 위치를 확인합니다.
   예를 들어 같은 앱의 파일 메뉴와 폴더 배경 메뉴 중 하나만 골라 정리할 수 있습니다.
3. 지울 항목을 체크합니다. **편집 → 현재 목록에서 정리 후보만 체크**를 누르면 보이는 항목 중
   **경로 없음**과 **등록 없음**만 체크하고 나머지 체크는 해제합니다. 필터 자체는 체크를 바꾸지 않습니다.
4. 탐색기를 자동으로 다시 시작하려면 작업 전에 **옵션 → 변경 후 Windows 탐색기 자동 재시작**을 켭니다.
5. **삭제**(Del) 또는 **사용 안 함**(F7)을 누릅니다. 확인 창에서 대상 이름과 등록 위치 수를 살펴보고,
   여러 항목의 전체 경로는 **대상 목록 복사**로 확인한 뒤 진행합니다.
6. 잘못 선택했다면 **복원**으로 마지막 작업을 되돌리거나 **백업**에서 이전 작업을 고릅니다.
   차단한 메뉴는 **사용**(F8)으로 다시 켤 수도 있습니다.

| 실행 방법 | 변경 대상 |
|---|---|
| 도구 모음, 편집 메뉴, Del·F7·F8 | 화면에 보이는 체크 항목을 우선합니다. 보이는 체크가 없으면 선택한 행을 사용합니다. |
| 목록에서 마우스 오른쪽 버튼으로 연 메뉴 | 선택한 행만 변경합니다. 다른 행의 체크는 적용하지 않습니다. |

상태 표시줄은 보이는 항목과 숨은 체크 수를 구분합니다. 필터로 숨긴 체크 항목은 변경하지 않습니다.
새로고침을 마치면 이전 선택과 체크가 초기화됩니다.

HKCU 정리에는 관리자 권한을 요구하지 않습니다. 쓰기 권한이 부족한 등록을 처리할 때만
UAC 작업자를 요청합니다. 다른 관리자 계정의 자격 증명을 사용한 작업은 사용자 하이브 혼동을
막기 위해 지원하지 않습니다.

탐색기 재시작을 선택하면 파일 복사·이동 작업과 열린 탐색기 창이 중단될 수 있습니다.
확인 화면에도 이 내용을 표시합니다. 삭제가 전혀 성공하지 않으면 재시작하지 않습니다.

<a id="backup"></a>

## 백업과 복원

기본 백업 위치는 `%LOCALAPPDATA%\ShellTidy\Backups`입니다.
삭제 전 `.stb` 파일을 디스크에 기록·확정하고, 각 변경의 진행 상태를 갱신합니다.
파일은 손상 검사용 체크섬을 포함한 ShellTidy 전용 바이너리 형식이며 `.reg` 파일이 아닙니다.
0.0.2부터 실행 명령 재검증 정보를 포함한 백업 v2를 저장하며, 0.0.1의 백업 v1도 복원합니다.
확장자의 이전 `*_auto_file` 값을 포함한 백업은 해당 값을 지원하는 0.0.4 이상에서 복원하세요.
v2로 갱신한 백업은 0.0.1에서 열 수 없습니다.

복원은 해당 작업이 백업한 등록만 대상으로 합니다. 이후 추가된 무관한 값을 보존하고,
동일 값이 다른 내용으로 존재하면 충돌로 표시합니다. 연결 프로그램의 자리에 다른 앱이 들어온 경우
새로 등록된 앱과 현재 사용 순서를 유지합니다. 앱 파일, 설치 폴더, 문서, Obsidian Vault는
삭제하거나 복원하지 않습니다.

사용 안 함 작업을 복원하면 ShellTidy가 만든 `LegacyDisable` 또는 Blocked 값을 제거합니다.
그 값이 이후 다른 내용으로 바뀌었다면 충돌로 보고하고 보존합니다. **파일 → 복원이 끝난 백업 정리**는
복원할 변경이 남지 않은 백업만 확인 후 삭제하며, 읽을 수 없는 백업은 남겨 둡니다.

백업 위치를 바꾸려면 실행 전 `SHELLTIDY_BACKUP_DIR`에 절대 경로를 지정할 수 있습니다.
개발/자동 테스트는 F 드라이브의 격리 백업 위치를 사용합니다.

<a id="build"></a>

## 직접 빌드

필요한 개발 도구는 **Visual Studio C++ x64 빌드 도구와 Windows SDK, PowerShell**입니다.
Visual Studio 2026 Insiders / MSVC 14.52 / Windows SDK 10.0.26100.0으로 빌드했습니다.

```powershell
git clone https://github.com/deuxdoom/ShellTidy.git
cd ShellTidy
msbuild ShellTidy.vcxproj /p:Configuration=Release /p:Platform=x64
```

Visual Studio 개발자 PowerShell에서 위 명령을 실행하거나 `ShellTidy.vcxproj`를 열어
Release / x64로 빌드하세요. 결과는 **`dist/ShellTidy.exe`**, 중간 파일은 `build/`에 생성됩니다.
`/std:c++20 /O2 /MT`를 사용하며 별도 라이브러리 설치가 필요하지 않습니다.
개발 중 C 드라이브에 임시 파일을 만들지 않으려면 빌드 전에 `$env:TEMP`와 `$env:TMP`를
F 드라이브의 작업 디렉터리로 지정하세요. 프로젝트 전용 도구는 `tools/`에 모았습니다.
로컬 도구 준비·빌드·검증·이미지 재생성 방법은 [tools/README.md](tools/README.md)를 참고하세요.
개발 PC에서는 Python·Node·Git·MSVC·SDK도 `tools/runtime`, `tools/vendor`, `tools/toolchain`에
준비한 복사본으로 실행합니다.

격리 레지스트리 테스트는 배포용 EXE와 분리된 테스트 빌드에서 실행합니다.
배포용 `dist/ShellTidy.exe`에는 테스트 코드와 `--self-test` 옵션이 들어 있지 않습니다.

```powershell
msbuild ShellTidy.vcxproj /p:Configuration=Release /p:Platform=x64 /p:SelfTest=true
New-Item -ItemType Directory -Force build\test-backups | Out-Null
$env:SHELLTIDY_BACKUP_DIR = "$PWD\build\test-backups"
$report = "$PWD\build\test-results.txt"
$test = Start-Process .\build\test\ShellTidy.Tests.exe -ArgumentList @('--self-test',('"' + $report + '"')) -PassThru -Wait
Get-Content build\test-results.txt
$test.ExitCode
```

자동 테스트는 `HKCU\Software\ShellTidy\Tests\Run-*` 아래의 테스트 등록만 변경합니다.
사용자 앱의 실제 연결 등록이나 실제 Explorer 프로세스를 삭제·종료하지 않습니다.
검증 범위와 수동 확인 항목은 [TESTING.md](TESTING.md)에 기록합니다.

언어를 직접 확인할 때는 `--korean`, `--english`를 사용할 수 있습니다.
아이콘·Social Preview·가상 UI 이미지 원본은 `assets/`, 재생성 스크립트는 `tools/`에 있습니다.
이미 생성된 ICO가 포함되어 있으므로 일반 EXE 빌드에 Python은 필요하지 않습니다.

<a id="limits"></a>

## 지원 범위와 제한

- Windows 10/11 x64를 대상으로 합니다. 실제 사용 확인은 Windows 11에서 진행했으며,
  **Windows 10에서는 아직 검증하지 않았습니다.**
- 현재 기본 앱 및 확인된 Windows 구성요소를 보호합니다. **UserChoice는 직접 수정하지 않습니다.**
- 기본 앱 정보를 읽거나 해석하지 못하면 관련 확장자의 삭제를 보호합니다. 공유 등록은 32/64비트 중
  한쪽에서 보호/조회 전용으로 판정되어도 삭제할 수 없고, 다른 뷰에서 정상이면 확인 필요로 표시합니다.
- Windows 11 ExplorerCommand·DelegateExecute·캐스케이드 메뉴와 패키지 COM 후보는 삭제할 수 없습니다.
  보호되지 않은 일부 항목은 차단할 수 있습니다. 패키지 COM 후보는 기본적으로 숨기며 실제 메뉴인지 확인이 필요합니다.
- 사용 안 함은 Windows가 읽는 `LegacyDisable`과 `Shell Extensions\Blocked`를 사용합니다.
  격리 레지스트리에서 값의 추가·제거·복원을 자동 테스트하고, 0.0.2의 Windows 11 실제 사용에서 메뉴가
  숨겨지고 되돌아오는 것을 확인했습니다. 다만 앱마다 등록 방식이 달라 모든 앱에서 같은 결과를
  보장하지는 않으며, 이미 열린 Explorer 창에는 재시작 전까지 반영되지 않을 수 있습니다.
- Open With 항목은 확장자별로 되돌릴 수 있는 표준 차단 방식이 없어 삭제만 지원합니다.
- HKLM에 등록된 차단 값을 해제할 때는 UAC가 필요합니다.
- 동적으로만 등록되는 패키지 메뉴 전체를 열거하거나 제거하는 기능은 없습니다.
- 공유 ProgID를 보존하므로 선택하지 않은 다른 출처가 남아 있거나 앱이 재등록하면
  메뉴 항목이 다시 나타날 수 있습니다.
- 0.0.4에서 폴더를 지운 앱의 연결 등록 삭제를 Windows 11에서 직접 확인했습니다.
  격리 등록과 가상 목록을 사용한 자동 테스트 174개가 통과했습니다.
  이번 버전에서 실제 탐색기 재시작과 대화형 UAC는 검증하지 않았습니다.
- 한글·영문 창에서 100·125·150·200% 배율을 모의해 컨트롤 겹침과 선택 범위를 자동 검증했습니다.
  실제 모니터별 글자 잘림과 창 이동은 별도 확인이 필요합니다.

## 소스와 라이선스

전체 앱 소스는 `src/`, 리소스는 `resources/`에 공개합니다.
ShellTidy는 [MIT License](LICENSE)입니다. 내부 버튼의 Fluent UI 아이콘에도 MIT 라이선스를
적용하며 원문 고지는 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)와 EXE 안에 포함합니다.
**도움말 → ShellTidy 정보**에서 버전과 고지를 확인할 수 있습니다.

Copyright (c) 2026 SAKURA.
