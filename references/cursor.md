# Cursor 플랫폼 가이드

## 출력 경로

| 템플릿 | 대상 경로 |
|--------|-----------|
| `templates/cursor/rules/model-routing.mdc` | `.cursor/rules/model-routing.mdc` |
| `templates/cursor/agents/*.md` | `.cursor/agents/<이름>.md` |

기본 스코프: **프로젝트**(`.cursor/`). 사용자 레벨: 사용자가 전역 에이전트를 요청하면 `~/.cursor/agents/`.

## 두 라우팅 계층

### 계층 1: 내장 서브에이전트 (제품 제어)

| 서브에이전트 | 위임 시점 | 모델 |
|--------------|-----------|------|
| `explore` | 코드베이스 검색, 파일 발견, 키워드 조회 | 제품 기본값(fast) |
| `shell` | 터미널, git, npm, CI 명령 | 제품 기본값 |
| `bugbot` | 사용자가 버그 중심 코드 리뷰 요청 | 제품 기본값 |
| `security-review` | 사용자가 보안 리뷰 요청 | 제품 기본값 |
| `generalPurpose` | 다양한 도구가 필요한 다단계 작업 | 단순 검색/셸엔 피함 |

부모 에이전트는 `.cursor/rules/model-routing.mdc`를 따라 `generalPurpose`로 기본 처리하는 대신 알맞은 내장을 고른다.

### 계층 2: 커스텀 에이전트 (사용자 제어)

`.cursor/agents/<이름>.md`:

```markdown
---
name: reviewer
description: 전문 코드 리뷰. 코드 변경 후나 PR 직전에 사용.
model: claude-4.6-sonnet-medium-thinking
---

시스템 프롬프트 본문.
```

카탈로그 치환값으로 `model:`을 포함한다. Task 도구로 호출할 때 일관성을 위해 같은 `model` 슬러그를 넘긴다.

## model-routing.mdc

- `alwaysApply: true`로 두어 부모 에이전트가 항상 위임 규칙을 보게 한다.
- 내용: 내장 vs 커스텀 에이전트를 언제 쓰는지, grep만 필요한 작업에 `generalPurpose`를 띄우지 않기.

## 부분 파일

Cursor 출력은 partial이 **아니다**. `model-routing.mdc`와 에이전트 파일을 직접 쓴다. 충돌 시:

| 파일 | 기본 정책 |
|------|-----------|
| 새 에이전트 파일 | `merge` (작성) |
| 기존 에이전트 | 질문: `overwrite`, `skip`, 또는 `field-merge`(`model:`만 갱신) |
| `model-routing.mdc` 존재 | 질문: `overwrite` 또는 `skip` |

## 생성 체크리스트

- [ ] 에이전트 템플릿의 `{{TIER_*}}` 치환
- [ ] `.cursor/rules/model-routing.mdc` 작성
- [ ] `.cursor/agents/explorer.md`, `reviewer.md`, `tester.md` 작성
- [ ] 사용자가 요청한 선택 에이전트
- [ ] 같은 실행에서 Claude Code나 Windsurf 파일을 쓰지 않음
