# Neo4j Aura MCP를 Claude · OpenCode에 연결하기

미적분 지식그래프(Aura Free 인스턴스 `7440000f`)를 AI 에이전트가 직접 읽고 쓰게 하는 설정입니다.

## 핵심: 설치할 서버가 없다

Aura는 인스턴스마다 **호스팅 MCP 서버**를 기본 제공합니다 (Free 포함, 추가 비용 없음).

```
https://7440000f.mcp-instances.neo4j.io
```

- 비밀번호를 설정 파일에 넣지 않습니다. 처음 도구를 쓸 때 브라우저가 열리고 **Aura 계정(구글)으로 로그인**하면 끝(OAuth).
- 제공 도구: 스키마 읽기 / 읽기 전용 Cypher / 쓰기 Cypher (쓰기는 별도 도구라 따로 허용)
- 주의: 이 주소는 MCP 전용입니다. `neo4j+s://...` 접속 주소와 다릅니다.

## 0. Aura 쪽 준비 (완료됨 · 2026-12-17 확인)

Aura 콘솔 → 조직 → **Security → Tool authentication with Aura user** 가 켜져 있고, `Free instance (7440000f)`가 체크돼 있어야 합니다.

## 1. Claude (웹 · 모바일 · 데스크톱 앱 공통)

claude.ai **설정 → 커넥터 → 커스텀 커넥터 추가**

| 항목 | 값 |
| --- | --- |
| 이름 | `Neo4j 미적분 그래프` |
| URL | `https://7440000f.mcp-instances.neo4j.io` |

추가 후 **연결** → Aura 로그인 창에서 구글 로그인 → 허용.
한 번 붙이면 폰 Claude 앱에서도 같은 그래프를 씁니다.

## 2. Claude Code

```bash
claude mcp add --transport http neo4j-aura https://7440000f.mcp-instances.neo4j.io
```

Claude Code 안에서 `/mcp` → `neo4j-aura` → Authenticate.

## 3. OpenCode (Windows)

`%USERPROFILE%\.config\opencode\opencode.jsonc` 에 `mcp` 블록 추가 ([예시](../examples/opencode.jsonc)):

```jsonc
"mcp": {
  "neo4j": {
    "type": "remote",
    "url": "https://7440000f.mcp-instances.neo4j.io",
    "enabled": true
  }
}
```

로그인:

```powershell
opencode mcp auth neo4j     # 브라우저가 열림 → Aura 로그인
opencode mcp list           # neo4j 가 connected 인지 확인
```

회사 프록시 환경이면 [프록시 가이드](opencode-windows-proxy-websearch.md)의 `HTTPS_PROXY` 설정이 그대로 적용됩니다.
`*.mcp-instances.neo4j.io` 가 프록시에서 막혀 있으면 아래 확인 명령이 실패합니다.

```powershell
curl.exe -s -o NUL -w "%{http_code}" https://7440000f.mcp-instances.neo4j.io
# 401 이면 정상 (로그인 필요하다는 뜻), 000 / 403 이면 프록시 차단
```

## 4. 연결 확인용 첫 질문

> 미적분 그래프의 스키마를 보여 주고, 지금 시작할 수 있는 Task를 우선순위 순으로 알려 줘.

정상이면 T01(연속 다지기), T07, T03, T11이 나옵니다. T07을 끝냈다면:

```cypher
MATCH (x:Task {id: 'T07'}) SET x.status = 'done', x.done = date()
```

→ T08(학습 기록 갱신 루틴), T09(AI 튜터 MVP 범위)가 열립니다.

## 문제 해결

| 증상 | 원인 · 해결 |
| --- | --- |
| 로그인 창이 안 뜸 | `opencode mcp debug neo4j` 로 OAuth 탐색 단계 확인 |
| 401 계속 | 세션 만료 → `opencode mcp logout neo4j` 후 다시 `auth` |
| 연결 안 됨 / 타임아웃 | Free 인스턴스가 일시정지(Paused)됐는지 Aura 콘솔에서 확인 → Resume |
| 쓰기가 안 됨 | 클라이언트에서 쓰기 도구 허용 여부 확인 (읽기 도구와 별개) |

> Free 인스턴스는 일정 기간 안 쓰면 일시정지됩니다 (T11 Aura 유지 과제).
