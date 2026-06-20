# 10f1965f-1e25-47a2-844a-eae3f1c1ecf9 implementation handoff

This archive is the source of truth for turning the design into production code. Start from `mqmhgs80-nobleza-cafe-catalogo.html`, then preserve the visual system, responsive behavior, and interactions found in the exported files.

## Implementation target
- Build production UI from the exported design, not a loose reinterpretation.
- Preserve typography scale, spacing rhythm, color tokens, border radii, shadows, motion timing, and component states.
- Replace static placeholders only when the target app has real data or functional equivalents.
- Keep generated product UI free of Open Design chrome, preview labels, or design-process annotations.
- Treat this handoff as a visual contract: if implementation choices conflict, match the exported pixels and behavior first, then refactor internals.

## Source map
- Primary entry: `mqmhgs80-nobleza-cafe-catalogo.html`
- HTML screens detected: 2
- Stylesheets detected: 0
- Script/component files detected: 0
- Supporting assets detected: 82

## Responsive contract
Validate the implementation across this 2025–2026 viewport matrix:
- Mobile compact: 360×800
- Mobile standard: 390×844
- Mobile large: 430×932
- Foldable / small tablet: 600×960
- Tablet portrait: 820×1180
- Tablet landscape: 1024×768
- Laptop: 1366×768
- Desktop: 1440×900
- Wide desktop: 1920×1080

For responsive web exports, treat these as a modern breakpoint system for one adaptive web experience, not three fixed screenshots. Do not split responsive web into unrelated native app screens unless the project explicitly includes native targets. Use semantic layout thresholds, fluid `clamp()` type/spacing, and container queries where component width matters more than viewport width. Preserve any CSS media queries, container queries, fluid `clamp()` scales, and layout changes already present in the exported files.

## Design fidelity contract
- Extract reusable tokens before writing components: background, surface, foreground, muted text, border, accent, radius, shadow, spacing, type scale, and motion duration/easing.
- Map product screens, in-app modules/components, optional landing page, and optional OS widget surfaces before coding. Keep these surfaces separate in the target architecture.
- Match layout geometry: max-widths, gutters, grid columns, card proportions, sticky/fixed elements, and viewport-specific navigation.
- Preserve real copy, labels, and data shown in the export. Do not replace specific text with generic marketing filler.
- Preserve interactive affordances: hover, focus, pressed, disabled, loading, validation, copy/share, tab/accordion, modal/sheet, and keyboard states where present.
- Preserve accessibility semantics when converting: headings stay hierarchical, controls remain buttons/links/inputs, focus states stay visible.
- Do not keep prototype-only annotations, frame labels, or Open Design chrome in the production UI.

## CJX-ready UX contract
- Use `DESIGN-MANIFEST.json` as the machine-readable map for screens, app modules, OS widgets, landing pages, tokens, interactions, and viewport checks.
- Screen-file-first: when multiple user-facing surfaces exist, implement each HTML screen as its own route/file. Treat `index.html` as a launcher/overview when the manifest marks it that way, not as a combined final UI.
- If `landing.html`, app screens, platform screens, or OS widget files exist, preserve those boundaries in the target app instead of merging them into one page.
- A single self-contained `mqmhgs80-nobleza-cafe-catalogo.html` is acceptable only when the export truly contains one user-facing screen and its CSS/JS are structured enough to extract tokens, components, states, and behavior.
- If separate `css/` or `js/` files exist, treat them as source of truth for token/component/interactions before porting to React, Vue, SwiftUI, Compose, or another target stack.
- In-app modules/components are product UI blocks inside the app. OS widgets are home-screen/lock-screen/quick-access surfaces outside the app. Do not merge those concepts.

## Color and brand contract
- Use the exported design tokens and product/domain context as the color source of truth.
- Do not introduce warm beige / cream / peach / pink / orange-brown background washes unless they are already explicit brand/reference colors in the export.
- No obvious token stylesheet was detected; sample colors from the entry file and convert them into named tokens before coding.

## Implementation sequence for AI coding tools
1. Open `mqmhgs80-nobleza-cafe-catalogo.html` and `DESIGN-MANIFEST.json`; identify every screen file, launcher/overview file, app module, and interaction before coding.
2. If multiple HTML screens exist, map them to separate routes/surfaces first; do not merge `landing.html`, product app screens, platform screens, or OS widgets into one route.
3. Extract a token table from CSS/root styles and inline styles before building framework components.
4. Build product screens and domain-specific in-app modules from largest layout regions down to controls; avoid starting with isolated atoms that lose spatial intent.
5. Port responsive behavior across the modern viewport matrix and test each semantic breakpoint before cleanup.
6. Port interactions and states, then replace static placeholders only with real app data or functional equivalents.
7. Keep optional landing page and OS widget surfaces as separate surfaces if present.
8. Compare final screenshots against the export at 360×800, 390×844, 430×932, 820×1180, 1024×768, 1366×768, 1440×900, and 1920×1080 before declaring done.

## Entry points
- `mqmhgs80-nobleza-cafe-catalogo.html`
- `test-image.html`

## Styles
- None detected

## Scripts/components
- None detected

## Assets and supporting files
- `image-flux-pro-ultra-mqmj4ix8.jpg`
- `image-flux-pro-ultra-mqmj4nzq.jpg`
- `image-flux-pro-ultra-mqmj4so4.jpg`
- `image-flux-pro-ultra-mqmj5q0r.jpg`
- `image-flux-pro-ultra-mqmjbtq3.jpg`
- `image-flux-pro-ultra-mqmjbuc1.jpg`
- `image-flux-pro-ultra-mqmjbud0.jpg`
- `image-flux-pro-ultra-mqmjc30v.jpg`
- `image-flux-pro-ultra-mqmjez3l.jpg`
- `image-flux-pro-ultra-mqmjezrn.jpg`
- `image-flux-pro-ultra-mqmjezsf.jpg`
- `image-flux-pro-ultra-mqmjezsh.jpg`
- `image-flux-pro-ultra-mqmjezsi.jpg`
- `image-flux-pro-ultra-mqmjf7io.jpg`
- `image-flux-pro-ultra-mqmjfc8p.jpg`
- `image-flux-pro-ultra-mqmjtwls.jpg`
- `image-flux-pro-ultra-mqmju4fu.jpg`
- `image-flux-pro-ultra-mqmjugya.jpg`
- `image-flux-pro-ultra-mqmjy4gs.jpg`
- `image-flux-pro-ultra-mqmjy8wz.jpg`
- `image-flux-pro-ultra-mqmjz7xb.jpg`
- `image-flux-pro-ultra-mqmk1tyi.jpg`
- `image-flux-pro-ultra-mqmk1uao.jpg`
- `image-flux-pro-ultra-mqmk23zo.jpg`
- `image-flux-pro-ultra-mqmk2cge.jpg`
- `image-flux-pro-ultra-mqmk2hc3.jpg`
- `image-flux-pro-ultra-mqmk34ct.jpg`
- `image-flux-pro-ultra-mqmk3fpc.jpg`
- `image-flux-pro-ultra-mqmk3ht5.jpg`
- `image-flux-pro-ultra-mqmk3ib9.jpg`
- `image-flux-pro-ultra-mqmk3idk.jpg`
- `image-flux-pro-ultra-mqmk3idl.jpg`
- `image-flux-pro-ultra-mqml8hpt.jpg`
- `image-flux-pro-ultra-mqml8lfu.jpg`
- `image-flux-pro-ultra-mqmledl3.jpg`
- `image-flux-pro-ultra-mqmlele3.jpg`
- `image-flux-pro-ultra-mqmlf9v4.jpg`
- `image-flux-pro-ultra-mqmlfabx.jpg`
- `image-flux-pro-ultra-mqmlfac4.jpg`
- `image-flux-pro-ultra-mqmlfac5.jpg`
- `image-flux-pro-ultra-mqmlg23s.jpg`
- `image-flux-pro-ultra-mqmlg23w.jpg`
- `image-flux-pro-ultra-mqmlg23x.jpg`
- `image-flux-pro-ultra-mqmlgvr7.jpg`
- `image-flux-pro-ultra-mqmlhbep.jpg`
- `image-flux-pro-ultra-mqmlho7a.jpg`
- `image-flux-pro-ultra-mqmli0so.jpg`
- `image-flux-pro-ultra-mqmlifey.jpg`
- `image-flux-pro-ultra-mqmlirsg.jpg`
- `image-flux-pro-ultra-mqmljbt6.jpg`
- `image-flux-pro-ultra-mqmljot5.jpg`
- `image-flux-pro-ultra-mqmlk1n3.jpg`
- `image-flux-pro-ultra-mqmlkeq4.jpg`
- `image-flux-pro-ultra-mqmlkr3m.jpg`
- `image-flux-pro-ultra-mqmll69j.jpg`
- `image-flux-pro-ultra-mqmlllhn.jpg`
- `image-flux-pro-ultra-mqmlly96.jpg`
- `image-flux-pro-ultra-mqmlmgn2.jpg`
- `image-flux-pro-ultra-mqmlmt7b.jpg`
- `image-flux-pro-ultra-mqmln5mk.jpg`
- `image-flux-pro-ultra-mqmlnhx5.jpg`
- `image-flux-pro-ultra-mqmlnwpg.jpg`
- `image-flux-pro-ultra-mqmlo9ep.jpg`
- `image-flux-pro-ultra-mqmlolya.jpg`
- `image-flux-pro-ultra-mqmloyp6.jpg`
- `image-flux-pro-ultra-mqmlpjnx.jpg`
- `image-flux-pro-ultra-mqmlpwz3.jpg`
- `image-flux-pro-ultra-mqmlq9m6.jpg`
- `image-flux-pro-ultra-mqmlqmk8.jpg`
- `image-flux-pro-ultra-mqmlr1pn.jpg`
- `image-flux-pro-ultra-mqmlrgnm.jpg`
- `image-flux-pro-ultra-mqmlrt7j.jpg`
- `image-flux-pro-ultra-mqmls67i.jpg`
- `image-flux-pro-ultra-mqmlsqfi.jpg`
- `image-flux-pro-ultra-mqmlt46s.jpg`
- `image-flux-pro-ultra-mqmltjk4.jpg`
- `image-flux-pro-ultra-mqmltw5z.jpg`
- `image-flux-pro-ultra-mqmlu8jv.jpg`
- `image-flux-pro-ultra-mqmlun8t.jpg`
- `image-flux-pro-ultra-mqmluzg5.jpg`
- `image-flux-pro-ultra-mqmlvbw6.jpg`
- `mqmk99h4-WhatsApp-Image-2026-06-20-at-11.02.37-AM.jpeg`

## Coding checklist for AI tools
1. Inspect `mqmhgs80-nobleza-cafe-catalogo.html` and `DESIGN-MANIFEST.json` first and identify reusable components before coding.
2. Implement each user-facing screen file as its own route/surface; keep launcher, landing, app, platform, and OS widget files separate.
3. Extract design tokens into the target stack: colors, type scale, spacing, radius, shadows, and motion.
4. Implement layout with real 2025–2026 responsive breakpoints, fluid type/spacing, and container-query-aware component behavior; test with no horizontal overflow.
5. Preserve interactive controls, hover/focus/pressed states, form behavior, validation, and copy actions where present.
6. Implement domain-specific in-app modules with real states; do not flatten them into generic cards.
7. Keep landing page, product screens, and OS widget/quick-access surfaces separate when present.
8. Confirm the production result visually matches the exported design before refactoring internals.
9. Reject implementation shortcuts that flatten the design into generic cards, generic gradients, placeholder stats, or framework-default typography.
10. If a detail is ambiguous, keep the exported HTML/CSS/JS behavior rather than inventing a new pattern.
