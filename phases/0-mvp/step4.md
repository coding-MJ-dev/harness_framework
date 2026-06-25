# Step 4: ui

## 읽어야 할 파일

먼저 아래 파일을 읽고 이전 step의 산출물과 설계 의도를 파악하라:

- `/CLAUDE.md`
- `/docs/UI_GUIDE.md` (팔레트·안티패턴 — 반드시 준수)
- `/docs/ARCHITECTURE.md`
- `/src/types/index.ts`
- `/src/app/api/analyze/route.ts` (응답 형태 `AnalyzeResult` / `AnalyzeError`)

## 작업

`src/app/page.tsx`(Client Component, 최상단 `"use client"`)와 결과 표현 컴포넌트(`src/components/`)를 만들어 전체 UX를 완성한다. `docs/UI_GUIDE.md`의 다크 미니멀 팔레트와 안티패턴을 반드시 따른다.

화면 상태는 `useState`로 관리한다: `idle` → `loading` → `result` | `error`.

1. **입력 화면**: 채널 입력창 1개 + "분석하기" 버튼. placeholder에 예시(`@handle`, URL, `UC...`). 빈 입력은 클라이언트에서 막는다.
2. **로딩**: 단계 라벨을 타이머로 순차 강조 표시한다 — `채널 정보 가져오는 중 → 최근 영상 살펴보는 중 → 지금 뜨는 콘텐츠 찾는 중 → 다음 콘텐츠 추천 만드는 중`. (단일 fetch로 처리하되 라벨만 순차 전환)
3. **결과**: 3개 섹션 카드
   - ① 채널 분석: 채널명/구독자수/영상수 + `tone`/`targetAudience`/`strengths`/`summary` (`niche`는 있으면 표시)
   - ② 바이럴 영상 리스트: 제목(클릭 시 `url` 새 탭)/조회수/상대 시간/채널명
   - ③ 추천 3개: 제목 / 포맷 뱃지(`쇼츠`/`롱폼`) / 훅 / 이유 / 참고 영상 번호. 하단에 "추천 복사"(클립보드), "다시 분석"(초기화) 버튼.
4. **에러**: `code`별로 사람이 읽을 메시지 + "다시 입력하기" 버튼.

fetch는 `POST /api/analyze`로 `{ channel }`을 전송한다. 컴포넌트는 `src/components/`에 **필요한 만큼만** 둔다(과분할 금지).

## Acceptance Criteria

```bash
npm run build
```

## 검증 절차

1. AC 실행 — 빌드 통과.
2. UI_GUIDE 준수 체크: 보라색/그라데이션 텍스트/`backdrop-blur`/글로우 애니메이션/gradient orb가 없는가? 다크 팔레트(`#0a0a0a`/`#141414`)인가?
3. 클라이언트가 키를 직접 다루지 않고 `/api/analyze`만 호출하는가?
4. `phases/0-mvp/index.json`의 step 4를 업데이트한다.

## 금지사항

- 클라이언트에서 YouTube/OpenAI를 직접 호출하거나 키를 참조하지 마라. 반드시 `/api/analyze`를 경유하라. 이유: 키 노출 방지(CRITICAL).
- UI_GUIDE 안티패턴(보라색, 그라데이션 텍스트, `backdrop-filter: blur`, 글로우 애니메이션, gradient orb)을 쓰지 마라.
- 상태관리 라이브러리를 도입하지 마라. 이유: `useState`로 충분하다.
- 기존 테스트를 깨뜨리지 마라.
