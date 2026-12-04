# Step 9: landing-page

## 읽어야 할 파일

먼저 아래 파일들을 읽고 프로젝트의 아키텍처와 설계 의도를 파악하라:

- `/CLAUDE.md`
- `/docs/PRD.md`
- `/docs/ARCHITECTURE.md`
- `/docs/ADR.md`
- `/docs/UI_GUIDE.md`

이전 step에서 만들어진 코드를 꼼꼼히 읽고, 설계 의도를 이해한 뒤 작업하라.

## 작업

랜딩 페이지를 만든다. Supabase를 호출하지 않는 정적 페이지다. (UC-01)

테스트 먼저 `src/app/page.test.tsx` → `src/app/page.tsx` (step 0 임시 내용 교체). 컴포넌트를 따로 만들지 말고 이 파일 안에 작성한다.
- 상단 바: "가계부 분석기", 오른쪽 [로그인] → `/login`
- 히어로(좌측 정렬): 제목 "카드명세서 CSV 하나로 내 지출을 한눈에", 설명 "계좌 연동 없이, 카드번호는 가려서 분석해요", [무료로 시작하기] → `/login`
- 사용법 3단계: ① 카드사에서 CSV 내려받기 ② 올리기 ③ 카테고리별·월별 지출 확인
- 안심 문구: 계좌 연동 없음 / 카드·계좌번호는 가린 뒤 분석 / 금액 계산은 AI가 아니라 코드로
- 가격: Free(월 1회 분석) / Pro(₩4,900/월, 무제한) 카드, 각각 [시작하기] → `/login`
- 하단: "데모 서비스입니다. 결제는 테스트 모드로 동작해요."
테스트: 렌더 후 `/login` 링크가 있고, "₩4,900"과 "계좌 연동 없이"가 보인다.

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

- 그라데이션, blur, 글로우, 보라색, "Powered by AI" 배지를 쓰지 마라. 이유: UI_GUIDE 금지 목록.
- 이 페이지에서 Supabase·외부 API를 호출하지 마라. 이유: 정적 페이지로 둔다.
- 기존 테스트를 깨뜨리지 마라.
- 소스 파일(.ts/.tsx)을 Bash heredoc·echo로 쓰지 마라. 이유: TDD 가드를 우회한다. Write/Edit 도구를 써라.
- 실제 외부 API(Anthropic, Supabase, Polar)를 호출하지 마라. 이유: 키가 없고 테스트는 모킹이 원칙이다.
- 이 step 범위 밖의 파일·기능을 만들지 마라. 엣지케이스 처리를 추가하지 마라. 이유: MVP다.
