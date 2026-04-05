# Admin Guide

Access the admin panel by tapping **Manage** on the profile selection screen and entering the PIN (default: `0000` on first setup, `1234` in dev seed data).

![Admin PIN](images/10-admin-pin.png)

## Chores Tab

![Admin Chores](images/05-admin-chores.png)

### Creating Chores
Click **+ Add Chore** to open the creation wizard:

![Chore Wizard](images/12-chore-wizard.png)

1. **Details** — Title, icon, description, category, points, penalty, estimated time, approval/photo flags
2. **Schedule** — Assign to kids, pick days (weekly/interval/one-off), time locks, deadlines, expiry penalties
3. **Review** — Confirm and create

### Quick Assign
The blue **+** button in the bottom-right corner opens Quick Assign for instant one-off chore assignment:

![Quick Assign](images/11-quick-assign.png)

Pick a chore (or create a new one), select kids, choose today/tomorrow/custom date, and assign.

### Editing Chores
Click the edit icon on any chore to open the full edit modal with:
- Chore details (title, points, category, penalties, etc.)
- Schedule manager (add/remove schedules)
- Trigger manager (webhook URLs for external systems like Home Assistant)

## Rewards Tab

![Admin Rewards](images/06-admin-rewards.png)

Create rewards with icons, point costs, optional stock limits, and per-kid visibility with custom pricing.

### Streak Milestones
Configure bonus point awards for consecutive-day streaks (e.g., 7-day streak = +25 pts).

## Points Tab

![Admin Points](images/07-admin-points.png)

View each kid's point balance and manually adjust points with a reason note. Full transaction ledger available in the Log tab.

## People Tab

![Admin People](images/08-admin-people.png)

- **Pause/Unpause** — vacation mode, suspends a kid's chores without deleting schedules
- **Point Decay** — configure per-user daily decay (clock icon) if chores aren't completed
- **Edit/Delete** — manage user details

## Other Tabs
- **Approvals** — review pending chore completions that require parent approval (with photos)
- **Log** — full transaction history with undo capability
- **Settings** — system configuration, API tokens, webhooks, and [AI features](AI-Features) (photo review, TTS, LiteRT/Kokoro endpoints)
