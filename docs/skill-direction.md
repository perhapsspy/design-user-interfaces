# 스킬 방향

## 목적

- AI가 화면부터 꾸미기 전에 사용자 과업, 실제 콘텐츠, 정보 구조와 관련 상태를 먼저 결정하게 한다.
- 새 화면과 큰 재설계가 제품의 surface, 기존 디자인 체계와 증거 경계를 유지한 채 실제 렌더 검증까지 이어지게 한다.

## 유지할 것

- `근거 -> 구조 -> 시각 체계 -> 상태 -> 렌더 -> 장식` 순서를 유지한다.
- 특정 미학을 금지하지 않고 새 선택에 정보·상호작용·정체성 역할을 요구한다.
- 기존 token, component와 의도적인 brand expression을 우선 보존한다.
- 수치뿐 아니라 식별자, 운영 metadata와 오류 원인도 사실성 검증 대상으로 다룬다.
- 상태와 viewport가 바뀌어도 핵심 사용자 과업과 surface 종류를 유지한다.
- 작은 화면에는 작은 절차, 큰 재설계에는 명시적인 checkpoint를 적용한다.

## 피할 것

- 완성된 화면을 사후에 검사하는 anti-slop scanner로 축소하는 방향.
- gradient, card, 특정 서체나 색상을 금지하는 미학 법전으로 키우는 방향.
- 모든 화면에 같은 상태와 viewport matrix를 의례적으로 강제하는 방향.
- 디자인 시스템, source ownership, async freshness와 일반 코드 구조 전문 스킬을 흡수하는 방향.
- dogfood 사례와 실험 연대기를 runtime `SKILL.md`에 계속 추가하는 방향.

## 수정 기준

- 공개 README와 UI metadata는 내부 제작 절차보다 사용자가 얻는 결과와 도움이 필요한 상황을 먼저 설명한다.
- 실제 생성 작업에서 같은 miss, over-trigger, surface drift 또는 증거 과장이 반복될 때만 runtime 계약을 수정한다.
- 한 샘플의 취향 문제보다 여러 domain에서 재현되는 의미 경계를 우선 고친다.
- 새 규칙은 의도적인 브랜드 표현과 정당한 예외를 허용하는 최소 경계여야 한다.
- 영문 base skill과 runtime reference를 정본으로 유지하고 한국어 페어는 의미와 trigger 경계를 보존한다.
- 저장소 문서와 task 기록은 runtime 사용 계약을 대신하지 않는다.
