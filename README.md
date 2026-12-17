# my-agent

AI 코딩 에이전트(OpenCode 등)를 내 환경에서 쓰기 위한 설정과 노하우 모음입니다.

## 문서

- [OpenCode (Windows) 프록시 · 인증서 · 웹 검색 설정 가이드](docs/opencode-windows-proxy-websearch.md)
  - 회사 프록시 환경에서 HTTP/HTTPS 프록시, 회사 루트 인증서, Tavily 웹 검색, 권한 설정까지
- [Neo4j Aura MCP를 Claude · OpenCode에 연결](docs/neo4j-aura-mcp.md)
  - Aura 호스팅 MCP(설치 없음, Aura 로그인 OAuth)로 미적분 지식그래프 연결

## 예시 설정

- [examples/opencode.jsonc](examples/opencode.jsonc) — Tavily 웹 검색 + websearch 권한 + Neo4j Aura MCP

> API 키, 비밀번호, 실제 프록시 주소는 이 저장소에 올리지 않습니다. 환경 변수로만 관리합니다.
