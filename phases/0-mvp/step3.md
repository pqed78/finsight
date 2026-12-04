# Step 3: claude-service

## 읽어야 할 파일

먼저 아래 파일들을 읽고 프로젝트의 아키텍처와 설계 의도를 파악하라:

- `/CLAUDE.md`
- `/docs/PRD.md`
- `/docs/ARCHITECTURE.md`
- `/docs/ADR.md`
- `/src/types/index.ts`
- `/src/lib/env.ts`
- `/src/lib/transactions.ts`

이전 step에서 만들어진 코드를 꼼꼼히 읽고, 설계 의도를 이해한 뒤 작업하라.

## 작업

Claude로 ① 컬럼 매핑 ② 가맹점 분류를 한다. Claude 호출은 이 파일에서만 한다. (UC-04)

테스트 먼저: `src/services/claude.test.ts` → 구현: `src/services/claude.ts`

```ts
export async function inferColumnMapping(headers: string[], sampleRows: Record<string, string>[]): Promise<ColumnMapping | null>;
  // sampleRows는 앞 5행만. 모든 값을 maskSensitive()로 가린 뒤 전송.
  // 응답 스키마(zod): { date: string | null, merchant: string | null, amount: string | null } — amount는 "지출(출금) 금액" 컬럼.
  // 하나라도 null이거나 headers에 없는 이름이면 null 반환.
export async function classifyMerchants(merchants: string[]): Promise<Record<string, Category>>;
  // 중복 제거 후 200개씩 순차 호출. 응답 스키마: { items: { merchant: string, category: z.enum(CATEGORIES) }[] }. 결과를 합쳐 반환.
```

호출 형태 (두 함수 공통, 클라이언트는 함수 안에서 `new Anthropic({ apiKey: requireEnv("ANTHROPIC_API_KEY") })`):
```ts
import Anthropic from "@anthropic-ai/sdk";
import { betaZodOutputFormat } from "@anthropic-ai/sdk/helpers/beta/zod";
const res = await client.beta.messages.parse({
  model: "claude-opus-5-5",
  max_tokens: 16000,
  betas: ["server-side-fallback-2026-07-01"],
  fallbacks: "default",
  output_config: { effort: "low", format: betaZodOutputFormat(Schema) },
  system: "...한국어 지시...",
  messages: [{ role: "user", content: "..." }],
});
// res.stop_reason === "refusal" 이거나 res.parsed_output == null 이면 Error를 던진다.
```
- 위 이름(`client.beta.messages.parse`, `betaZodOutputFormat`, `fallbacks`)이 설치된 SDK 타입과 다르면, 추측하지 말고 `node_modules/@anthropic-ai/sdk`의 타입 정의를 확인해 맞춰라.

테스트 (`vi.mock("@anthropic-ai/sdk")`로 `beta.messages.parse`를 가짜로 만든다):
- 요청에 `"claude-opus-5-5"`를 쓰고, 보낸 메시지에 `1234-5678-9012-3456`이 없다(마스킹됨).
- 응답의 이름이 headers에 없으면 null.
- 가맹점 450개(중복 포함) → 중복 제거 후 3번 호출, 결과가 합쳐진다.
- `stop_reason: "refusal"`이면 throw.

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

- `temperature`, `thinking: { type: "disabled" }`, `budget_tokens`, 강제 `tool_choice`, assistant prefill을 쓰지 마라. 이유: claude-opus-5-5에서 400 에러다.
- 금액을 Claude에 보내거나 Claude에게 계산을 시키지 마라. 이유: CRITICAL 규칙.
- 병렬 호출·재시도 로직을 직접 만들지 마라. 이유: SDK가 재시도하고, MVP는 순차로 충분하다.
- 기존 테스트를 깨뜨리지 마라.
- 소스 파일(.ts/.tsx)을 Bash heredoc·echo로 쓰지 마라. 이유: TDD 가드를 우회한다. Write/Edit 도구를 써라.
- 실제 외부 API(Anthropic, Supabase, Polar)를 호출하지 마라. 이유: 키가 없고 테스트는 모킹이 원칙이다.
- 이 step 범위 밖의 파일·기능을 만들지 마라. 엣지케이스 처리를 추가하지 마라. 이유: MVP다.
