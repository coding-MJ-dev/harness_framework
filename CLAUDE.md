# 프로젝트: ViralCast

YouTube 채널을 분석해 콘텐츠 정체성을 파악하고, 같은 장르에서 지금 바이럴한 영상을 찾아 "다음에 만들 콘텐츠"를 추천하는 MVP 웹앱.

## 기술 스택
- Next.js 15 (App Router)
- TypeScript (strict mode)
- Tailwind CSS
- OpenAI SDK (분석·추천 LLM, 기본 모델 gpt-4o)
- YouTube Data API v3 (fetch로 REST 직접 호출, googleapis SDK 미사용)
- Vitest (테스트)

## 아키텍처 규칙
- CRITICAL: 외부 API 키(`YOUTUBE_API_KEY`, `OPENAI_API_KEY`)는 서버에서만 사용한다. 클라이언트 컴포넌트나 `NEXT_PUBLIC_` 환경변수로 절대 노출하지 마라.
- CRITICAL: 모든 외부 API 호출은 `src/lib/*`, `src/services/*`, `src/app/api/*` 라우트 핸들러에서만 처리한다. 클라이언트 컴포넌트에서 직접 YouTube/OpenAI를 호출하지 마라.
- 무상태(stateless): DB·캐시·세션 없음. 요청마다 전체 파이프라인을 실행하고 JSON을 반환한다.
- 얇은 4레이어 유지: UI(page) → HTTP(route) → 오케스트레이션(services) → 외부 API(lib). 그 이상 추상화하지 마라.
- 컴포넌트는 `src/components/`, 타입은 `src/types/`, 유틸·외부 API 래퍼는 `src/lib/`, 오케스트레이션은 `src/services/`에 둔다.
- MVP 원칙: 오버엔지니어링 금지. DB/캐시/큐/인증/스트리밍/rate limiter/상태관리 라이브러리/E2E 테스트를 도입하지 마라.

## 개발 프로세스
- 테스트 정책 (MVP): `src/lib/*`·`src/services/*`의 **순수 로직**(입력 파싱, JSON 파싱 등)만 단위 테스트로 검증한다. 네트워크 호출과 UI는 테스트하지 않는다. 실제 외부 API를 호출하는 테스트는 작성하지 마라.
- 커밋 메시지는 conventional commits 형식을 따를 것 (feat:, fix:, docs:, refactor:, chore:)

## 명령어
npm run dev      # 개발 서버
npm run build    # 프로덕션 빌드
npm run lint     # ESLint
npm run test     # 테스트 (Vitest)
