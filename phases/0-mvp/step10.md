# Step 10: polar-billing

## 읽어야 할 파일

먼저 아래 파일들을 읽고 프로젝트의 아키텍처와 설계 의도를 파악하라:

- `/CLAUDE.md`
- `/docs/PRD.md`
- `/docs/ARCHITECTURE.md`
- `/docs/ADR.md`
- `/src/lib/plan.ts`
- `/src/lib/supabase/admin.ts`
- `/src/lib/supabase/server.ts`
- `/src/app/dashboard/page.tsx`

이전 step에서 만들어진 코드를 꼼꼼히 읽고, 설계 의도를 이해한 뒤 작업하라.

## 작업

Polar 샌드박스 결제·웹훅·고객 포털을 붙인다. (UC-07, UC-08, UC-10)
`@polar-sh/nextjs`의 `Checkout`, `CustomerPortal`, `Webhooks`를 쓴다. 옵션 이름·이벤트 이름·payload 필드는 **설치된 패키지의 타입과 README를 확인**하고 맞춰라 (예상: `environment: "sandbox"`, 이벤트 `onSubscriptionCreated/Updated/Active/Canceled/Revoked`, payload는 snake_case).
모든 헬퍼는 build 시점에 실행되지 않도록 핸들러 함수 안에서 만들고 호출한다: `export async function GET(req: NextRequest) { return Checkout({...})(req); }`

1. `src/lib/plan.ts`에 추가 (테스트 먼저 `plan.test.ts`에 케이스 추가):
   `export async function syncSubscription(sub: { id: string; status: string; current_period_end: string | null; customer: { external_id: string | null } }): Promise<void>` — `createAdminClient()`로 `subscriptions`에 upsert(`user_id = customer.external_id`). external_id가 없으면 아무것도 안 한다.
2. 테스트 먼저 `src/app/api/webhooks/polar/route.test.ts` → `route.ts`: `POST` — `Webhooks({ webhookSecret: requireEnv("POLAR_WEBHOOK_SECRET"), environment 등, 구독 이벤트들 → syncSubscription(payload.data) })`. 테스트는 `@polar-sh/nextjs`를 모킹해 핸들러가 syncSubscription을 호출하는지 확인.
3. 테스트 먼저 `src/app/api/checkout/route.test.ts` → `route.ts`: `GET` — 세션의 `getClaims` 없으면 `/login`. 있으면 Checkout 헬퍼에 상품 `POLAR_PRO_PRODUCT_ID`, 고객 external id = 세션 user id, `successUrl = ${NEXT_PUBLIC_SITE_URL}/dashboard?checkout=success`를 넘긴다.
   **고객 external id는 반드시 서버 세션에서 가져온다.** 요청 쿼리스트링 값을 쓰지 마라 (헬퍼가 쿼리로 받는 구조면 서버에서 새 URL을 만들어 넘긴다).
4. 테스트 먼저 `src/app/api/portal/route.test.ts` → `route.ts`: `GET` — `CustomerPortal({ accessToken, environment: "sandbox", getExternalCustomerId: 세션 user id, returnUrl: /dashboard })`
5. `src/app/dashboard/page.tsx` 상단 바: Free면 [Pro 업그레이드](`/api/checkout`, Primary), Pro면 [구독 관리](`/api/portal`, Secondary). `searchParams.checkout === "success"`면 "결제가 반영되기까지 몇 초 걸릴 수 있어요" 표시.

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

- 결제 금액·플랜을 클라이언트 값으로 판단하지 마라. 이유: 플랜은 웹훅이 저장한 subscriptions.status로만 판단한다.
- `SUPABASE_SECRET_KEY`를 웹훅 외의 곳에서 쓰지 마라. 이유: CRITICAL 규칙.
- 환불·쿠폰·연간 요금제를 넣지 마라. 이유: MVP 제외 사항이다.
- 기존 테스트를 깨뜨리지 마라.
- 소스 파일(.ts/.tsx)을 Bash heredoc·echo로 쓰지 마라. 이유: TDD 가드를 우회한다. Write/Edit 도구를 써라.
- 실제 외부 API(Anthropic, Supabase, Polar)를 호출하지 마라. 이유: 키가 없고 테스트는 모킹이 원칙이다.
- 이 step 범위 밖의 파일·기능을 만들지 마라. 엣지케이스 처리를 추가하지 마라. 이유: MVP다.
