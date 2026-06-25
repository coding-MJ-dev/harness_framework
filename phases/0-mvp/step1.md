# Step 1: youtube-client

## 읽어야 할 파일

먼저 아래 파일을 읽고 이전 step의 산출물과 설계 의도를 파악하라:

- `/CLAUDE.md`
- `/docs/ARCHITECTURE.md`
- `/src/types/index.ts` (step 0에서 생성된 공유 타입 — 반환 타입으로 사용)

## 작업

`src/lib/youtube.ts`를 만들어 YouTube Data API v3를 **`fetch`로 직접** 호출한다. 키는 `process.env.YOUTUBE_API_KEY`에서만 읽는다.

export 함수 (시그니처):

```ts
export async function resolveChannel(input: string): Promise<ChannelInfo>;
export async function getRecentVideos(channelId: string, max?: number): Promise<VideoStat[]>; // max 기본 20
export async function searchViralVideos(
  queries: string[],
  opts?: { publishedAfterDays?: number; perQuery?: number; excludeChannelId?: string; limit?: number }
): Promise<VideoStat[]>; // 기본: publishedAfterDays 60, perQuery 10, limit 6
```

동작 규칙:

- 입력 정규화는 **순수 함수로 분리**하라: `export function parseChannelInput(input: string): { kind: 'id' | 'handle' | 'search'; value: string }`.
  - `UC[\w-]{22}` 형태 → `id`
  - `@handle` 또는 URL의 `/@handle` → `handle`
  - URL `/channel/UC...` → `id`
  - `/c/이름`, `/user/이름`, 그 외 일반 텍스트 → `search`
- `resolveChannel`: `parseChannelInput` 결과로 channelId를 해석한다. `search`면 `search.list?type=channel&q=`로 첫 결과 channelId를 얻는다. 이후 `channels.list?part=snippet,statistics,contentDetails`로 `ChannelInfo`를 채운다(uploads 플레이리스트 id는 다음 함수에서 내부적으로 사용). 채널을 못 찾으면 식별 가능한 에러를 throw하라(메시지에 `CHANNEL_NOT_FOUND` 포함).
- `getRecentVideos`: 채널의 uploads 플레이리스트 → `playlistItems.list`로 videoId 수집 → `videos.list?part=snippet,statistics`로 통계/태그를 채워 `VideoStat[]` 반환.
- `searchViralVideos`: 각 query마다 `search.list?type=video&order=viewCount&publishedAfter=<now-Ndays>` → videoId 수집 → `videos.list`로 통계 보강 → `excludeChannelId` 영상 제외, videoId 중복 제거, `viewCount` 내림차순 정렬 후 상위 `limit`개 반환.

## Acceptance Criteria

```bash
npm run build
npm test
```

## 검증 절차

1. AC 실행 — 빌드 통과 + `parseChannelInput` 단위 테스트 통과.
2. 키를 `process.env`에서만 읽는가? (하드코딩 금지)
3. 반환 타입이 `/src/types/index.ts`의 `ChannelInfo`/`VideoStat`와 일치하는가?
4. `phases/0-mvp/index.json`의 step 1을 업데이트한다.

## 금지사항

- `googleapis` 등 SDK를 설치/사용하지 마라. 이유: 의존성 최소화 — `fetch`로 충분하다.
- 실제 네트워크 호출(YouTube API)을 테스트에 넣지 마라. 이유: API 키·쿼터·비결정성. 순수 함수 `parseChannelInput`만 테스트하라.
- UI나 OpenAI 코드를 만들지 마라. 이유: 이후 step의 범위다.
- API 키를 코드에 하드코딩하거나 `NEXT_PUBLIC_`로 노출하지 마라.
- 기존 테스트를 깨뜨리지 마라.
