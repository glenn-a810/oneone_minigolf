# HANDOFF — oneone_minigolf

## 만든 것

- 원온 미니골프 (ONEONE MINI GOLF) — 로그인 없이 바로 즐기는 3홀 3D 미니골프 웹앱 MVP
- 스택: Vite + TypeScript + Three.js + cannon-es + Cloudflare Workers / Durable Objects (`worker/`, 실시간 동기화)
- 3D 대기실(클럽하우스 광장), 이모지 소통, 플레이룸 게이트 → 3홀 라운드, 스코어카드, 기록·공유, 다른 기기/탭 간 실시간 동기화
- 그래픽 룩 토글: Synty 폴리 스타일 ↔ 실사형(PBR)
- 쿠폰 기능 제외 상태. `dist/`를 어느 정적 호스팅에 올려도 동작한다 (GitHub Pages 포함).

## 검증된 것 (명령어 + 결과)

(미작성 — 첫 인계 때 채운다)

## 다음 할 일

(미작성)

## 알려진 문제

(미작성)

## 명령어

- `npm install`
- `npm run dev` — http://localhost:5173
- `npm run build` — `tsc --noEmit && vite build` → `dist/`
- `npm run preview` — `dist/` 미리보기
- `npm run typecheck` — `tsc --noEmit`
- `npm run verify:*` — physics / sync / lobby / look / swing / gauge / relay / net 검증

## 결정 사항

(미작성)
