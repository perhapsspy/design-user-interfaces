# Design User Interfaces

[한국어](README.md) | [English](README.en.md)

## Summary

`design-user-interfaces` makes an AI decide the user task, real content, information structure, and relevant states before styling a finished screen. It guides new web, mobile, and desktop interfaces or major redesigns through implementation, real rendering, and core interaction checks while preserving the product context.

It is not a post-hoc scanner that bans particular colors or styles. It intervenes at the start of production to reduce unexplained defaults, unsupported claims, and testing conveniences that leak into the product design.

## Quick Start

**Install locally**

From the repository root, copy the skill folder into the Codex skills directory.

```bash
cp -R skills/design-user-interfaces "${CODEX_HOME:-$HOME/.codex}/skills/"
```

**Use**

```text
Use $design-user-interfaces to design and build an operations screen for reviewing return exceptions.

Use $design-user-interfaces to create a new permission-management screen within the existing design system.

Use $design-user-interfaces to build a mobile first-run and permission-request flow with its relevant states.
```

## Use When

- A landing page, dashboard, or app screen still has open layout, hierarchy, content, or visual-direction decisions.
- An existing interface needs a major redesign starting from information structure and user flow.
- The work must include relevant loading, empty, error, permission, and narrow-screen states rather than only the happy path.
- A new screen must reuse an existing token and component system while still deciding structure and state behavior.

Do not use it for small style edits, mechanical implementation of a settled detailed specification, read-only interface review, CLI or email work, or standalone graphics.

## Support

[![Buy Me A Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://www.buymeacoffee.com/perhapsspy)

## License

[MIT](LICENSE)
