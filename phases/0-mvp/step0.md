# Step 0: project-setup

## 읽어야 할 파일

먼저 아래 파일을 읽고 프로젝트의 아키텍처와 설계 의도를 파악하라:

- `/CLAUDE.md`
- `/docs/ARCHITECTURE.md`
- `/docs/ADR.md`
- `/.env.example`
- `/.gitignore`

## 작업

Next.js 15(App Router) + TypeScript(strict) + Tailwind CSS + Vitest 프로젝트를 repo 루트에 **수동으로** 구성한다.

1. `package.json`
   - dependencies: `next@15`, `react`, `react-dom`, `openai`
   - devDependencies: `typescript`, `@types/react`, `@types/node`, `@types/react-dom`, `tailwindcss`, `postcss`, `autoprefixer`, `vitest`, `eslint`, `eslint-config-next`
   - scripts:
     - `"dev": "next dev"`
     - `"build": "next build"`
     - `"lint": "next lint"`
     - `"test": "vitest run --passWithNoTests"`
2. `tsconfig.json` — `strict: true`, `paths`에 `"@/*": ["./src/*"]` 별칭, Next.js 권장 설정.
3. `next.config.mjs`, `postcss.config.mjs`, `tailwind.config.ts`(content: `./src/**/*.{ts,tsx}`), `vitest.config.ts`.
   - Tailwind는 설치되는 버전의 **공식 방식**대로 설정하라 (v4면 `@import "tailwindcss"` + `@tailwindcss/postcss`, v3면 directives + config). 빌드가 통과하는 방식을 따른다.
4. `src/app/globals.css` — Tailwind 적용 + 페이지 배경 `#0a0a0a`, 기본 텍스트 흰색 (docs/UI_GUIDE.md 팔레트 기준).
5. `src/app/layout.tsx` — 루트 레이아웃(html `lang="ko"`/body), globals.css import. Server Component.
6. `src/app/page.tsx` — 최소 플레이스홀더("ViralCast" 제목 정도). 다음 step에서 교체된다.
7. `src/types/index.ts` — 아래 타입을 **정확히 이 시그니처로** 전부 export (구현 로직 없음, 인터페이스/타입 정의만):

```ts
export interface ChannelInfo {
  id: string; title: string; handle?: string; description: string;
  subscriberCount: number; videoCount: number; viewCount: number; thumbnailUrl: string;
}
export interface VideoStat {
  id: string; title: string; publishedAt: string;
  viewCount: number; likeCount: number; commentCount: number;
  tags: string[]; thumbnailUrl: string; channelTitle: string; url: string;
}
export interface SearchPlan { niche: string; searchQueries: string[]; }
export interface ChannelAnalysis { summary: string; tone: string; targetAudience: string; strengths: string[]; }
export interface Recommendation {
  title: string; hook: string; format: '쇼츠' | '롱폼';
  rationale: string; referenceVideoIds: string[];
}
export interface AnalyzeResult {
  channel: ChannelInfo; analysis: ChannelAnalysis; trends: string[];
  viralVideos: VideoStat[]; recommendations: Recommendation[];
}
export type AnalyzeErrorCode = 'CHANNEL_NOT_FOUND' | 'NO_VIDEOS' | 'YOUTUBE_ERROR' | 'OPENAI_ERROR' | 'BAD_INPUT';
export interface AnalyzeError { error: string; code: AnalyzeErrorCode; }
```

8. `.env.example`에 `OPENAI_API_KEY`/`OPENAI_MODEL`이 있는지, `.gitignore`에 `.env*` + `!.env.example`이 있는지 확인하고 빠졌으면 보강하라. (이미 채워져 있으면 그대로 둔다.)

## Acceptance Criteria

```bash
npm install
npm run build
```

## 검증 절차

1. 위 AC 커맨드를 실행해 설치·빌드가 에러 없이 끝나는지 확인한다.
2. 아키텍처 체크리스트:
   - `src/` 구조가 ARCHITECTURE.md와 일치하는가?
   - TypeScript strict 모드인가? `@/*` 별칭이 동작하는가?
3. 결과에 따라 `phases/0-mvp/index.json`의 step 0을 업데이트한다 (성공 → `completed` + `summary`에 생성한 설정/파일 한 줄 요약).

## 금지사항

- 비어있지 않은 repo 루트에서 `create-next-app`을 실행하지 마라. 이유: 기존 `docs/`·`scripts/`·`CLAUDE.md`와 충돌해 거부되거나 파일을 덮어쓴다. 설정 파일을 직접 작성하라.
- `src/` 외부의 앱 코드를 만들지 마라. `scripts/`, `docs/`, `phases/`는 건드리지 마라.
- YouTube/OpenAI 호출 등 기능 로직을 이 step에서 구현하지 마라. 이유: 이후 step의 범위다.
- 기존 테스트를 깨뜨리지 마라.
