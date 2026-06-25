# 아키텍처

## 디렉토리 구조
```
src/
├── app/
│   ├── layout.tsx, globals.css
│   ├── page.tsx              # 입력+로딩+결과+에러 (유일한 Client Component)
│   └── api/analyze/route.ts  # POST {channel} → AnalyzeResult | AnalyzeError (runtime=nodejs)
├── components/               # 결과 표현용 소수 컴포넌트 (과분할 금지)
├── lib/
│   ├── youtube.ts            # YouTube Data API v3 (fetch로 REST 직접 호출)
│   └── openai.ts             # OpenAI 호출 2개 (검색전략 / 분석+추천)
├── services/
│   └── analyze.ts            # analyze(input) 오케스트레이션 1개
└── types/
    └── index.ts              # 공유 타입
```

## 패턴
- Server Component 기본. 인터랙션(입력/fetch/상태)이 필요한 `page.tsx`만 Client Component(`"use client"`).
- 키는 서버 전용. 클라이언트는 `/api/analyze`만 호출한다.
- 얇은 4레이어: UI → HTTP(route) → 오케스트레이션(service) → 외부 API(lib). 그 이상 추상화하지 않는다.

## 데이터 흐름
```
사용자 입력 → page.tsx(Client) → POST /api/analyze → services/analyze.ts
  → lib/youtube.ts  : resolveChannel, getRecentVideos
  → lib/openai.ts   : deriveSearchQueries
  → lib/youtube.ts  : searchViralVideos (본인 채널 제외)
  → lib/openai.ts   : recommendNextContent
  → AnalyzeResult → JSON 응답 → UI 렌더(채널분석 / 바이럴 / 추천)
```

## 상태 관리
- 서버 상태 없음(무상태). 클라이언트 상태는 `page.tsx`의 `useState`만 사용한다(입력값, 로딩 단계, 결과, 에러). 상태관리 라이브러리(Redux 등) 도입 금지.
