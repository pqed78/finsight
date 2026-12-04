# Step 11: deploy

## 읽어야 할 파일

먼저 아래 파일들을 읽고 프로젝트의 아키텍처와 설계 의도를 파악하라:

- `/CLAUDE.md`
- `/docs/PRD.md`
- `/docs/ARCHITECTURE.md`
- `/docs/ADR.md`
- `/supabase/migrations/0001_init.sql`
- `/.env.example`

이전 step에서 만들어진 코드를 꼼꼼히 읽고, 설계 의도를 이해한 뒤 작업하라.

## 작업

배포 가이드를 쓰고, 사용자가 외부 서비스를 설정하도록 넘긴다.

1. `README.md` 작성:
   - 소개(한 문단), 로컬 실행(`npm install` → `.env.example`을 `.env.local`로 복사해 값 채우기 → `npm run dev`)
   - **수동 설정** (번호 목록, 각 항목에 어느 화면에서 무엇을 복사해 어느 환경변수에 넣는지 적는다):
     1. Supabase: 프로젝트 생성 → SQL Editor에서 `supabase/migrations/0001_init.sql` 실행 → URL·publishable key·secret key
     2. Google OAuth: Google Cloud Console에서 OAuth 클라이언트 생성(승인된 리디렉션 URI `https://<project-ref>.supabase.co/auth/v1/callback`) → Supabase Auth > Providers > Google에 Client ID·Secret 입력 → Supabase Auth URL 설정에 사이트 URL과 `https://<배포도메인>/auth/callback` 추가
     3. Polar 샌드박스(sandbox.polar.sh): 조직 생성 → Pro 월 구독 상품(₩4,900) → 상품 ID, Access Token → 웹훅 엔드포인트 `https://<배포도메인>/api/webhooks/polar`(subscription 이벤트) → 웹훅 시크릿
     4. Anthropic API 키
     5. Vercel: 저장소 연결 → Node.js 24 → 환경변수 8개 입력 → 배포
   - 배포 후 확인 체크리스트: `docs/PRD.md` 유스케이스 UC-01~UC-13 순서
2. `phases/0-mvp/index.json`의 이 step 항목에 `deploy_url` 필드가 **없으면**: AC의 빌드·테스트만 확인한 뒤 `"status": "blocked"`, `"blocked_reason": "README의 수동 설정 1~5를 완료하고, 이 step에 \"deploy_url\": \"https://...\"를 추가한 뒤 status를 pending으로 바꿔 다시 실행하세요"`로 기록하고 즉시 중단한다.
3. `deploy_url`이 **있으면**: 아래 AC의 curl 검증까지 통과하면 completed.

## Acceptance Criteria

```bash
npm run lint && npm run build && npm run test
```
```bash
# deploy_url이 있을 때만
URL=$(python3 -c "import json;print(next(s['deploy_url'] for s in json.load(open('phases/0-mvp/index.json'))['steps'] if s['step']==11))")
test "$(curl -s -o /dev/null -w '%{http_code}' "$URL/")" = "200"
test "$(curl -s -o /dev/null -w '%{http_code}' "$URL/login")" = "200"
curl -s -o /dev/null -w '%{redirect_url}' "$URL/dashboard" | grep -q "/login"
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

- Vercel·Supabase·Polar 설정을 CLI로 대신 하려 하지 마라. 이유: 사용자 계정 인증이 필요하다.
- `.env.local`이나 키 값을 커밋하거나 README에 적지 마라. 이유: 비밀값 유출.
- 기존 테스트를 깨뜨리지 마라.
- 소스 파일(.ts/.tsx)을 Bash heredoc·echo로 쓰지 마라. 이유: TDD 가드를 우회한다. Write/Edit 도구를 써라.
- 실제 외부 API(Anthropic, Supabase, Polar)를 호출하지 마라. 이유: 키가 없고 테스트는 모킹이 원칙이다.
- 이 step 범위 밖의 파일·기능을 만들지 마라. 엣지케이스 처리를 추가하지 마라. 이유: MVP다.
