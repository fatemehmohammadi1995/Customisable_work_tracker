# User guide

This guide explains how to use both versions of the Goal-Share Work Tracker. The short story behind the project is in the [README](README.md).

## 1. Plan your goals (do this first, for either version)

1. **List your main paths.** These are the 3–6 big areas you want to grow in, for example Core work, Learning & skills, Personal growth, Sharing & mentoring.
2. **Break each path into subtasks.** Keep them concrete and few (2–7 per path).
3. **Set your monthly hours.** Start from your real capacity. For example, 35 hours a week is about 140 hours a month.
4. **Give each subtask its monthly goal in hours.** Its share is `subtask goal / total monthly goal`. Check that the totals per path match the balance you want, for example 45% / 25% / 20% / 10%.
5. **Decide how you log time.** The tracker assumes pomodoros of 25 minutes. If yours are different, change it (see below).

Tip: be realistic. A plan you reach 80% of is better than one you never reach.

---

## 2. Using the web app

### Setup

1. Open the app and go to **Setup**.
2. Set **Pomodoro length** (default 25 minutes) and **Working months per year** (12, or 11 if you take a month off).
3. Click **Add project** for each main path, rename it, and add its subtasks with **Add subtask**.
4. Type each subtask's **monthly goal hours**. Shares per subtask and per project update automatically.
5. If you want a starting point, click **Start from example plan**. It loads an example plan, which you can then rename and edit.

To delete a project or subtask, click **✕** and then click again to confirm.

### Logging a month

1. Pick the **Year** and **Month** at the top.
2. Go to **Log month**.
3. For each subtask, type the pomodoros you did that month, or use **−** and **+**.
4. Everything saves automatically. The small bar shows how close you are to that subtask's goal.

### Reading the report

Go to **Report** and choose a year and month.

- **This month** compares the hours you did with your monthly goals.
- **Year to date** adds up January to the selected month and compares it with `monthly goal × number of months`. This tells you whether you are on pace.

What you see:

| Item | Meaning |
| --- | --- |
| Goal achieved | Total hours done ÷ total goal hours |
| Project cards | % of goal per project and its share of your time |
| Goal h | Hours planned for the period |
| Pomodoros / Hours | What you logged, and the hours it equals |
| Share | Part of your total logged time spent on this item |
| % of goal | Hours done ÷ goal hours. The bar is full at 100%. |

### Backup and moving devices

Your data stays in the browser where you entered it. To keep it safe:

1. Go to **Setup → Backup and restore**.
2. Click **Copy backup** and paste the text into a file or note.
3. To restore, on any device, paste the text (or choose the saved file) and click **Restore**.

Clearing your browser data deletes the tracker data too, so back it up from time to time.

---

## 3. Using the Excel template

The file `Goal_Share_Tracker_Template.xlsx` has one sheet, **Tracker**, with two tables. It comes with example paths (Core work, Learning & skills, Personal growth, Sharing & mentoring) and example goals that add up to 140 hours a month. Rename them and change the goals to fit your own plan.

### Top table: monthly tracking

| Column | Meaning | You type it? |
| --- | --- | --- |
| C – Goal per month (h) | Monthly goal hours per subtask | Yes, once |
| D – Share per month | That goal's share of the month | Reference only |
| p | Pomodoros done that month | **Yes, every month** |
| h | Hours = `p × 25 / 60` | No (formula) |
| s | Share of that month's total hours (in %) | No (formula) |
| % Goal Achievement | `h / monthly goal`, shown as a bar | No (formula) |

Each month (January to December) has its own p / h / s / % block. The **Total Group** rows add up each path, and the **Total** row adds up everything.

### Bottom table: year to date (accumulated)

| Column | Meaning |
| --- | --- |
| Goal per year | Monthly goal × 12 |
| p | Pomodoros added up from January to this month |
| h | Accumulated hours |
| s | Share of all hours done so far |
| % Goal Achievement | Accumulated hours ÷ (yearly goal × months so far / 12), which shows whether you are on pace |

You never type anything here. It fills itself from the top table.

### Customising the Excel file

- **Different goals:** change the numbers in column C. Everything else updates.
- **Different pomodoro length:** replace `25` in the `h` formulas with your length in minutes (Find & Replace `*25/60`).
- **A month off:** change the Goal per year formulas from `*12` to `*11`.
- **Renaming subtasks:** type over the names in column B. Rename the matching row in the bottom table too.
- **Adding subtasks:** insert a row inside the group, then copy the formulas from the row above in both tables, and check that the Total Group `SUM` covers the new row.
- **Excel with Italian or other regional settings:** if a formula you type is rejected, use `;` instead of `,` between arguments.

---

## 4. A monthly routine that works

1. **Every day:** log your pomodoros in your timer app.
2. **At the end of the month:** copy the totals per subtask into the tracker (about 5 minutes).
3. **Review (10 minutes):** look at the three subtasks furthest from their goal. Decide whether to give them more time next month or to lower their goal.
4. **Every six months:** check whether your goal shares still match what you want, and adjust.
