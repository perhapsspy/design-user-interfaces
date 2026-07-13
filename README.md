# Design User Interfaces

[한국어](README.md) | [English](README.en.md)

## 요약

`design-user-interfaces`는 새 화면을 부탁할 때 보기 좋은 시안 하나가 아니라 실제로 사용할 수 있는 완성된 인터페이스를 만들어 줍니다. 무엇을 보여주고 어떤 행동을 가능하게 해야 하는지 정리하고, 필요한 로딩·빈 화면·오류·권한 상태와 모바일 화면까지 함께 챙깁니다.

기존 브랜드나 디자인 시스템이 있으면 그 정체성을 살리고, 없으면 제품 목적과 사용 환경에 맞는 방향을 잡습니다. 근거 없는 숫자, 내용 없는 카드와 테스트용 조작부가 제품 화면에 섞이는 일을 줄여 바로 검토하고 이어서 개발할 수 있는 결과를 남깁니다.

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

- 제품 아이디어를 실제 랜딩 페이지, 대시보드 또는 앱 화면으로 만들고 싶을 때
- 기존 화면이 사용 목적과 맞지 않아 정보 구조와 사용자 흐름부터 다시 만들고 싶을 때
- 정상 화면 하나가 아니라 로딩, 빈 화면, 오류, 권한 상태와 모바일까지 준비된 결과가 필요할 때
- 기존 브랜드와 디자인 시스템을 유지하면서 새로운 화면을 추가하고 싶을 때

작은 스타일 수정, 확정된 상세 스펙의 기계적 구현, 읽기 전용 화면 리뷰, CLI·이메일·순수 그래픽 작업에는 사용하지 않습니다.

## 지원

[![Buy Me A Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://www.buymeacoffee.com/perhapsspy)

## 라이선스

[MIT](LICENSE)
