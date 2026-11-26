# Material 3 Expressive UI Implementation

PTShot's desktop interface is a dedicated **Electron + React** application rather than a reskinned Tkinter UI. The existing Python screenshot and upload pipeline runs as an isolated child worker communicating over JSON-lines stdio, without requiring any local HTTP server or remote UI assets.

## Design System

- **Library & version**: Built on `@kyralabs/m3e-react`, `m3e-css`, and `m3e-tokens` pinned to `1.8.0`, targeting **Material 3 Expressive** (modeled after Jetpack Compose Material3 `1.5.0-beta01`). Note that M3 Expressive Web is an independent open-source implementation and not an official Google product.
- **Native component usage**: Navigation rails, buttons, connected button groups, text fields, switches, dialogs, snackbars, and progress/loading indicators all use the library's Expressive components directly.
- **Motion & interaction fidelity**: Upstream spring motion, shape morphing, focus indicators, state layers, minimum touch/click targets, and reduced-motion behavior are preserved intact. Application CSS handles layout only and does not override component internals with custom approximations.
- **Typography, icons & color**: Uses semantic color roles, expressive corner scales, container surfaces, emphasized typography, and locally bundled **Google Sans Flex** and **Material Symbols Rounded**. Chinese text falls back cleanly to the local system's Chinese sans-serif font.

## Layout & Navigation

- **Default window**: Opens at `1120 × 820` with a compact navigation rail containing three primary destinations: **Screenshot**, **Results**, and **Settings** (which also houses the project repository link).
- **Focused chrome**: Non-functional decorations, design-system badges, and redundant status badges are omitted so the workspace stays clean and task-oriented.
- **Ergonomic scrolling**: Content panes scroll independently while the primary action button remains anchored outside the scroll region, keeping core actions reachable across Windows DPI scaling settings.

## Accessibility & Verification

Light and dark themes, keyboard navigation, accessible icon button labels, visible focus rings, and `prefers-reduced-motion` support are verified alongside functional end-to-end flows:

```powershell
npm run build
npm test
npm run test:desktop
python -m unittest discover -v
```

Desktop verification exercises the real Python worker, local synthetic-video screenshot capture, result previews, and clipboard export. UI tests inspect the actual rendered component tree across light/dark themes, compact window sizes, and reduced-motion states.

## References

- [Building with Material 3 Expressive](https://m3.material.io/blog/building-with-m3-expressive)
- [Material 3 Button Groups](https://m3.material.io/components/button-groups/overview)
- [Material 3 Motion Guidelines](https://m3.material.io/styles/motion)
- [M3 Expressive Web — React Getting Started](https://m3e.kyralabs.dev/get-started/react/)
- [M3 Expressive Web — Foundations](https://m3e.kyralabs.dev/foundations/)
- [M3 Expressive Web — Upstream Sources](https://github.com/kyra-labs/m3exp-web/blob/main/SOURCES.md)
