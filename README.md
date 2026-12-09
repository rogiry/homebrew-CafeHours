# CafeHours

macOS 26 메뉴바 앱. 요일별 스케줄에 따라 화면 덮개를 닫아도 잠들지 않는 "덮개 모드"를 자동으로 켜고 끕니다.
0.2.0부터는 Claude Code·Cowork 같은 코딩 에이전트가 작업 중인 동안 맥을 깨워 두고, 명령줄 도구 `cafehours`로 제어할 수 있습니다.
0.3.0부터는 등록한 휴대폰의 블루투스 연결이 끊기면 화면을 잠그는 "워크어웨이"가 있습니다.

| 메뉴바 | 스케줄 | 설정 |
|---|---|---|
| ![메뉴바 드롭다운](screenshots/menu.png) | ![스케줄 탭](screenshots/schedule.png) | ![설정 탭](screenshots/settings.png) |

## 설치

```
brew tap rogiry/CafeHours
brew trust --tap rogiry/cafehours
brew install --cask cafehours
xattr -dr com.apple.quarantine /Applications/CafeHours.app  # Gatekeeper 경고 없이 바로 열려면(선택)
```

## 에이전트 대기와 명령줄 도구 (0.2.0부터)

- 메뉴 **에이전트 작업이 끝날 때까지 켜기**: 에이전트가 모두 idle이 되고 3분이 지나면 스스로 풉니다
- **에이전트 ▸ 스케줄 종료 시 에이전트 작업이 끝날 때까지 유지**: 영업 종료 시각에 에이전트가 바쁘면 꺼짐을 미룹니다(기본 꺼짐)
- Claude Code 세션은 설정 탭 **에이전트 · 명령줄 > Claude Code 훅 > 설치**(또는 `cafehours hooks install`)로 정확하게 잡힙니다. `~/.claude/settings.json`에 CafeHours 항목만 더하고 원본을 백업하며 다른 도구의 훅은 그대로 둡니다. 훅이 없어도 트랜스크립트 갱신으로 추정합니다

cask가 `cafehours`를 `$(brew --prefix)/bin`에 연결합니다.

```
cafehours status                 # 현재 상태와 에이전트 요약 (--json)
cafehours on --until-idle        # 에이전트 작업이 끝날 때까지 켜기
cafehours wait --idle --timeout 2h && ./deploy.sh   # 다른 에이전트가 모두 끝나면 (자기 세션은 제외)
cafehours agent busy --id build --ttl 30m           # 스크립트 작업을 등록 (끝나면 agent idle --id build)
cafehours doctor                 # 설치·연결 진단
```

## 워크어웨이 (0.3.0부터)

자리를 비우면 맥 화면을 잠급니다. 등록한 블루투스 휴대폰(안드로이드·iPhone)과의 연결이 끊기면 유예 시간 뒤 잠깁니다.

1. 휴대폰을 맥과 페어링합니다(시스템 설정 > 블루투스)
2. 설정 창 **워크어웨이** 탭에서 **블루투스 기기 불러오기** → macOS 블루투스 권한 허용 → 휴대폰 **등록**
3. 메뉴의 **워크어웨이** 또는 탭의 **워크어웨이 사용**을 켭니다. 감시 중이면 메뉴바 컵 옆에 걷는 사람 아이콘이 붙습니다

- 유예 시간(기본 10초)과 감시 시간(**항상** / **스케줄 구간에만**)을 탭에서 정합니다
- 켤 때 휴대폰이 끊겨 있으면 연결될 때까지 기다리고, 잠근 뒤에는 잠금을 풀고 휴대폰이 다시 연결돼야 감시를 이어 갑니다
- 블루투스 연결이 끊길 때 판정하므로, 벽이 없으면 꽤 멀어져야 잠깁니다
- 블루투스가 꺼져 있거나 권한이 없으면 잠그지 않고 "감시 불가"로 표시합니다

```
cafehours walkaway status        # 감시 상태와 등록 기기 (--json)
cafehours walkaway on            # 켜기 (off로 끄기)
cafehours walkaway grace 20      # 유예 시간(초)
cafehours walkaway mode schedule # 스케줄 구간에만 (always로 되돌리기)
```

## 업데이트

```
brew upgrade --cask cafehours
cafehours version; cafehours doctor    # 0.2.0부터: 연결 확인 (훅을 설치하지 않았으면 훅 항목만 ✗)
```

## 제거

덮개 모드를 쓰고 있었다면 먼저 CafeHours 메뉴에서 꺼서 `/etc/sudoers.d/cafehours`를 정리한 뒤 지우세요.
Claude Code 훅을 설치했다면 `cafehours hooks uninstall`로 먼저 제거하세요(지운 뒤 남은 훅은 아무것도 하지 않고 조용히 끝납니다).

```
brew uninstall --zap --cask cafehours
```

## 참고

- 개인 배포용 ad-hoc 서명 앱입니다(Developer ID 서명·공증 없음). 위 `xattr` 줄을 건너뛰었는데 Gatekeeper가 막으면 시스템 설정 > 개인정보 보호 및 보안에서 "그래도 열기"를 눌러주세요.
- macOS 26 이상 필요.
- 덮개 모드를 켜면 관리자 인증과 함께 sudoers 드롭인이 설치됩니다.
