# Step 5: auth-flow

## 읽어야 할 파일

먼저 아래 파일들을 읽고 프로젝트의 아키텍처와 설계 의도를 파악하라:

- `/CLAUDE.md`
- `/docs/PRD.md`
- `/docs/ARCHITECTURE.md`
- `/docs/ADR.md`
- `/src/lib/supabase/server.ts`
- `/src/lib/supabase/client.ts`
- `/docs/UI_GUIDE.md`

이전 step에서 만들어진 코드를 꼼꼼히 읽고, 설계 의도를 이해한 뒤 작업하라.

## 작업

Google 로그인, 콜백, 로그아웃, 라우트 보호를 만든다. (UC-02, UC-11, UC-12)

1. 테스트 먼저 `src/proxy.test.ts` → `src/proxy.ts` (Next 16은 middleware 대신 proxy)
   - `export async function proxy(request: NextRequest)`: `createServerClient`로 요청 쿠키 `getAll`, 응답 쿠키 `setAll`(Supabase 공식 패턴) → `await supabase.auth.getClaims()`
   - 비로그인 + `/dashboard*` → `/login` 리다이렉트. 로그인 + `/login` → `/dashboard` 리다이렉트. 그 외 통과.
   - `export const config = { matcher: ["/((?!_next/static|_next/image|favicon.ico|sample-card-statement.csv|api/webhooks).*)"] }`
2. 테스트 먼저 `src/components/LoginButton.test.tsx` → `src/components/LoginButton.tsx` (client)
   - "Google로 계속하기" 버튼 → `createClient().auth.signInWithOAuth({ provider: "google", options: { redirectTo: `${window.location.origin}/auth/callback` } })`
3. `src/app/login/page.tsx`: 서비스명, 한 줄 설명, `<LoginButton />`. `searchParams`(Promise)에 `error`가 있으면 "로그인에 실패했어요. 다시 시도해 주세요".
4. 테스트 먼저 `src/app/auth/callback/route.test.ts` → `route.ts`: GET, `code`로 `exchangeCodeForSession` 성공 → `/dashboard`, 코드 없음·실패 → `/login?error=1`.
5. 테스트 먼저 `src/app/auth/signout/route.test.ts` → `route.ts`: POST, `signOut()` 후 `/`로 303 리다이렉트.
6. `src/app/dashboard/page.tsx`: 임시로 "대시보드" 제목과 로그아웃 폼(`<form action="/auth/signout" method="post">`)만 (본문은 step 7).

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

- 이메일·카카오 등 다른 로그인 방식을 넣지 마라. 이유: Google만 쓰기로 했다.
- `getSession()`으로 보호하지 마라. 이유: 서버에서는 `getClaims()`를 쓴다.
- 기존 테스트를 깨뜨리지 마라.
- 소스 파일(.ts/.tsx)을 Bash heredoc·echo로 쓰지 마라. 이유: TDD 가드를 우회한다. Write/Edit 도구를 써라.
- 실제 외부 API(Anthropic, Supabase, Polar)를 호출하지 마라. 이유: 키가 없고 테스트는 모킹이 원칙이다.
- 이 step 범위 밖의 파일·기능을 만들지 마라. 엣지케이스 처리를 추가하지 마라. 이유: MVP다.
