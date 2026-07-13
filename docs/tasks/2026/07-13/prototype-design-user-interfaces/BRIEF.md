# Design User Interfaces 스킬 프로토타입

## Goal

- AI가 화면을 생성하는 시작점부터 목적·콘텐츠·구조·시각 체계·상태·렌더 순서를 지키게 하는 독립 스킬 후보를 만들고 실제 요청에서 검증한다.

## Scope

- 화면 기반 웹·모바일·데스크톱 인터페이스의 신규 생성과 큰 재설계를 대상으로 한다.
- Project Legibility 플러그인 편입과 release는 이번 프로토타입 검증 뒤 별도 결정한다.

## Current Understanding

- 사후 anti-slop review는 개입 시점이 늦다. 스킬은 사용자가 일반적인 UI 생성 요청을 했을 때 별도 경고 문구 없이 trigger해야 한다.
- `purpose-fit-design`은 작은 초기 적합성 게이트이므로 제작 전체를 흡수하지 않고 clear specialist인 새 스킬이 직접 진입한다.
- source scan과 표면 패턴은 보조 신호이며, 실제 콘텐츠·상태·렌더 검증보다 앞설 수 없다.

## Current State

- 독립 스킬 리포의 루트 문서, 라이선스와 운영 계약이 sibling 저장소 역할 관례를 따른다.
- 영문 `SKILL.md`와 runtime reference가 배포 정본이고, frontmatter 없는 `*.ko.md`가 한국어 페어다.
- 공개 README와 UI metadata는 내부 제작 순서보다 사용자가 얻는 결과와 사용 상황을 먼저 설명한다.
- dogfood 기록은 task에, trigger 회귀는 `tests/routing/`에 남고 플러그인 export 대상은 `skills/design-user-interfaces/`로 제한된다.
- skill validator, 13개 routing fixture schema, 내부 링크와 project-context runtime shape가 저장소 검증 경계를 이룬다.
- remote 생성, push와 Project Legibility source-lock 편입은 후속 승인 범위다.

## Next Step

- remote publish 또는 Project Legibility source-lock 편입을 진행하기로 할 때 다시 연다.

## Working Boundary

- `skills/design-user-interfaces/`
- `tests/routing/`
- `README.md`
- `docs/skill-direction.md`
