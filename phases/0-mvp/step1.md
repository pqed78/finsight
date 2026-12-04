# Step 1: csv-parsing

## 읽어야 할 파일

먼저 아래 파일들을 읽고 프로젝트의 아키텍처와 설계 의도를 파악하라:

- `/CLAUDE.md`
- `/docs/PRD.md`
- `/docs/ARCHITECTURE.md`
- `/docs/ADR.md`
- `/src/types/index.ts`
- `/public/sample-card-statement.csv (CP949 인코딩)`

이전 step에서 만들어진 코드를 꼼꼼히 읽고, 설계 의도를 이해한 뒤 작업하라.

## 작업

업로드된 CSV 바이트를 문자열로 디코딩하고 행으로 파싱한다. (UC-04)

테스트 먼저: `src/lib/csv.test.ts` → 구현: `src/lib/csv.ts`

```ts
export const MAX_ROWS = 3000;
export class CsvError extends Error { constructor(public code: "EMPTY" | "TOO_MANY_ROWS") }
export function decodeCsv(bytes: Uint8Array): string;
  // new TextDecoder("utf-8", { fatal: true })로 시도 → 실패하면 iconv-lite의 "cp949"로 디코딩. 앞의 BOM 제거.
export function parseCsv(text: string): { headers: string[]; rows: Record<string, string>[] };
  // papaparse, header: true, skipEmptyLines: true. 헤더나 행이 없으면 CsvError("EMPTY"), 3,000행 초과면 CsvError("TOO_MANY_ROWS")
```

테스트 (샘플은 `fs.readFileSync(path.join(process.cwd(), "public/sample-card-statement.csv"))`로 읽는다):
- 샘플(CP949) 디코딩 결과에 `이용가맹점`이 들어 있다.
- `new TextEncoder().encode("날짜,금액\n2026-09-01,1000")`(UTF-8)도 같은 문자열로 디코딩된다.
- 샘플 파싱: 헤더 7개(`이용일자,이용시간,카드번호,이용가맹점,이용금액,할부,승인번호`), 행 60개, 첫 행 `이용금액`은 `"12,000"` 문자열.
- 빈 문자열 → `CsvError` code `EMPTY`. 3,001행 → `TOO_MANY_ROWS`.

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

- 헤더 위 요약 줄 탐지, 구분자 추측, 엑셀 지원을 넣지 마라. 이유: MVP 제외 사항이다.
- 기존 테스트를 깨뜨리지 마라.
- 소스 파일(.ts/.tsx)을 Bash heredoc·echo로 쓰지 마라. 이유: TDD 가드를 우회한다. Write/Edit 도구를 써라.
- 실제 외부 API(Anthropic, Supabase, Polar)를 호출하지 마라. 이유: 키가 없고 테스트는 모킹이 원칙이다.
- 이 step 범위 밖의 파일·기능을 만들지 마라. 엣지케이스 처리를 추가하지 마라. 이유: MVP다.
