# 아키텍처

## 디렉토리 구조
```
src/
├── app/                              # 페이지 + API 라우트
│   ├── page.tsx                      # 랜딩
│   ├── auth/callback/route.ts        # Google OAuth 콜백
│   ├── dashboard/page.tsx            # 업로드 → 열 확인 → 분석 중, 과거 분석 목록
│   ├── dashboard/analyses/[id]/page.tsx  # 분석 결과
│   └── api/
│       ├── columns/route.ts          # POST: CSV → 열 인식 결과 + 미리보기
│       ├── analyses/route.ts         # POST: CSV + 확인된 열 → 분석·저장 (maxDuration 300)
│       ├── analyses/[id]/route.ts    # DELETE: 분석 삭제
│       ├── checkout/route.ts         # Polar 체크아웃
│       ├── portal/route.ts           # Polar 고객 포털
│       └── webhooks/polar/route.ts   # Polar 웹훅 → subscriptions
├── components/                       # UI 컴포넌트 (결과 화면 컴포넌트는 랜딩 데모와 공유)
├── types/                            # TypeScript 타입 정의
├── lib/
│   ├── csv.ts                        # 인코딩 감지, 파싱, 1,000행/1MB 제한
│   ├── mask.ts                       # maskSensitive()
│   ├── verify.ts                     # verifyTotal()
│   ├── plan.ts                       # Free/Pro 판정, 이번 달 남은 횟수
│   ├── sample-data.ts                # 랜딩 데모용 고정 샘플 결과
│   └── supabase/                     # 브라우저·서버 클라이언트
└── services/
    ├── claude.ts                     # 유일한 Claude 호출 지점
    └── polar.ts                      # Polar SDK 래퍼
public/sample-statement.csv           # 샘플 CSV (가짜 데이터, UTF-8)
```

## 패턴
- Server Components가 기본이다. 업로드·열 확인·분석 중처럼 인터랙션이 필요한 곳만 Client Component로 만든다.
- 외부 서비스(Anthropic, Supabase, Polar)는 `services/`와 `lib/supabase/`로만 접근하고, 테스트에서는 이 경계를 모킹한다.
- 비밀값은 서버 코드에서만 읽는다. 클라이언트에는 Supabase URL과 공개 키만 노출한다.
- 결과 화면 컴포넌트는 데이터만 받아 그리는 순수 컴포넌트로 만들어, 랜딩 데모에서 `sample-data.ts`로 재사용한다.

## 데이터 흐름
```
[열 인식]
CSV 선택 → POST /api/columns (파일)
  → csv.ts 파싱·제한 검사 → mask.ts → claude.ts 열 인식(헤더 + 앞 5행)
  → { 제안된 열, 미리보기 5행 } → 사용자가 [맞아요] 또는 열 직접 선택

[분석]
POST /api/analyses (같은 파일 + 확인된 열)
  → plan.ts 남은 횟수 확인 (없으면 거절)
  → csv.ts 파싱 → 코드가 금액 열 합계 계산
  → mask.ts → claude.ts 분석(전체 행) → 구조화 출력
  → verify.ts 총액 비교 → 다르면 1회 재요청 → 그래도 다르면 total_mismatch
  → Storage에 원본 CSV 저장, DB에 analyses·transactions·usage_log 저장
  → { id } → /dashboard/analyses/[id]로 이동

[결과 조회]
Server Component → Supabase(RLS) → 요금제가 Free면 인사이트 1개만 렌더

[결제]
[Pro로 업그레이드] → /api/checkout → Polar 체크아웃 → Polar 웹훅 → subscriptions 갱신
```

파일은 서버에 임시로 두지 않고 두 번 보낸다(최대 1MB). 그래서 열 확인 단계에서 이탈해도 남는 데이터가 없다.

## 데이터 모델 (모든 테이블 RLS: 자기 `user_id` 행만)
| 테이블 | 주요 열 |
|---|---|
| `analyses` | id, user_id, file_name, storage_path, column_mapping(jsonb), total_by_code, total_by_claude, total_mismatch, result(jsonb: 카테고리 합계·비율, 가맹점 상위, 인사이트 3~5개), created_at |
| `transactions` | id, analysis_id(삭제 시 cascade), user_id, date, merchant, amount, category |
| `usage_log` | id, user_id, created_at — 성공한 분석마다 1행. 분석을 지워도 남는다 |
| `subscriptions` | user_id, polar_customer_id, polar_subscription_id, status, current_period_end — Polar 웹훅만 쓴다 |

Storage: 비공개 버킷 `statements`, 경로 `{user_id}/{analysis_id}.csv`.

## 환경변수
| 이름 | 쓰는 곳 |
|---|---|
| `ANTHROPIC_API_KEY` | `services/claude.ts` |
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` | 브라우저·서버 클라이언트 |
| `SUPABASE_SERVICE_ROLE_KEY` | Polar 웹훅에서만 |
| `POLAR_ACCESS_TOKEN`, `POLAR_WEBHOOK_SECRET`, `POLAR_PRODUCT_ID` | `services/polar.ts`, 웹훅 |

Supabase 키 이름은 콘솔이 제공하는 이름에 맞춰 조정한다. 값은 `.env.local`에 두고 커밋하지 않는다. `.env.example`에는 이름만 적는다.

## 상태 관리
- 서버 상태(분석 목록, 결과, 요금제)는 Server Components에서 Supabase로 읽는다.
- 업로드 단계(업로드 → 열 확인 → 분석 중)는 대시보드의 Client Component 안에서 `useState`로 관리한다.
- 전역 상태 라이브러리는 쓰지 않는다.
