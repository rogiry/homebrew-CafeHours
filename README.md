<div align="center">

<img src="screenshots/icon.png" width="112" alt="CafeHours 아이콘">

# CafeHours

**맥이 깨어 있을 시간을 정해 두는 메뉴바 앱**

요일별 스케줄 · 덮개 닫아도 유지 · 코딩 에이전트 대기 · 자리 비우면 화면 잠금

[![macOS 26+](https://img.shields.io/badge/macOS-26%2B-111111?logo=apple&logoColor=white)](#참고)
[![Release](https://img.shields.io/github/v/release/rogiry/homebrew-CafeHours?label=release&color=a86b3f)](https://github.com/rogiry/homebrew-CafeHours/releases/latest)
[![Homebrew cask](https://img.shields.io/badge/homebrew-cask-FBB040?logo=homebrew&logoColor=white)](#설치)

<img src="screenshots/schedule.png" width="680" alt="스케줄 탭: 주간 타임라인에서 끌어서 켜는 시간을 정한다">

</div>

## 설치

```sh
brew tap rogiry/CafeHours
brew trust --tap rogiry/cafehours
brew install --cask cafehours
```

Gatekeeper 경고 없이 바로 열려면(선택):

```sh
xattr -dr com.apple.quarantine /Applications/CafeHours.app
```

## 무엇을 하나요

<table>
<tr>
<td width="50%" valign="top">

### 🗓 스케줄
요일별로 정한 시간에는 맥이 잠들지 않게 하고, 시간이 끝나면 놓아줍니다. **지금 켜기**, **시간 지정 켜기**(30분~8시간·직접 입력), **오늘 스킵**으로 그때그때 바꿀 수 있습니다.

</td>
<td width="50%" valign="top">

### 💻 덮개 닫아도 유지
**덮개 닫힘 모드**를 켜면 덮개를 닫아도 깨어 있습니다. 기본은 AC 전원에서만 동작하고, 앱이 끝나면 원래 전원 설정으로 되돌립니다.

</td>
</tr>
<tr>
<td valign="top">

### 🤖 에이전트 대기 <sub>0.2.0+</sub>
Claude Code·Cowork 같은 코딩 에이전트가 작업하는 동안 맥을 깨워 두고, 모두 끝나면 3분 뒤 스스로 풉니다. 명령줄 도구 `cafehours`로 제어합니다.

</td>
<td valign="top">

### 🚶 워크어웨이 <sub>0.3.0+</sub>
등록한 휴대폰의 블루투스 연결이 끊기면 유예 시간 뒤 화면을 잠급니다. 항상 또는 스케줄 구간에만 감시합니다.

</td>
</tr>
</table>

## 스케줄 편집 <sub>0.4.0+</sub>

주간 타임라인에서 마우스로 바로 고칩니다. 끄는 동안 위쪽에 바뀌는 시간이 보이고, 손을 떼면 저장됩니다.

| 동작 | 결과 |
|---|---|
| 빈 칸을 끌기 | 그 요일의 새 규칙 |
| 빈 칸을 클릭 | 1시간짜리 새 규칙 |
| 막대 몸통을 끌기 | 길이는 그대로 두고 이동 |
| 막대 양 끝을 끌기 | 시작·종료 조절. 종료를 오른쪽 끝 너머로 끌면 다음날까지 이어짐 `(+1)` |
| <kbd>⌥</kbd> 누른 채 막대 끌기 | 그 요일만 새 규칙으로 떼어 냄(평일 규칙에서 수요일만 바꿀 때) |

- 끌기 단위는 오른쪽 위에서 **15분 / 30분**을 고릅니다
- 같은 규칙의 막대는 함께 움직입니다. 평일 규칙의 수요일 막대를 끌면 월~금이 같이 바뀝니다
- 분 단위로 정확히 넣으려면 아래 규칙 상세의 시각 입력칸을 씁니다. 꺼진 규칙은 회색으로 보입니다

## 메뉴와 설정

<img src="screenshots/menubar.png" width="100" alt="메뉴바 아이콘: 컵, 걷는 사람, 1h 41m" align="left">

메뉴바에는 컵 아이콘과 남은 시간이 보이고, 워크어웨이가 감시 중이면 걷는 사람 아이콘이 붙습니다. 메뉴에서 바로 켜고 끄거나 시간을 지정하고, 스케줄 편집 창(<kbd>⌘</kbd><kbd>,</kbd>)을 엽니다.

<br clear="left">

| 메뉴 | 설정 |
|:---:|:---:|
| <img src="screenshots/menu.png" width="260" alt="메뉴바 드롭다운"> | <img src="screenshots/settings.png" width="440" alt="설정 탭: 덮개 닫힘 모드, 에이전트 · 명령줄"> |

## 에이전트 대기와 명령줄 도구 <sub>0.2.0+</sub>

- 메뉴 **에이전트 작업이 끝날 때까지 켜기**: 에이전트가 모두 idle이 되고 3분이 지나면 스스로 풉니다
- **에이전트 ▸ 스케줄 종료 시 에이전트 작업이 끝날 때까지 유지**: 스케줄 종료 시각에 에이전트가 바쁘면 꺼짐을 미룹니다(기본 꺼짐)
- Claude Code 세션은 설정 탭 **에이전트 · 명령줄 > Claude Code 훅 > 설치**(또는 `cafehours hooks install`)로 정확하게 잡힙니다. `~/.claude/settings.json`에 CafeHours 항목만 더하고 원본을 백업하며 다른 도구의 훅은 그대로 둡니다. 훅이 없어도 트랜스크립트 갱신으로 추정합니다

cask가 `cafehours`를 `$(brew --prefix)/bin`에 연결합니다.

```sh
cafehours status                 # 현재 상태와 에이전트 요약 (--json)
cafehours on --until-idle        # 에이전트 작업이 끝날 때까지 켜기
cafehours wait --idle --timeout 2h && ./deploy.sh   # 다른 에이전트가 모두 끝나면 (자기 세션은 제외)
cafehours agent busy --id build --ttl 30m           # 스크립트 작업을 등록 (끝나면 agent idle --id build)
cafehours doctor                 # 설치·연결 진단
```

## 워크어웨이 <sub>0.3.0+</sub>

자리를 비우면 맥 화면을 잠급니다. 등록한 블루투스 휴대폰(안드로이드·iPhone)과의 연결이 끊기면 유예 시간 뒤 잠깁니다.

1. 휴대폰을 맥과 페어링합니다(시스템 설정 > 블루투스)
2. 설정 창 **워크어웨이** 탭에서 **블루투스 기기 불러오기** → macOS 블루투스 권한 허용 → 휴대폰 **등록**
3. 메뉴의 **워크어웨이** 또는 탭의 **워크어웨이 사용**을 켭니다. 감시 중이면 메뉴바 컵 옆에 걷는 사람 아이콘이 붙습니다

- 유예 시간(기본 10초)과 감시 시간(**항상** / **스케줄 구간에만**)을 탭에서 정합니다
- 켤 때 휴대폰이 끊겨 있으면 연결될 때까지 기다리고, 잠근 뒤에는 잠금을 풀고 휴대폰이 다시 연결돼야 감시를 이어 갑니다
- 블루투스 연결이 끊길 때 판정하므로, 벽이 없으면 꽤 멀어져야 잠깁니다
- 블루투스가 꺼져 있거나 권한이 없으면 잠그지 않고 "감시 불가"로 표시합니다

```sh
cafehours walkaway status        # 감시 상태와 등록 기기 (--json)
cafehours walkaway on            # 켜기 (off로 끄기)
cafehours walkaway grace 20      # 유예 시간(초)
cafehours walkaway mode schedule # 스케줄 구간에만 (always로 되돌리기)
```

## 업데이트

```sh
brew upgrade --cask cafehours
cafehours version; cafehours doctor    # 0.2.0부터: 연결 확인 (훅을 설치하지 않았으면 훅 항목만 ✗)
```

## 제거

> [!IMPORTANT]
> 덮개 모드를 쓰고 있었다면 먼저 CafeHours 메뉴에서 꺼서 `/etc/sudoers.d/cafehours`를 정리한 뒤 지우세요.
> Claude Code 훅을 설치했다면 `cafehours hooks uninstall`로 먼저 제거하세요(지운 뒤 남은 훅은 아무것도 하지 않고 조용히 끝납니다).

```sh
brew uninstall --zap --cask cafehours
```

## 참고

- 개인 배포용 ad-hoc 서명 앱입니다(Developer ID 서명·공증 없음). 위 `xattr` 줄을 건너뛰었는데 Gatekeeper가 막으면 시스템 설정 > 개인정보 보호 및 보안에서 "그래도 열기"를 눌러주세요.
- macOS 26 이상 필요.
- 덮개 모드를 켜면 관리자 인증과 함께 sudoers 드롭인이 설치됩니다.
