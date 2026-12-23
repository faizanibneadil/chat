# AI Agent

For any Payload-related work, reference the skill at `apps/chat/node_modules/payload/skills/payload/SKILL.md`.

Before using ui-sdk, follow the `ui-sdk` skill if it's installed, and read `packages/ui/node_modules/@ui-sdk/react/docs/llms.txt`. To build a new component, also search `packages/ui/node_modules/@ui-sdk/react/docs/core.md` by heading, and read `rendering.md` next to it.

Shared code lives in two workspace packages:

- `packages/ui` (`@repo/ui`): reusable components built on ui-sdk. One file per component in `src/`, imported as `@repo/ui/button`. Apps import `@repo/ui/styles.css` once, in the root layout.
- `packages/tailwind` (`@repo/tailwind`): Tailwind CSS, the shared theme and the PostCSS config.
