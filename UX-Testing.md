# UX Testing

## Round 1

Participant: University of Leeds student (not enrolled in CS), similar to our persona Eleanor (busy young professional).
Browser: Chrome
Account:`alice@email.com`.

### Tasks
1. Sign in and navigate to dashboard.
2. Log oatmeal to today's breakfast. 
3. Find a salmon recipe and save to favourites. 
4. Set a daily calorie goal.
5. Read a message from the health professional and reply.

### Findings

| # | Issue observed | Fix | Shipped in |
|---|---|---|---|
| 1 | "Add to diary" button stayed disabled after typing "oatmeal" with no hint as to why. | Add inline hint or replace search with a visual food picker grid. | v0.5.1 (#38), v0.6.33 (#114) |
| 2 | Missed Goals in the sidebar as inactive links are too low-contrast. | Bump inactive link colour. | v0.6.10 (#62) |
| 3 | Star-rating buttons had no `aria-pressed`. | Add `aria-pressed`. | v0.6.10 (#62) |
| 4 | Login error not read by screen readers. | Add `role="alert"` / `aria-live`. | v0.6.10 (#62) |

### Time taken per task

| Task | Time | Result |
|---|---|---|
| 1. Sign in | 0:18 | OK |
| 2. Log oatmeal | 0:40 | 2 retries |
| 3. Favourite a recipe | 0:15 | OK |
| 4. Set calorie goal | 0:12 | OK |
| 5. Reply to message | 0:25 | OK |


## Round 2 

Participant: Different University of Leeds student
Browser: Safari
Accounts: new account registered during the test, `sarah@clinic.com` for the professional account.

### Tasks
1. Register a new subscriber account.
2. Log breakfast and check today's calorie ring.
3. Navigate the diary back a day and then return to today.
4. Navigate to Goals and view the weekly progress chart
5. Sign in as Sarah, view a client's diary.

### Findings

| # | Issue observed | Fix | Shipped in |
|---|---|---|---|
| 1 | Couldn't tell whether Tuesday had any logged meals as progress lines looked identical for empty days and days with few items logged. | New 12 px pill bars. | v0.6.16 (#80) |
| 2 | On a 1920 px monitor the page stopped halfway and the right ~30 % was blank. | Widen `.main` from 1200 → 1680 px, switch padding to `clamp()`. | v0.6.27 (#102) |
| 3 | When logged in as professional, a client at 130 % of goal still showed `100 %` / `On Track`. | Tighten compliance band to 80–100 % On Track. | v0.6.34 (#116) |
| 4 | On register screen, submit button was out of view and the page wouldn't scroll. | `.auth-body` switched to column flex + `margin: auto 0` | v0.6.32 (#112) |

### Time taken per task

| Task | Time | Result |
|---|---|---|
| 1. Register | 0:56 | Couldn't scroll down to submit, had to sign in as existing account instead |
| 2. Log breakfast | 0:33 | OK |
| 3. Navigate diary | 0:10 | OK |
| 4. Set goal | 0:12 | OK |
| 5. View client diary | 0:35 | OK but confusion about the data displayed |


## Round 3 

Participant: University of Leeds student
Browser: desktop Chrome 
Accounts: new subscriber + `sarah@clinic.com`.

### Tasks
1. Register, set calorie + protein goals, log lunch.
2. Filter recipes to "high protein, ≤ 20 min". 
3. Open Messages, send a hello to a nutritionist you've never messaged. 
4. On the second device, sign in as Sarah and reply. 
5. Signed in as a professional, open the client list, click a client whose compliance is over 100 %. 

### Findings

| # | Issue observed | Fix | Shipped in |
|---|---|---|---|
| 1 | Messages list only showed past conversations, with no way to start a chat with someone they hadn't messaged. | Add a directory section listing every opposite-role user not yet in conversation. | v0.6.30 (#108) |
| 2 | The message sent from the first device never reached the second, and upon refreshing, the message was gone from the first device too. | Switch body to `URLSearchParams` and add a 4-second polling endpoint for cross-device updates. | v0.6.37 (#122), v0.6.39 (#126) |

### Time taken per task

| Task | Time | Result |
|---|---|---|
| 1. Register, set goals, log lunch | 0:52 | OK |
| 2. Filter recipes | 0:12 | 2 retries |
| 3. Send message | 0:36 | Could not message a previously not-messaged account |
| 4. Reply to message | N/A | Couldn't reply as message was never recieved |
| 5. Click client | 0:10 | OK |




