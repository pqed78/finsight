# Step 2: transactions

## 읽어야 할 파일

먼저 아래 파일들을 읽고 프로젝트의 아키텍처와 설계 의도를 파악하라:

- `/CLAUDE.md`
- `/docs/PRD.md`
- `/docs/ARCHITECTURE.md`
- `/docs/ADR.md`
- `/src/types/index.ts`
- `/src/lib/csv.ts`

이전 step에서 만들어진 코드를 꼼꼼히 읽고, 설계 의도를 이해한 뒤 작업하라.

## 작업

파싱된 행을 지출 거래로 바꾸고(마스킹 포함), 합계를 코드로 계산한다. (UC-04)

### A. 테스트 먼저: `src/lib/transactions.test.ts` → 구현: `src/lib/transactions.ts`
```ts
export function maskSensitive(text: string): string;
  // 숫자와 하이픈·공백으로 이어진 문자열에서 숫자가 10개 이상이면 "****"로 바꾼다. 규칙은 이것 하나뿐이다.
export function parseAmount(raw: string | undefined): number | null; // "12,000" / "12000원" → 12000, 빈 값 → null
export function parseDate(raw: string | undefined): string | null;   // "2026.09.01" "2026-09-01" "2026/09/01" "20260901" (뒤에 시간 붙어도 됨) → "2026-09-01"
export function toTransactions(rows: Record<string, string>[], mapping: ColumnMapping): Transaction[];
  // 날짜·금액 변환 실패 행, 금액이 0 이하인 행은 버린다 (지출만). merchant는 trim.
```
테스트:
- `maskSensitive("1234-5678-9012-3456")` → `"****"`, `"110-123-456789"`(계좌) → `"****"`, `"56993738"`(8자리 승인번호)와 `"12,000"`은 그대로.
- 샘플 CSV(`decodeCsv`→`parseCsv`)를 매핑 `{ date: "이용일자", merchant: "이용가맹점", amount: "이용금액" }`으로 변환하면 거래 60건, 금액 합 1,234,300.

### B. 테스트 먼저: `src/lib/analytics.test.ts` → 구현: `src/lib/analytics.ts`
```ts
export function summarize(txs: Transaction[]): AnalysisSummary;
  // categoryTotals 키는 category ?? "기타". monthlyTotals 키는 "YYYY-MM", 오름차순. periodStart/End는 최소·최대 날짜.
```
테스트 (샘플 60건 기준): totalAmount 1,234,300 / monthlyTotals `{"2026-09": 462000, "2026-10": 399300, "2026-11": 373000}` / period `2026-09-01`~`2026-11-*` / category가 없으면 전부 "기타".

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

- 금액 계산을 `src/lib/analytics.ts` 밖에서 하지 마라. 이유: CRITICAL 규칙(금액은 여기서만).
- 수입·취소·환불 구분, 통화 변환을 넣지 마라. 이유: MVP 제외 사항이다.
- 기존 테스트를 깨뜨리지 마라.
- 소스 파일(.ts/.tsx)을 Bash heredoc·echo로 쓰지 마라. 이유: TDD 가드를 우회한다. Write/Edit 도구를 써라.
- 실제 외부 API(Anthropic, Supabase, Polar)를 호출하지 마라. 이유: 키가 없고 테스트는 모킹이 원칙이다.
- 이 step 범위 밖의 파일·기능을 만들지 마라. 엣지케이스 처리를 추가하지 마라. 이유: MVP다.
