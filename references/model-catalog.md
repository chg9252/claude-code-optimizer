# 모델 카탈로그

능력 등급을 플랫폼별 모델 식별자로 매핑한다.
**공급자가 모델을 출시하거나 폐기하면 이 파일을 갱신한다.** 템플릿은 자리표시자를 쓴다. 템플릿에 ID를 하드코딩하지 않는다.

> 카탈로그 버전: 2026-06-24

## 자리표시자

| 자리표시자 | 등급 |
|-------------|------|
| `{{TIER_FAST}}` | `fast` |
| `{{TIER_BALANCED}}` | `balanced` |
| `{{TIER_BALANCED_THINKING}}` | `balanced-thinking` |
| `{{TIER_HIGH_THINKING}}` | `high-thinking` |

## Claude Code

Claude Code `model:` frontmatter가 받는 별칭 또는 전체 모델 ID.

| 등급 | 모델 ID |
|------|---------|
| `fast` | `haiku` |
| `balanced` | `sonnet` |
| `balanced-thinking` | `sonnet` |
| `high-thinking` | `opus` |

치환 맵:

```
{{TIER_FAST}}              → haiku
{{TIER_BALANCED}}          → sonnet
{{TIER_BALANCED_THINKING}} → sonnet
{{TIER_HIGH_THINKING}}     → opus
```

## Cursor

`.cursor/agents/*.md` frontmatter와 위임 시 Task `model` 파라미터에 사용.

| 등급 | 모델 ID |
|------|---------|
| `fast` | `composer-2.5-fast` |
| `balanced` | `claude-4.6-sonnet-medium-thinking` |
| `balanced-thinking` | `claude-4.6-sonnet-medium-thinking` |
| `high-thinking` | `claude-opus-4-8-thinking-high` |

치환 맵:

```
{{TIER_FAST}}              → composer-2.5-fast
{{TIER_BALANCED}}          → claude-4.6-sonnet-medium-thinking
{{TIER_BALANCED_THINKING}} → claude-4.6-sonnet-medium-thinking
{{TIER_HIGH_THINKING}}     → claude-opus-4-8-thinking-high
```

내장 서브에이전트(`explore`, `shell`, `bugbot` 등)는 제품 기본값을 쓴다. 이 카탈로그로 덮어쓰지 않는다.

## Codex

`AGENTS.md` 에이전트 `model:` 필드에 사용.

| 등급 | 모델 ID |
|------|---------|
| `fast` | `gpt-5.5-medium` |
| `balanced` | `gpt-5.5-medium` |
| `balanced-thinking` | `gpt-5.3-codex` |
| `high-thinking` | `gpt-5.3-codex` |

치환 맵:

```
{{TIER_FAST}}              → gpt-5.5-medium
{{TIER_BALANCED}}          → gpt-5.5-medium
{{TIER_BALANCED_THINKING}} → gpt-5.3-codex
{{TIER_HIGH_THINKING}}     → gpt-5.3-codex
```

## Windsurf

Windsurf는 Claude Code나 Cursor처럼 `.windsurfrules`에서 서브에이전트별 모델 ID를 노출하지 않는다. partial 템플릿은 모델 슬러그 대신 **tier 이름과 행동 가이드**를 쓴다.

| 등급 | Windsurf 표현 |
|------|---------------|
| `fast` | 탐색·셸 작업에 Cascade Fast / 경량 모드 선호 |
| `balanced` | 구현·테스트에 기본 코딩 모델 |
| `balanced-thinking` | 리뷰·디버그에 명시적 추론이 있는 표준 모델 |
| `high-thinking` | 보안·아키텍처에 가용한 최고 성능 모델 |

Windsurf partial에는 `{{TIER_*}}` 치환이 없다. tier 라벨은 사람이 읽는 가이드로 쓰인다.

## 선택 에이전트 (전 플랫폼)

| 에이전트 | 등급 키 | 비고 |
|----------|---------|------|
| `security-auditor` | `high-thinking` | routing-matrix의 프로파일 하한 준수 |
| `architect` | `high-thinking` | 동일 |
| `docs-writer` | `fast` (`quality` → `balanced`) | 프로파일 먼저 해석 |
