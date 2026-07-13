# 결정 기록

**2026-07-13**

- **Background:** 사후 UI 정리 스킬은 AI가 이미 기본값 중심으로 화면을 만든 뒤에야 개입한다.
- **Decision:** 새 스킬은 UI 생성과 큰 재설계에 직접 trigger하고, 화면 표현 계층의 설계·구현·중간 렌더 검증을 함께 소유한다.
- **Why:** 디자인 결정만 넘기면 구현 단계에서 generic 콘텐츠·카드·장식으로 퇴행할 수 있고, 기존 `purpose-fit-design`을 전면 제작 프레임워크로 키우면 책임이 흐려진다.
- **Impact:** 플러그인 편입 전 독립 프로토타입으로 검증하며, 기존 스킬과 generated plugin snapshot은 변경하지 않는다.

**2026-07-13**

- **Background:** 표면 패턴 scanner는 빠르지만 실제 사용자 과업, 상태, 접근성, 브랜드 의도를 판정하지 못한다.
- **Decision:** 초기 프로토타입에는 scanner를 넣지 않고 source·render·interaction·provenance·human judgment 근거를 분리한다.
- **Why:** 검증되지 않은 정규식 규칙이 디자인 verdict나 자동 수정 권한으로 오해되는 것을 막기 위해서다.
- **Impact:** 반복되는 실제 실패 신호가 쌓인 뒤에만 후보 위치를 찾는 companion script를 검토한다.

**2026-07-13**
- 초기 forward-test는 근거 없는 주장과 상태 누락은 막았지만, 중복 kicker와 순서 없는 번호 같은 새 장식 motif를 남겼다.
- 장식 후보를 단순 경고로 두지 않고, existing brand evidence나 정보·상호작용 역할이 없는 AI 생성 motif는 생략하며 첫 styled render 뒤 삭제 검사를 수행한다.
- 장식을 마지막에 추가한다는 순서 규칙만으로는 이미 추가한 장식을 스스로 제거하게 만들지 못했기 때문이다.
- 스킬은 설명 가능한 장식을 허용하되, 정보·조작·정체성 손실 없이 제거 가능한 표현에는 유지 근거를 요구한다.

**2026-07-13**
- 1라운드에서 장식 삭제 검사만으로는 새 motif와 화면 유형 변형을 막지 못했다.
- 스타일링 전 1~2문장 surface contract를 고정하고, structure·styled checkpoint에서 목적 보존을 확인하며 AI가 새로 만든 motif만 역할 근거가 없으면 생략한다.
- 특정 미학의 blacklist보다 제품 작업 화면이 viewport에 따라 marketing page로 변하거나 clean style이 새 기본값이 되는 원인을 직접 막기 위해서다.
- 기존 디자인 시스템 motif는 재심사하지 않고, 큰 재설계에서만 checkpoint artifact를 요구해 의도적 identity와 작은 작업의 비용을 보존한다.

**2026-07-13**
- 2라운드에서 strong identity가 근거 규율을 약화시키고, 비정상 상태가 기존 작업 surface를 통째로 대체하는 실패가 관찰됐다.
- 금칙어를 늘리지 않고 사실로 읽히는 식별자·운영 metadata·기간·상태 이유·오류 원인에 provenance 경계를 적용하며, 상태는 영향받은 범위만 대체하고 필요한 task·recovery 맥락을 유지한다.
- 두 실패는 미학이 아니라 콘텐츠 의미와 상태 영향 범위의 소유권 문제이며, 이 경계는 의도적 brand와 정당한 full-page takeover를 허용한다.
- SKILL.md 제작 흐름과 interface-evidence reference에 두 최소 규칙을 추가하고, 강한 identity의 시각 체계는 유지했다.

**2026-07-13**
- 세 라운드와 여섯 유형의 forward sample에서 새로운 공통 문제는 3라운드에 test harness·검증 증거 경계로 수렴했고 routing 경계는 안정적으로 분리됐다.
- 추가 미학별 샘플을 계속 늘리기보다 prototype을 experimental 편입 후보로 판정하고, 실제 플러그인 clean install 뒤 새 화면 한 건으로 최종 smoke test한다.
- 현재 남은 위험은 설계 철학보다 설치·자동 trigger·최종 보강 규칙의 fresh-agent 적용 여부이며, 이는 prototype 안에서 비슷한 샘플을 더 만드는 것보다 편입 환경에서 더 잘 검증된다.
- 이번 작업에서는 plugin·global install·commit을 변경하지 않고 독립 repo의 skill candidate와 검증 기록만 유지한다.

**2026-07-13**
- 플러그인 편입 전에 prototype을 sibling skill source 저장소와 같은 독립 repo 계약으로 정리해야 한다는 사용자 정정이 있었다.
- 영문 runtime 파일을 배포 정본, frontmatter 없는 `*.ko.md`를 한국어 페어로 두고, root 문서·task 기록·routing fixture와 export 대상 `skills/design-user-interfaces/`의 책임을 분리한다.
- Project Legibility source-lock는 clean main, canonical origin과 pushed HEAD를 요구하므로 local repo-ready와 plugin-ready를 같은 단계로 취급할 수 없다.
- 이번 단계는 main의 로컬 source repo와 첫 커밋까지만 소유하고 remote 생성·push·source-lock 수정은 후속 승인으로 남긴다.

**2026-07-13**
- 공개 설명이 사용자가 얻는 결과보다 내부 구현 순서와 검증 절차를 앞세운다는 사용자 정정이 있었다.
- README와 UI metadata는 완성된 usable interface, 필요한 상태, 기존 brand 보존과 사용 상황을 먼저 설명하고, 실행 절차는 runtime skill 본문만 소유한다.
- 사용자는 스킬을 고를 때 내부 제작 방식보다 무엇을 부탁할 수 있고 어떤 결과를 받는지 먼저 알아야 하며, routing description은 그 관점에서도 trigger 경계를 유지할 수 있다.
- README pair, frontmatter description, `agents/openai.yaml`과 skill direction을 outcome-first 문구로 맞춘다.
