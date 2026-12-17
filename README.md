# Goal-Share Work Tracker

A free, simple way to plan your working month by **goal shares** and check, month by month, whether your time actually goes where you want it to.

It comes in two versions that work the same way:

| Version | File | Best for |
| --- | --- | --- |
| Excel template | `Monthly_Report_2027.xlsx` | People who like spreadsheets and want everything offline |
| Web app | `index.html` | Using it in the browser, on desktop or phone, with no install |

## Why this exists

Most time trackers tell you *how much* you worked. This one tells you whether your time matches *the plan you chose*.

It started as a personal career plan for an academic researcher who wanted to grow in four directions at once:

1. **Research**: doing original research, reading papers, writing, networking
2. **Technical skills & development**: building research workflows, keeping up with new tools
3. **Languages & communication**: English, Italian, personal development
4. **Teaching**: preparing materials, supervising students, practising teaching

The problem was not motivation to work. It was knowing whether the hours were balanced. Weeks went by with plenty of work and very little reading, teaching or language study.

## How it was built

1. **Choose the paths and subtasks.** Each main path was broken into concrete subtasks (see the list above).
2. **Set a realistic budget.** 5 days × 7 hours = **35 hours a week**, of which about 4–5 hours a day are deep, focused work. That gives **140 hours a month**.
3. **Split the budget by goal share.** The main paths got 45% / 25% / 20% / 10%, and each subtask got its own monthly hours inside its path. Example: *Doing our research* = 38 h/month = 27.1% of the month.
4. **Track real time with pomodoros.** Time is logged with a pomodoro app (Focus To-Do). Each pomodoro is 25 minutes, so `hours = pomodoros × 25 / 60`.
5. **Compare plan and reality.** For each subtask, the tracker shows hours done, share of total time and **% of goal reached**. It does this for every month and for the year to date.
6. **Turn it into a web app.** The same logic was rebuilt as a single-page web app so anyone can define their own projects and use it from a link.

## What you get

- **Monthly view:** pomodoros, hours, share of your time and % of goal for every subtask and every project, with progress bars.
- **Year-to-date view:** accumulated hours compared with where you *should* be by now (monthly goal × months so far).
- **Your own structure:** any projects, any subtasks, any monthly goals. The shares are calculated for you.

## Quick start

- **Excel:** download `Monthly_Report_2027.xlsx`, change the goals in column C to your own, and type your pomodoros each month.
- **Web app:** open the GitHub Pages link of this repository (or open `index.html` in a browser), go to **Setup**, add your projects, then log your month.

For step-by-step instructions, see **[GUIDE.md](GUIDE.md)**.

## Privacy

The web app has no server and no account. Your data stays in your own browser. Use **Setup → Backup and restore** to keep a copy or move it to another device.

## License and feedback

Free to use and adapt. Suggestions and issues are welcome in the Issues tab.
