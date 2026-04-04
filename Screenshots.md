# Screenshots

All screenshots are captured automatically via Playwright during e2e tests. Run `npx playwright test screenshots.spec.ts` in the `e2e/` directory to regenerate.

## Profile Selection
The landing page where family members pick their profile. Kids are shown prominently, with admin access and the wall display at the bottom.

![Profile Selection](images/01-profile-selection.png)

## Kid Dashboard (Daily View)
Each kid sees their chores for the day, grouped by time period (morning, afternoon, evening). Progress bar shows completion, with points, streak, and milestone tracking.

![Kid Dashboard - Daily](images/02-kid-dashboard-daily.png)

## Kid Dashboard (Weekly View)
Seven-day calendar view showing all scheduled chores across the week.

![Kid Dashboard - Weekly](images/03-kid-dashboard-weekly.png)

## Rewards Store
Kids spend earned points on parent-configured rewards. Each reward shows cost, availability, and stock.

![Rewards Store](images/04-rewards-store.png)

## Admin Dashboard — Chores
Parents manage the chore library with categories (Required, Core, Bonus), points, penalties, and scheduling. The blue FAB in the bottom-right opens Quick Assign.

![Admin Chores](images/05-admin-chores.png)

## Admin Dashboard — Rewards
Configure the rewards store with custom icons, point costs, stock limits, and per-kid visibility.

![Admin Rewards](images/06-admin-rewards.png)

## Admin Dashboard — Points
View point balances for all kids with manual adjustment capability.

![Admin Points](images/07-admin-points.png)

## Admin Dashboard — People
Manage users, pause/unpause chores (vacation mode), and configure per-user point decay.

![Admin People](images/08-admin-people.png)

## Ambient Dashboard
Wall-mounted family overview mode showing all kids' progress with a live race graph. Designed for an always-on iPad display.

![Ambient Dashboard](images/09-ambient-dashboard.png)

## Admin PIN Entry
Passcode-protected admin access with a numeric keypad.

![Admin PIN](images/10-admin-pin.png)

## Quick Assign
Floating action button opens a lightweight modal to instantly assign a chore to a kid for today, tomorrow, or a custom date.

![Quick Assign](images/11-quick-assign.png)

## Chore Creation Wizard
Multi-step wizard for creating new chores with scheduling, time locks, deadlines, and penalty configuration.

![Chore Wizard](images/12-chore-wizard.png)
