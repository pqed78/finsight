# 아키텍처

## 디렉토리 구조
```
src/
├── app/
│   ├── page.tsx                     # 랜딩
│   ├── login/                       # Google 로그인
│   ├── auth/callback/route.ts       # OAuth 코드 교환
│   ├── auth/signout/route.ts        # 로그아웃
│   ├── dashboard/page.tsx           # 업로드 + 분석 목록
│   ├── dashboard/analyses/[id]/     # 분석 결과
│   └── api/
│       ├── analyses/route.ts        # POST 업로드·분석
│       ├── checkout/route.ts        # Polar 결제
│       ├── portal/route.ts          # Polar 고객 포털
│       └── webhooks/polar/route.ts  # Polar 웹훅
├── components/                      # UI 컴포넌트 (각각 테스트 파일 동반)
├── lib/
│   ├── env.ts                       # 환경변수 getter
│   ├── csv.ts                       # 디코딩 + 파싱
│   ├── transactions.ts              # 매핑 → Transaction[], 마스킹
│   ├── analytics.ts                 # 합계·추이 계산 (금액 계산은 여기서만)
│   ├── plan.ts                      # Free/Pro 판정
│   └── supabase/{server,client,admin}.ts
├── services/
│   ├── claude.ts                    # Claude 호출 (여기서만)
│   └── analysis.ts                  # 분석 파이프라인
├── types/index.ts                   # 공용 타입
└── proxy.ts                         # 세션 갱신 + 라우트 보호
supabase/migrations/                 # SQL
public/sample-card-statement.csv     # 샘플 (CP949, 다운로드·테스트 공용)
```
테스트는 대상 파일 옆에 `이름.test.ts(x)`로 둔다.

## 패턴
- Server Components가 기본이다. 업로드 폼·차트처럼 상호작용이 필요한 곳만 Client Component로 만든다.
- 데이터 조회는 Server Component에서 `lib/supabase/server.ts`로 한다 (RLS 적용). 쓰기는 Route Handler에서 한다.
- 외부 서비스 클라이언트는 함수 안에서 생성한다. 모듈 최상단에서 만들지 않는다 (키 없이 build 통과).

## 데이터 흐름
업로드 분석 (`POST /api/analyses`, `maxDuration = 300`):
```
FormData(file)
 → ① 로그인 확인 (getClaims)                      실패 401
 → ② 플랜·이번 달 분석 수 확인 (lib/plan.ts)        Free이고 1건 이상 403
 → ③ decodeCsv → parseCsv (lib/csv.ts)            CSV 아님·빈 파일 400, 3,000행 초과 400
 → ④ inferColumnMapping(헤더, 마스킹한 5행)          못 찾음 422
 → ⑤ toTransactions(지출만, 금액 빈 행 제외)
 → ⑥ classifyMerchants(중복 제거한 가맹점명, 200개씩)
 → ⑦ summarize(카테고리별·월별 합계)
 → ⑧ 원본 Storage 업로드 + analyses·transactions insert
 → 201 { id }                                     ④⑥⑧ 실패는 502
```
실패한 분석은 저장하지 않으므로 무료 횟수에 포함되지 않는다.

인증: `/login` → `signInWithOAuth({ provider: "google", redirectTo: /auth/callback })` → `exchangeCodeForSession` → `/dashboard`. `src/proxy.ts`가 세션을 갱신하고, 비로그인 `/dashboard*` → `/login`, 로그인 상태 `/login` → `/dashboard`로 보낸다.

결제: `/api/checkout`(Polar Checkout, 고객 ID = 세션의 user id) → Polar 결제 → `/dashboard?checkout=success`. Polar 웹훅 → `subscriptions` upsert(admin 클라이언트). `/api/portal` → Polar 고객 포털.

플랜 규칙: `subscriptions.status = 'active'`면 Pro, 그 외는 Free. Free는 이번 달(서버 시간 기준 달력 월) `analyses`가 1건 이상이면 업로드를 막는다.

## 데이터 모델 (Postgres)
| 테이블 | 컬럼 | RLS |
|---|---|---|
| `analyses` | `id uuid pk`, `user_id uuid`, `file_name`, `file_path`, `row_count int`, `total_amount bigint`, `period_start date`, `period_end date`, `category_totals jsonb`, `monthly_totals jsonb`, `created_at` | 본인 select·insert |
| `transactions` | `id bigint pk`, `analysis_id uuid fk(cascade)`, `user_id uuid`, `date date`, `merchant text`, `amount bigint`, `category text` | 본인 select·insert |
| `subscriptions` | `user_id uuid pk`, `polar_subscription_id text`, `status text`, `current_period_end timestamptz`, `updated_at` | 본인 select만 (쓰기는 웹훅 admin) |

Storage: 비공개 버킷 `statements`, 경로 `{user_id}/{analysis_id}.csv`, 첫 폴더가 `auth.uid()`인 경우만 insert·select 허용.

금액은 원 단위 양의 정수(`bigint`/`number`)로 다룬다.

## 환경변수
| 이름 | 쓰는 곳 |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Supabase 클라이언트 |
| `SUPABASE_SECRET_KEY` | admin 클라이언트 (웹훅만) |
| `ANTHROPIC_API_KEY` | `services/claude.ts` |
| `POLAR_ACCESS_TOKEN`, `POLAR_WEBHOOK_SECRET`, `POLAR_PRO_PRODUCT_ID` | 결제 라우트 |
| `NEXT_PUBLIC_SITE_URL` | OAuth·결제 복귀 URL |

## 상태 관리
- 서버 상태: Server Components에서 직접 조회. 변경 후에는 `router.push` 또는 `router.refresh()`.
- 클라이언트 상태: 업로드 폼의 로딩·에러만 `useState`. 전역 상태 라이브러리는 쓰지 않는다.
