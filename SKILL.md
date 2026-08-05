---
name: agent-model-optimizer
description: >-
  AI 코딩 도구(Cursor, Claude Code, Codex, Windsurf)를 위한 작업별 모델 라우팅 설정을 생성한다.
  서브에이전트·작업 유형을 모델 등급(tier)에 매핑하고 도구별 설정 파일을 작성한다.
  사용자가 모델 최적화, 서브에이전트 설정, 모델 라우팅, 토큰 효율, 작업별 에이전트 구성을
  언급하면 사용한다.
disable-model-invocation: true
---

# Agent Model Optimizer

서브에이전트가 작업 성격에 맞는 능력 등급(tier)을 쓰도록, 도구별 모델 라우팅 설정을 생성한다.

**사용자에게는 사용자의 언어로 응답한다.** 생성되는 설정 파일의 한글 설명·프롬프트는 한글로 쓰되, 기계가 읽는 값(모델 ID, frontmatter 키, `fast`/`balanced` 같은 tier 키, 경로, `{{TIER_*}}` 자리표시자)은 그대로 둔다.

비용 절감이나 품질 결과를 보장한다고 말하지 않는다. 라우팅을 권장할 뿐, 결과는 워크플로에 달려 있다.

---

## 언제 쓰나

- 서브에이전트 또는 작업 단위 모델 라우팅을 원할 때
- 가벼운 위임 작업에 불필요하게 큰 비용이 나가는 걸 줄이고 싶을 때
- Cursor, Claude Code, Codex, Windsurf로 새 프로젝트를 세팅할 때
- explorer / reviewer / tester 에이전트를 적절한 모델로 두고 싶을 때

---

## 워크플로 개요

```
감지 → 프로파일 → 해석 → 충돌 정책 → 생성 → 요약
```

생성 전에 [routing-matrix.md](references/routing-matrix.md)와 [model-catalog.md](references/model-catalog.md)를 읽는다. 선택한 도구의 플랫폼 가이드도 읽는다.

---

## 1단계: 감지

### 1.1 도구 감지

| 신호 | 도구 |
|------|------|
| `.cursor/` 존재 또는 사용자가 Cursor라고 함 | `cursor` |
| `CLAUDE.md`, `.claude/`, 또는 사용자가 Claude Code라고 함 | `claude-code` |
| 에이전트 섹션이 있는 `AGENTS.md`, Codex CLI 맥락 | `codex` |
| `.windsurfrules` 또는 사용자가 Windsurf라고 함 | `windsurf` |
| 여럿이거나 없음 | 물어본다: Cursor / Claude Code / Codex / Windsurf |

한 번 실행에 **도구 하나만** 생성한다.

### 1.2 스코프

| 스코프 | Claude Code | Cursor | Codex | Windsurf |
|--------|-------------|--------|-------|----------|
| 프로젝트 (기본) | `.claude/agents/` | `.cursor/agents/`, `.cursor/rules/` | `AGENTS.md` | `.windsurfrules` |
| 사용자 | `~/.claude/agents/` | `~/.cursor/agents/` | 해당 없음 | 해당 없음 |

불명확할 때만 물어본다. 기본값: 프로젝트 스코프.

### 1.3 기존 설정 스캔

작성될 경로를 나열하고 충돌을 표시한다:

**cursor:** `.cursor/rules/model-routing.mdc`, `.cursor/agents/{explorer,reviewer,tester,...}.md`

**claude-code:** `.claude/agents/*.md`, `CLAUDE.md` (부분 병합)

**codex:** `AGENTS.md` (부분 병합)

**windsurf:** `.windsurfrules` (부분 병합)

기존 `<!-- agent-model-optimizer:start -->` 구분자 블록이 있는지도 확인한다.

---

## 2단계: 프로파일

대화에서 유추되지 않을 때만 물어본다.

### 2.1 등급 편향

| 프로파일 | 효과 |
|----------|------|
| `budget` | 한 등급 낮춤 (최저 `fast`) |
| `balanced` | 기본 매트릭스 (권장) |
| `quality` | 한 등급 높임 (최고 `high-thinking`) |

[routing-matrix.md](references/routing-matrix.md#user-profiles)의 규칙을 적용한다. `budget`에서 `security-auditor`와 `architect`의 하한을 지킨다.

### 2.2 선택 에이전트

기본 세트: `explorer`, `reviewer`, `tester`.

선택 제안: `security-auditor`, `architect`, `docs-writer`. 사용자가 확인한 것만 생성한다.

**codex**와 **windsurf**에서 선택 에이전트는 부분 병합(codex) 안이나 등급 행(windsurf)으로만 나타난다. codex 부분 병합 시 쓰지 않는 에이전트 섹션은 건너뛴다.

---

## 3단계: 해석

1. 생성할 각 에이전트의 기본 등급을 [routing-matrix.md](references/routing-matrix.md)에서 찾는다.
2. 프로파일 편향을 적용한다.
3. 선택한 도구에 대해 [model-catalog.md](references/model-catalog.md)로 등급 → 모델 ID를 매핑한다.
4. 플랫폼 가이드를 읽는다: [claude-code.md](references/claude-code.md) | [cursor.md](references/cursor.md) | [codex.md](references/codex.md) | [windsurf.md](references/windsurf.md).

### 자리표시자 치환

템플릿 파일을 쓰기 전에 치환한다:

| 자리표시자 | 카탈로그에서 해석 |
|-------------|---------------------|
| `{{TIER_FAST}}` | 도구의 `fast` 행 |
| `{{TIER_BALANCED}}` | `balanced` 행 |
| `{{TIER_BALANCED_THINKING}}` | `balanced-thinking` 행 |
| `{{TIER_HIGH_THINKING}}` | `high-thinking` 행 |

Windsurf 부분 병합: 자리표시자 치환 없음 (tier 이름은 가이드로만 사용).

### 템플릿 소스 경로

| 도구 | 템플릿 |
|------|--------|
| `cursor` | `templates/cursor/` |
| `claude-code` | `templates/claude-code/` |
| `codex` | `templates/codex/` |
| `windsurf` | `templates/windsurf/` |

스킬 루트: 이 `SKILL.md`가 있는 디렉터리(`agent-model-optimizer` 폴더).

---

## 4단계: 충돌 정책

충돌이 있으면 물어본다. 단, 사용자가 이미 "전부 덮어써" 등으로 지시했으면 생략.

| 정책 | 동작 |
|------|------|
| `merge` (기본) | 새 파일 작성. 부분 파일은 구분자 블록으로 병합 |
| `overwrite` | 파일 전체 교체 |
| `skip` | 기존 파일 그대로 둠 |
| `field-merge` | 기존 에이전트 파일의 `model:`만 갱신 |

커스터마이즈된 파일을 **말없이 덮어쓰지 않는다.**

### 부분 병합 규칙

구분자:

```markdown
<!-- agent-model-optimizer:start -->
...
<!-- agent-model-optimizer:end -->
```

| 대상 | 동작 |
|------|------|
| `CLAUDE.md` | 구분자 블록 삽입 또는 교체. 새 파일이면 `## 모델 라우팅` 맥락 추가 |
| `AGENTS.md` | `## Agents` 아래 구분자 블록 삽입 또는 교체 |
| `.windsurfrules` | 구분자 블록 추가 또는 교체 |

`merge`로 재실행하면 구분자 사이 내용만 교체한다.

codex 부분 병합: 사용자가 요청하지 않은 에이전트의 `###` 섹션은 뺀다(선택 에이전트를 확인하지 않았으면 기본 3개만 유지).

---

## 5단계: 생성

### cursor

1. `templates/cursor/rules/model-routing.mdc` → `.cursor/rules/model-routing.mdc`
2. 선택한 각 에이전트에 대해 자리표시자를 치환해 `templates/cursor/agents/<이름>.md` → `.cursor/agents/<이름>.md`

### claude-code

1. 선택한 각 에이전트에 대해 `templates/claude-code/agents/<이름>.md` → `.claude/agents/<이름>.md`
2. `templates/claude-code/CLAUDE.md.partial`을 `CLAUDE.md`에 병합

### codex

1. `templates/codex/AGENTS.md.partial`로 내용 구성(요청한 에이전트만)
2. `AGENTS.md`에 병합

### windsurf

1. `templates/windsurf/windsurfrules.partial`을 `.windsurfrules`에 병합

상위 디렉터리가 없으면 생성한다.

---

## 6단계: 요약

사용자의 언어로 제시한다:

1. **라우팅 표**: 에이전트/작업 | 등급 | 해석된 모델 ID (또는 Windsurf 가이드)
2. **작성된 파일**: 경로와 병합/덮어쓰기/건너뛰기 동작
3. **내장 참고**(Cursor / Claude Code): `explore`, `shell` 등을 언제 쓰는지
4. **조정 방법**: 스킬 리포의 `routing-matrix.md`에서 등급을, `model-catalog.md`에서 모델 ID를 수정한 뒤 재실행

### 요약 예시

```
Cursor 모델 라우팅 설정 완료 (프로젝트, balanced).

| 에이전트 / 작업     | 등급              | 모델                              |
|---------------------|-------------------|-----------------------------------|
| explorer            | fast              | composer-2.5-fast                 |
| reviewer            | balanced-thinking | claude-4.6-sonnet-medium-thinking |
| tester              | balanced          | claude-4.6-sonnet-medium-thinking |
| explore (내장)      | 제품 기본값       | 빠른 탐색에 사용                  |
| shell (내장)        | 제품 기본값       | 터미널 작업에 사용                |

파일: .cursor/rules/model-routing.mdc, .cursor/agents/{explorer,reviewer,tester}.md
```

---

## 도구별 출력 매트릭스

| 도구 | 생성 파일 |
|------|-----------|
| Cursor | `.cursor/rules/model-routing.mdc`, `.cursor/agents/*.md` |
| Claude Code | `.claude/agents/*.md`, `CLAUDE.md` (섹션) |
| Codex | `AGENTS.md` (섹션) |
| Windsurf | `.windsurfrules` (섹션) |

---

## 추가 자료

- [routing-matrix.md](references/routing-matrix.md): 작업 → 등급
- [model-catalog.md](references/model-catalog.md): 등급 → 모델 ID
- [claude-code.md](references/claude-code.md)
- [cursor.md](references/cursor.md)
- [codex.md](references/codex.md)
- [windsurf.md](references/windsurf.md)
- [DESIGN.md](DESIGN.md): 전체 아키텍처

---

## 유지보수 (스킬 작성자용)

| 변경 | 수정 대상 |
|------|-----------|
| 공급자 신모델 | `references/model-catalog.md`만 |
| 새 작업 유형 | `references/routing-matrix.md` + 필요 시 템플릿 에이전트 |
| 도구 포맷 변경 | `references/<도구>.md` + 영향받는 템플릿 |
