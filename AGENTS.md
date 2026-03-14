# AGENTS.md instructions for C:\Users\gomad\codex\keyword-tool

## Skills

### Available skills

- naver-keyword-intelligence: EIGHTMIX 네이버 키워드 분석 업무(API/대시보드/트렌딩)의 구현, 튜닝, 회귀 검증을 수행한다. 키워드 스코어링/정확키워드 폴백/지역·업종 컨텍스트/안내문 로직을 안전하게 유지하며 개선할 때 사용한다. (file: C:/Users/gomad/codex/keyword-tool/.codex/skills/naver-keyword-intelligence/SKILL.md)
- cafe-board-parser-hardening: 네이버 카페 활성 게시판 분석기의 게시판 목록 파싱을 안정화하고 레이아웃 변경 대응을 수행한다. menuId/boardName 추출 누락, 파싱 경로 실패, 폴백 경로 보강 요청에서 사용한다. (file: C:/Users/gomad/codex/keyword-tool/.codex/skills/cafe-board-parser-hardening/SKILL.md)
- crawl-retry-backoff-guard: 카페 크롤링 실패 내성을 높이기 위해 재시도/백오프/부분실패 허용 정책을 적용한다. 타임아웃, 간헐적 실패, 수집 성공률 저하 이슈에서 사용한다. (file: C:/Users/gomad/codex/keyword-tool/.codex/skills/crawl-retry-backoff-guard/SKILL.md)
- board-sampling-quality-check: 게시판 표본 품질과 활성도 지표 신뢰도를 점검/보정한다. 표본 부족, 이상치, 상대지표 왜곡, activityLevel 오분류 의심 시 사용한다. (file: C:/Users/gomad/codex/keyword-tool/.codex/skills/board-sampling-quality-check/SKILL.md)
- searchad-rps-guard: 카테고리 진입/갱신 시 SearchAd API RPS 초과를 막기 위해 요청 제한, 큐잉, 배치 실행을 적용한다. `Request Not Over 100 rps` 오류가 발생할 때 사용한다. (file: C:/Users/gomad/codex/keyword-tool/.codex/skills/searchad-rps-guard/SKILL.md)
- category-fetch-queue-manager: 카테고리별 키워드 초기 로딩을 동시성 제한 큐로 관리한다. `Promise.allSettled` 기반 동시 폭주를 완화할 때 사용한다. (file: C:/Users/gomad/codex/keyword-tool/.codex/skills/category-fetch-queue-manager/SKILL.md)
- keyword-cache-deduper: 키워드 API 중복 호출을 캐시 및 in-flight dedupe로 줄인다. 동일/유사 요청 반복으로 호출량이 과도할 때 사용한다. (file: C:/Users/gomad/codex/keyword-tool/.codex/skills/keyword-cache-deduper/SKILL.md)
- commercial-relevance-reranker: 카테고리별 상업형 추천 키워드의 연관성·상업성 재정렬 규칙을 개선한다. 검색량만 높고 연관도 낮은 키워드가 상위 노출될 때 사용한다. (file: C:/Users/gomad/codex/keyword-tool/.codex/skills/commercial-relevance-reranker/SKILL.md)
- keyword-noise-pruner: 카테고리 추천 결과의 노이즈 키워드를 감점/제거해 사용성을 높인다. 정보성/범용 잡음어가 과다 노출될 때 사용한다. (file: C:/Users/gomad/codex/keyword-tool/.codex/skills/keyword-noise-pruner/SKILL.md)
- keyword-quality-regression-check: 추천 키워드 품질 지표 회귀를 점검한다. 랭킹/필터/호출 제어 변경 이후 품질 저하 여부를 검증할 때 사용한다. (file: C:/Users/gomad/codex/keyword-tool/.codex/skills/keyword-quality-regression-check/SKILL.md)

### How to use skills

- Trigger: 사용자가 `$naver-keyword-intelligence`를 명시하거나, 네이버 키워드 인텔리전스 로직 개선/검증 요청을 할 때 이 스킬을 사용한다.
- Loading order: 먼저 `SKILL.md`를 읽고, 필요할 때만 `references/system-map.md`와 `references/validation-checklist.md`를 추가로 읽는다.
- Scope: `keyword-tool/app/api/naver/keywords/route.ts`, `keyword-tool/app/page.tsx`, `keyword-tool/app/trending/page.tsx` 변경 시 우선 적용한다.
- Trigger: 사용자가 `$cafe-board-parser-hardening`, `$crawl-retry-backoff-guard`, `$board-sampling-quality-check`를 명시하거나 카페 게시판 분석기 안정화/신뢰도 개선을 요청하면 해당 스킬을 사용한다.
- Scope: `keyword-tool/app/api/naver/cafe-boards/route.ts`, `keyword-tool/app/cafe-boards/page.tsx` 변경 시 우선 적용한다.
- Trigger: 사용자가 `$searchad-rps-guard`, `$category-fetch-queue-manager`, `$keyword-cache-deduper`, `$commercial-relevance-reranker`, `$keyword-noise-pruner`, `$keyword-quality-regression-check`를 명시하거나 카테고리 추천 키워드 품질/호출안정화 개선을 요청하면 해당 스킬을 사용한다.
- Scope: `keyword-tool/app/trending/page.tsx`, `keyword-tool/app/api/naver/keywords/route.ts` 변경 시 우선 적용한다.
