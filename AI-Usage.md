# AI Usage Log

Used Claude to explain how to implement a dark-mode for the website

|

### v0.4.0 — UI visual refresh, dark mode, component polish (PR #2)

| File | Drafted by AI | Human verification |
|---|---|---|
| `2850final project/src/main/resources/static/css/styles.css` | Whole-file rewrite (~767 added lines): semantic color tokens, light/dark theme variables, `:focus-visible` rings, animation keyframes (`shimmer`, `bubble-in`, `toast-in`, `skeleton`), card hover lift, modal scale-in + backdrop blur, mobile drawer styles, tablet breakpoint, `prefers-reduced-motion` rule, print stylesheet | Charlie Wu ran `./gradlew run`, navigated every page, tested light/dark toggle, resized to <840 px and <480 px in Chrome DevTools, confirmed no console errors, no layout regressions. |
| `2850final project/src/main/resources/static/js/app.js` | Added `initTheme()` (theme-toggle handler with localStorage persistence + flash-of-wrong-theme prevention) and `initSidebarDrawer()` (mobile drawer open/close logic) | Charlie Wu tested theme persistence across reloads, drawer open via hamburger, close via backdrop / Escape / nav-link click. |
| `2850final project/src/main/resources/templates/auth/login.html` | Inserted floating theme-toggle button (3 lines) | Charlie Wu visually verified position and dark-mode contrast. |
| `2850final project/src/main/resources/templates/{subscriber,professional}/*.html` (10 files) | Inserted hamburger toggle, sidebar backdrop, and theme-toggle button (3 lines added per file via a Python script) | Charlie Wu spot-checked dashboard, diary, recipes, professional dashboard, professional client-detail. |

### v0.4.1 — Codespace devcontainer (PR #3)

| File | Drafted by AI | Human verification |
|---|---|---|
| `.devcontainer/devcontainer.json` | Whole file: pinned JDK 17 base image, port 8080 forward + auto-open-browser, `postCreateCommand` to warm Gradle, recommended VS Code extensions | Charlie Wu validated against the project's `build.gradle.kts` `jvmToolchain(17)` requirement and confirmed the structure follows the official devcontainer schema. |

### v0.4.2 — AI acknowledgment & code comments (this PR)

| File | Drafted by AI | Human verification |
|---|---|---|
| Header comments in `styles.css` and `app.js` | Wording of the AI-acknowledgment block | Charlie Wu reviewed the wording and confirmed it accurately describes what AI did and what the human did. |
| `AI_USAGE.md` (this file) | Initial structure and entries | Charlie Wu reviewed every entry for accuracy. |

### v0.6.0 — Warm wellness redesign + animated login background (closes #40)

| File | Drafted by AI | Human verification |
|---|---|---|
| `2850final project/src/main/resources/static/css/styles.css` | Whole-file rewrite (~900 lines): the team chose the new design direction (warm cream / sage / terracotta wellness consumer feel) and Charlie Wu specified the must-have constraints (no class-name changes, dark mode preserved, animated login background); AI drafted the token system, the per-component restyling, the animated `::before` / `::after` blob keyframes on `.auth-body`, the dark-mode inversion, and the responsive breakpoints. | Charlie Wu walked every page in light + dark + the <840 px drawer, verified the animated login background renders without jank and respects `prefers-reduced-motion`, confirmed all 21 tests still pass, confirmed the v0.4.x JS (theme toggle, mobile drawer, food-search modal, star-rating) still works. |
| `DESIGN_DECISIONS.md` (new entry D-12) | Wording of the design-rationale entry. | Charlie Wu cross-checked the entry against why the team actually wanted to retire v0.5.0. |
| `CHANGELOG.md` (v0.6.0 entry) | The narrative paragraph and bullet list. | Charlie Wu confirmed the description matches the team's reasoning. |

### v0.5.1 — Food-search hint and threshold (closes #38)

| File | Drafted by AI | Human verification |
|---|---|---|
| `src/main/resources/templates/subscriber/diary.html` | The wording of the inline hint (`"Type at least 3 letters to search. Try ban, chi, or oat."`) and the `aria-describedby` wiring. | Charlie Wu read the seeded food list and chose the example terms (`ban`, `chi`, `oat`) so the hint examples actually return results. |
| `src/main/resources/static/js/app.js` | Pulling the magic number `2` out into a named `MIN_QUERY_LEN = 3` constant, plus the comment linking the threshold back to the hint in the template. | Charlie Wu confirmed the new threshold matches the hint exactly. |

### v0.5.0 — Anthropic-inspired visual identity refresh (closes #36)

| File | Drafted by AI | Human verification |
|---|---|---|
| `2850final project/src/main/resources/static/css/styles.css` | Whole-file rewrite (~700 lines): the team supplied the Anthropic design reference (`tokens.json`, `variables.css`, `theme.css`, `DESIGN.md`) and the design direction; AI translated those tokens onto the existing class-name surface so the templates needed no edits. AI generated: the semantic-token mapping, the dark-mode inversion, the per-component restyling (buttons, cards, sidebar, forms, modal, toast, skeleton, macro/recipe/chat/table components), the underline-emphasis utility, the responsive breakpoints. | Charlie Wu walked every page in light and dark themes, tested the mobile drawer (`<840 px`), verified the hover / focus / active states on buttons, confirmed inputs and tables render correctly, and that all v0.4.x JS (theme toggle persistence, mobile drawer, food-search, modal) still works. |
| `DESIGN_DECISIONS.md` (new entry D-11) | Wording of the design-rationale entry (what / why / trade-offs / alternatives). | Charlie Wu cross-checked the rationale against the team's actual reasoning for picking the Anthropic style over alternatives. |
| `CHANGELOG.md` (v0.5.0 entry) | The narrative paragraph and the bullet list of changes. | Charlie Wu confirmed the narrative matches what the team actually did (studied Anthropic's public reference, applied it as a learning exercise to the existing class surface). |






