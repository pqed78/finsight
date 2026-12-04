# Step 4: supabase-setup

## 읽어야 할 파일

먼저 아래 파일들을 읽고 프로젝트의 아키텍처와 설계 의도를 파악하라:

- `/CLAUDE.md`
- `/docs/PRD.md`
- `/docs/ARCHITECTURE.md`
- `/docs/ADR.md`
- `/src/lib/env.ts`

이전 step에서 만들어진 코드를 꼼꼼히 읽고, 설계 의도를 이해한 뒤 작업하라.

## 작업

DB 스키마 SQL과 Supabase 클라이언트 팩토리를 만든다. migration 적용은 사용자가 마지막 step에서 한다.

### A. `supabase/migrations/0001_init.sql`
- `docs/ARCHITECTURE.md` 데이터 모델 표 그대로 `analyses`, `transactions`, `subscriptions`를 만든다. `user_id`는 `auth.users(id)` 참조. `analyses(user_id, created_at)` 인덱스.
- 세 테이블 모두 `enable row level security`.
  - analyses·transactions: 본인(`user_id = auth.uid()`) select·insert 정책
  - subscriptions: 본인 select 정책만 (쓰기는 웹훅의 secret key가 RLS를 우회)
- Storage: `insert into storage.buckets (id, name, public) values ('statements', 'statements', false)`, `storage.objects`에 bucket `statements`이고 `(storage.foldername(name))[1] = auth.uid()::text`일 때 insert·select 허용.

### B. 클라이언트 (각각 테스트 먼저)
- `src/lib/supabase/server.test.ts` → `server.ts`: `export async function createClient()` — `@supabase/ssr`의 `createServerClient`, `await cookies()`의 `getAll`/`setAll`(Server Component에서 set 실패는 try/catch로 무시하는 Supabase 공식 패턴)
- `src/lib/supabase/client.test.ts` → `client.ts`: `export function createClient()` — `createBrowserClient`
- `src/lib/supabase/admin.test.ts` → `admin.ts`: `export function createAdminClient()` — `@supabase/supabase-js`의 `createClient(url, SUPABASE_SECRET_KEY, { auth: { persistSession: false } })`
- URL·키는 `requireEnv`로 읽는다. 테스트는 `@supabase/ssr`, `@supabase/supabase-js`, `next/headers`를 모킹해 올바른 인자로 호출되는지 확인한다.

## Acceptance Criteria

```bash
npm run lint && npm run build && npm run test
```
```bash
test $(grep -ci "enable row level security" supabase/migrations/0001_init.sql) -ge 3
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

- `getSession()`을 서버에서 쓰지 마라. 이유: 검증되지 않은 세션이다. 보호에는 `getClaims()`를 쓴다(다음 step).
- SQL에 profiles 테이블·트리거·함수를 추가하지 마라. 이유: MVP에서 필요 없다.
- 기존 테스트를 깨뜨리지 마라.
- 소스 파일(.ts/.tsx)을 Bash heredoc·echo로 쓰지 마라. 이유: TDD 가드를 우회한다. Write/Edit 도구를 써라.
- 실제 외부 API(Anthropic, Supabase, Polar)를 호출하지 마라. 이유: 키가 없고 테스트는 모킹이 원칙이다.
- 이 step 범위 밖의 파일·기능을 만들지 마라. 엣지케이스 처리를 추가하지 마라. 이유: MVP다.
