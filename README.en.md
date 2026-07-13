# Design User Interfaces

[한국어](README.md) | [English](README.en.md)

## Summary

`design-user-interfaces` turns a request for a new screen into a complete interface people can actually use, not just a polished mockup. It works out what users need to see and do, then includes the relevant loading, empty, error, permission, and mobile states.

When a brand or design system already exists, the result keeps that identity. When it does not, the product purpose and environment drive the direction. The skill reduces unsupported numbers, empty template cards, and test controls that leak into the product so the result is ready to review and continue building.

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

- You want to turn a product idea into a real landing page, dashboard, or app screen.
- An existing interface no longer fits its purpose and needs a new information structure and user flow.
- You need a result that handles loading, empty, error, permission, and mobile states instead of only the happy path.
- You want to add a new screen without losing the existing brand or design system.

Do not use it for small style edits, mechanical implementation of a settled detailed specification, read-only interface review, CLI or email work, or standalone graphics.

## Support

[![Buy Me A Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://www.buymeacoffee.com/perhapsspy)

## License

[MIT](LICENSE)
