# Planning rituals, weekly review and timeboxing in daily-planner apps (for Axenda)

Research date: 2026-12-06. Most product docs were fetched live on that date (Sunsama help centre, Akiflow help centre, Sunsama weekly planning). Review-site claims are dated 2026 but are secondary. Star counts come from the GitHub search API on 2026-12-06.

## 1. How do Sunsama, Akiflow, Motion, Morgen, Amie, Reclaim, Structured, Tweek and Ellie run their daily planning ritual (morning plan, shutdown)?

### Takeaway
The pattern most worth copying is Sunsama's legacy manual wizard: (1) reflect on yesterday, (2) pull tasks into today, (3) check predicted workload against the shutdown time, (4) order the tasks and timebox them, (5) write a short plan or note. It is mirrored by a short shutdown: review the day, write highlights or a reflection with a mood, and roll unfinished tasks over. Akiflow's version is a lighter copy with four steps and adds a "Rate your day" step. If yesterday's shutdown was skipped, both apps make it the first step of the next morning's plan. Apps without a ritual (Structured, Tweek, Ellie) use a different flow: brain dump, pick what fits, drag it onto the timeline.

### Cited Findings
**Sunsama: legacy (manual) guided daily planning. This is the most relevant model for Axenda.**
- You can start it by hand (press `P` / click Plan) or automatically at a set time ("When do you plan your day" in Settings > Rituals). — [Sunsama Legacy Daily Planning](https://help.sunsama.com/docs/usage-guides/daily-planning/legacy)
- Step 1, **Reflect on yesterday**: if you skipped yesterday's Daily Shutdown, you first review yesterday's tasks and mark incomplete items as done or edit them. — [Sunsama Legacy](https://help.sunsama.com/docs/usage-guides/daily-planning/legacy)
- Step 2, **Add tasks to your day**: from the backlog, weekly objectives, integrations, or new tasks. It may prompt you to import calendar events as tasks. — [Sunsama Legacy](https://help.sunsama.com/docs/usage-guides/daily-planning/legacy)
- Step 3, **Check your predicted workload**: "Sunsama sums up the planned times for all your work-related tasks and compares them against your workload threshold (configured in settings). If you're over, a warning appears. A timeline shows your estimated completion time versus your preferred shutdown time. You can defer overcommitted tasks to future days (press D) or move them to the backlog (press Z)." — [Sunsama Legacy](https://help.sunsama.com/docs/usage-guides/daily-planning/legacy)
- Step 4, **Finalize**: arrange the tasks in working order, optionally timebox them onto the calendar, and adjust the shutdown time or create a calendar event for it. — [Sunsama Legacy](https://help.sunsama.com/docs/usage-guides/daily-planning/legacy)
- Step 5, **Share your plan**: "Review your day's plan, note any potential obstacles", optionally post to Slack/Teams, then "Get Started". — [Sunsama Legacy](https://help.sunsama.com/docs/usage-guides/daily-planning/legacy)
- Best practices: you can plan ahead for future days with a date picker, re-run planning mid-day when priorities shift, and run planning per context (work vs personal) using channel filters. — [Sunsama Legacy](https://help.sunsama.com/docs/usage-guides/daily-planning/legacy)
- One reviewer said the morning process "takes no more than 10 minutes and has 3 or 4 steps" (older article, undated in snippet). — [The Sweet Setup](https://thesweetsetup.com/how-to-startup-and-shutdown-your-day-with-sunsama/)

**Sunsama: new agentic "Autoplan" (current default, late 2026)**
- Flow: write a rough braindump of what matters today and what is in the way ("meetings until noon", "low energy"), click "Plan my day", and the agent takes 2–4 min. You then get a Review Plan screen listing every action (a plus for created tasks, an arrow for moved tasks) with per-action **Undo**, **Undo all**, **Re-plan**, and "judgement calls" (tasks moved because they did not fit: keep, move to today and make room, work overtime, or discard). — [Sunsama Daily Planning](https://help.sunsama.com/docs/usage-guides/daily-planning/)
- Context shown beside the input box: shutdown time, weekly objectives, **daily theme** (a focus per weekday, e.g. "Deep work" on Wednesdays, which repeats weekly), connected tools, what is already on the day, the backlog, and **rules** (standing instructions such as "Keep my afternoons for lighter work", which can be paused, given an expiry, or learned from "from now on…" phrasing). — [Sunsama Daily Planning](https://help.sunsama.com/docs/usage-guides/daily-planning/)
- Late-day planning: within 2 h of the shutdown time it asks "You're out of time today" and offers to extend the shutdown or plan the next workday (Fri/Sat jump to Monday). — [Sunsama Daily Planning](https://help.sunsama.com/docs/usage-guides/daily-planning/)
- Calendar heuristics: solo "Focus block"/"Deep work" events are opened up for tasks, while meetings stay blocked. Solo all-day events like "WORK" don't block the day. "Dentist at 3" mentioned in the braindump becomes an event. — [Sunsama Daily Planning](https://help.sunsama.com/docs/usage-guides/daily-planning/)

**Sunsama: daily shutdown**
- You set the shutdown time per weekday (Settings > Schedule, default 5 PM). At that time a "Daily shutdown" reminder appears, which you can snooze 30 min or dismiss until tomorrow. The nav item shows "Start" after the shutdown time and a checkmark when done. — [Sunsama Shutdown and highlights](https://help.sunsama.com/docs/usage-guides/daily-highlights)
- Flow: (1) the **Today in review** screen shows total time, what you worked on and what you didn't get to; (2) **Publish highlights**: an AI-drafted list of notable work you can remove, star, reorder or nest, plus "Other activities" you can include; (3) **Personal reflection**: pick an emoji for how the day went and write starting from "Today was…", with optional custom prompts; (4) "Done for the day" shows an end-of-day message (daily encouragement, none, or custom). — [Sunsama Shutdown](https://help.sunsama.com/docs/usage-guides/daily-highlights)
- "Shutdown doesn't move unfinished tasks. They roll over to the next day as usual." — [Sunsama Shutdown](https://help.sunsama.com/docs/usage-guides/daily-highlights)
- Shutdown is not available in a phone-sized browser window, per the third-party summary of Sunsama help (not verified on the current help page). — [Routinery blog, 2026-11-30](https://www.routinery.app/blog/evening-shutdown-routine-apps-remote-workers)
- Sunsama's changelog states the daily shutdown "is only for folks who plan their day in the morning", because the shutdown time is chosen during planning (older changelog entry). — [Sunsama changelog](https://roadmap.sunsama.com/changelog/daily-shutdown)

**Akiflow: four rituals (Daily Planning, Daily Shutdown, Weekly Planning, Weekly Shutdown)**
- Daily Planning steps: (1) Yesterday's recap; (2) check Inbox, This Week and Month to-dos "to be sure that everything important is planned"; (3) decide today's focus and **defer non-urgent tasks**; (4) **plan your custom Shutdown** by adding a calendar task that reminds you to wrap up. — [Akiflow Rituals](https://product.akiflow.com/help/articles/0805246-rituals)
- Daily Shutdown steps: (1) check completed tasks and "analyze how you spend your time"; (2) **Rate your Day**; (3) optionally Plan Tomorrow. — [Akiflow Rituals](https://product.akiflow.com/help/articles/0805246-rituals)
- "If you haven't completed your Daily Shutdown, that will be the first step of the Daily Planning for the following day" (the same rule applies to weekly). — [Akiflow Rituals](https://product.akiflow.com/help/articles/0805246-rituals)
- In Settings > Rituals you can have Daily Planning open automatically and set custom shutdown times per day. — [Akiflow Rituals](https://product.akiflow.com/help/articles/0805246-rituals)
- Akiflow's marketing describes the shutdown as "2–3 min → Review the day → Replan anything unfinished → Reflect on what to improve tomorrow". — [Akiflow LinkedIn](https://www.linkedin.com/posts/akiflow_our-entire-productivity-system-runs-in-5-activity-7332852067381764096-uOkF)
- Known bug class: a user-reported issue says the shutdown "gets really messy after midnight", clearing items on Done. This is a date-boundary edge case worth designing for. — [Akiflow feedback board](https://product.akiflow.com/p/rituals-do-the-daily-shutdown-after-midnight)

**Morgen (AI Planner + Frames)**
- There is no dedicated daily-planning tab. The AI suggests a plan from availability, priorities and time estimates, and "Nothing gets locked in until you click 'Schedule all.'" — [Morgen review 2026 (dhruvirzala.com)](https://dhruvirzala.com/morgen-review/)
- **Frames** are recurring time blocks where the AI is allowed to schedule, optionally filtered to certain task types or lists (e.g. "Deep Work, 8–12, high-priority tasks only"). — [Morgen review 2026](https://dhruvirzala.com/morgen-review/)

**Structured / Tweek / Ellie (lightweight, no formal ritual)**
- Structured shows one vertical timeline. Each task has a start time and a length, and a marker slides down as the hours pass ("what is now and what is next"). There are no projects or boards. Recurring routines appear automatically each day in a distinct colour. — [Habitbox Structured review 2026](https://habitbox.app/blog/structured-app-review); [Dave Swift review](https://daveswift.com/structured/)
- Structured flags free time and "proactively suggests you fill it", even recommending tasks based on history. AI dictation turns a spoken ramble into tasks with estimated durations, and you then review them and drag them onto slots. — [Dave Swift review](https://daveswift.com/structured/)
- Ellie: everything starts in a **Brain Dump** (an undated list). You then pick what fits today and drag it into time blocks next to calendar events. It has a built-in per-task time estimate and a weekly board. Timebox mode is Pro. — [FOCO Ellie review, Oct 2026](https://www.tryfoco.com/ellie-planner-review/); [Griply comparison 2026](https://griply.app/compare/best-daily-planner-apps); [Medium first impressions](https://medium.com/illuminations-mirror/ellie-daily-planner-first-impressions-69e2d2634d8d)
- Tweek: the default view is a week with a column per day and the weekend sharing the last column. **Someday lists** sit below the week for undated tasks. Tasks can have a time, note, subtasks, colour, reminder and repeat. — [Tweek at a glance (docs, updated 2026-11-03)](https://tweek.so/docs/facts)

**Motion / Reclaim (auto-schedulers, no ritual)**
- Motion has no morning ritual. You enter tasks with a duration, deadline and priority, and it places them inside a "Work schedule". When meetings collide it moves blocks automatically. Overdue tasks go to an "AI Agenda" with three actions: **Do ASAP / Extend deadline / Ignore warning**. — [Viktor Motion review 2026, citing Motion help](https://viktor.com/blog/motion-ai-review)
- Reclaim distinguishes three kinds of items. **Habits** recur and are flexible, placed within a time window you set. **Tasks** are one-off with a deadline, auto-scheduled before the due date from priority and estimated work time. **Focus Time** is generic deep-work protection. — [Reclaim help](https://help.reclaim.ai/en/articles/11325700-habits-vs-tasks-vs-focus-time-when-to-use-each-in-reclaim)

### Inferences
- A good Axenda ritual is the Sunsama legacy wizard plus Akiflow's "skipped shutdown becomes step 1 tomorrow". Proposed modal "Planificar o día", 4–5 steps that work equally on phone (one step per screen) and PC:
  1. **Onte**: list yesterday's open `•` tasks. For each, choose ✓ done / `>` migrate to today / `<` to future log / strike as irrelevant. This doubles as BuJo daily migration.
  2. **Engadir**: pull from this week's tasks, the month task list, overdue future-log items and tagged backlog. Quick-add field.
  3. **As 3 importantes**: pick the top 3 (already exists, so reuse it).
  4. **Carga**: sum of estimates vs free minutes until the shutdown time minus Google Calendar events. Red bar if over, with "Aprazar" / "Ao backlog" buttons per task.
  5. **Horario**: open the existing timeline with an "auto-encher ocos" button. Optional one-line "Obstáculos / intención do día".
- The shutdown ("Pechar o día") should be: done/undone summary, minutes planned vs done, habit check-off, mood 1–5 or emoji, a "Hoxe foi…" free text, and confirmation of where unfinished tasks go. It should run as a rapid-log note on that day so it stays searchable.
- Ideas to drop or defer: AI braindump parsing, Slack sharing, and integrations. Daily "themes" (one text per weekday) are cheap and worth adding.
- Design for the midnight boundary: bind the shutdown to the *logical* day being reviewed, not `new Date()`. Akiflow's bug shows the risk.

### Gaps
- Amie: I found no primary documentation on Amie's planning ritual. The only source (efficient.app) describes Amie as now centred on AI meeting notes. Treat Amie as low-relevance or unknown.
- Motion's day-start UX beyond auto-scheduling and Reclaim's "planner" view were not checked against current primary docs (I only used a secondary review that cites Motion's help).
- I did not read Structured's or Ellie's own help centres, so their details come from 2026 reviews, some explicitly "not tested hands-on".

## 2. How do they handle time estimates, workload warnings (planned hours vs available) and automatic timeboxing?

### Takeaway
Every serious planner treats the **time estimate as the core field**. Workload is then (a) the sum of estimates compared with a threshold or the shutdown time (Sunsama), or (b) placement of estimated tasks into free calendar gaps ordered by deadline and priority (Motion, Reclaim, Morgen). For a single-file app, a greedy "fill free gaps in order" algorithm with a preview-then-accept step (Morgen's "Schedule all") is the sweet spot. Continuous auto-rescheduling (Motion) is overkill.

### Cited Findings
- Sunsama compares the sum of planned times with a configurable workload threshold and shows "estimated completion time versus your preferred shutdown time", with one-key defer (D) or backlog (Z). — [Sunsama Legacy](https://help.sunsama.com/docs/usage-guides/daily-planning/legacy)
- Sunsama's weekly planning has a **"What remains"** card showing "whether the planned work fits in your week". — [Sunsama Weekly Planning](https://help.sunsama.com/docs/usage-guides/weekly-objectives/weekly-planning/)
- Motion's scheduling priority order: ASAP → hard deadlines → soft deadlines → priority (High/Med/Low) → duration → start dates/recurrence. The default duration is 30 min. A task with no duration "cannot be scheduled". Tasks never go before their start date. "Min chunk" splits long tasks into blocks (e.g. a 4 h task in two 2 h chunks). Calendar events always override task blocks. ETA "beacons" warn of likely misses and suggest longer hours, a priority change or redistribution. — [Viktor Motion review 2026, quoting Motion help pages](https://viktor.com/blog/motion-ai-review)
- Motion's docs contradict each other on tasks without a deadline ("Won't be scheduled" vs "Deadlines are automatically added"). — [Viktor Motion review](https://viktor.com/blog/motion-ai-review)
- Reclaim auto-schedules Tasks "based on priority, estimated work time, and your deadlines", around meetings. Habits find "the best time ... within your preferred scheduling window". — [Reclaim help](https://help.reclaim.ai/en/articles/11325700-habits-vs-tasks-vs-focus-time-when-to-use-each-in-reclaim)
- Reclaim "takes an active, continuous role in defending and shifting blocks in the background", whereas Morgen proposes and the user approves. — [Volticen Morgen vs Reclaim](https://volticen.com/morgen-vs-reclaim/); [Morgen review](https://dhruvirzala.com/morgen-review/)
- Morgen Frames constrain *where* auto-scheduling may place tasks, with per-frame filters and their own recurrence. — [Morgen review](https://dhruvirzala.com/morgen-review/)
- Sunsama Autoplan treats solo "focus" events as available for tasks and can put named work inside an existing block as subtasks. — [Sunsama Daily Planning](https://help.sunsama.com/docs/usage-guides/daily-planning/)
- Structured makes overload visible through geometry: "A timeline says 'you have 90 minutes and three of these will not fit'". — [Habitbox Structured review](https://habitbox.app/blog/structured-app-review)
- Super Productivity's daily planner shows "estimate summaries and schedule view" and has timers with idle detection, Pomodoro, and a worklog/"Quick History" for past days. — [Super Productivity vs Sunsama](https://super-productivity.com/compare/sunsama-vs-super-productivity/); [SP discussion #6641](https://github.com/super-productivity/super-productivity/discussions/6641)
- Open Sunsama: "Blocks link back to their tasks, so estimates meet reality", and each task has a priority, an estimate and a timer. — [open-sunsama README](https://github.com/kaijiabo/open-sunsama)

### Inferences
Concrete, cheap implementation for Axenda (vanilla JS):
- **Estimate field**: parse `~30m`, `~1h`, `~1h30` in rapid-log text (like Obsidian Day Planner's inline `10:00 - 10:30` format) and store it as `est` minutes. Show a chip, and use a default (e.g. 30 min, as in Motion) when it is missing, flagged as "sen estimar".
- **Workload bar** in the day view header: `planned = Σ est(open tasks today)`, `available = (shutdown − max(now, start)) − Σ GCal busy minutes − Σ already-timeboxed`. Show green/amber/red and a "remata ás HH:MM" projection (Sunsama-style). Thresholds: >100 % red, 85–100 % amber.
- **Auto-timebox ("Encher ocos")**: greedy pass. Sort unscheduled tasks by (top-3 first, then migrated-count desc or age, then est asc). Walk the free intervals (working hours minus GCal events minus existing blocks) with a 5–10 min buffer, place each task if it fits, and optionally split it into chunks ≥ N min. Show a ghost preview with "Aceptar todo / Desfacer" (reuse the existing undo stack), like Morgen's approve step and Sunsama's undo-all.
- **Weekly capacity**: Σ est for week tasks vs Σ free hours per day (from working hours minus GCal), shown as a mini bar per day in the week view (Sunsama "What remains").
- Overkill for Axenda: continuous background rescheduling (Motion/Reclaim), deadline-hardness tiers, ETA beacons across projects, AI parsing. A simple "atrasado" badge with Motion's three actions (Facer xa / Mover data / Ignorar) is cheap and useful.
- Optional **actual vs estimated**: start/stop a timer from the timeline block and log `real` minutes. The shutdown can then show "estimado 4h · real 5h10", which builds estimation calibration over time (Super Productivity, Open Sunsama).

### Gaps
- I did not fetch Sunsama's Timeboxing help page itself (https://help.sunsama.com/docs/usage-guides/timeboxing), so details such as auto-sizing a block from its estimate are unverified.
- I did not find the exact workload-threshold default in Sunsama.
- I did not inspect Super Productivity's scheduling algorithm source code.

## 3. Weekly review patterns: Sunsama weekly planning/review, GTD weekly review, BuJo migration rituals

### Takeaway
All three converge on the same loop: **look back** (what got done, time spent, unfinished objectives), **clean up** (carry over or drop each open item explicitly), **look ahead** (calendar 1–3 weeks, set 3–5 weekly objectives), and **write a short summary**. BuJo adds the key friction idea: re-writing (migrating) forces a decision on each task, and anything not worth migrating gets struck out.

### Cited Findings
**Sunsama weekly planning and weekly review (two short rituals, each a few minutes; web/desktop only)**
- Weekly planning: (1) **Weekly objectives**: add objectives and their tasks. "Unfinished from last week" is listed with a **Carry over** button. Backlog "Someday in the next week or two" is shown for pulling in, plus the "What remains" fit card. (2) **Weekly plan**: an auto-drafted summary of the week's objectives and last week's finished work, which you edit and then Share or mark Done. From Thursday on it plans *next* week. — [Sunsama Weekly Planning and Review](https://help.sunsama.com/docs/usage-guides/weekly-objectives/weekly-planning/)
- Weekly review: (1) **Week in review**: each objective with time spent and a Progress card; (2) **What got done**: tasks per day, total time logged, a "Daily productivity" chart and "How you spent your time" by channel; (3) a drafted summary to edit and Share or "Wrap up". Mon–Wed it reviews last week, later it reviews this week. — [Sunsama Weekly](https://help.sunsama.com/docs/usage-guides/weekly-objectives/weekly-planning/)
- Defaults: plan the week Monday 08:00 and review Friday 15:00, with reminders on. There is an option to **combine review + planning** into one ritual, and an option to include weekends. When a ritual is completed it adds a checkmark in the nav and **a completed "Weekly planning" task to your day**. — [Sunsama Weekly](https://help.sunsama.com/docs/usage-guides/weekly-objectives/weekly-planning/)

**Akiflow weekly rituals**
- Weekly Planning: (1) last week's recap of completed and overdue tasks; (2) review last week's goals; (3) write weekly goals (tasks with "Goal" priority); (4) notes for reference, which are shown at the bottom of Today; (5) pull to-dos from Inbox/Month/Someday into "Week"; (6) create time slots and time-block everything. — [Akiflow Rituals](https://product.akiflow.com/help/articles/0805246-rituals)
- Weekly Shutdown (5 min): (1) review stats; (2) reflect on accomplishments; (3) review goals and notes; (4) optionally plan next week. — [Akiflow Rituals](https://product.akiflow.com/help/articles/0805246-rituals)

**GTD weekly review (practitioner checklist; secondary source)**
- Collect loose papers, notebook notes and "empty your head" into the inbox. Process the tickler. Review **last week's calendar** for new actions. Review the **upcoming calendar at 1, 2 and 3 weeks ahead** (prep, milestones, travel). Process the inbox into projects and contexts. Find **projects without a next action**. Review the next-actions list, the waiting-for list and Someday/Maybe (activate or defer). — [Venugopalan, "GTD: The weekly review checklist" (2019)](https://medium.com/@criticalmind/gtd-the-weekly-review-checklist-ba05175a69d5)

**Bullet Journal migration**
- Monthly migration: at a new month, X out completed tasks and assess each open one. If it is irrelevant, strike it out. If it is still needed, turn "•" into ">" and copy it to the new Monthly Log's task page or a Collection. Also check the **Future Log** for items scheduled this month and migrate them into the new Monthly Log. — [bulletjournal.com Migration 101](https://bulletjournal.com/blogs/faq/migration)
- Rationale: "If an entry isn't worth the effort to rewrite, then it's probably not that important. Get rid of it." — [bulletjournal.com Migration 101](https://bulletjournal.com/blogs/faq/migration)
- Community reading: Ryder's method is a monthly migration, not migrating every open task daily. — [r/bujo thread](https://www.reddit.com/r/bujo/comments/aqunsq/does_anyone_follow_the_ryder_carroll_method/) (forum, low authority)
- Yearly migration (Ryder Carroll): use December as a productivity sprint, scope the next journal, and review on January 1. — [Ryder Carroll, "Migrating Notebooks" (Medium)](https://medium.com/bullet-journal/migrating-notebooks-d018973491a9)

### Inferences
Proposed Axenda "Revisión semanal" (one wizard, combined review + plan as in Sunsama's option, default Sunday evening or Monday morning, configurable):
1. **Semana en cifras**: tasks done / migrated / dropped per day (bar per day), habits streak summary, top-3 hit rate, and estimated vs real if tracked.
2. **Logros**: auto-list completed tasks plus a free "highlights" textarea, saved as a note on the week.
3. **Migración**: every open task from the past week, one row each, with actions ✓ / `>` this week (choose a day) / `<` future log / strike. Show a **migration counter**: tasks migrated ≥3 times get a badge asking "Seguro? Delegar, dividir ou eliminar?". This is the BuJo friction principle, automated.
4. **Mirar adiante**: next 7–21 days of GCal events plus future-log items, with a "preparar algo?" quick-add per event (GTD 1/2/3-week look-ahead).
5. **Obxectivos da semana**: 3–5 objectives (tags or a special bullet). Tasks link to them via a tag, and progress is shown in the week view (Sunsama weekly objectives, Akiflow "Goal" priority).
6. **Capacidade**: per-day load bars for the coming week (Σ est vs free hours) with drag-to-another-day.
7. **Resumo**: auto-drafted text ("Rematei X, migrei Y, obxectivos: …"), editable, saved as a note; mark the ritual complete (a checkmark in the nav, like Sunsama).
- **Monthly migration** ritual on the first day of the month: same UI as step 3 but over the whole month, plus pulling this month's Future Log items into the Monthly Log. This is the most BuJo-authentic feature and fits Axenda's existing month and future views.
- Keep "skipped ritual becomes the first step of the next one" (Akiflow) so missed reviews don't accumulate.

### Gaps
- I did not fetch the official GTD source (gettingthingsdone.com "Get Clear / Get Current / Get Creative" weekly review checklist). The three-phase structure is from general knowledge and is unverified here, so the checklist above relies on a practitioner blog.
- I did not fetch the content of Ryder Carroll's book on daily/monthly reflection (AM/PM reflection) beyond the official migration page.

## 4. Open-source equivalents on GitHub (URLs, stars, license, reusable ideas)

### Takeaway
Super Productivity (MIT, about 24.4k★) is the most complete OSS planner (estimates, schedule, timers, worklog), but it is a large Angular app, so mine it for ideas, not code. For vanilla single-file reuse, the most relevant repos are **Planly** (MIT, one HTML file, timeline where height = duration) and **dayGLANCE** (MIT, JavaScript). The **Obsidian Day Planner** inline time format and **obsidian-rollover-daily-todos** rollover logic are simple patterns to copy.

### Cited Findings
Star and license data from the GitHub search API, 2026-12-06 (counts change):
| Repo | ★ | License | Lang | Relevance |
|---|---|---|---|---|
| [super-productivity/super-productivity](https://github.com/super-productivity/super-productivity) | 24,395 | MIT | TypeScript | "To-do list, time tracker and daily planner… offline-first". Planner with estimate summaries, schedule view, timeboxing, timers with idle detection, Pomodoro, worklog. |
| [logseq/logseq](https://github.com/logseq/logseq) | 45,809 | AGPL-3.0 | Clojure | Journal-first outliner (daily-note workflow). AGPL, so ideas only. |
| [obsidian-tasks-group/obsidian-tasks](https://github.com/obsidian-tasks-group/obsidian-tasks) | 4,139 | MIT | TypeScript | Inline task metadata (`⏳ scheduled`, due dates). |
| [ivan-lednev/obsidian-day-planner](https://github.com/ivan-lednev/obsidian-day-planner) | 2,750 | MIT | TypeScript | Timeline + multi-day planner from daily notes, ICS overlay, time tracking (clocks). |
| [liamcain/obsidian-periodic-notes](https://github.com/liamcain/obsidian-periodic-notes) | 1,373 | MIT | TypeScript | Daily/weekly/monthly notes (last push 2024-08, likely unmaintained). |
| [lumoe/obsidian-rollover-daily-todos](https://github.com/lumoe/obsidian-rollover-daily-todos) | 372 | MIT | JavaScript | Rolls open todos from the previous daily note into today's. |
| [j-palindrome/obsidian-time-ruler](https://github.com/j-palindrome/obsidian-time-ruler) | 352 | MIT | TypeScript | Drag-and-drop "time ruler" combining a task list and a calendar. |
| [kaijiabo/open-sunsama](https://github.com/kaijiabo/open-sunsama) | 207 | NOASSERTION (check before reuse) | TypeScript | Sunsama clone: kanban of days, drag-to-calendar timeboxing, focus mode + timer, rollover. |
| [krelltunez/dayGLANCE](https://github.com/krelltunez/dayGLANCE) | 198 | MIT | JavaScript | "Your day, at a glance". Timeline you drag tasks onto. |
| [ebullient/obsidian-day-planner-og](https://github.com/ebullient/obsidian-day-planner-og) | 179 | MIT | TypeScript | Original day planner with pomodoro from a markdown list. |
| [hy4hy/Planly](https://github.com/hy4hy/Planly) | 17 | MIT | HTML | "Self-hosted, privacy-first day planner PWA… Vertical timeline where a task's height is its duration, drag to reschedule, repeating tasks… Offline-first… **One HTML file, MIT**." |
| [TJ-coding/life-console](https://github.com/TJ-coding/life-console) | 12 | AGPL-3.0 | JavaScript | Keyboard-first PWA planner: time-blocking, deadlines, goals. |
| [MatsuriMW/nautilus-spiral](https://github.com/MatsuriMW/nautilus-spiral) | 41 | AGPL-3.0 | JavaScript | Events pinned, to-dos "flow into the gaps" (a gap-fill pattern). |
| [mihaiconstantin/bujo](https://github.com/mihaiconstantin/bujo) | 75 | MIT | TypeScript | BuJo syntax highlighting for Markdown (signifier grammar). |
- Obsidian Day Planner's task format: `- [ ] 10:00 - 10:30 Wake up` in a daily note shows on the timeline. Tasks elsewhere appear via a scheduled property (`⏳ 2021-08-29` or `[scheduled:: …]`). It shows internet calendars via an `.ics` link and has a mini-timeline in the status bar for the "upcoming 3 hours". Time tracking records clock-in/out as properties and renders them as a second timeline (experimental). — [obsidian-day-planner README](https://github.com/ivan-lednev/obsidian-day-planner)
- Open Sunsama: "Each day is a column on a board, next to your backlog. Each morning you drag in what fits today. Tasks you don't finish roll over to tomorrow". Blocks are resizable on the calendar. — [opensunsama.com blog, Nov 2026](https://opensunsama.com/blog/best-open-source-planner-apps) (vendor blog, self-ranked #1)
- Super Productivity "doesn't force a specific ritual. You get the same building blocks with more flexibility" (vendor's own comparison). — [super-productivity.com](https://super-productivity.com/compare/sunsama-vs-super-productivity/)
- Super Productivity v18.5.0 (2026) changes: rebuilt Focus Mode, week-view scaling in the schedule, estimated time in iCal planner entries, project sections. — [r/linuxapps](https://www.reddit.com/r/linuxapps/comments/1taavbd/super_productivity_v1850_open_source_task/)

### Inferences
Reusable in vanilla JS (ideas or code, MIT only):
- **Inline time syntax** (Day Planner): parse `HH:MM-HH:MM` or `HH:MM ~45m` at the start of a rapid-log line so timeboxing can be typed on mobile without dragging. Regex-level complexity.
- **Rollover** (obsidian-rollover-daily-todos): on first open of a new day, offer "Pasar N tarefas abertas de onte?" rather than moving them silently. Combine it with the BuJo `>` signifier and a migration counter.
- **Height = duration timeline** (Planly, Structured): Axenda already has a timeline. Make block height proportional to `est`, show a "now" line, and support resize handles for the estimate. Pointer Events give one code path for touch and mouse.
- **Mini "next 3 hours" strip** (Day Planner status bar): a compact header widget on phone.
- **Worklog / clock-in** (Super Productivity, Day Planner): optional start/stop on a block, feeding estimated-vs-real in reviews.
- Libraries via CDN if needed: SortableJS for drag lists. Use the existing GCal overlay for busy intervals. No scheduling library is needed because greedy gap-filling is about 50 lines.
- AGPL projects (Logseq, life-console, nautilus-spiral) are for ideas only. Don't copy code into a personal app you might share. Open Sunsama's license is NOASSERTION, so verify it first.

### Gaps
- The direct GitHub repo API was blocked in this session, so stars and licenses come from GitHub search results. I could not open Planly's or dayGLANCE's source to confirm code quality or exact features beyond their descriptions.
- I didn't verify Super Productivity's exact "plan your day" dialog steps (e.g. "Add tasks for today" or a day-end review screen) from primary docs. The search returned nothing for those terms.

## 5. Which features fit a lightweight single-file app, and what is overkill

### Takeaway
High value at low cost: the guided morning wizard, the evening shutdown with rating and reflection, estimates with a workload bar, greedy "fill gaps" with preview and undo, rollover/migration with a counter, a weekly review wizard with objectives, monthly migration, and daily themes. Overkill: AI agents and parsing, continuous auto-rescheduling, integrations and sharing, team features, deadline-hardness scheduling engines, and complex statistics.

### Cited Findings
- Sunsama's own direction shows the ritual's core is a handful of steps. The legacy wizard has 5 steps, weekly planning has 2 and weekly review has 3, "each takes a few minutes". — [Sunsama Legacy](https://help.sunsama.com/docs/usage-guides/daily-planning/legacy); [Sunsama Weekly](https://help.sunsama.com/docs/usage-guides/weekly-objectives/weekly-planning/)
- Sunsama's weekly rituals "aren't available in the mobile app" and its shutdown reportedly isn't available on phone-sized browsers. This is a gap Axenda can fill with phone-first single-step screens. — [Sunsama Weekly](https://help.sunsama.com/docs/usage-guides/weekly-objectives/weekly-planning/); [Routinery](https://www.routinery.app/blog/evening-shutdown-routine-apps-remote-workers)
- Ellie is described as "skip it if a planning ritual every morning is the part you always skip", so rituals must be skippable and short. — [FOCO Ellie review](https://www.tryfoco.com/ellie-planner-review/)
- Structured's appeal is "One screen, one decision… Setup fatigue kills a lot of planners before week two". — [Habitbox Structured review](https://habitbox.app/blog/structured-app-review)
- Motion's scheduler "depends on its inputs" (tasks without a duration can't be scheduled), so auto-scheduling demands disciplined data entry. — [Viktor Motion review](https://viktor.com/blog/motion-ai-review)
- Research summarised by Routinery: unfinished tasks correlate with more work-related thoughts in time off (meta-analysis, ρ = .382 between-person). This supports "park open loops" at shutdown, though no study tested an app. — [Routinery, citing PubMed 41554526](https://www.routinery.app/blog/evening-shutdown-routine-apps-remote-workers)

### Inferences
**Fits Axenda (priority order):**
1. "Planificar o día" wizard (5 steps above), auto-offered on first open after a configurable hour and always skippable. If yesterday's shutdown was skipped, it opens with "Onte" first.
2. Per-task estimate (`~30m`) plus a workload bar against the shutdown time and GCal busy time.
3. "Pechar o día": summary, mood 1–5, "Hoxe foi…", habits tick, decision on unfinished tasks, saved as a note. Optional shutdown-time reminder via the Notification API when the tab is open (no push server).
4. "Encher ocos" greedy auto-timebox with ghost preview, accept-all and undo.
5. Migration counter and "stale task" prompt (≥3 migrations).
6. Weekly review + plan wizard with 3–5 weekly objectives and per-day capacity bars.
7. Monthly migration wizard (BuJo), including Future Log → Monthly Log.
8. Daily theme per weekday (one string, shown as a header and used to suggest tagged tasks).
9. Ritual completion markers (checkmark in nav, plus a logged "✓ Planificación" entry in the day like Sunsama).
10. Optional: start/stop timer for estimated vs real; "now" line and next-3-hours strip.

**Overkill for Axenda:** AI braindump/agent planning and learned rules (Sunsama Autoplan), continuous background rescheduling and ETA beacons (Motion/Reclaim), Frames with filters (keep only simple "working hours"), Slack/Teams/email sharing of highlights, third-party task integrations, team highlight feeds, booking links, per-channel time analytics.

### Gaps
- No user-research data was found on completion rates of planning rituals (how often users skip them). The skippability recommendation is an inference.
- Data model and storage details for Axenda (localStorage vs IndexedDB, sync) weren't researched here and affect how stats and history can be computed.
