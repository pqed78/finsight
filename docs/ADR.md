# Architecture Decision Records

## 철학
MVP 속도와 단순함이 최우선이다. 정상 흐름만 동작하면 된다. 단, 두 가지는 타협하지 않는다: 금액은 정확해야 하고(코드로 계산), 금융 데이터는 최소한만 밖으로 보낸다(마스킹·RLS).

---

### ADR-001: Next.js 16 App Router + Supabase
**결정**: Next.js 16(App Router) 하나로 화면과 API를 만들고, 로그인·DB·파일 저장은 Supabase 하나로 해결한다. 배포는 Vercel.
**이유**: 서비스 하나로 Google 로그인, Postgres, Storage, RLS를 모두 얻는다. 가입·연동할 외부 서비스 수가 가장 적다.
**트레이드오프**: Supabase에 종속된다. 무료 플랜은 오래 안 쓰면 일시 정지되므로 시연 전에 깨워야 한다.

### ADR-002: Claude는 해석·분류만, 계산은 코드로
**결정**: Claude(`claude-opus-5-5`)는 ① 컬럼 매핑 추론 ② 가맹점 카테고리 분류만 한다. structured outputs(`client.beta.messages.parse` + `betaZodOutputFormat`)로 받고, `effort: "low"`, 서버 측 `fallbacks: "default"`를 쓴다. 합계·추이는 `lib/analytics.ts`가 계산한다.
**이유**: LLM이 더한 금액은 틀릴 수 있다. 가맹점명은 중복을 제거해 보내면 토큰이 크게 준다.
**트레이드오프**: 분류가 틀려도 MVP에서는 사용자가 고칠 수 없다.

### ADR-003: 마스킹 후 전송, 금액은 보내지 않음
**결정**: 컬럼 매핑에는 헤더와 `maskSensitive()`를 거친 5행만, 분류에는 가맹점 이름만 보낸다. 마스킹 규칙은 "숫자와 하이픈으로 된 10자리 이상 연속 숫자 → `****`" 하나다.
**이유**: 카드·계좌번호 노출을 최소화하면서 구현은 정규식 하나로 끝난다.
**트레이드오프**: 가맹점명에 포함된 개인정보까지는 걸러내지 못한다.

### ADR-004: Polar 샌드박스 구독
**결정**: Polar(`@polar-sh/nextjs`의 Checkout·CustomerPortal·Webhooks, `environment: "sandbox"`)로 Free/Pro 월 구독을 만든다. 플랜은 웹훅이 저장한 `subscriptions.status`로만 판단한다.
**이유**: 구독·고객 포털·웹훅 서명 검증이 헬퍼로 제공되고, 샌드박스는 사업자 등록 없이 쓸 수 있다.
**트레이드오프**: 실결제는 하지 않는다. 웹훅이 늦으면 결제 직후 잠시 Free로 보인다(안내 문구로 대체).

### ADR-005: 원본 CSV와 결과 모두 저장
**결정**: 원본은 Storage 비공개 버킷(`{user_id}/{analysis_id}.csv`)에, 결과는 Postgres에 저장한다. 성공한 분석만 저장한다.
**이유**: 사용자가 결정했다. 재분석 등 나중 기능의 여지를 남긴다.
**트레이드오프**: 민감한 원본을 보관하는 부담이 있다. RLS·Storage 정책으로 본인만 접근하게 한다.
