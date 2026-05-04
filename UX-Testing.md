## Test setup

* App version: `v0.4.5`
* Browser / viewport: Chrome 124 on macOS, default desktop window 1440 × 900; second pass at iPhone 13 viewport (390 × 844) via DevTools device toolbar.
* Account used: seeded subscriber `alice@email.com` / `password`.
* Date: 2026-04-30.
* Participant: a University of Leeds student (not studying Computer Science)
* Observer: Charlie Wu

## Tasks:
1. Sign in as Alice and reach today's dashboard.
2. Log a meal: add oatmeal (any quantity) to today's breakfast.
3. Find a recipe for salmon and add it to favourites.
4. Set a daily calorie goal different from the default and confirm the dashboard reflects it.
5. Read a message from your dietitian and reply with one line.

## Findings
| Task | Observation | Action needed|
|---|---|---|
| Add food to diary | After typing "oatmeal" the participant saw the dropdown but did not realise they had to click a result before the green "Add to diary" button activates. They tried submitting twice without selecting. | Fix: the submit button is disabled but there is no helper text explaining why. Add a small inline hint like "Pick a food from the list to enable Add". |
| Go to 'Goals'| The participant initially missed the "Goals" entry because the nav-link styling makes inactive items relatively low-contrast. | Fix: bump inactive sidebar link colour from `rgba(255,255,255,0.88)` → `rgba(255,255,255,0.95)`. |
| Add recipe to favourites | Star-rating buttons are clickable but do not announce their pressed state via `aria-pressed`, making this inaccessible to screen-reader users. | Fix |
| Log in | Error message "Invalid credentials" appears above the form but is not announced to screen readers (no `role="alert"` / `aria-live`). | Fix |

## Time taken per task

| Task                         | Time | Result                  |
| -------------------------------- | ---- | ----------------------- |
| 1. Sign in                       | 0:18 |  no friction            |
| 2. Log a meal (oatmeal, breakfast) | 0:55 |  2 retries |
| 3. Favourite a salmon recipe     | 0:27 | Success                 |
| 4. Set a daily calorie goal      | 0:25 | Success                 |
| 5. Read + reply to a message     | 0:40 | Success                 |


