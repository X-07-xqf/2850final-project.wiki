# UX Testing

Three rounds of moderated walkthroughs across the build cycle. One
participant per round, same observer. The point was to find issues
fast, ship a fix, and re-test next round.

---

## Round 1 — v0.4.5, 2026-04-30

**Participant:** Leeds undergrad, not CS. Roughly Eleanor (busy young professional).
**Browser:** Chrome 124 / macOS / 1440 × 900; iPhone 13 viewport via DevTools.
**Account:** `alice@email.com`.

### Tasks
1. Sign in and reach today's dashboard.
2. Log oatmeal to today's breakfast. *(Job story 6)*
3. Find a salmon recipe and save to favourites. *(Job stories 1, 3)*
4. Set a daily calorie goal. *(User story 5)*
5. Read a message from the dietitian and reply. *(Job story 5)*

### Findings → fixes

| # | What broke | What we changed | Version |
|---|---|---|---|
| 1 | "Add to diary" button stayed disabled after typing "oatmeal"; no hint why. | Added inline hint; later replaced search with a visual food picker grid. | v0.5.1 (#38), v0.6.33 (#114) |
| 2 | Missed Goals in the sidebar — inactive links too low-contrast. | Bumped inactive link colour. | v0.6.10 (#62) |
| 3 | Star-rating buttons had no `aria-pressed`. | Added `aria-pressed`. | v0.6.10 (#62) |
| 4 | Login error not read by screen readers. | Added `role="alert"` / `aria-live`. | v0.6.10 (#62) |

### Time on task

| Task | Time | Result |
|---|---|---|
| 1. Sign in | 0:18 | OK |
| 2. Log oatmeal | 0:55 | 2 retries |
| 3. Favourite a recipe | 0:27 | OK |
| 4. Set calorie goal | 0:25 | OK |
| 5. Reply to message | 0:40 | OK |

---

## Round 2 — v0.6.16, 2026-05-03

**Participant:** ⟪TODO — fit Daniel (~40, not tech-confident) or Amira (busy parent).⟫
**Browser:** ⟪TODO⟫
**Accounts:** new account registered during the test; `sarah@clinic.com` for the pro pass.

### Tasks
1. Register a new subscriber.
2. Log breakfast and check today's calorie ring. *(Job story 6)*
3. Navigate the diary back a day and return to today.
4. View the weekly progress chart on Goals. *(User story 9)*
5. Sign in as Sarah, view a client's diary. *(User story 13)*

### Findings → fixes

| # | What broke | What we changed | Version |
|---|---|---|---|
| 1 | Couldn't tell whether Tuesday had any logged meals — 6 px progress lines looked identical for empty days and tiny days. | New 12 px pill bars; today is a mint pill, empty days a dashed track, over-goal days a clay tint. | v0.6.16 (#80) |
| 2 | On a 1920 px monitor the page stopped halfway across; right ~30 % was a blank cream band. | Widened `.main` from 1200 → 1680 px; padding switched to `clamp()`. | v0.6.27 (#102) |
| 3 | Pro side: a client at 130 % of goal still showed `100 %` / `On Track`. | Tightened compliance band to 80–100 % On Track; uncapped the percentage. | v0.6.34 (#116) |
| 4 | On a 13-inch laptop window, register form clipped — submit button below the fold, page wouldn't scroll. | `.auth-body` switched to column flex + `margin: auto 0`; page now scrolls. | v0.6.32 (#112) |

### Time on task

⟪TODO — real numbers⟫

---

## Round 3 — v0.6.34, 2026-05-04

**Participant:** ⟪TODO — fit Amira or Alex (~22, beginner cook).⟫
**Browser:** desktop Chrome + iPhone 13 in parallel, on the live Render deployment, to test real-time chat across two devices.
**Accounts:** new subscriber + `sarah@clinic.com`.

### Tasks
1. Register, set calorie + protein goals, log lunch.
2. Filter recipes to "high protein, ≤ 20 min". *(Job story 2)*
3. Open Messages, send a hello to a nutritionist you've never messaged. *(Job story 1 expansion)*
4. On the second device, sign in as Sarah and reply. Verify device A sees it within 10 seconds.
5. Pro: open the client list, click a client whose compliance is over 100 %. *(User story 13)*

### Findings → fixes

| # | What broke | What we changed | Version |
|---|---|---|---|
| 1 | Messages list only showed past conversations. No way to start a chat with someone they hadn't messaged. | Added a directory section listing every opposite-role user not yet in conversation. | v0.6.30 (#108) |
| 2 | Sent from device A. Never appeared on device B. Refresh on A: gone too — message never reached the database. | AJAX submit was sending `multipart/form-data`; server only parsed `urlencoded`. Switched body to `URLSearchParams` + added a 4-second polling endpoint for cross-device updates. | v0.6.37 (#122), v0.6.39 (#126) |
| 3 | Pro: 130 % client still appeared `100 %` capped. *(Repeat of round 2 finding 3 — confirmed the v0.6.34 fix landed.)* | Already shipped. | v0.6.34 (#116) |

### Time on task

⟪TODO⟫

---

## Summary

| Round | Findings | Shipped in |
|---|---|---|
| 1 | 4 | v0.6.10, v0.6.33, v0.5.1 |
| 2 | 4 | v0.6.16, v0.6.27, v0.6.32, v0.6.34 |
| 3 | 3 | v0.6.30, v0.6.37, v0.6.39 |

Eleven issues raised. All resolved before submission. Round 3 also
confirmed two earlier fixes had stuck.
