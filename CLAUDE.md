# 운영 메모

- 작업을 시작하면 STATUS.md를 먼저 읽는다. 이정표(발행, Issue 반영, 새 글 시작)를 지나면 STATUS.md를 고치고 커밋을 제안한다.
- 글을 발행하기 전에는 SKILL.md를 수정하지 않는다. 한 편을 한 버전의 스킬로 써야 그 글의 피드백과 글마다 잰 숫자를 이전 글과 비교할 수 있다.
- 쓰다가 불편한 점은 바로 고치지 말고 feedback/ 파일에 적는다. 발행한 뒤 승격 기준에 맞는 항목만 Issue로 옮긴다.
- 개인 설정은 skills/dev-blog-outline/references/personal-config.md에 있고, 이 파일은 커밋하지 않는다.
- 글 개요와 초안은 저장소 밖 ~/Desktop/blog-drafts/<글 이름>/에 두고, 스킬 피드백은 저장소 안 feedback/에 글 한 편당 파일 하나로 둔다.
- ~/Desktop/blog-drafts/는 별도 private 저장소(pipi-shortstocking/blog-drafts)다. 이 저장소의 커밋과 dev-blog-outline의 커밋은 섞지 않는다.
- 이 저장소(dev-blog-outline)에서는 커밋할 시점과 메시지만 제안하고, 커밋은 사용자가 한다. 사용자가 변경을 직접 검토한 뒤 커밋하기 때문이다.

# 글 폴더와 커밋 시점 (blog-drafts)

- 글 폴더에는 outline.md, draft.md, fact-fixes.md, images/를 둔다. 초안은 draft.md 하나를 Claude와 사용자가 이어서 고친다. 예전 상태는 커밋 이력으로 본다. 기준본을 따로 고정하거나 스냅샷 파일을 만들지 않는다.
- 발행 정보(확정 제목, 태그, 시리즈, 썸네일 문구, 소개글)는 outline.md 맨 위에 둔다. draft.md에는 본문만 두어 그대로 붙여 넣을 수 있게 한다.
- 아래 시점마다 Claude가 직접 커밋하고, push는 하기 전에 묻는다. 글 한 편에 커밋이 수십 번이라 매번 물으면 작업 흐름이 끊기기 때문이다. 커밋 메시지 앞에 누가 고쳤는지 붙인다(`claude:`, `jy:`). 초안이 남은 비율과 Claude가 고친 양을 이 표시로 나눠 잰다.
  1. 개요 확정
  2. 초안 작성 직후 (`claude:`)
  3. stop-slop-ko 교정 직후 (`claude:`)
  4. 사용자가 말투 작업을 하는 동안 Claude가 요청받아 고칠 때. 고치기 전에 사용자의 수정분을 먼저 `jy:`로 커밋하고, 고친 뒤 `claude:`로 커밋한다
  5. 사용자 수정 완료
  6. 발행본
- 커밋하기 전에 `git diff`로 직전에 고친 내용이 그대로 있는지 본다. VSCode에 열려 있던 예전 내용이 저장되면 수정이 덮이기 때문이다. 덮였으면 커밋 이력에서 되살리고 사용자에게 알린다.
