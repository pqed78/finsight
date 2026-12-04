# Step 6: analysis-api

## 읽어야 할 파일

먼저 아래 파일들을 읽고 프로젝트의 아키텍처와 설계 의도를 파악하라:

- `/CLAUDE.md`
- `/docs/PRD.md`
- `/docs/ARCHITECTURE.md`
- `/docs/ADR.md`
- `/src/lib/csv.ts`
- `/src/lib/transactions.ts`
- `/src/lib/analytics.ts`
- `/src/services/claude.ts`
- `/src/lib/supabase/server.ts`
- `/supabase/migrations/0001_init.sql`

이전 step에서 만들어진 코드를 꼼꼼히 읽고, 설계 의도를 이해한 뒤 작업하라.

## 작업

업로드 분석 파이프라인과 API를 만든다. 순서·상태 코드·문구는 `docs/ARCHITECTURE.md` 데이터 흐름과 `docs/PRD.md` 에러 문구 표를 그대로 따른다. (UC-04, UC-07, UC-09)

### A. 테스트 먼저 `src/lib/plan.test.ts` → `src/lib/plan.ts`
```ts
export const FREE_MONTHLY_LIMIT = 1;
export async function getPlan(supabase: SupabaseClient, userId: string): Promise<Plan>;      // subscriptions.status === "active" → "pro"
export async function countAnalysesThisMonth(supabase: SupabaseClient, userId: string): Promise<number>; // 이번 달 1일 0시(서버 시간) 이후 analyses 수
```

### B. 테스트 먼저 `src/services/analysis.test.ts` → `src/services/analysis.ts`
```ts
export class AnalysisError extends Error { constructor(public code: "EMPTY" | "TOO_MANY_ROWS" | "UNMAPPABLE") }
export async function runAnalysis(bytes: Uint8Array): Promise<{ transactions: Transaction[]; summary: AnalysisSummary }>;
  // decodeCsv → parseCsv(CsvError를 같은 code의 AnalysisError로) → inferColumnMapping(headers, rows 앞 5개) (null → UNMAPPABLE)
  // → toTransactions (0건 → UNMAPPABLE) → classifyMerchants(가맹점명) → category 붙이기(없으면 "기타") → summarize
```
테스트: `@/services/claude`를 모킹하고 샘플 CSV로 실행 → summary.totalAmount 1,234,300, 모든 거래에 category 존재. 매핑 null → `UNMAPPABLE`.

### C. 테스트 먼저 `src/app/api/analyses/route.test.ts` → `src/app/api/analyses/route.ts`
- `export const maxDuration = 300;` `export async function POST(request: Request)`
- 흐름: `getClaims` 없음 → 401 / Free이고 이번 달 1건 이상 → 403 `{ error: "이번 달 무료 분석을 다 썼어요", code: "QUOTA" }` / FormData `file` 없음 → 400 / `runAnalysis` → id = `crypto.randomUUID()` → Storage `statements`에 `${userId}/${id}.csv` 업로드 → `analyses` insert(요약 컬럼) → `transactions` 일괄 insert → 201 `{ id }`
- 에러 매핑: EMPTY → 400 "CSV 파일을 올려 주세요", TOO_MANY_ROWS → 400 "3,000행 이하 파일만 분석할 수 있어요", UNMAPPABLE → 422 "이 파일 형식은 아직 분석할 수 없어요", 그 밖의 모든 에러 → 502 "잠시 후 다시 시도해 주세요". 응답 본문은 `{ error: string, code?: string }`.
- 테스트: `@/lib/supabase/server`, `@/lib/plan`, `@/services/analysis`를 모킹. 사용하는 메서드만 가진 작은 가짜 supabase 객체를 쓴다. 401·403·400·201 케이스.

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

- 실패한 분석을 DB에 저장하지 마라. 이유: 성공한 분석만 무료 횟수에 센다.
- 동시 업로드 잠금, 중복 업로드 방지, 롤백 로직을 넣지 마라. 이유: MVP 제외 사항이다.
- 기존 테스트를 깨뜨리지 마라.
- 소스 파일(.ts/.tsx)을 Bash heredoc·echo로 쓰지 마라. 이유: TDD 가드를 우회한다. Write/Edit 도구를 써라.
- 실제 외부 API(Anthropic, Supabase, Polar)를 호출하지 마라. 이유: 키가 없고 테스트는 모킹이 원칙이다.
- 이 step 범위 밖의 파일·기능을 만들지 마라. 엣지케이스 처리를 추가하지 마라. 이유: MVP다.
