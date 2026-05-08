# Design Decisions

A log of significant decisions during the project. Each entry follows the
same shape: trigger → decision → trade-off → PR.

UX-test-driven changes are documented separately in [UX Testing](UX-Testing).
This page covers the bigger architectural and visual decisions.

---

## DD-1 Feature-based module layout
**Trigger.** Initial Ktor scaffold split code by *layer* (`routes/`, `services/`,
`tables/`). After ~5 features cross-feature coupling was hard to follow.

**Decision.** Restructure to *feature*-based modules: `auth/`, `diary/`,
`recipes/`, `goals/`, `messages/`, `professional/`, `profile/`, `seed/`,
`config/`. Each folder owns its routes, services, and Exposed tables.

**Trade-off.** Cross-feature imports (e.g. `professional/` reading the
diary) are slightly noisier, but feature ownership is clear.

---

## DD-2 Visual identity pivot
**Trigger.** The first identity used an Anthropic-inspired "research
journal" look — ivory base, slate text, clay accent, Inter + Playfair
Display. UX testing Round 1 with Eleanor (busy young professional) read
it as "clinical" for a consumer wellness product about food and home
cooking.

**Decision.** Full redesign with the warm-wellness pass: cream / sage /
terracotta palette, Plus Jakarta Sans, soft rounded geometry. Warmer,
friendlier system.

**Trade-off.** ~3000 lines of CSS rewritten. Token-based approach kept
HTML templates intact, so no template churn.

**Shipped in.** #40.

---

## DD-3 Brand rename: Good Food → Sage
**Trigger.** "Good Food" reads generic — same name as several existing
products. The brand should signal *intentional* eating, not just any
food.

**Decision.** Rebranded to "Sage" — the herb plus the wisdom connotation.
Salad emoji → custom SVG sage-leaf logo with oil-paint texture.

**Trade-off.** Domain stayed `two850final-project.onrender.com` (sunk
cost). Wordmark uses Cormorant Garamond italic to soften the brand.

**Shipped in.** #84, refined in #86, #92, #96.

---

## DD-4 Public landing page
**Trigger.** `/` redirected straight to `/login` for everyone. New
visitors had no way to evaluate the product before committing to
register.

**Decision.** Built a marketing landing page at `/` with scroll-reveal
animations, hero, feature strip, CTAs. CTAs adapt to session state — if
already signed in, "Open dashboard" replaces "Get started".

**Trade-off.** Adds a public page to maintain. Worth the conversion path.

**Shipped in.** #88, #90.

---

## DD-5 Liquid Glass card system
**Trigger.** Flat cream cards on a flat cream page lacked depth — looked
like plain rectangles with no hierarchy.

**Decision.** Glassmorphism pass: translucent cards with `backdrop-filter`
blur, multi-layer inset highlights, atmospheric backdrop layer (fixed
radial blobs). The blob behind the page gives the glass something to
refract.

**Trade-off.** iOS Safari composites multiple `backdrop-filter` layers
unpredictably — caused the sidebar-blur bug fixed in #136. Worth the
visual depth gain.

**Shipped in.** #104.

---

## DD-6 Database: H2 → PostgreSQL on Render
**Trigger.** Render's free tier wipes the container filesystem on every
redeploy. H2 file-mode persistence got lost; the demo would lose all
data on every push.

**Decision.** Switched to PostgreSQL via `DATABASE_URL` env var when
present, fall back to in-memory H2 in dev. Same Exposed ORM, same
schema — just a different driver string.

**Trade-off.** Adds a managed Postgres dependency. No migration tooling
yet; relying on `SchemaUtils.create` for the demo schema.

**Shipped in.** #44.

---

## DD-7 Security hardening pass
**Trigger.** Self-audit before submission found four real
vulnerabilities.

**Decision.** Closed all four in one release:
- IDOR on professional client view + advice endpoint (defence-in-depth filter)
- Session cookie marked `HttpOnly` + `SameSite=Lax`
- LIKE wildcard injection in food / recipe search (escape `%` and `_`)
- Password complexity policy added later

**Trade-off.** None — security debt is real debt.

**Shipped in.** #16, #17, #18, #19, #120.

---

## DD-8 Pro Clients: 80–100% On Track band
**Trigger.** UX testing Round 2 — a client at 130 % of goal still showed
`100 %` / `On Track`. Compliance was capped at 100 and the status band
ignored over-eating.

**Decision.** Compliance percentage uncapped (130 % shows as 130 %).
Status band tightened: 80–100 % is "On Track", anything outside is
"Needs Attention".

**Trade-off.** Visual progress bar still clamps at 100 % so the layout
doesn't break, but the numeric percentage tells the truth.

**Shipped in.** #116.

---

## DD-9 Messaging: directory + cross-device polling
**Trigger.** UX Round 3 — a subscriber wanted to message a professional
they'd never spoken to, but Messages only listed past conversations.
Separately: messages sent on device A never appeared on device B (silently
dropped).

**Decision.**
- Added a directory section listing every opposite-role user not yet in
  conversation. Tap to start a fresh chat.
- Switched the AJAX submit body to `URLSearchParams` so Ktor's
  `receiveParameters()` could parse it. Added a 4-second polling endpoint
  for cross-device live updates.

**Trade-off.** 4 s polling is wasteful vs. WebSockets, but it's the right
tool for this scope (small user count, dev simplicity).

**Shipped in.** #108, #122, #126.

---

## DD-10 Mobile messages: single-pane UX
**Trigger.** On phones the chat layout showed conversation rail + chat
side-by-side in a tiny grid. Both panels too narrow, chat unreadable.

**Decision.** Below 840 px the page goes single-pane: conversation list
fills the screen until you pick someone, then the rail hides and the chat
takes the full width with a back arrow in the header. Desktop unchanged.

**Trade-off.** One more conditional class on the template, but no JS —
pure CSS toggle.

**Shipped in.** #142.

---

## How a marker can audit these

Every entry above lists the PR number. `gh pr view <NN>` (or
`https://github.com/X-07-xqf/2850final-project/pull/NN`) shows the
specific code change. The CHANGELOG has the chronological version history.
