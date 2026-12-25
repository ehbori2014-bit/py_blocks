# 파이썬 블록 코딩 (PyBlocks)

오른쪽의 **블록을 끌어다 놓으면** 왼쪽에 **파이썬 코드가 자동으로 만들어지는** 입문자용 프로그램입니다.
엔트리·스크래치처럼 블록으로 프로그래밍을 시작하고, 익숙해지면 실제 파이썬 코드를 읽고 쓰는 것을 목표로 합니다.

## 주요 기능

- **블록 → 코드 변환**: 블록을 조립하면 실시간으로 파이썬 코드가 나옵니다.
- **카테고리별 블록**: 기본 문법, 수학·연산자, 무작위, 시간, 날짜, JSON, 인터넷(requests), 거북이, 배열(numpy), 표(pandas), 그래프(matplotlib), 이미지(Pillow), 웹 읽기(bs4), 게임(pygame), 디스코드, .env 설정
- **라이브러리 설치 버튼**: 블록에 필요한 외부 라이브러리를 pip로 한 번에 설치합니다. 설치 목록은 `libs.json`에서 관리합니다.
- **▶ 실행 버튼**: 만든 코드를 바로 실행하고, 아래 터미널에 결과를 보여 줍니다. 명령 창은 뜨지 않습니다.
- **파이썬 폴더에 저장**: 바탕화면의 `파이썬` 폴더에 `프로그램이름.py`로 저장합니다.
- **테마 변경**: 흰색(기본) / 검은색 테마를 고를 수 있습니다.
- **디스코드 봇 블록**: 명령어 블록과 메시지 블록으로 디스코드 봇을 만듭니다. 접두사는 `!`, `/`, 둘 다 중에서 고릅니다.

## 블록 사용 예시

1. 왼쪽 목록에서 **[화면에 출력하기]** 블록을 가져옵니다.
2. **[만약 ~ 이라면]** 블록을 가져와 조건을 넣고, 안에 출력 블록을 넣습니다.
3. ▶ 실행을 누르면 터미널에 결과가 나옵니다.

## 디스코드 봇 만들기

1. [Discord Developer Portal](https://discord.com/developers/applications)에서 애플리케이션을 만들고 **Bot** 메뉴에서 토큰을 발급받습니다.
2. 같은 메뉴의 **MESSAGE CONTENT INTENT**를 켭니다. 꺼져 있으면 명령어에 반응하지 않습니다.
3. 봇을 서버에 초대할 때 메시지 읽기·보내기 권한을 줍니다.
4. 프로그램 폴더 `%LOCALAPPDATA%\PyBlocks\run`에 `.env` 파일을 만들고 토큰을 적습니다.

   ```
   DISCORD_TOKEN=여기에_토큰
   ```

5. 블록에서 **[.env 파일 읽어오기]**를 쓰고, 봇 켜기 블록의 토큰 칸에 **[환경 변수 값]**(기본값 `DISCORD_TOKEN`)을 넣습니다.

> 토큰은 비밀번호와 같습니다. 코드나 README에 직접 적거나 다른 사람에게 보내지 마세요.

## 설치 및 실행

### 방법 1: 실행 파일(.exe)로 쓰기

`dist\PyBlocks.exe`를 더블클릭하면 됩니다. 별도로 파이썬을 설치하지 않아도 창이 열립니다.
라이브러리 설치와 코드 실행에는 PC에 파이썬이 필요합니다. 권장 버전은 **Python 3.12**입니다.

### 방법 2: 소스 코드로 실행하기

```powershell
cd pyblocks
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\run.bat
```

### 실행 파일 다시 만들기

```powershell
.\.venv\Scripts\python.exe -m pip install pyinstaller
.\.venv\Scripts\python.exe -m PyInstaller --noconfirm --onefile --windowed --name PyBlocks --add-data "web;web" --add-data "libs.json;." --collect-all webview main.py
```

## 폴더 구조

| 경로 | 내용 |
|---|---|
| `main.py` | 프로그램 본체 (서버, 설치, 실행, 저장) |
| `web/` | 블록 화면 (HTML, JS). `index.html`을 열면 웹 브라우저에서도 볼 수 있습니다 |
| `libs.json` | 설치를 허용할 라이브러리 목록 |
| `run.bat` | 개발용 실행 파일 |
| `requirements.txt` | 프로그램 자체에 필요한 패키지 (pywebview) |

## 저장 위치

| 종류 | 위치 |
|---|---|
| 저장한 코드 | 바탕화면 `파이썬\프로그램이름.py` |
| 실행 임시 파일 · `.env` | `%LOCALAPPDATA%\PyBlocks\run` |
| 라이브러리 가상환경 | `%LOCALAPPDATA%\PyBlocks\venv` |

## 문제 해결

- **창이 열리지 않아요**: Windows의 WebView2 런타임이 필요합니다. 파이썬은 3.12를 권장합니다.
- **pygame 등이 설치되지 않아요**: 최신 파이썬(3.13 이상)에서 아직 지원하지 않을 수 있습니다. Python 3.12로 가상환경을 다시 만드세요.
- **디스코드 명령어가 응답하지 않아요**: MESSAGE CONTENT INTENT 설정, 봇 권한, `.env`의 토큰 이름(`DISCORD_TOKEN`)을 확인하세요. 프로그램이 실행 중이어야 합니다.
- **파일 경로가 길어서 pygame 오류가 나요**: 프로젝트를 짧은 경로(예: `C:\pyblocks`)로 옮긴 뒤 다시 실행하세요.

## 보안

- 라이브러리 설치는 `libs.json`에 적힌 패키지만 허용합니다.
- 로컬 서버는 `127.0.0.1`에서만 열리고, 실행할 때마다 임의의 토큰으로 요청을 확인합니다.

## 라이선스

개인 학습용으로 만든 프로젝트입니다. 필요에 따라 라이선스를 정해 주세요.
