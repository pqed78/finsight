# UI 디자인 가이드

## 디자인 원칙
1. 도구처럼 보여야 한다. 마케팅 장식보다 숫자와 표가 먼저 눈에 들어와야 한다.
2. 그린은 행동(주 버튼, Pro, 차트)에만 쓴다. 나머지는 무채색이다.
3. 상태를 글로 말한다. 로딩·빈 화면·에러는 아이콘이나 애니메이션 대신 짧은 한국어 문장으로 보여준다 (문구는 PRD 에러 문구 표).

## AI 슬롭 안티패턴 — 하지 마라
| 금지 사항 | 이유 |
|-----------|------|
| backdrop-filter: blur() | glass morphism은 AI 템플릿의 가장 흔한 징후 |
| gradient-text (배경 그라데이션 텍스트) | AI가 만든 SaaS 랜딩의 1번 특징 |
| "Powered by AI" 배지 | 기능이 아니라 장식. 사용자에게 가치 없음 |
| box-shadow 글로우 애니메이션 | 네온 글로우 = AI 슬롭 |
| 보라/인디고 브랜드 색상 | "AI = 보라색" 클리셰 |
| 모든 카드에 동일한 rounded-2xl | 균일한 둥근 모서리는 템플릿 느낌 |
| 배경 gradient orb (blur-3xl 원형) | 모든 AI 랜딩 페이지에 있는 장식 |
| 파이·도넛 차트 | 카테고리 비교가 어렵다. 가로 막대를 쓴다 |

## 색상
### 배경
| 용도 | 값 |
|------|------|
| 페이지 | `bg-neutral-50` (#fafafa) |
| 카드 | `bg-white` + `border-neutral-200` |

### 텍스트
| 용도 | 값 |
|------|------|
| 주 텍스트·금액 | `text-neutral-900` |
| 본문 | `text-neutral-700` |
| 보조 | `text-neutral-500` |
| 비활성 | `text-neutral-400` |

### 포인트·시맨틱
| 용도 | 값 |
|------|------|
| 포인트(주 버튼, 차트, Pro) | `green-600` (#16a34a), hover `green-700` |
| 포인트 옅은 배경 | `green-50` |
| 에러 | `text-red-600` |
| 중립 | `neutral-400` |

차트는 그린 단색(`#16a34a`)만 쓴다. 카테고리 합계는 가로 막대(금액 내림차순), 월별 추이는 세로 막대.

## 컴포넌트
### 카드
```
rounded-lg border border-neutral-200 bg-white p-6
```

### 버튼
```
Primary:   rounded-md bg-green-600 px-4 py-2 text-sm font-medium text-white hover:bg-green-700 disabled:opacity-50
Secondary: rounded-md border border-neutral-300 bg-white px-4 py-2 text-sm text-neutral-800 hover:bg-neutral-50
Text:      text-sm text-neutral-500 hover:text-neutral-800
```

### 입력 필드 (파일 선택)
```
block w-full rounded-md border border-neutral-300 bg-white px-3 py-2 text-sm
```

### 플랜 배지
```
Free: rounded px-2 py-0.5 text-xs font-medium bg-neutral-100 text-neutral-700
Pro:  rounded px-2 py-0.5 text-xs font-medium bg-green-50 text-green-700
```

### 표
```
w-full text-sm, 헤더 text-neutral-500 font-medium, 행 border-t border-neutral-100, 금액 열 text-right tabular-nums
```

## 레이아웃
- 전체 너비: `max-w-5xl mx-auto px-6`
- 정렬: 좌측 정렬 기본. 랜딩 히어로도 좌측 정렬
- 간격: 카드 내부 `space-y-4`, 섹션 간 `space-y-8`
- 상단 바: 왼쪽 서비스명 "가계부 분석기", 오른쪽 플랜 배지·버튼

## 타이포그래피
글꼴은 시스템 기본(`font-sans`). 웹폰트를 불러오지 않는다.

| 용도 | 스타일 |
|------|--------|
| 페이지 제목 | `text-2xl font-semibold text-neutral-900` |
| 카드 제목 | `text-sm font-medium text-neutral-500` |
| 핵심 숫자(총 지출) | `text-3xl font-semibold tabular-nums text-neutral-900` |
| 본문 | `text-sm text-neutral-700 leading-relaxed` |

금액 표기: `Intl.NumberFormat("ko-KR")` + "원" (예: `12,500원`).

## 애니메이션
- `transition-colors` (hover)만 허용
- 그 외 모든 애니메이션 금지 (로딩 스피너 포함. 로딩은 문구로 표시)

## 아이콘
- 쓰지 않는다. 꼭 필요하면 SVG 인라인, `strokeWidth 1.5`
- 아이콘을 둥근 배경 박스로 감싸지 않는다
