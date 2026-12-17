# OpenCode (Windows) 프록시 · 인증서 · 웹 검색 설정 가이드

회사 프록시 환경의 Windows에서 OpenCode를 쓰기 위해 실제로 설정하고 확인한 내용을 정리한 문서입니다.

- 대상: Windows 10/11, PowerShell, OpenCode V2(백그라운드 서비스 `opencode service` 사용)
- V1과 다른 부분은 따로 표시했습니다.
- `프록시주소:포트`, `tvly-...` 같은 값은 실제 값으로 바꿔 쓰세요. 실제 키와 비밀번호는 이 저장소에 올리지 않습니다.

---

## 1. 설치

| 방법 | 명령 | 비고 |
| --- | --- | --- |
| WSL (공식 권장) | `wsl --install` 후 Ubuntu에서 `curl -fsSL https://opencode.ai/install \| bash` | 터미널 호환성이 가장 좋음 |
| npm | `npm install -g opencode-ai` | 패키지 이름은 `opencode`가 아니라 `opencode-ai` |
| Scoop | `scoop install opencode` | 관리자 권한 불필요 |
| Chocolatey | `choco install opencode` | |

```powershell
opencode --version   # 2.x 이면 V2
```

> ARM 노트북(스냅드래곤 등)은 Windows arm64 실행 파일이 없어 npm 설치가 실패할 수 있습니다. 이 경우 WSL을 쓰세요.
>
> 이 문서는 **Windows 네이티브 설치** 기준입니다. WSL 안에서 쓰면 아래의 `setx` 대신 `~/.bashrc`에 `export`로 설정합니다.

---

## 2. 현재 프록시 상태 확인

```powershell
# 현재 창의 환경 변수 (OpenCode가 실제로 읽는 값)
Get-ChildItem Env: | Where-Object Name -match "proxy"

# setx로 영구 저장된 값 (사용자 / 시스템)
reg query HKCU\Environment | findstr /i proxy
reg query "HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Environment" | findstr /i proxy

# Windows 시스템 프록시 (회사 프록시 주소를 알아낼 때 참고, OpenCode가 자동으로 쓰지는 않음)
netsh winhttp show proxy
reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Internet Settings" | findstr /i proxy

# OpenCode 서비스에 저장된 값 (V2) — 출력에 비밀번호가 보일 수 있으니 공유 금지
opencode service get env
```

---

## 3. 프록시 설정

### 3-1. 환경 변수 (영구 저장)

```powershell
setx HTTP_PROXY  "http://프록시주소:포트"
setx HTTPS_PROXY "http://프록시주소:포트"
setx NO_PROXY    "localhost,127.0.0.1"
```

- **HTTPS_PROXY가 핵심입니다.** AI API와 opencode.ai는 모두 https라서 HTTP_PROXY만 넣으면 외부 접속이 안 됩니다. (실제로 겪은 문제)
- 프록시 주소 앞에 `http://`를 붙입니다. HTTPS_PROXY 값도 보통 `http://`로 씁니다.
- 로그인이 필요한 프록시: `http://아이디:비밀번호@프록시주소:포트` (특수문자는 인코딩, 예: `@` → `%40`)
- NTLM/Kerberos 인증 프록시는 이 방식으로 안 될 수 있습니다. 해당 인증을 지원하는 LLM 게이트웨이를 고려하세요.

### 3-2. OpenCode 백그라운드 서비스에도 넣기 (V2)

서비스에 저장한 변수는 서버 프로세스에만 적용되므로, 셸 환경 변수와 별도로 넣어야 합니다.

```powershell
opencode service set env HTTPS_PROXY $env:HTTPS_PROXY
opencode service set env HTTP_PROXY  $env:HTTP_PROXY
opencode service start
```

- 서비스 환경 변수를 바꾸면 서비스가 멈추므로 `opencode service start`로 다시 시작합니다.
- `--standalone`, `serve`로 실행할 때는 서비스 값이 아니라 그 프로세스의 환경 변수를 씁니다.
- V1에는 `service` 명령이 없습니다. 환경 변수가 보이는 창에서 `opencode`를 실행하면 됩니다.

### 3-3. 적용 시점

| 설정 방법 | 적용 범위 | 재시작 |
| --- | --- | --- |
| `$env:...` (PowerShell) / `set` (cmd) | 그 창에서만, 창 닫으면 사라짐 | 같은 창에서 opencode 재실행 |
| `setx` | 현재 Windows 사용자, 재부팅 후에도 유지 | **새 터미널**을 열어야 적용 (VS Code는 통째로 재시작) |
| `opencode service set env` | OpenCode 서비스, 재부팅 후에도 유지 | `opencode service start` |

> 회사 밖에서 노트북을 쓰면 회사 프록시에 연결이 안 돼 오히려 OpenCode가 안 될 수 있습니다. 이럴 땐 아래 명령으로 지우거나, 회사에서만 `$env:`로 그 창에만 설정하세요.

```powershell
reg delete HKCU\Environment /v HTTPS_PROXY /f
opencode service unset env HTTPS_PROXY
```

---

## 4. 회사 인증서 (SSL 검사 프록시인 경우만)

### 4-1. 필요한지 판단

```powershell
curl.exe -I -x $env:HTTPS_PROXY https://api.anthropic.com
```

- PowerShell에서는 반드시 `curl.exe`로 씁니다. (`curl`은 다른 명령의 별칭)
- **주의:** Windows의 `curl.exe`는 Windows 인증서 저장소를 믿기 때문에, SSL 검사 프록시여도 200이 나올 수 있습니다. OpenCode는 Windows 저장소를 쓰지 않으므로 200이 나와도 인증서 문제가 남아 있을 수 있습니다.
- 확실히 보려면 크롬에서 `https://api.anthropic.com` → 자물쇠 → 인증서 → **발급자**를 확인합니다.
  - Google Trust Services, Let's Encrypt 등 공인 기관 → 인증서 설정 불필요
  - 회사·보안 솔루션 이름 → 아래 설정 필요
- OpenCode 오류에 `SELF_SIGNED_CERT_IN_CHAIN`, `CERT_...`, `certificate`가 보이면 인증서 문제입니다.

### 4-2. 인증서 준비

1. IT 부서에 "프록시 루트 인증서(PEM/Base64)" 요청, 또는
2. `certmgr.msc` → 신뢰할 수 있는 루트 인증 기관 → 해당 인증서 → 모든 작업 → 내보내기 → **Base-64로 인코딩된 X.509(.CER)**

`.crt` 파일을 받았다면 메모장으로 열어 형식을 확인합니다.

- `-----BEGIN CERTIFICATE-----`로 시작 → PEM, 그대로 사용
- 깨진 글자 → DER, 변환 필요:

```powershell
certutil -encode C:\certs\company-ca.crt C:\certs\company-ca.pem
```

### 4-3. 설정

```powershell
setx NODE_EXTRA_CA_CERTS "C:\certs\company-ca.pem"
opencode service set env NODE_EXTRA_CA_CERTS C:\certs\company-ca.pem
opencode service start
```

- 경로는 한글·공백 없는 단순한 경로(예: `C:\certs`)를 씁니다.
- 백신의 "HTTPS 검사" 때문이라면 백신 설정에서 `opencode.ai`, `*.opencode.ai`, 제공자 API 주소(예: `api.anthropic.com`)를 검사 대상에서 제외하는 방법도 있습니다.

---

## 5. 연결 테스트와 문제 해결

```powershell
curl.exe -I https://opencode.ai
curl.exe -v -x $env:HTTPS_PROXY https://api.github.com
```

| 증상 | 원인 | 조치 |
| --- | --- | --- |
| HTTP_PROXY만 넣었는데 외부 접속 불가 | https 접속에 프록시 미적용 | HTTPS_PROXY 추가 |
| `407 Proxy Authentication Required` | 프록시 로그인 필요 | `http://id:pw@host:port` |
| SSL/인증서 오류 | SSL 검사 프록시 | 4장 인증서 설정 |
| 시간 초과 | 프록시 주소·포트 오류 또는 조용한 차단 | `netsh winhttp show proxy` 값과 비교 |
| `CONNECT` 직후 프록시가 403/차단 페이지 | 회사 정책으로 해당 주소 차단 | IT 부서에 허용 요청 |
| GitHub가 403 + `x-ratelimit-remaining: 0` | GitHub API 호출 한도 | 토큰 사용 또는 대기 |
| github.com 성공, api.github.com 실패 | API 주소만 정책 차단된 경우가 많음 | `-v`로 응답 주체 확인 |
| 구글 검색 → "자동 액세스 차단" | 구글이 봇 접근 차단 (프록시 문제 아님) | 6장 websearch 사용 |

> 참고: OpenCode로 AI와 대화하는 데는 api.github.com이 필요 없습니다. GitHub 연동 기능이나 Copilot을 제공자로 쓸 때만 필요합니다.

---

## 6. 웹 검색 (websearch) — Tavily 사용

### 6-1. 왜 필요한가

`webfetch`로 `google.com/search`를 열면 구글이 자동 접근으로 차단합니다. 회사 프록시는 여러 사람이 같은 IP로 나가서 더 잘 막힙니다. 검색은 검색 전용 API를 쓰는 `websearch` 도구로 해야 합니다. 특정 문서 주소를 아는 경우에는 `webfetch`로 바로 열면 됩니다.

### 6-2. Tavily 키 발급

1. **app.tavily.com** 에서 이메일 / 구글 / GitHub 계정으로 가입
2. 대시보드에서 `tvly-`로 시작하는 키 복사

- 무료: 매달 1,000 크레딧, 신용카드 불필요. 카드를 등록하지 않으면 한도를 넘어도 요금이 나가지 않고 다음 달 1일까지 멈춤
- 기본 검색 1크레딧, 심화 검색 2크레딧
- 키 종류: 개발용(분당 100회) / 운영용(분당 1,000회), 월 사용 한도 설정 가능
- `api.tavily.com`을 브라우저로 열면 `message: Alive`만 나옵니다. API 서버가 살아 있다는 뜻이며 정상입니다.

### 6-3. 키 등록

```powershell
setx TAVILY_API_KEY "tvly-발급받은키"
opencode service set env TAVILY_API_KEY tvly-발급받은키
opencode service start

curl.exe -I https://api.tavily.com   # 프록시 통과 확인
```

V2 내장 검색 제공자: Exa(`EXA_API_KEY`), Firecrawl(`FIRECRAWL_API_KEY`), Parallel(`PARALLEL_API_KEY`), Tavily(`TAVILY_API_KEY`) 등.

### 6-4. 설정 파일 (V2)

위치:

- 전역: `C:\Users\사용자이름\.config\opencode\opencode.jsonc`
- 프로젝트: 프로젝트 폴더 최상단 `opencode.jsonc` (전역보다 우선)

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.config\opencode"
notepad "$env:USERPROFILE\.config\opencode\opencode.jsonc"
```

> 메모장 저장 시 파일 형식을 "모든 파일"로 바꿔 `opencode.jsonc.txt`가 되지 않게 합니다.

예시는 [`../examples/opencode.jsonc`](../examples/opencode.jsonc) 참고.

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "websearch": {
    "provider": "tavily"
  },
  "permissions": [
    { "action": "websearch", "resource": "*", "effect": "allow" }
  ]
}
```

- 매번 확인받으려면 `"effect": "ask"`
- 끄려면 `"websearch": false`
- 문서 버전에 따라 권한 키가 `permission`(객체) / `permissions`(목록)로 다를 수 있습니다. 실행 시 경고가 나오면 그 안내를 따릅니다.

### 6-5. V1인 경우

V1의 내장 websearch는 Exa 방식이라 Tavily 키를 넣어도 쓰이지 않습니다. (Tavily를 쓰려면 Tavily MCP 서버를 따로 연결)

```powershell
setx OPENCODE_ENABLE_EXA "true"
```

```json
{
  "$schema": "https://opencode.ai/config.json",
  "permission": { "websearch": "allow" }
}
```

### 6-6. 사용법

- "웹 검색해서 찾아 줘", "websearch로 최신 정보 찾아 줘"처럼 말하면 됩니다.
- "구글링해 줘"도 되지만, AI가 webfetch로 google.com을 직접 열면 차단됩니다. 그럴 땐 "구글 말고 websearch 도구로 다시 찾아 줘".
- 실제 검색은 구글이 아니라 Tavily가 하므로 결과가 구글과 다를 수 있습니다.

---

## 7. 권한(permission)으로 에이전트 동작 제한

OpenCode에는 네트워크 방화벽 기능이 따로 없고, `permission` 설정이 방화벽 역할을 합니다. 값은 `allow` / `ask` / `deny`.

제어 항목: `read`, `edit`, `glob`, `grep`, `bash`, `task`, `skill`, `lsp`, `webfetch`, `websearch`, `external_directory`(프로젝트 밖 경로), `doom_loop`(같은 호출 3회 반복)

잠그는 예시 (V1 객체 문법):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "permission": {
    "*": "ask",
    "read": { "*": "allow", "*.env": "deny", "*.env.*": "deny" },
    "edit": "ask",
    "bash": {
      "*": "ask",
      "git status*": "allow",
      "git diff*": "allow",
      "git push *": "deny",
      "rm *": "deny",
      "curl *": "deny",
      "wget *": "deny"
    },
    "webfetch": "deny",
    "websearch": "ask",
    "external_directory": "deny"
  }
}
```

- `opencode --auto`로 실행하면 `deny`가 아닌 것은 모두 자동 승인되므로, 막을 것은 반드시 `deny`로 적습니다.
- `.env` 파일은 기본적으로 읽기 거부입니다.
- bash 패턴 차단은 다른 명령으로 우회될 수 있어 완벽하지 않습니다.

---

## 8. 재부팅 후 점검

```powershell
Get-ChildItem Env: | Where-Object Name -match "proxy|tavily|node_extra"
opencode service get env
opencode service start   # 서비스가 꺼져 있으면
opencode
```

## 참고 문서

- OpenCode Network: https://opencode.ai/docs/network
- OpenCode Permissions: https://opencode.ai/docs/permissions
- OpenCode Web search: https://opencode.ai/docs/websearch
- OpenCode Windows (WSL): https://opencode.ai/docs/windows-wsl
- Tavily 크레딧·요금: https://docs.tavily.com/documentation/api-credits
