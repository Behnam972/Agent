# UI Prototype

Use this path to explore what an interface should look like.

## Process
1. State the question and target route/surface.
2. Default to three structurally distinct variants; cap at five.
3. Prefer embedding variants in an existing page so they share real context and data. Create a throwaway route only when no suitable host page exists.
4. Use the existing component library, tokens, and styling conventions.
5. Differentiate hierarchy, layout, and primary affordance—not merely colors or copy.
6. Add a development-only switcher, ideally URL-addressable with `?variant=`, and keyboard support where appropriate.
7. Stub mutations; do not connect exploratory UI to real financial or destructive operations.
8. Capture the chosen direction and rationale. Reimplement the winner properly and remove throwaway switchers/losing variants from production.

## Anti-patterns
- Superficial variations.
- Forcing all variants into one shared layout.
- Real backend mutations.
- Promoting prototype code directly without production-quality review and tests.
