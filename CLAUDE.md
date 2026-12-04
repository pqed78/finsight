# 프로젝트: 가계부 분석기

카드명세서·거래내역 CSV를 올리면 Claude API가 컬럼을 해석하고 가맹점을 카테고리로 분류해, 지출 구조를 대시보드로 보여주는 개인 가계부 SaaS 데모.

## 기술 스택
- Next.js 16 (App Router, `src/` 디렉토리, `src/proxy.ts`)
- TypeScript strict (`typescript ~6.0.3` 고정)
- Tailwind CSS 4
- Supabase (Auth: Google OAuth / Postgres + RLS / Storage)
- Claude API: `@anthropic-ai/sdk`, 모델 `claude-opus-5-5`
- 결제: Polar 샌드박스 (`@polar-sh/nextjs`)
- 테스트: Vitest + React Testing Library + jsdom
- 배포: Vercel (Node 24)

## 아키텍처 규칙
- CRITICAL: MVP다. 정상 흐름만 구현한다. 엣지케이스 처리, 추상화, 요청에 없는 기능을 넣지 마라. 예외 상황은 PRD의 에러 문구 표에 있는 것만 처리한다.
- CRITICAL: 금액 합계·추이는 `src/lib/analytics.ts`의 코드로만 계산한다. Claude 응답에 들어 있는 숫자를 화면이나 DB에 쓰지 마라.
- CRITICAL: Claude 호출은 `src/services/claude.ts`에서만 한다. `ANTHROPIC_API_KEY`, `SUPABASE_SECRET_KEY`, `POLAR_*` 비밀값은 서버 코드에서만 읽는다. Claude로 보내는 거래 텍스트는 반드시 `maskSensitive()`를 거친다.
- CRITICAL: 모든 Supabase 테이블에 RLS를 켜고, 사용자는 자기 행만 읽는다. `SUPABASE_SECRET_KEY`(admin 클라이언트)는 Polar 웹훅에서만 쓴다.
- CRITICAL: 테스트에서 Supabase·Anthropic·Polar는 모킹한다. 실제 키 없이 `npm run lint && npm run build && npm run test`가 통과해야 한다. 환경변수는 모듈 최상단이 아니라 `src/lib/env.ts`의 함수 안에서 읽는다.
- 소스 파일은 Write/Edit 도구로만 작성한다. Bash heredoc으로 `.ts/.tsx`를 쓰지 마라 (TDD 가드 우회).
- 디렉토리 구조는 `docs/ARCHITECTURE.md`를 따른다. 화면 문구와 흐름은 `docs/PRD.md`, 스타일은 `docs/UI_GUIDE.md`를 따른다.

## 개발 프로세스
- CRITICAL: 새 기능 구현 시 반드시 테스트를 먼저 작성하고, 테스트가 통과하는 구현을 작성할 것 (TDD)
- 커밋 메시지는 conventional commits 형식을 따를 것 (feat:, fix:, docs:, refactor:)

## 명령어
npm run dev      # 개발 서버
npm run build    # 프로덕션 빌드
npm run lint     # ESLint (eslint .)
npm run test     # 테스트 (vitest run)
