# Design User Interfaces

[한국어](README.md) | [English](README.en.md)

## 요약

`design-user-interfaces`는 AI가 화면부터 꾸미기 전에 사용자 과업, 실제 콘텐츠, 정보 구조와 상태를 먼저 결정하게 합니다. 새 웹·모바일·데스크톱 화면이나 큰 재설계를 구현하면서 제품 맥락을 유지하고, 실제 렌더와 핵심 상호작용까지 확인합니다.

특정 색상이나 스타일을 금지하는 사후 검사기가 아닙니다. 설명되지 않은 기본값, 근거 없는 주장과 테스트 편의가 제품 디자인으로 굳어지는 일을 제작 시작점에서 줄이는 스킬입니다.

## 빠른 시작

**로컬 설치**

저장소 루트에서 스킬 폴더를 Codex 스킬 디렉터리로 복사합니다.

```bash
cp -R skills/design-user-interfaces "${CODEX_HOME:-$HOME/.codex}/skills/"
```

**바로 사용**

```text
$design-user-interfaces 반품 예외를 검토하고 처리하는 운영 화면을 새로 설계하고 구현해줘.

$design-user-interfaces 기존 디자인 시스템으로 새 권한 관리 화면을 만들어줘.

$design-user-interfaces 모바일 앱의 첫 실행과 권한 요청 흐름을 상태까지 포함해 만들어줘.
```

## 이런 때 사용

- landing page, dashboard 또는 앱 화면의 레이아웃·위계·콘텐츠·시각 방향이 열려 있을 때
- 기존 화면을 정보 구조와 사용자 흐름부터 크게 재설계할 때
- 정상 화면뿐 아니라 loading, empty, error, permission과 좁은 화면까지 함께 구현해야 할 때
- 기존 token과 component를 지키면서 새 화면의 구조와 상태를 결정해야 할 때

작은 스타일 수정, 확정된 상세 스펙의 기계적 구현, 읽기 전용 화면 리뷰, CLI·이메일·순수 그래픽 작업에는 사용하지 않습니다.

## 지원

[![Buy Me A Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://www.buymeacoffee.com/perhapsspy)

## 라이선스

[MIT](LICENSE)
