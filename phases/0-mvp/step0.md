# Step 0: project-setup

## 읽어야 할 파일

먼저 아래 파일들을 읽고 프로젝트의 아키텍처와 설계 의도를 파악하라:

- `/CLAUDE.md`
- `/docs/PRD.md`
- `/docs/ARCHITECTURE.md`
- `/docs/ADR.md`
- `/docs/UI_GUIDE.md`

이전 step에서 만들어진 코드를 꼼꼼히 읽고, 설계 의도를 이해한 뒤 작업하라.

## 작업

저장소에는 아직 앱 코드가 없다. Next.js 16 프로젝트 골격을 만든다. **디렉토리가 비어 있지 않으므로 `create-next-app`을 쓰지 말고 파일을 직접 작성한다.**

1. `package.json` (name `gagyebu-analyzer`, private)
   - scripts: `"dev": "next dev"`, `"build": "next build"`, `"start": "next start"`, `"lint": "eslint ."`, `"test": "vitest run"`
   - `npm install`로 설치: `next@^16.5` `react` `react-dom` `@supabase/ssr` `@supabase/supabase-js` `@anthropic-ai/sdk` `@polar-sh/nextjs` `@polar-sh/sdk` `zod@^4` `papaparse` `iconv-lite` `recharts`
   - `npm install -D`로 설치: `typescript@~6.0.3` `@types/node` `@types/react` `@types/react-dom` `@types/papaparse` `eslint@^9` `eslint-config-next`(next와 같은 버전) `tailwindcss@^4` `@tailwindcss/postcss` `vitest` `@vitejs/plugin-react` `jsdom` `@testing-library/react` `@testing-library/dom` `@testing-library/jest-dom`
   - 버전 고정 이유: `typescript` 7.x와 `eslint` 10은 eslint-config-next와 충돌한다. peer 충돌이 나면 버전을 맞춰 해결하라.
2. 설정 파일
   - `tsconfig.json`: strict, `moduleResolution: "bundler"`, paths `"@/*": ["./src/*"]`, Next 플러그인
   - `next.config.ts`: 최소 설정
   - `postcss.config.mjs`: `@tailwindcss/postcss`
   - `eslint.config.mjs`: eslint-config-next의 flat config(core-web-vitals + typescript). 정확한 import 형태는 설치된 패키지의 exports/README를 확인하라.
   - `vitest.config.ts`: `@vitejs/plugin-react`, `environment: "jsdom"`, `setupFiles: ["./vitest.setup.ts"]`, alias `@` → `src`
   - `vitest.setup.ts`: `import "@testing-library/jest-dom/vitest"` + `ResizeObserver` 전역 mock(recharts용)
3. 앱 골격
   - `src/app/globals.css`: `@import "tailwindcss";`, body는 `bg-neutral-50 text-neutral-900`
   - `src/app/layout.tsx`: `<html lang="ko">`, metadata title "가계부 분석기"
   - `src/app/page.tsx`: 임시로 "가계부 분석기" 제목만 (랜딩은 step 9)
4. 공용 타입 `src/types/index.ts`
   ```ts
   export const CATEGORIES = ["식비","카페·간식","편의점·마트","쇼핑","교통·자동차","통신·공과금","구독·문화","의료·건강","기타"] as const;
   export type Category = (typeof CATEGORIES)[number];
   export type ColumnMapping = { date: string; merchant: string; amount: string }; // CSV 헤더 이름
   export type Transaction = { date: string /* YYYY-MM-DD */; merchant: string; amount: number /* 원, 양수 */; category?: Category };
   export type AnalysisSummary = { rowCount: number; totalAmount: number; periodStart: string; periodEnd: string;
     categoryTotals: Record<string, number>; monthlyTotals: Record<string, number> /* "YYYY-MM" */ };
   export type Plan = "free" | "pro";
   ```
5. 환경변수 (테스트 먼저: `src/lib/env.test.ts` → `src/lib/env.ts`)
   ```ts
   export type EnvName = "NEXT_PUBLIC_SUPABASE_URL" | "NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY" | "SUPABASE_SECRET_KEY"
     | "ANTHROPIC_API_KEY" | "POLAR_ACCESS_TOKEN" | "POLAR_WEBHOOK_SECRET" | "POLAR_PRO_PRODUCT_ID" | "NEXT_PUBLIC_SITE_URL";
   export function requireEnv(name: EnvName): string; // 없으면 Error("환경변수 X가 없습니다")
   ```
   - 주의: `NEXT_PUBLIC_*`는 클라이언트 번들에서 `process.env[name]` 동적 접근이 치환되지 않는다. 함수 안에서 `switch`로 `process.env.NEXT_PUBLIC_SUPABASE_URL`처럼 정적으로 접근하라.
   - 테스트: 값이 있으면 반환, 없으면 throw.
6. `.env.example`: 위 8개 이름을 값 없이 나열.

테스트 파일은 `import { describe, it, expect, vi } from "vitest"`로 명시적으로 import한다 (`next build`가 테스트 파일도 타입 검사한다).

## Acceptance Criteria

```bash
npm run lint && npm run build && npm run test
```

## 검증 절차

1. 위 AC 커맨드를 실행한다.
2. 아키텍처 체크리스트를 확인한다:
   - ARCHITECTURE.md 디렉토리 구조를 따르는가?
   - ADR 기술 스택을 벗어나지 않았는가?
   - CLAUDE.md CRITICAL 규칙을 위반하지 않았는가? (MVP·정상 흐름만 / 금액은 코드로 / 마스킹 / RLS / 키 없이 빌드)
3. 결과에 따라 `phases/0-mvp/index.json`의 해당 step을 업데이트한다:
   - 성공 → `"status": "completed"`, `"summary": "산출물 한 줄 요약 (생성한 파일과 공개 함수 이름 포함)"`
   - 수정 3회 시도 후에도 실패 → `"status": "error"`, `"error_message": "구체적 에러 내용"`
   - 사용자 개입 필요 (API 키, 외부 인증, 수동 설정 등) → `"status": "blocked"`, `"blocked_reason": "구체적 사유"` 후 즉시 중단

## 금지사항

- `create-next-app`을 쓰지 마라. 이유: 비어 있지 않은 디렉토리라 실패한다.
- `npm install --force`를 쓰지 마라. 이유: peer 충돌을 숨긴다.
- 로그인·분석 등 앱 기능을 구현하지 마라. 이유: 이후 step의 범위다.
- 기존 테스트를 깨뜨리지 마라.
- 소스 파일(.ts/.tsx)을 Bash heredoc·echo로 쓰지 마라. 이유: TDD 가드를 우회한다. Write/Edit 도구를 써라.
- 실제 외부 API(Anthropic, Supabase, Polar)를 호출하지 마라. 이유: 키가 없고 테스트는 모킹이 원칙이다.
- 이 step 범위 밖의 파일·기능을 만들지 마라. 엣지케이스 처리를 추가하지 마라. 이유: MVP다.
