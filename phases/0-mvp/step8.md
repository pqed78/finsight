# Step 8: analysis-detail

## 읽어야 할 파일

먼저 아래 파일들을 읽고 프로젝트의 아키텍처와 설계 의도를 파악하라:

- `/CLAUDE.md`
- `/docs/PRD.md`
- `/docs/ARCHITECTURE.md`
- `/docs/ADR.md`
- `/docs/UI_GUIDE.md`
- `/src/lib/format.ts`
- `/src/app/dashboard/page.tsx`

이전 step에서 만들어진 코드를 꼼꼼히 읽고, 설계 의도를 이해한 뒤 작업하라.

## 작업

분석 결과 화면을 만든다. (UC-05, UC-06, UC-13)

컴포넌트 (각각 테스트 먼저):
- `SummaryCards({ totalAmount, periodStart, periodEnd, rowCount })`: 총 지출(핵심 숫자 스타일), 기간, 거래 수
- `CategoryChart({ totals })` (client, recharts): 가로 막대, 금액 내림차순, 색 `#16a34a` 단색
- `MonthlyChart({ totals })` (client, recharts): 월별 세로 막대, `#16a34a`
- `TransactionTable({ transactions })`: 날짜·가맹점·카테고리·금액(오른쪽 정렬, `formatKRW`)
- 차트 테스트는 jsdom에서 크기가 0이므로 제목 렌더링과 정렬된 데이터(내림차순)만 확인한다. 정렬은 컴포넌트 안의 작은 순수 함수로 두고 그것을 테스트한다.

`src/app/dashboard/analyses/[id]/page.tsx` (Server Component):
- `params`는 Promise다(`const { id } = await params`).
- `analyses`를 id로 조회(RLS 때문에 남의 것은 안 나옴) → 없으면 `notFound()`.
- `transactions`를 `analysis_id`로 조회(날짜순).
- 구성: [← 대시보드] 링크, 파일명, `SummaryCards`, `CategoryChart`, `MonthlyChart`, `TransactionTable`.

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

- 파이·도넛 차트, 여러 색 팔레트를 쓰지 마라. 이유: UI_GUIDE 규칙.
- 카테고리 수정·삭제·내보내기 기능을 넣지 마라. 이유: MVP 제외 사항이다.
- 기존 테스트를 깨뜨리지 마라.
- 소스 파일(.ts/.tsx)을 Bash heredoc·echo로 쓰지 마라. 이유: TDD 가드를 우회한다. Write/Edit 도구를 써라.
- 실제 외부 API(Anthropic, Supabase, Polar)를 호출하지 마라. 이유: 키가 없고 테스트는 모킹이 원칙이다.
- 이 step 범위 밖의 파일·기능을 만들지 마라. 엣지케이스 처리를 추가하지 마라. 이유: MVP다.
