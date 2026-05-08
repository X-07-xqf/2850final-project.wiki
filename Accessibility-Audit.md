# Accessibility Audit

## Target
WCAG 2.1 AA, driven by user story #14:
> *As a user using a screen reader or keyboard, I want to navigate the app
> with focus indicators, ARIA labels, and `prefers-reduced-motion` honoured,
> so that my disability does not block me from logging food.*

## What we tested

| Area | How |
|---|---|
| Keyboard navigation | Manual walkthrough — tab through every page, escape closes modals, arrow keys on tab strips, Enter submits forms |
| Screen reader | macOS VoiceOver on login, dashboard, diary, recipes, messages, goals |
| Colour contrast | Lighthouse Accessibility audit on every page, light + dark themes |
| Reduced motion | macOS System Settings → Reduce Motion toggled on, verified all auto-animations stop |
| Touch targets | Manual measure on iPhone 13 viewport — every interactive element ≥ 44 × 44 px |
| Forms | Label association via `for` / `id`, error announcement |
| Mobile | iOS Safari real device — input font 16 px (no auto-zoom), `100dvh` (no URL bar cut), overscroll-behavior on modals |

## Tools

- Chrome DevTools Lighthouse — Accessibility audit
- axe DevTools browser extension
- macOS VoiceOver
- Manual keyboard-only walkthrough
- Real-device test: iPhone 13, Chrome 124 / Safari

## Findings → fixes

| Issue | Fix | Shipped in |
|---|---|---|
| Star-rating buttons missing `aria-pressed` | Added `aria-pressed` toggle | #62 |
| Login error not announced to screen readers | Added `role="alert"` + `aria-live="assertive"` | #62 |
| Inactive sidebar links failed contrast in dark mode | Tokenised colour, bumped contrast | #62, #71 |
| Keyboard focus not visible on cards / buttons | `:focus-visible` 2 px outline globally | #62 |
| No skip-link for keyboard users | Added `Skip to main content` on every authenticated page + landing | #62 |
| Images missing intrinsic dimensions (CLS) | Added `width` / `height` on every `<img>` | #62 |
| Animations triggered for users with reduced-motion preference | Universal `@media (prefers-reduced-motion: reduce)` clamp | #68 |
| iOS Safari inputs zoomed unexpectedly on focus | Bumped input font to 16 px on `<= 840 px` | #140 |
| Mobile sidebar drawer un-clickable when open | Fixed `isolation: isolate` stacking context | #138 |
| Mobile tap targets too small | Larger paddings, full-width filter selects | #134 |

## WCAG 2.1 AA criteria covered

| SC | Title | Evidence |
|---|---|---|
| 1.1.1 | Non-text Content | Every `<img>` has `alt`; decorative SVGs are `aria-hidden="true"`; icon-only buttons have `aria-label` (theme toggle, menu toggle, chat send, back arrow) |
| 1.3.1 | Info and Relationships | Semantic `<h1>`–`<h3>`, `<nav>`, `<main>`; `aria-labelledby` on dialogs; `role="tablist" / "tab" / "tabpanel"` on auth tabs |
| 1.4.3 | Contrast (Minimum) | Lighthouse pass in light + dark themes |
| 1.4.10 | Reflow | `clamp()` padding, no horizontal scroll below 320 CSS px |
| 1.4.11 | Non-text Contrast | Focus ring + button outlines ≥ 3 : 1 |
| 2.1.1 | Keyboard | Every interactive element reachable; Escape closes modals + drawer |
| 2.4.1 | Bypass Blocks | `Skip to main content` on every page |
| 2.4.7 | Focus Visible | `:focus-visible` 2 px outline globally |
| 2.5.5 | Target Size (AAA) | ≥ 44 × 44 px on mobile (`<= 840 px`) |
| 3.2.4 | Consistent Identification | Unified button styles across pages |
| 3.3.1 | Error Identification | Login error has `role="alert"` |
| 4.1.2 | Name, Role, Value | `aria-label` on icon-only buttons; `aria-pressed` on toggles; `aria-expanded` on menu toggle |
| 4.1.3 | Status Messages | Toast region uses `aria-live="polite"`; chat scroll is `role="log" aria-live="polite"`; progress bars use `aria-valuemin / max / now` |

## Known limitations

- Manual + Lighthouse only. Not a formal third-party accessibility audit.
- Screen-reader pass was VoiceOver only — no NVDA / JAWS test.
- Calorie ring and weekly chart use SVG; raw numbers are rendered alongside as text fallback for screen readers, but the chart itself has no `<title>` element.
- Recipe cover emojis are decorative (`aria-hidden="true"`); the recipe title carries the meaning.

## How a marker can verify

```
Open Chrome DevTools → Lighthouse → Accessibility, run on:
  https://two850final-project.onrender.com/login
  https://two850final-project.onrender.com/dashboard   (after sign-in)
  https://two850final-project.onrender.com/diary
  https://two850final-project.onrender.com/recipes
```

Look for a green Accessibility score with no Critical findings.
