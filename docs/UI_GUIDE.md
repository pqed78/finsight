# UI 디자인 가이드

## 디자인 원칙
1. 숫자가 주인공이다. 금액은 크고 분명하게, 꾸밈은 최소로.
2. 신뢰가 먼저다. 무엇을 저장하고 무엇을 Claude에 보내는지 항상 찾을 수 있게 한다.
3. 도구처럼 보여야 한다. 마케팅 페이지가 아니라 매달 쓰는 가계부 도구.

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
| 파이·도넛 차트 | 카테고리 비교는 가로 막대가 더 읽기 쉽다 |

## 색상
### 배경
| 용도 | 값 |
|------|------|
| 페이지 | #fafafa (bg-neutral-50) |
| 카드 | #ffffff (bg-white) |

### 텍스트
| 용도 | 값 |
|------|------|
| 주 텍스트 | text-neutral-900 |
| 본문 | text-neutral-700 |
| 보조 | text-neutral-500 |
| 비활성 | text-neutral-400 |

### 데이터/시맨틱 색상
| 용도 | 값 |
|------|------|
| 포인트·주요 버튼·차트 막대 | #15803d (green-700) |
| 오류 | #dc2626 (red-600) |
| 경고(총액 검산 불일치) | #d97706 (amber-600) |
| 중립·잠긴 인사이트 | #737373 (neutral-500) |

## 컴포넌트
### 카드
```
rounded-md bg-white border border-neutral-200 p-5
```

### 버튼
```
Primary: rounded-md bg-green-700 text-white px-4 py-2 hover:bg-green-800
Text:    text-neutral-500 hover:text-neutral-900
```

### 입력 필드
```
rounded-md bg-white border border-neutral-300 px-3 py-2
```

### 차트
- 카테고리별 가로 막대. 차트 라이브러리 없이 `div` 너비(%)로 그린다.
- 막대 옆에 금액과 비율을 숫자로 함께 쓴다.

### 잠긴 인사이트 (Free)
- 제목만 보이고 본문은 neutral-400 자리표시 줄로 대신한다. 흐림(blur) 효과는 쓰지 않는다.
- 목록 아래에 [Pro로 업그레이드] 버튼 하나.

## 레이아웃
- 전체 너비: max-w-5xl
- 정렬: 좌측 정렬 기본. 랜딩 히어로도 좌측 정렬.
- 간격: 카드 사이 gap-4, 섹션 사이 space-y-10

## 타이포그래피
- 글꼴: 시스템 글꼴 스택(웹폰트 없음)
- 금액: `tabular-nums`, `Intl.NumberFormat('ko-KR')`로 천 단위 구분, 앞에 ₩

| 용도 | 스타일 |
|------|--------|
| 페이지 제목 | text-3xl font-semibold text-neutral-900 |
| 카드 제목 | text-sm font-medium text-neutral-500 |
| 본문 | text-sm text-neutral-700 leading-relaxed |
| 큰 금액 | text-2xl font-semibold text-neutral-900 tabular-nums |

## 애니메이션
- 분석 중 진행 표시(스피너)만 허용한다.
- 그 외 모든 애니메이션 금지

## 아이콘
- SVG 인라인, strokeWidth 1.5
- 아이콘 컨테이너(둥근 배경 박스)로 감싸지 않는다
