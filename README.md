# dev-blog-outline

개발 경험(트러블슈팅, 인프라 이전, 성능 개선 등)을 기술 블로그 글로 만들기 전에 핵심 메시지와 섹션별 개요를 먼저 잡아 주는 Claude 스킬입니다.
아직 개발 중입니다.
설치 방법은 나중에 채울 예정입니다.

## 선택 스킬

공개할 글을 더 다듬고 싶다면 [stop-slop-ko](https://github.com/limleesol/stop-slop-ko)(MIT, Lim Leesol)를 함께 설치할 수 있습니다. 한국어 글에서 AI 문체를 걸러 주는 스킬입니다.

```bash
git clone https://github.com/limleesol/stop-slop-ko.git ~/.claude/skills/stop-slop-ko
```

- 없어도 dev-blog-outline은 동작합니다. 다만 AI 문체를 따로 걸러 주는 규칙은 없으니, 피하고 싶은 표현이 있으면 개인 설정(`personal-config.md`)에 적어 두세요.
- stop-slop-ko는 새 글을 쓸 때 초안 작성과 최종 교정을 별도 호출로 나눕니다. 호출이 늘어나지 않도록, 언제 쓸지는 개인 설정(`personal-config.md`)에서 정합니다.
