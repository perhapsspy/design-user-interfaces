# AGENTS.md

- 이 저장소는 `design-user-interfaces` 독립 스킬 리포다.
- 장기·재개 가능한 작업 맥락만 `$project-context` 기준으로 남긴다.
- 배포 스킬 계약은 `skills/design-user-interfaces/SKILL.md`에 둔다.
- `SKILL.md`와 runtime reference는 영어 정본, `*.ko.md`는 frontmatter 없는 한국어 페어로 유지한다.
- 명시적으로 영어가 필요한 파일을 제외하면 한국어를 기본으로 쓴다.

## 역할 경계

- README는 소개, 로컬 설치, 사용 진입점과 라이선스 안내를 맡는다.
- `docs/skill-direction.md`는 제품 방향과 진화 기준을 맡는다.
- `docs/tasks/**`는 현재 작업 상태와 검증 기록을 맡고 runtime 계약이 되지 않는다.
- `tests/routing/**`는 standalone trigger 회귀 사례를 맡는다.
- `skills/design-user-interfaces/`에는 플러그인으로 내보낼 runtime 파일만 둔다.
