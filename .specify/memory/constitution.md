# oneone_minigolf 헌법

## 핵심 원칙

### I. 로그인 없는 플레이
계정이 없다. 닉네임과 캐릭터 색상만으로 3D 클럽하우스 로비에 들어간다. 소통은 이모지만 하며 채팅은 없다.

### II. 3홀 MVP 범위
이 앱은 홍보·이벤트용 웹앱이다: 3D 클럽하우스 로비와 3홀 미니골프. 쿠폰 기능은 현재 버전에서 제외한다.

### III. 실물 물리
공 비행은 cannon-es 시뮬레이션을 쓴다. 비거리와 총 거리는 `npm run verify:physics`로 실제 물리 측정을 한다. 클럽 추천은 남은 거리와 지형(티, 페어웨이, 러프, 벙커, 그린)을 따른다.

### IV. 실시간 동기화, 우아한 저하
Cloudflare Workers / Durable Objects가 위치, 방향, 이모지, 플레이룸 이동을 기기와 탭 사이에서 동기화한다. 같은 브라우저의 탭은 실시간 서버 없이도 동작을 유지한다.

### V. 오디오 파일 없음
효과음은 Web Audio로 실시간 합성한다. 오디오 파일을 번들에 넣지 않는다.

### VI. 어느 정적 호스팅에서나 동작
`vite.config.ts`의 `base: ./` 덕분에 `dist/`는 서버 라우팅 없이 어느 정적 호스트(GitHub Pages, S3, CDN)에서나 동작한다.

## 추가 제약

Vite + TypeScript + Three.js + cannon-es. 검증은 영역별로 `npm run verify:*`(physics, sync, lobby, look, swing, gauge, relay, net)를 쓴다. 그래픽 외형 토글(Synty poly ↔ 사실적 PBR)은 새로고침 없이 장면 전체를 바꾸며 선택은 `localStorage`에 저장된다.

## 개발 방식

뮤즈/피클이 아이디어, MVP, 인수인계를 맡고, PC에서는 agy가 개발하고 Claude가 검증하며 Codex가 보조한다 — 역할은 선호도이며 고정 배정이 아니다. 세션은 기본 브랜치에서 `git fetch`와 `git pull --ff-only`로 시작한다. PC와 외부에서는 같은 브랜치에서 동시에 작업하지 않는다. 경량 트랙이 기본이며, 풀 파이프라인은 큰 기능에만 쓴다.

- 계약을 먼저 정하고 테스트를 먼저 쓴다(MUST).
- 커밋 메시지는 한국어로 쓴다(MUST). 커밋은 Conventional Commits이며 본문은 왜를 설명하고 푸터에는 spec 경로를 적는다.
- `main` 브랜치에 직접 작업하지 않고 기능 브랜치와 PR을 통해 머지한다(MUST).

## Governance

- 이 헌법은 다른 모든 관행보다 우선한다.
- 원칙을 어기려면 헌법을 먼저 고친다. 예외를 코드에 몰래 두지 않는다(MUST NOT).
- 개정할 때는 무엇이 왜 바뀌었는지 명확히 기록한다(MUST). 개정 커밋에는 `BREAKING CHANGE:` 푸터를 넣는다.

모든 PR과 리뷰는 준수 여부를 검증해야 하며, 복잡성은 정당화해야 한다. 실행 시 지침은 `CLAUDE.md`와 `docs/agents.md`에 있다.

**버전**: 1.0.0 | **제정**: 2026-12-10 | **마지막 개정**: 2026-12-10
