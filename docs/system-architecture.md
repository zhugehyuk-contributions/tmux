# tmux 시스템 아키텍처 문서

## 1. 문서 목적과 범위

이 문서는 현재 코드베이스(`tmux` C 소스) 기준으로 시스템 전체 아키텍처를 기술한다.

- 포함 범위
  - 프로세스/모듈 컴포넌트 구조
  - 핵심 런타임 데이터 플로우
  - 바이너리 IPC + Control Mode 텍스트 API 계약
- 제외 범위
  - 모든 사용자 명령어(`cmd-*.c`)의 UX 설명
  - OS/터미널별 세부 차이의 완전 목록

문서 기준 소스:

- `tmux.c`, `client.c`, `server.c`, `server-client.c`, `window.c`, `spawn.c`
- `cmd-queue.c`, `cmd.c`, `cmd-refresh-client.c`
- `proc.c`, `tmux-protocol.h`, `control.c`, `control-notify.c`, `notify.c`, `file.c`
- `tmux.1`

---

## 2. 시스템 개요

tmux는 "클라이언트-서버 분리형 터미널 멀티플렉서"다.

- 클라이언트 프로세스: 사용자 CLI/TTY와 통신
- 서버 프로세스: 세션/윈도우/패널 상태 유지, 렌더링, PTY 자식 프로세스 관리
- 통신: UNIX domain socket + `imsg` 프레이밍 + 버전 검증

### 2.1 컴포넌트 다이어그램

```mermaid
flowchart LR
    U[User / Shell] -->|tmux CLI| C[Client Process]
    C -->|AF_UNIX socket + imsg| S[Server Process]

    subgraph Server Runtime
      Q[Command Queue]
      N[Notify + Hook Engine]
      M[Session/Window/Pane Model]
      R[Redraw Pipeline]
      K[Key Binding Engine]
      P[PTY Child Processes]
      X[Control Mode Engine]
      F[File Stream IPC Engine]
    end

    S --> Q
    Q --> N
    Q --> M
    K --> Q
    M --> R
    M --> X
    M --> P
    S --> F

    C -->|stdin/stdout tty| TTY[(Terminal)]
    R -->|escape sequences| TTY
    TTY -->|key/mouse| C
    P -->|PTY output| M
    M -->|input_key/write| P

    C -->|control mode text protocol| X
```

### 2.2 핵심 특성

- 이벤트 루프 기반: `libevent`
- 상태 저장 방식: 메모리 상주(세션/윈도우/패널 객체)
- 화면 모델: pane별 virtual screen(grid) 유지 후 redraw
- 프로토콜 버전 고정: `PROTOCOL_VERSION` (`tmux-protocol.h`)

---

## 3. 컴포넌트 상세

| 컴포넌트 | 책임 | 주요 소스 |
|---|---|---|
| Bootstrap/Entry | 옵션 파싱, 소켓 경로 결정, client로 제어 이관 | `tmux.c` |
| Client Runtime | 서버 연결/기동, identify 전송, 종료/신호 처리 | `client.c` |
| Server Runtime | 소켓 accept, 전역 루프, 종료 조건/신호 처리 | `server.c` |
| Peer/IPC Core | `imsg` 송수신, 버전 체크, peer 라이프사이클 | `proc.c` |
| Command Registry/Parser | 명령 테이블, alias 확장, 구문 파싱 | `cmd.c`, `cmd-parse.y` |
| Command Queue | 명령 실행 순서화, guard(`%begin/%end/%error`) | `cmd-queue.c` |
| Session/Window/Pane Model | 계층 상태 모델과 참조 수명 관리 | `session.c`, `window.c`, `tmux.h` |
| Pane Spawn/PTY | pane 자식 프로세스/PTY 생성, env/cwd/shell 적용 | `spawn.c` |
| TTY/Draw Pipeline | terminal 입력 해석, redraw 및 escape 출력 | `tty*.c`, `screen-*.c`, `input*.c` |
| Control Mode | 텍스트 프로토콜 입출력, output backpressure, subscriptions | `control.c`, `control-notify.c` |
| Notify/Hook | 내부 이벤트 -> hook + control notifications | `notify.c` |
| File Stream IPC | 파일 read/write를 peer 간 프로토콜로 중계 | `file.c` |
| ACL/Security | peer UID 기반 접근 제어, read-only 플래그 | `server-acl.c`, `cmd-server-access.c` |

---

## 4. 런타임 도메인 모델

`tmux.h` 구조체 기준 핵심 엔터티 관계:

```mermaid
classDiagram
    class Client {
      +name
      +peer
      +session
      +flags
      +tty
      +control_state
    }
    class Session {
      +id
      +name
      +windows (RB tree of winlink)
      +curw
      +options
      +environ
    }
    class Winlink {
      +idx
      +session
      +window
    }
    class Window {
      +id
      +name
      +panes
      +active
      +layout_root
      +options
    }
    class WindowPane {
      +id
      +pid
      +fd
      +event
      +offset/base_offset
      +screen/base
      +modes
    }

    Client --> Session : attached to (0..1)
    Session --> Winlink : owns many
    Winlink --> Window : points to
    Window --> WindowPane : owns many
```

관계 요약:

- Session은 Window를 직접 소유하지 않고 `Winlink`로 참조한다.
- Window는 전역 리스트(`windows`)와 여러 Session에 동시에 링크될 수 있다.
- Pane은 PTY child process + 입력 버퍼 + virtual screen 상태를 가진다.

---

## 5. 데이터 플로우

## 5.1 부팅/접속 플로우

```mermaid
sequenceDiagram
    participant U as User
    participant C as Client
    participant S as Server

    U->>C: tmux [command]
    C->>S: connect(socket)
    alt 서버 없음 + start 허용
      C->>S: server_start()
    end
    C->>S: MSG_IDENTIFY_* (term/cwd/env/fds/flags...)
    C->>S: MSG_IDENTIFY_DONE
    C->>S: MSG_COMMAND 또는 MSG_SHELL
    S->>S: parse -> cmdq enqueue -> execute
    alt attach 성공
      S->>C: MSG_READY
      C->>S: MSG_RESIZE
    else 즉시 종료/오류
      S->>C: MSG_EXIT 또는 MSG_SHUTDOWN
    end
```

핵심 포인트:

- identify 완료 전에는 클라이언트가 wait state.
- `MSG_READY` 이후 attached state로 전이.
- 프로토콜 버전 불일치 시 `MSG_VERSION`로 종료.

## 5.2 키 입력 -> pane 전달 플로우

```mermaid
sequenceDiagram
    participant T as Terminal
    participant C as Client tty
    participant S as Server client loop
    participant Q as Cmd Queue
    participant P as Pane PTY

    T->>C: key/mouse sequence
    C->>S: decoded key event
    S->>S: server_client_handle_key()
    S->>Q: enqueue callback item
    Q->>S: server_client_key_callback()
    S->>S: key_bindings_dispatch / window_pane_key
    S->>P: input_key_pane() -> bufferevent_write()
```

## 5.3 pane 출력 -> 렌더/Control Mode 전파 플로우

```mermaid
sequenceDiagram
    participant P as Pane PTY
    participant W as window_pane_read_callback
    participant I as input_parse_pane
    participant S as server_client_loop
    participant T as TTY redraw
    participant X as Control Clients

    P->>W: PTY output bytes
    W->>X: control_write_output() (%output/%extended-output)
    W->>I: input_parse_pane()
    I->>I: escape parse + screen/grid update
    S->>S: check_redraw / check_pane_buffer
    S->>T: screen redraw
    T->>T: terminal escape emit
```

backpressure:

- control client가 소비 못하면 pane read를 일시 중지할 수 있다.
- `pause-after` 미사용 시 지연이 임계값 초과하면 `too far behind`로 종료.

## 5.4 Control Mode 명령 플로우

```mermaid
sequenceDiagram
    participant A as Automation Client (-C/-CC)
    participant S as tmux Server
    participant Q as cmdq

    A->>S: "list-sessions\n"
    S->>Q: cmd_parse_and_append()
    Q->>A: %begin <time> <number> <flags>
    Q->>A: command output lines
    alt success
      Q->>A: %end <time> <number> <flags>
    else error
      Q->>A: %error <time> <number> <flags>
    end
```

---

## 6. API 계약

## 6.1 바이너리 IPC 계약 (Client <-> Server)

### 6.1.1 전송/프레이밍

- Transport: `AF_UNIX`, `SOCK_STREAM`
- Framing: OpenBSD `imsg`
- 버전: `PROTOCOL_VERSION` (`tmux-protocol.h`)
- 버전 검증: `imsg.hdr.peerid & 0xff` 비교(`proc.c`)
- 메시지 크기 제한: `MAX_IMSGSIZE` 기반 (명령/환경/파일 payload 분할)

### 6.1.2 상태 전이 계약

- Client wait state (before `MSG_READY`)
  - 수신 가능: `MSG_READY`, `MSG_EXIT`, `MSG_SHUTDOWN`, `MSG_FLAGS`, 파일 관련 메시지
- Client attached state (after `MSG_READY`)
  - 수신 가능: detach/exec/exit/suspend/lock/flags 등
- 종료 handshake
  - Client -> Server: `MSG_EXITING`
  - Server -> Client: `MSG_EXITED`

### 6.1.3 메시지 카탈로그

#### Identify 그룹 (`100+`)

| 타입 | 방향 | Payload | 의미 |
|---|---|---|---|
| `MSG_IDENTIFY_FLAGS` | C->S (legacy) | `int flags` | 식별 플래그 전달 |
| `MSG_IDENTIFY_LONGFLAGS` | C->S | `uint64_t flags` | 장기 플래그 전달 |
| `MSG_IDENTIFY_TERM` | C->S | `char[]` NUL | TERM 이름 |
| `MSG_IDENTIFY_TTYNAME` | C->S | `char[]` NUL | tty 경로 |
| `MSG_IDENTIFY_CWD` | C->S | `char[]` NUL | 클라이언트 cwd |
| `MSG_IDENTIFY_FEATURES` | C->S | `int` | terminal feature bitset |
| `MSG_IDENTIFY_TERMINFO` | C->S | `char[]` NUL | terminfo capability(반복) |
| `MSG_IDENTIFY_STDIN` | C->S | fd pass | stdin fd 전달 |
| `MSG_IDENTIFY_STDOUT` | C->S | fd pass | stdout fd 전달 |
| `MSG_IDENTIFY_ENVIRON` | C->S | `char[]` NUL | `KEY=VALUE` (반복) |
| `MSG_IDENTIFY_CLIENTPID` | C->S | `pid_t` | client pid |
| `MSG_IDENTIFY_DONE` | C->S | none | identify 종료 |
| `MSG_IDENTIFY_OLDCWD` | unused | - | 미사용 |

#### Command/Control 그룹 (`200+`)

| 타입 | 방향 | Payload | 의미 |
|---|---|---|---|
| `MSG_COMMAND` | C->S | `struct msg_command + packed argv` | 명령 실행 요청 |
| `MSG_SHELL` | C->S or S->C | none or `char[]` | shell 조회 요청 / 응답 |
| `MSG_READY` | S->C | none | attach 완료 |
| `MSG_RESIZE` | C->S | none | tty 크기 변경 |
| `MSG_FLAGS` | S->C | `uint64_t` | 클라이언트 플래그 동기화 |
| `MSG_DETACH` | S->C | `char[]` session name | detach 알림 |
| `MSG_DETACHKILL` | S->C | `char[]` session name | detach + SIGHUP 시나리오 |
| `MSG_EXEC` | S->C | `cmd\0shell\0` | client 대체 exec |
| `MSG_LOCK` | S->C | `char[]` lock command | client 잠금 실행 지시 |
| `MSG_UNLOCK` | C->S | none | lock 실행 완료 |
| `MSG_SUSPEND` | S->C | none | SIGTSTP 유도 |
| `MSG_WAKEUP` | C->S | none | SIGCONT 복귀 알림 |
| `MSG_EXIT` | S->C | `int retval` + optional message | 정상/오류 종료 |
| `MSG_SHUTDOWN` | S->C | none | 서버 종료 |
| `MSG_EXITING` | C->S | none | client 종료 시작 |
| `MSG_EXITED` | S->C | none | 종료 handshake 완료 |
| `MSG_VERSION` | S->C | none | 프로토콜 mismatch 통지 |
| `MSG_OLDSTDERR/STDIN/STDOUT` | deprecated | - | 구버전 호환 경고용 |

#### File 그룹 (`300+`)

| 타입 | 방향 | Payload | 의미 |
|---|---|---|---|
| `MSG_READ_OPEN` | requester->reader | `struct msg_read_open + path` | read stream 열기 |
| `MSG_READ` | reader->requester | `struct msg_read_data + bytes` | read chunk |
| `MSG_READ_DONE` | reader->requester | `struct msg_read_done` | read 완료/에러 |
| `MSG_READ_CANCEL` | requester->reader | `struct msg_read_cancel` | read 취소 |
| `MSG_WRITE_OPEN` | requester->writer | `struct msg_write_open + path` | write stream 열기 |
| `MSG_WRITE` | requester->writer | `struct msg_write_data + bytes` | write chunk |
| `MSG_WRITE_READY` | writer->requester | `struct msg_write_ready` | write open 결과 |
| `MSG_WRITE_CLOSE` | requester->writer | `struct msg_write_close` | write 종료 |

### 6.1.4 파일 스트림 서브프로토콜 계약

Write:

1. requester: `MSG_WRITE_OPEN(stream, fd/path, flags)`
2. writer: `MSG_WRITE_READY(stream, error)`
3. requester: `MSG_WRITE`(N회)
4. requester: `MSG_WRITE_CLOSE` (stream > 2)

Read:

1. requester: `MSG_READ_OPEN(stream, fd/path)`
2. reader: `MSG_READ`(N회)
3. reader: `MSG_READ_DONE(stream, error)`
4. requester 필요 시: `MSG_READ_CANCEL`

에러 계약:

- stream unknown / payload malformed -> fatal path
- open 실패 errno를 `*_READY` 또는 `*_DONE.error`로 전달

---

## 6.2 Control Mode 텍스트 API 계약

Control mode는 `tmux -C`(또는 `-CC`)로 활성화한다.

- 입력 계약: 한 줄 = 한 명령 (`\n` 종료)
- 출력 계약: command output block + async notifications
- `-CC`: DCS passthrough framing(`ESC P 1000p ... ESC \`) 사용

### 6.2.1 요청 형식

```text
<tmux command line>\n
```

예:

```text
list-sessions
refresh-client -f pause-after=2
refresh-client -A %1:pause
```

### 6.2.2 응답 블록 형식

```text
%begin <epoch_seconds> <command_number> <flags>
<0..N lines>
%end <epoch_seconds> <command_number> <flags>
```

실패 시:

```text
%begin ...
<error lines>
%error <epoch_seconds> <command_number> <flags>
```

생성 규칙:

- `command_number`: cmdq 실행 시 단조 증가 정수
- `flags`: control context 여부(현재 0/1)

### 6.2.3 pane 출력 이벤트 형식

- 기본:

```text
%output %<pane_id> <escaped-bytes>
```

- pause-after 활성:

```text
%extended-output %<pane_id> <age_ms> : <escaped-bytes>
```

escape 규칙:

- printable ASCII 그대로
- non-printable 및 `\` 는 `\ooo` (octal) 로 이스케이프

### 6.2.4 비동기 notification 목록

| Notification | 의미 |
|---|---|
| `%client-detached <client>` | client detach |
| `%client-session-changed <client> <session-id> <name>` | 타 client session 변경 |
| `%session-changed <session-id> <name>` | 현재 client session 변경 |
| `%config-error <error>` | config 로딩 에러 |
| `%continue %<pane-id>` | pause된 pane 재개 |
| `%pause %<pane-id>` | pane 일시정지 |
| `%exit [reason]` | control client 종료 예정 |
| `%output ...` | pane 출력 |
| `%extended-output ...` | pane 출력 + age 정보 |
| `%layout-change <window-id> <layout> <visible-layout> <flags>` | 레이아웃 변경 |
| `%message <message>` | display-message 결과 |
| `%pane-mode-changed %<pane-id>` | pane mode 변경 |
| `%paste-buffer-changed <name>` | paste buffer 변경 |
| `%paste-buffer-deleted <name>` | paste buffer 삭제 |
| `%session-renamed <session-id> <name>` | session 이름 변경 |
| `%session-window-changed <session-id> <window-id>` | active window 변경 |
| `%sessions-changed` | session 생성/삭제 |
| `%subscription-changed <name> <session-id> <window-id> <window-index> <pane-id> ... : <value>` | 구독 값 변경 |
| `%window-add <window-id>` | linked window 추가 |
| `%window-close <window-id>` | linked window 종료 |
| `%window-pane-changed <window-id> <pane-id>` | active pane 변경 |
| `%window-renamed <window-id> <name>` | linked window 이름 변경 |
| `%unlinked-window-add <window-id>` | 현재 session 비링크 window 추가 |
| `%unlinked-window-close <window-id>` | 현재 session 비링크 window 종료 |
| `%unlinked-window-renamed <window-id> <name>` | 비링크 window 이름 변경 |

### 6.2.5 `refresh-client` 기반 Control 확장 계약

`refresh-client`는 control client 조작 API 역할을 한다.

- `-A %pane:on|off|continue|pause`
  - pane별 출력 on/off 및 pause 제어
- `-B name:what:format`
  - format subscription 설정/삭제
  - `what`: `%<pane>`, `%*`, `@<window>`, `@*`, 또는 empty(session scope)
- `-C WxH` 또는 `@<window>:WxH`
  - control client 또는 window별 size 오버라이드
- `-f`
  - control 관련 플래그: `pause-after[=sec]`, `no-output`, `wait-exit`, `read-only`, ...
- `-r %pane:<report-seq>`
  - pane report(예: OSC 색상 응답) 반영

---

## 6.3 CLI/명령 실행 계약

명령 실행 파이프라인:

1. `cmd_parse_*` (`cmd-parse.y`)로 명령 구문 분석/alias 확장
2. `cmdq_get_command`로 queue item 생성
3. `cmdq_next` 루프에서 실행
4. command별 `entry->exec` 호출
5. control client면 guard line `%begin/%end/%error` 자동 출력

보장:

- 같은 queue 내 순서 보장
- `CMD_RETURN_WAIT`는 외부 이벤트까지 block
- 같은 group에서 error 발생 시 후속 group item 제거 가능

---

## 7. 보안/권한 모델

### 7.1 소켓/파일시스템

- 기본 소켓 디렉터리: 사용자별 안전 권한 검증 후 생성
- attach 상태에 따라 소켓 execute 비트 동적 조정(`server_update_socket`)

### 7.2 ACL

- peer UID 기반 allow/deny
- read-only 강제 가능 (`CLIENT_READONLY`)
- `server-access` 명령으로 동적 변경

### 7.3 방어 로직

- nested tmux 경고(`TMUX` + 동일 tty 검사)
- protocol version mismatch 즉시 종료
- payload 길이/NUL 종료 검증

---

## 8. 성능/안정성 계약

- 이벤트 루프 + nonblocking I/O
- control mode watermark
  - low: `512`
  - high: `8192`
- pane output backpressure
  - 기본: 지연 임계(`CONTROL_MAXIMUM_AGE`) 초과 시 client 종료
  - `pause-after`: 종료 대신 pane pause + `%pause`
- pane buffer drain은 "최소 소비 offset" 기준으로 안전하게 수행

---

## 9. 확장 포인트

새 기능 추가 시 권장 확장 지점:

- 새 명령: `cmd-*.c` + `cmd.c` table 등록
- 새 notification: `notify.c` 이벤트 + `control-notify.c` 라인 포맷 추가
- 새 IPC 타입: `tmux-protocol.h` + dispatcher 양단 추가 + `PROTOCOL_VERSION` 증가
- 새 control subscription 유형: `control.c`의 `enum control_sub_type` 및 검사기 확장

---

## 10. 구현 시 주의사항 체크리스트

- [ ] `tmux-protocol.h` 메시지/struct 변경 시 `PROTOCOL_VERSION` 올렸는가?
- [ ] client/server dispatcher 양쪽 `case MSG_*`를 모두 구현했는가?
- [ ] Control mode에서 `%begin/%end/%error` 순서 보장을 깨지 않는가?
- [ ] pane output backpressure 경로(`pause-after`, `too far behind`) 회귀가 없는가?
- [ ] read-only client에서 write 명령 차단이 유지되는가?
- [ ] notify hook과 control notification의 이중 영향(순서/중복)을 점검했는가?

