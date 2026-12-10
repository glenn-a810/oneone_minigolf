# AGENTS.md — oneone_minigolf

원온 미니골프 (ONEONE MINI GOLF) — 로그인 없이 바로 즐기는 3홀 3D 미니골프 웹앱 MVP. Vite + TypeScript + Three.js + cannon-es + Cloudflare Workers / Durable Objects.

## 워크플로

- `CLAUDE.md`는 이 저장소의 AI 작업 규칙이다.
- `docs/agents.md`는 멀티 에이전트 역할표(선호도)와 인계 계약의 정본이다. 뮤즈·피클이 아이디어·MVP·인수인계를 맡고, PC에서 agy가 개발, Claude가 검증, Codex가 보조한다.
- `docs/HANDOFF.md`는 인수인계 문서다. 작업 시작 전에 먼저 읽는다.

## 규칙 요약

- 커밋: Conventional Commits, 한국어 명령형, 본문에는 왜 했는지, 푸터에 `Spec:`/`Refs:`.
- 작업 시작 전 동기화: `git fetch` 후 `git pull --ff-only`. PC와 외부(뮤즈·피클)에서 같은 브랜치를 동시에 건드리지 않는다.
- 검증: `npm run typecheck`, `npm run build`, 해당 `npm run verify:*`.

## 명령어

- `npm run dev` / `npm run build` / `npm run preview` / `npm run typecheck`
