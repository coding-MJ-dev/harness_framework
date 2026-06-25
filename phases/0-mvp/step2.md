# Step 2: openai-client

## 읽어야 할 파일

먼저 아래 파일을 읽고 이전 step의 산출물과 설계 의도를 파악하라:

- `/CLAUDE.md`
- `/docs/ARCHITECTURE.md`
- `/docs/ADR.md`
- `/src/types/index.ts`
- `/src/lib/youtube.ts` (입력으로 받을 `ChannelInfo`/`VideoStat` 형태 참고)

## 작업

`src/lib/openai.ts`를 만들어 OpenAI로 검색 전략과 추천을 생성한다. 공식 `openai` SDK 사용. 키는 `process.env.OPENAI_API_KEY`, 모델은 `process.env.OPENAI_MODEL ?? 'gpt-4o'`. 모든 호출은 `response_format: { type: 'json_object' }`.

export 함수 (시그니처):

```ts
export async function deriveSearchQueries(channel: ChannelInfo, recentVideos: VideoStat[]): Promise<SearchPlan>;
export async function recommendNextContent(
  channel: ChannelInfo, recentVideos: VideoStat[], viralVideos: VideoStat[]
): Promise<{ analysis: ChannelAnalysis; trends: string[]; recommendations: Recommendation[] }>;
```

동작 규칙:

- `deriveSearchQueries`: 채널 제목/설명 + 최근 영상 제목/태그를 바탕으로 니치(`niche`)와, 같은 장르의 바이럴 영상을 찾기 위한 YouTube 검색어 3~5개(`searchQueries`)를 생성한다. 한국어 채널이면 한국어 검색어 위주로.
- `recommendNextContent`: 채널 분석(`summary`/`tone`/`targetAudience`/`strengths`), 한 줄 트렌드 노트 배열(`trends`), 다음 콘텐츠 추천 3개(`title`/`hook`/`format`(`'쇼츠'|'롱폼'`)/`rationale`/`referenceVideoIds`)를 생성한다. `referenceVideoIds`는 **전달된 `viralVideos`의 `id` 중에서만** 고른다.
- LLM 응답 JSON을 파싱·검증하는 **순수 헬퍼를 분리**하라 (예: `export function parseSearchPlan(raw: string): SearchPlan`). 필수 필드 누락 시 안전한 기본값으로 보정하거나 throw한다. 이 파서만 단위 테스트한다.
- 프롬프트는 명확한 시스템 지시 + 출력 JSON 스키마 설명을 포함하고, 결과는 반드시 위 타입 구조의 JSON이어야 한다.

## Acceptance Criteria

```bash
npm run build
npm test
```

## 검증 절차

1. AC 실행 — 빌드 통과 + JSON 파서 단위 테스트 통과.
2. 모델이 `OPENAI_MODEL ?? 'gpt-4o'`로 설정됐는가? 키는 `process.env`에서만 읽는가?
3. 반환 타입이 `/src/types/index.ts`와 일치하는가?
4. `phases/0-mvp/index.json`의 step 2를 업데이트한다.

## 금지사항

- 실제 OpenAI API를 호출하는 테스트를 작성하지 마라. 이유: 키·비용·비결정성. JSON 파서(순수 함수)만 테스트하라.
- 저가 모델로 임의 다운그레이드하지 마라. 이유: 결과 품질을 우선한다(기본 `gpt-4o`).
- `youtube.ts`/UI/route 코드를 건드리지 마라. 이유: 이후/이전 step의 범위다.
- 기존 테스트를 깨뜨리지 마라.
