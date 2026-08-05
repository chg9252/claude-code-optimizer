# Codex 플랫폼 가이드

## 출력 경로

| 템플릿 | 대상 |
|--------|------|
| `templates/codex/AGENTS.md.partial` | `AGENTS.md` (프로젝트 루트, 병합) |

폴백: 사용자가 Codex 전용 `instructions.md`를 선호하면, 같은 구분자 규약으로 동등한 에이전트 블록을 거기에 추가한다.

## AGENTS.md 에이전트 포맷

```markdown
## reviewer

description: 전문 코드 리뷰. 커밋이나 PR 전에 사용.
tools: read, bash
model: gpt-5.3-codex

당신은 시니어 코드 리뷰어입니다...
```

또는 `###` 헤딩 아래 YAML 스타일 frontmatter. 병합 시 기존 프로젝트 `AGENTS.md` 스타일에 맞춘다.

## 부분 병합: AGENTS.md

1. 기존 `AGENTS.md` 스타일 감지(헤딩 레벨, 필드 포맷).
2. 구분자 블록 삽입 또는 교체:
   ```markdown
   <!-- agent-model-optimizer:start -->
   ...
   <!-- agent-model-optimizer:end -->
   ```
3. 에이전트별 병합: 에이전트 헤딩이 있고 정책이 `field-merge`면 `model:`만 갱신.

## 생성 체크리스트

- [ ] 카탈로그의 `{{TIER_*}}` 치환
- [ ] partial을 `AGENTS.md`에 병합
- [ ] 기본 3개 에이전트 포함 (+ 요청 시 선택)
- [ ] 같은 실행에서 `.cursor/`나 `.claude/` 파일을 쓰지 않음
