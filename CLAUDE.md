# 프로젝트: FinSight (카드명세서 AI 분석)

카드명세서 CSV를 올리면 Claude API가 거래를 분류하고 지출 요약과 AI 인사이트를 만들어 주는 한국 개인용 SaaS 데모(MVP). 결제는 Polar 샌드박스.

## 기술 스택
- Next.js (App Router, `src/` 디렉토리), Node 24
- TypeScript strict mode
- Tailwind CSS
- Supabase (Google 로그인 / Postgres + RLS / Storage)
- Claude API: `@anthropic-ai/sdk`, 모델 `claude-opus-5-5`
- 결제: Polar 샌드박스
- 테스트: Vitest + React Testing Library
- 배포: Vercel

## 아키텍처 규칙
- CRITICAL: Claude 호출은 `src/services/claude.ts`에서만 한다. Anthropic API 키, Supabase 서버 키, Polar 비밀값은 서버 코드에서만 읽는다.
- CRITICAL: Claude로 보내는 CSV 텍스트는 반드시 `maskSensitive()`(10자리 이상 숫자열 → `****`)를 거친다.
- CRITICAL: Claude가 낸 총액은 반드시 `verifyTotal()`로 코드 합계와 비교한다. 다르면 1회 재요청하고, 그래도 다르면 `total_mismatch`를 저장하고 화면에 경고한다.
- CRITICAL: 모든 Supabase 테이블에 RLS를 켜고 사용자는 자기 행만 읽는다. 서버 전용(service role) 키는 Polar 웹훅에서만 쓴다.
- CRITICAL: Free/Pro 판정과 횟수 제한은 서버에서 `subscriptions`·`usage_log` 테이블로만 한다. Free 사용자에게는 AI 인사이트를 1개만 내려보낸다.
- CRITICAL: 테스트에서 Supabase·Anthropic·Polar는 모킹한다. 실제 키 없이 `npm run lint && npm run build && npm run test`가 통과해야 한다.
- 디렉토리 구조는 `docs/ARCHITECTURE.md`, 화면·흐름·문구는 `docs/PRD.md`, 스타일은 `docs/UI_GUIDE.md`, 결정 이유는 `docs/ADR.md`를 따른다.

## 개발 프로세스
- CRITICAL: 새 기능 구현 시 반드시 테스트를 먼저 작성하고, 테스트가 통과하는 구현을 작성할 것 (TDD)
- 커밋 메시지는 conventional commits 형식을 따를 것 (feat:, fix:, docs:, refactor:)

## 명령어
npm run dev      # 개발 서버
npm run build    # 프로덕션 빌드
npm run lint     # ESLint
npm run test     # 테스트
