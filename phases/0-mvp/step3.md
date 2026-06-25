# Step 3: analyze-api

## 읽어야 할 파일

먼저 아래 파일을 읽고 이전 step의 산출물과 설계 의도를 파악하라:

- `/CLAUDE.md`
- `/docs/ARCHITECTURE.md`
- `/src/types/index.ts`
- `/src/lib/youtube.ts`, `/src/lib/openai.ts`

## 작업

오케스트레이션과 API 라우트를 만든다.

1. `src/services/analyze.ts`:

```ts
export async function analyze(input: string): Promise<AnalyzeResult>;
```

호출 순서: `resolveChannel(input)` → `getRecentVideos(channelId)` → `deriveSearchQueries` → `searchViralVideos(queries, { excludeChannelId: channel.id })` → `recommendNextContent` → `AnalyzeResult` 조립.
- 최근 영상이 0개면 `NO_VIDEOS` 의미의 에러를 throw한다.
- 바이럴 검색 결과가 비어도 분석/추천은 가능한 범위에서 진행한다(부분 실패 허용). `referenceVideoIds`에는 실제 존재하는 id만 남긴다.

2. `src/app/api/analyze/route.ts` (POST, `export const runtime = 'nodejs'`):
- body `{ channel: string }`를 검증한다. 비었거나 형식 이상 → 400 + `{ error, code: 'BAD_INPUT' }`.
- `process.env.YOUTUBE_API_KEY` / `process.env.OPENAI_API_KEY`가 없으면 500 + 적절한 `code`(`'YOUTUBE_ERROR'` / `'OPENAI_ERROR'`)와 사람이 읽을 메시지를 반환한다.
- `analyze()`를 호출하고, 에러 종류에 따라 `AnalyzeError`(code)로 매핑해 적절한 상태코드와 함께 JSON으로 반환한다.
- 응답에 스택트레이스나 내부 에러 원문을 넣지 마라.

## Acceptance Criteria

```bash
npm run build
```

## 검증 절차

1. AC 실행 — 빌드 통과.
2. route가 키를 응답에 노출하지 않고, 에러를 구조화 JSON(`AnalyzeError`)으로 반환하는가?
3. `analyze()`가 ARCHITECTURE.md의 데이터 흐름 순서를 따르는가?
4. `phases/0-mvp/index.json`의 step 3을 업데이트한다.

## 금지사항

- 키가 없다는 이유로 step status를 `blocked`로 만들지 마라. 이유: 빌드는 키 없이 통과해야 하고, 키는 런타임 검증 대상이다. 런타임에 구조화 에러를 반환하도록 구현만 하라.
- UI(`page.tsx`, `components/`)를 건드리지 마라. 이유: 이후 step의 범위다.
- 외부 API 호출 결과를 캐시/DB/파일에 저장하지 마라(무상태 원칙).
- 기존 테스트를 깨뜨리지 마라.
