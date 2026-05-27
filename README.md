# claude-routines-warmup

> Automatically reset Claude's 5-hour usage window exactly when you need it.  
> **No CLI installation · No coding · Just a web browser.**

---

## Why do you need this?

Claude measures usage with a **5-hour rolling window**.  
The timer starts the moment you send your first message and resets 5 hours later.

For example, if you send your first message at 9 AM → reset at 2 PM.  
That means only 2 sessions available during a 9–5 workday.

**The fix:** Automatically send a warmup message before your workday starts to pre-anchor the timer.

Example: Auto-run at 5 AM → reset at 10 AM → reset at 3 PM  
→ **3 full sessions** available during a 9–6 workday

---

## Requirements

- Claude **Pro, Max, Team, or Enterprise** plan (Routines are not available on the Free plan)
- A web browser

---

## Setup Guide (5 minutes)

### Step 1 — Open the Routines page

Go to [claude.ai/code/routines](https://claude.ai/code/routines) and click **"New routine"**

![Step 1](screenshots/screenshots1.png)

---

### Step 2 — Enter basic routine info

- **Name:** `Session Warmup` (anything works)
- **Instructions:** `Hi`

> The content of the instructions doesn't matter much.  
> The act of the routine running is what starts the session timer.  
> Keep it short to minimize token usage.

- **Model:** Select `Claude Haiku` (lowest token cost)

![Step 2](screenshots/screenshots2.png)

---

### Step 3 — Skip repository selection

The repository field is **optional**. Just skip it.

![Step 3](screenshots/screenshots3.png)

---

### Step 4 — Configure the trigger (key step!)

Under **"Select a trigger"**, choose **Schedule**

You can select the frequency and time directly from the UI — no code or cron expressions needed. Just click to set your desired time.

Example: Repeat: `Daily` / Time: `5:00 AM`

![Step 4](screenshots/screenshots4.png)

---

### Step 5 — Save

Click **"Create"**. You're done!

The routine will now run automatically at your scheduled time every day, starting the 5-hour timer.

![Step 5](screenshots/screenshots5.png)

---

## Calculate your ideal warmup time

**Formula:** Warmup time = Work start time − (5 hours − desired buffer)

| Warmup time | 1st reset | 2nd reset | Best for |
|---|---|---|---|
| 4:00 AM | 9:00 AM | 2:00 PM | 9 AM start |
| 5:00 AM | 10:00 AM | 3:00 PM | 9 AM start (with buffer) |
| 6:00 AM | 11:00 AM | 4:00 PM | 10 AM start |

---

## Checking your usage

Visit [claude.ai/settings/usage](https://claude.ai/settings/usage) to see:

- 5-hour session usage
- Weekly usage
- **Daily routine run count** (limited by plan)

> On the Pro plan, the daily routine limit is approximately 5 runs.  
> 1 warmup execution = 1 routine run consumed.  
> Running warmup twice a day uses 2 of your daily routine runs.

---

## Important notes

- Each routine run consumes a **tiny** amount of usage (Haiku model + one word = minimal)
- Claude Code, Claude.ai chat, and Cowork all share the **same usage pool**
- Routines are in **Research Preview** — behavior may change

---

## Related projects (CLI-based)

If you're comfortable with the command line, check these out too:

- [tappress/claude-code-warmup](https://github.com/tappress/claude-code-warmup) — Vercel Cron approach
- [vdsmon/claude-warmup](https://github.com/vdsmon/claude-warmup) — GitHub Actions approach
- [nomadictuba2005/claude-session-keeper](https://github.com/nomadictuba2005/claude-session-keeper) — Node.js approach

---

## Contributing

PRs and issues welcome for screenshot updates, translation improvements, and bug reports!
