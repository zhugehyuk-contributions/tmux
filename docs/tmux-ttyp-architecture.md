# tmux-ttyp 아키텍처 문서

## 1. 목적

이 문서는 **macOS GUI 터미널 앱 `tmux-tty`(구현 컴포넌트명: `tmux-ttyp`)**를 설계한다.

- 목표
  - Ghostty 수준 UX를 가진 macOS 네이티브 터미널 앱
  - 터미널 세션/프로세스 관리는 `tmux-server`에 위임
  - 다중 창/탭/패널, 재접속, 백그라운드 지속성 제공
- 설계 기준
  - tmux 기존 프로토콜(`MSG_*`, Control Mode)과 완전 호환
  - UI/렌더링 계층과 tmux 통신 계층 분리

---

## 2. 시스템 컨텍스트

`tmux-ttyp`는 단일 프로세스 앱이 아니라 3계층 구조로 구성한다.

1. `tmux-tty.app` (Swift/SwiftUI + Metal 렌더러)
2. `ttypd` 브리지 데몬 (tmux 프로토콜 전담)
3. `tmux-server` (기존 tmux 프로세스)

핵심 원칙:

- 앱은 tmux 소켓/`imsg` 세부 구현을 직접 알지 않는다.
- `ttypd`가 Binary IPC + Control Mode + 파일 스트림을 모두 캡슐화한다.
- 앱-데몬 인터페이스는 안정적인 내부 API(예: XPC/UDS JSON-RPC)로 제공한다.

---

## 3. 컴포넌트 다이어그램

```mermaid
flowchart LR
    U[User] --> APP[tmux-tty.app]

    subgraph APPP[tmux-tty.app]
      UI[Window/Tab/Pane UI]
      RENDER[Renderer<br/>Metal + VT Screen]
      INPUT[Input Mapper]
      STORE[Session State Store]
      AIPC[App IPC Client]
    end

    subgraph BRIDGE[ttypd]
      API[App RPC API]
      CMGR[Connection Manager]
      BIMSG[Binary IPC Engine<br/>MSG_* + imsg]
      CPROTO[Control Mode Parser]
      FSTREAM[File Stream Proxy]
      FLOW[Backpressure Controller]
      SEC[ACL/Permission Guard]
    end

    subgraph TMUX[tmux-server]
      CORE[Session/Window/Pane Core]
      PTY[PTY Child Processes]
      CTRL[Control Mode Engine]
    end

    APP -->|XPC/UDS RPC| API
    API --> CMGR
    CMGR --> BIMSG
    CMGR --> CPROTO
    CMGR --> FSTREAM
    CMGR --> FLOW
    CMGR --> SEC

    BIMSG <-->|AF_UNIX + imsg| CORE
    CPROTO <-->|%begin/%output/notify| CTRL
    CORE <--> PTY

    INPUT --> STORE
    STORE --> RENDER
    RENDER --> UI
    UI --> INPUT
```

---

## 4. 컴포넌트 책임

| 컴포넌트 | 책임 | 구현 후보 |
|---|---|---|
| `tmux-tty.app` UI | 창/탭/패널 UX, 설정, 단축키, 마우스 이벤트 | SwiftUI/AppKit |
| Renderer | VT 파싱 결과 기반 화면 그리기, 폰트/컬러/커서 | Metal + CoreText |
| Session State Store | 세션/윈도우/패널 모델 캐시, diff 반영 | Swift actor/Redux형 |
| `ttypd` Connection Manager | 세션 연결/재연결, attach/new-session orchestration | Rust/C/C++ |
| Binary IPC Engine | tmux `MSG_*` 송수신, 버전/상태 머신 | `imsg` 호환 구현 |
| Control Mode Parser | `%begin/%end/%error`, `%output`, notifications 파싱 | streaming parser |
| File Stream Proxy | `MSG_READ_*`/`MSG_WRITE_*` 중계 | chunked transfer |
| Backpressure Controller | pane별 pause/resume, queue watermark 관리 | `refresh-client -A/-f` |
| ACL Guard | 소켓 권한, UID/ACL 정책 검사 | `server-access` 연동 |

---

## 5. 핵심 데이터 플로우

## 5.1 부팅/Attach 플로우

```mermaid
sequenceDiagram
    participant U as User
    participant APP as tmux-tty.app
    participant D as ttypd
    participant S as tmux-server

    U->>APP: 앱 실행
    APP->>D: start/connect bridge
    D->>S: connect(socket)
    alt server 없음
      D->>S: start-server (MSG_COMMAND 또는 tmux start-server)
    end
    D->>S: MSG_IDENTIFY_* + MSG_IDENTIFY_DONE
    D->>S: MSG_COMMAND (attach/new-session)
    S-->>D: MSG_READY
    D-->>APP: Attached(session snapshot)
    APP->>APP: 초기 pane 렌더
```

핵심:

- `MSG_READY` 전에는 wait state.
- attach 실패 시 `MSG_EXIT/MSG_SHUTDOWN` 원인을 앱에 전달.

## 5.2 입력 플로우 (키/마우스)

```mermaid
sequenceDiagram
    participant U as User
    participant APP as UI/Input
    participant D as ttypd
    participant S as tmux-server
    participant P as Pane Process

    U->>APP: key/mouse
    APP->>D: InputEvent(pane, key, mods, text)
    D->>S: MSG_COMMAND(send-keys/select-pane 등)
    S->>P: input_key/write
    S-->>D: (optional) notify/session update
    D-->>APP: state patch
```

## 5.3 Pane 출력 플로우

```mermaid
sequenceDiagram
    participant P as Pane Process
    participant S as tmux-server
    participant D as ttypd
    participant APP as Renderer

    P->>S: PTY output
    S->>D: %output / %extended-output
    D->>D: octal unescape + VT decode + pane model diff
    D-->>APP: RenderPatch(lines,cursor,style)
    APP->>APP: GPU redraw
```

## 5.4 Control Mode 운영 플로우

```mermaid
sequenceDiagram
    participant APP as tmux-tty.app
    participant D as ttypd
    participant S as tmux-server

    APP->>D: resize pane/window
    D->>S: refresh-client -C ...
    S-->>D: %layout-change / %session-window-changed
    D-->>APP: layout update

    APP->>D: subscribe format
    D->>S: refresh-client -B name:what:format
    S-->>D: %subscription-changed ...
    D-->>APP: status widget update
```

---

## 6. API 계약

## 6.1 Binary IPC 계약 (`MSG_*`)

Transport/Framing:

- UNIX socket (`AF_UNIX`, `SOCK_STREAM`)
- `imsg` framing
- `PROTOCOL_VERSION` 강제 일치

상태 머신:

- `WAIT_IDENTIFY` -> `WAIT_READY` -> `ATTACHED` -> `EXITING`

### 6.1.1 Identify 그룹

`ttypd -> tmux-server`:

- `MSG_IDENTIFY_LONGFLAGS`
- `MSG_IDENTIFY_TERM`
- `MSG_IDENTIFY_TTYNAME`
- `MSG_IDENTIFY_CWD`
- `MSG_IDENTIFY_FEATURES`
- `MSG_IDENTIFY_TERMINFO` (반복)
- `MSG_IDENTIFY_STDIN` / `MSG_IDENTIFY_STDOUT` (FD pass)
- `MSG_IDENTIFY_ENVIRON` (반복)
- `MSG_IDENTIFY_CLIENTPID`
- `MSG_IDENTIFY_DONE`

### 6.1.2 Command/Control 그룹

주요 사용:

- `MSG_COMMAND`: packed argv 명령 실행
- `MSG_READY`: attach 완료 신호
- `MSG_RESIZE`: 클라이언트 크기 갱신
- `MSG_FLAGS`: server -> client flag 동기화
- `MSG_EXIT`/`MSG_SHUTDOWN`/`MSG_EXITED`: 종료 계약
- `MSG_DETACH`/`MSG_DETACHKILL`, `MSG_EXEC`, `MSG_LOCK`/`MSG_UNLOCK`, `MSG_SUSPEND`/`MSG_WAKEUP`

호환 메시지:

- `MSG_VERSION` 수신 시 버전 mismatch 에러 처리 후 reconnect 금지
- `MSG_OLDSTDIN/OUT/ERR`는 구버전 경고 경로로 처리

### 6.1.3 Binary 메시지 카탈로그 (전체)

- Identify: `MSG_IDENTIFY_*`
- Runtime: `MSG_COMMAND`, `MSG_DETACH`, `MSG_DETACHKILL`, `MSG_EXIT`, `MSG_EXITED`, `MSG_EXITING`, `MSG_LOCK`, `MSG_READY`, `MSG_RESIZE`, `MSG_SHELL`, `MSG_SHUTDOWN`, `MSG_SUSPEND`, `MSG_UNLOCK`, `MSG_WAKEUP`, `MSG_EXEC`, `MSG_FLAGS`, `MSG_VERSION`
- File: `MSG_READ_OPEN`, `MSG_READ`, `MSG_READ_DONE`, `MSG_READ_CANCEL`, `MSG_WRITE_OPEN`, `MSG_WRITE`, `MSG_WRITE_READY`, `MSG_WRITE_CLOSE`

## 6.2 파일 스트림 프로토콜 계약

Write:

1. `MSG_WRITE_OPEN(stream, fd/path, flags)`
2. `MSG_WRITE_READY(stream,error)`
3. `MSG_WRITE` (chunk 반복)
4. `MSG_WRITE_CLOSE`

Read:

1. `MSG_READ_OPEN(stream, fd/path)`
2. `MSG_READ` (chunk 반복)
3. `MSG_READ_DONE(stream,error)`
4. 필요 시 `MSG_READ_CANCEL`

정책:

- `stream`은 `ttypd`에서 단조 증가 할당
- 큰 payload는 `MAX_IMSGSIZE` 이하로 청크 분할
- 잘못된 stream/invalid payload는 세션 손상 방지를 위해 fail-fast

## 6.3 Control Mode 텍스트 프로토콜 계약

입력:

- 한 줄 한 명령: `<command>\n`

출력 블록:

- `%begin <epoch> <command_no> <flags>`
- `<output lines...>`
- `%end ...` 또는 `%error ...`

출력 이벤트:

- `%output %<pane> <escaped>`
- `%extended-output %<pane> <age_ms> : <escaped>`
- `%pause %<pane>`, `%continue %<pane>`

notification(핵심):

- `%layout-change`, `%window-add/close/renamed`
- `%session-changed`, `%sessions-changed`, `%session-window-changed`
- `%window-pane-changed`, `%pane-mode-changed`
- `%client-detached`, `%client-session-changed`
- `%subscription-changed`
- `%paste-buffer-changed/deleted`
- `%message`, `%config-error`, `%exit`

## 6.4 `refresh-client` 확장 계약

`tmux-ttyp` 필수 사용 범위:

- `-C`: control client/window size 동기화 (`WxH`, `@id:WxH`)
- `-A`: pane on/off/pause/continue (`%pane:state`)
- `-B`: subscription 등록/해제 (`name:what:format`)
- `-f`: control flags (`pause-after`, `no-output`, `wait-exit`, `read-only`)
- `-r`: pane report 전달(색상/OSC 리포트 반영)

---

## 7. 보안/권한 설계

## 7.1 소켓/프로세스 권한

- tmux 소켓 경로 owner/perms 검증 후 연결
- user mismatch 소켓 거부
- 재사용 공격 방지: inode + uid + mode 확인

## 7.2 ACL 정책

- `server-access` 상태를 읽어 UI에 read-only 표시
- read-only 사용자는 쓰기 명령(send-keys/kill/rename) 차단
- `access not allowed` 종료 메시지 수신 시 즉시 세션 종료 처리

## 7.3 입력/명령 안전성

- app 입력을 직접 shell 문자열로 조합하지 않음
- command argv 구조화 후 `MSG_COMMAND`로 전송
- Control 텍스트 파싱은 line length/escape validation 포함

## 7.4 macOS 배포 권한

- App Sandbox 사용 시 tmux socket 접근/프로세스 실행 제한 검토 필요
- 초기 버전은 non-sandbox 배포를 기본으로 정의

---

## 8. 백프레셔/성능 설계

기본 정책:

- `ttypd` 내부 큐 워터마크: `low`, `high`, `critical`
- `high` 초과 pane은 `refresh-client -A %pane:pause` 적용
- 소비 회복 시 `%pane:continue`로 재개

tmux 연동:

- `pause-after=<sec>` 사용 시 `%extended-output`의 `age_ms` 기반 제어
- pause-after 미사용 환경에서 `too far behind` 발생 시 자동 재attach

렌더링 정책:

- 프레임 배치 전송(coalescing)으로 UI 업데이트 압축
- 백그라운드 창은 FPS/patch 주기 다운그레이드

---

## 9. 확장 포인트

- Transport 확장: local socket -> remote ssh tunnel
- Renderer 확장: ligature, image protocol(sixel/kitty graphics) 대응
- Session UX 확장: workspace profile, reconnect policy, multi-server switch
- Telemetry 확장: protocol RTT, output lag(age), dropped patch metrics

---

## 10. 구현 체크리스트

## 10.1 프로토콜 정합성

- [ ] `PROTOCOL_VERSION` mismatch 처리 구현
- [ ] `MSG_IDENTIFY_*` -> `MSG_READY` 상태 전이 테스트
- [ ] `MSG_EXITING`/`MSG_EXITED` 종료 handshake 검증
- [ ] `MSG_READ_*`/`MSG_WRITE_*` 청크/에러/취소 경로 테스트

## 10.2 Control Mode 정합성

- [ ] `%begin/%end/%error` 명령 번호 매칭 검증
- [ ] `%output` octal unescape 무손실 테스트
- [ ] `%subscription-changed` 파서 및 schema 버전 대응
- [ ] `%pause/%continue` 반영 후 pane 상태 일관성 검증

## 10.3 UX/렌더링

- [ ] pane resize(`-C`)와 실제 viewport 동기화
- [ ] 입력 지연/반응성(키 반복/IME/조합문자) 측정
- [ ] scrollback 가상화(대용량 로그) 성능 측정

## 10.4 보안/운영

- [ ] 소켓 권한 검사와 ACL read-only 반영
- [ ] 비정상 종료 후 자동 복구(reconnect/backoff)
- [ ] 로그에 민감정보(환경변수/커맨드) 마스킹

---

## 11. 초기 구현 우선순위 (MVP)

1. `ttypd` Binary IPC 연결 + Control Mode 파서
2. single-window/single-session 렌더링
3. 입력 전달(send-keys) + pane 출력 렌더
4. resize/attach/detach/reconnect
5. subscription 기반 상태바/탭 정보 동기화

