# Claude Code 플랫폼 가이드

## 출력 경로

| 템플릿 | 대상 경로 | 스코프 |
|--------|-----------|--------|
| `templates/claude-code/agents/*.md` | `.claude/agents/<이름>.md` | 프로젝트(기본) 또는 `~/.claude/agents/`(사용자) |
| `templates/claude-code/CLAUDE.md.partial` | `CLAUDE.md` (병합) | 프로젝트 루트 |

## 서브에이전트 파일 포맷

```markdown
---
name: explorer
description: 언제 위임할지 (구체적으로, 트리거 용어 포함)
model: haiku
tools: Read, Glob, Grep
---

시스템 프롬프트 본문.
```

### frontmatter 필드

| 필드 | 필수 | 비고 |
|------|------|------|
| `name` | 예 | 소문자, 하이픈 |
| `description` | 예 | 자동 위임을 좌우함 |
| `model` | 권장 | 카탈로그 치환값, 부모에 맞추려면 `inherit` |
| `tools` | 선택 | 읽기 전용 에이전트는 제한 |

## 모델 해석 순서 (Claude Code)

1. `CLAUDE_CODE_SUBAGENT_MODEL` 환경변수
2. 호출별 `model` 파라미터
3. 서브에이전트 `model:` frontmatter
4. 부모 대화 모델

## 내장 Explore 에이전트

Claude Code의 내장 Explore는 이미 빠른 모델을 쓴다. 커스텀 `explorer`는 팀별 프롬프트와 도구 제한을 위한 것이다. 팀 공유 프로젝트 동작이 필요한 게 아니면 중복 생성하지 않는다.

## 부분 병합: CLAUDE.md

1. `CLAUDE.md`가 없으면 → partial 내용으로 생성(첫 작성엔 구분자 불필요).
2. 있으면 → 아래 구분자 사이 블록을 삽입 또는 교체:
   ```markdown
   <!-- agent-model-optimizer:start -->
   ...
   <!-- agent-model-optimizer:end -->
   ```
3. 기본 충돌 정책: `merge` (재실행 시 구분자 블록만 교체).

## 생성 체크리스트

- [ ] [model-catalog.md](model-catalog.md)의 모든 `{{TIER_*}}` 치환
- [ ] `.claude/agents/`에 에이전트 작성
- [ ] `CLAUDE.md.partial`을 프로젝트 `CLAUDE.md`에 병합
- [ ] 같은 실행에서 Cursor나 Windsurf 파일을 쓰지 않음
