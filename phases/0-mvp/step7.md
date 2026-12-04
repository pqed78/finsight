# Step 7: dashboard

## 읽어야 할 파일

먼저 아래 파일들을 읽고 프로젝트의 아키텍처와 설계 의도를 파악하라:

- `/CLAUDE.md`
- `/docs/PRD.md`
- `/docs/ARCHITECTURE.md`
- `/docs/ADR.md`
- `/docs/UI_GUIDE.md`
- `/src/lib/plan.ts`
- `/src/app/api/analyses/route.ts`
- `/src/app/dashboard/page.tsx`

이전 step에서 만들어진 코드를 꼼꼼히 읽고, 설계 의도를 이해한 뒤 작업하라.

## 작업

대시보드 화면을 만든다. 스타일은 `docs/UI_GUIDE.md`를 따른다. (UC-03, UC-04, UC-06)

컴포넌트 (각각 테스트 먼저, `src/components/X.test.tsx` → `X.tsx`):
- `src/lib/format.test.ts` → `src/lib/format.ts`: `formatKRW(n) → "12,500원"`, `formatDate(iso) → "2026.09.01"`
- `PlanBadge({ plan })`: Free/Pro 배지
- `UploadForm` (client): `.csv` 파일 선택 + [분석하기]. 제출 중에는 버튼 비활성 + "분석 중이에요. 최대 1분 걸려요". `fetch("/api/analyses", { method: "POST", body: FormData })` → 201이면 `router.push(`/dashboard/analyses/${id}`)`, 실패면 응답의 `error` 문구를 `text-red-600`으로 표시. `code === "QUOTA"`면 문구 옆에 `<a href="/api/checkout">Pro 업그레이드</a>`(Primary 버튼 스타일, 라우트는 step 10에서 생김).
- `AnalysisList({ analyses })`: 파일명·분석일·총 지출, 각 행은 `/dashboard/analyses/[id]` 링크
- `EmptyState`: "카드사 홈페이지나 앱의 이용내역 조회에서 CSV로 내려받아 올려 주세요" + `<a href="/sample-card-statement.csv" download>샘플 CSV 받기</a>`

`src/app/dashboard/page.tsx` (Server Component, step 5 임시 내용 교체):
- 상단 바: "가계부 분석기", `PlanBadge`, 로그아웃 폼(`POST /auth/signout`)
- `getClaims`(없으면 `redirect("/login")`), `getPlan`, 본인 analyses 목록(`id, file_name, created_at, total_amount`, 최신순)
- 본문: `UploadForm` + (목록이 비면 `EmptyState`, 아니면 `AnalysisList`)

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

- 업그레이드·구독 관리 버튼(상단 바)과 결제 라우트를 만들지 마라. 이유: step 10의 범위다.
- 스피너·애니메이션을 넣지 마라. 이유: UI_GUIDE는 로딩을 문구로 표시한다.
- 기존 테스트를 깨뜨리지 마라.
- 소스 파일(.ts/.tsx)을 Bash heredoc·echo로 쓰지 마라. 이유: TDD 가드를 우회한다. Write/Edit 도구를 써라.
- 실제 외부 API(Anthropic, Supabase, Polar)를 호출하지 마라. 이유: 키가 없고 테스트는 모킹이 원칙이다.
- 이 step 범위 밖의 파일·기능을 만들지 마라. 엣지케이스 처리를 추가하지 마라. 이유: MVP다.
