# AGENTS.md

이 저장소에서 일하는 코딩 에이전트(Codex, Cursor 등)를 위한 지침이다. Claude Code는 같은 규칙을 `CLAUDE.md`에서 읽는다. 규칙을 바꿀 때는 두 파일을 함께 고친다.

## 프로젝트
FinSight: 카드명세서 CSV를 올리면 Claude API가 거래를 분류하고 지출 요약과 AI 인사이트를 만들어 주는 한국 개인용 SaaS 데모(MVP). 결제는 Polar 샌드박스.

현재 상태: 계획 문서만 있고 앱 코드는 없다(`package.json` 없음). 구현은 `docs/PRD.md`의 "구현 순서" 0단계(프로젝트 셋업)부터 시작한다.

## 먼저 읽을 문서
| 문서 | 내용 |
|---|---|
| `docs/PRD.md` | 기능, 요금제, 화면 흐름, 오류 문구, 입력 제한, 구현 순서 |
| `docs/ARCHITECTURE.md` | 디렉토리 구조, 데이터 흐름, 테이블, 환경변수 |
| `docs/ADR.md` | 기술 선택과 그 이유 |
| `docs/UI_GUIDE.md` | 색, 컴포넌트, 금지 스타일 |

## 기술 스택
- Next.js (App Router, `src/` 디렉토리), Node 24
- TypeScript strict mode
- Tailwind CSS
- Supabase (Google 로그인 / Postgres + RLS / Storage)
- Claude API: `@anthropic-ai/sdk`, 모델 `claude-opus-5-5`
- 결제: Polar 샌드박스
- 테스트: Vitest + React Testing Library
- 배포: Vercel

Anthropic SDK 사용법은 기억에 기대지 말고 공식 문서(https://platform.claude.com/docs)나 SDK 저장소(https://github.com/anthropics/anthropic-sdk-typescript)에서 확인한다. Opus 5.5는 assistant prefill과 강제 `tool_choice`를 400으로 거절하므로 JSON은 구조화 출력으로 받는다(ADR-005).

## 명령어
```bash
npm run dev      # 개발 서버
npm run build    # 프로덕션 빌드
npm run lint     # ESLint
npm run test     # 테스트
```
0단계 셋업이 끝나기 전에는 이 명령들이 동작하지 않는다.

## 반드시 지킬 규칙
- Claude 호출은 `src/services/claude.ts`에서만 한다. Anthropic API 키, Supabase 서버 키, Polar 비밀값은 서버 코드에서만 읽는다.
- Claude로 보내는 CSV 텍스트는 반드시 `maskSensitive()`(10자리 이상 숫자열 → `****`)를 거친다.
- Claude가 낸 총액은 반드시 `verifyTotal()`로 코드 합계와 비교한다. 다르면 1회 재요청하고, 그래도 다르면 `total_mismatch`를 저장하고 화면에 경고한다.
- 모든 Supabase 테이블에 RLS를 켜고 사용자는 자기 행만 읽는다. 서버 전용(service role) 키는 Polar 웹훅에서만 쓴다.
- Free/Pro 판정과 횟수 제한은 서버에서 `subscriptions`·`usage_log` 테이블로만 한다. Free 사용자에게는 AI 인사이트를 1개만 내려보낸다.
- 테스트에서 Supabase·Anthropic·Polar는 모킹한다. 실제 키 없이 `npm run lint && npm run build && npm run test`가 통과해야 한다.

## 개발 프로세스
- TDD: 구현 파일보다 테스트 파일을 먼저 만든다. 테스트는 같은 폴더의 `<이름>.test.ts(x)`나 `__tests__/`에 둔다. 설정·타입(`types/`)·스타일 파일과 Next.js 프레임워크 파일(`page.tsx`, `layout.tsx`, `loading.tsx`, `error.tsx`, `not-found.tsx`)은 예외다.
- 작업을 끝내기 전에 `npm run lint && npm run build && npm run test`를 실행해 통과시킨다.
- 커밋 메시지는 conventional commits 형식(`feat:`, `fix:`, `docs:`, `refactor:`)을 따른다.
- `.env*` 파일은 커밋하지 않는다(`.env.example`만 커밋). `.gitignore`에는 아직 없으니 0단계에서 추가한다.
- `rm -rf`, `git push --force`, `git reset --hard`, `DROP TABLE`은 사용자 승인 없이 실행하지 않는다.

Claude Code에서는 `.claude/settings.json`의 hook이 TDD(`scripts/hooks/tdd-guard.sh`)와 작업 종료 시 검사를 강제한다. 다른 에이전트에는 이 hook이 없으니 위 규칙을 직접 지킨다.

## Harness 단계 실행
`python3 scripts/execute.py <task>`는 `phases/<task>/step{N}.md`를 하나씩 `claude -p`로 실행하고 step마다 커밋한다. step 파일과 `index.json`의 형식은 `.claude/commands/harness.md`에 있다. step을 수행한 에이전트는 끝날 때 `phases/<task>/index.json`에서 그 step의 `status`를 바꾼다:
- 성공: `completed`와 한 줄 `summary`
- 3번 고쳐도 실패: `error`와 `error_message`
- 사용자 개입 필요(API 키, 외부 인증 등): `blocked`와 `blocked_reason`, 그리고 즉시 중단
