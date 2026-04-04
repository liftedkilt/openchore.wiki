# Kid Experience

## Daily Dashboard

When a kid selects their profile, they see their chores for the day grouped by time period:

- **Morning** — chores available before noon
- **Afternoon** — midday chores
- **Evening** — after-dinner tasks
- **Anytime** — no time restriction

Each chore card shows the title, icon, points value, estimated time, and completion status. Swipe right to complete, swipe left to undo.

![Daily View](images/02-kid-dashboard-daily.png)

### Progress Tracking
- Progress bar at top: "X of Y complete"
- Point summary cards: Balance, Streak, Today's Earned, Pending
- Streak milestone banner shows progress toward the next bonus

### Time Locks & Deadlines
- Chores with `available_at` show a countdown timer until unlocked
- Chores with `due_by` show expiry warnings
- Expired chores follow the schedule's penalty setting (block, 0 points, or deduct)

## Weekly View

Seven-day calendar showing all scheduled chores across the week, with per-day progress.

![Weekly View](images/03-kid-dashboard-weekly.png)

## Rewards Store

Kids spend earned points on rewards configured by parents. Each reward shows its icon, name, cost, and stock count.

![Rewards](images/04-rewards-store.png)

## Personalization

Kids can customize their experience from the dashboard header:

- **Avatar** — tap your profile picture to choose from 12 DiceBear styles with shuffle
- **Theme** — tap the palette icon to switch between Classic, Quest, Galaxy, and Forest themes
- **Line Color** — tap the sparkle icon to pick your color on the ambient dashboard race graph
- **Text-to-Speech** — toggle the speaker icon to have chore descriptions read aloud
