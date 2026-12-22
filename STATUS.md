# 현황

새 세션은 이 문서를 먼저 읽고 작업을 시작한다. 규칙과 기록은 아래 "어디를 읽을까"의 원본에 있고, 이 문서에는 옮겨 적지 않는다. 이정표(발행, Issue 반영, 새 글 시작)마다 고친다.

마지막 갱신: 2026-12-22

## 지금 상태

- 1편 「Django 쿼리 203개 → 31개 줄이기 대작전」을 2026-12-18에 velog에 발행했다. 글 폴더는 blog-drafts 저장소의 `dasii-query-improvement/`이고, 발행본은 그 안의 final.md다.
- 1편 피드백 14건 중 4건을 Issue #2~#5로 나눠 2026-12-21에 SKILL.md에 반영하고 닫았다. 반영 전 상태는 태그 `v0-before-issues`(35a60b3)다.
- 나머지 9건은 "관찰 중"이다. 그중 5건(9, 10, 11, 13, 14)은 개인 설정에 먼저 적용해 쓰고 있다. 목록은 Issue #1에 있다.
- 2편은 아직 시작하지 않았다. 다음 글을 발행하기 전까지 SKILL.md는 다시 고치지 않는다.

## 다음 할 일

1. 2026-12-25 이후: 운영 Sentry에서 배포 후 14일 p50을 배포 전 기준값과 같은 조건으로 조회한다. 결과를 1편 final.md와 velog 글에 덧붙이고, 그 숫자로 LinkedIn 요약을 쓴다(stop-slop-ko 별도 호출 한 번).
2. 2편 「응답을 바꾸지 않았다는 걸 어떻게 증명했나」(의사결정형): 1편 outline.md의 "1편과 2편의 범위" 표를 먼저 읽는다. 새 운영 방식(초안 직후 stop-slop-ko 교정, 개요의 섹션 흐름과 발행 정보, blog-drafts 커밋 규칙)을 처음 적용하는 글이다. 2편 글 폴더 이름은 아직 정하지 않았다.
3. 2편 발행 후: Issue #1의 관찰 중 항목을 다시 보고, 평가 체크리스트(`evals/rubric.md`)를 만들어 `v0-before-issues`와 최신 스킬을 같은 재료로 비교한다.

## 어디를 읽을까

| 알고 싶은 것 | 원본 |
|---|---|
| 운영 규칙, 커밋 시점, 글 폴더 구성 | `CLAUDE.md` |
| 스킬 지시 | `skills/dev-blog-outline/SKILL.md` |
| 개인 문체·개요·초안 규칙, stop-slop-ko 사용 시점 | `skills/dev-blog-outline/references/personal-config.md` (커밋하지 않음) |
| 피드백 기록, 규칙 승격 기준, 글마다 잴 숫자와 1편 기준선 | `feedback/2026-12-dasii-query-improvement.md` |
| 피드백 항목별 상태(반영, 관찰 중, 닫음) | GitHub Issue #1 |
| 글 개요·초안·사실 수정 기록 | `~/Desktop/blog-drafts/` (private 저장소 pipi-shortstocking/blog-drafts) |
| 1편 재료(읽기 전용, 시크릿 파일은 읽지 않음) | `~/Desktop/Dasii/Backend/` |
| 포트폴리오용 정리(사람이 읽는 스냅샷, 규칙의 원본 아님) | `~/Desktop/portfolio/dev-blog-outline/dev_blog_outline_summary.html` |
