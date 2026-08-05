# Windsurf 플랫폼 가이드

## 출력 경로

| 템플릿 | 대상 |
|--------|------|
| `templates/windsurf/windsurfrules.partial` | `.windsurfrules` (병합) |

## 한계

Windsurf는 Claude Code(`.claude/agents/`)나 Cursor(`.cursor/agents/`)처럼 `.windsurfrules`에서 서브에이전트별 모델 ID를 **지원하지 않는다**. 이 스킬이 생성하는 것:

- **행동 라우팅 규칙**: 어떤 작업 유형에 경량/유능 모델을 써야 하는지
- **tier 라벨**(`fast`, `balanced` 등): 사용자가 Windsurf 모델 선택기에서 맞출 가이드

생성 후 요약에서 정직한 기대치를 세운다: 특정 워크플로에서는 사용자가 Cascade Fast vs Pro를 직접 골라야 할 수 있다.

## 부분 병합: .windsurfrules

구분자 블록을 교체 또는 추가:

```markdown
<!-- agent-model-optimizer:start -->
...
<!-- agent-model-optimizer:end -->
```

`{{TIER_*}}` 치환 없음. tier 이름은 읽기 가이드로 나타난다([model-catalog.md](model-catalog.md)의 Windsurf 섹션 참고).

## 생성 체크리스트

- [ ] `windsurfrules.partial`을 `.windsurfrules`에 병합
- [ ] 등급별 수동 모델 선택 힌트 요약
- [ ] 같은 실행에서 `.cursor/`나 `.claude/` 파일을 쓰지 않음
