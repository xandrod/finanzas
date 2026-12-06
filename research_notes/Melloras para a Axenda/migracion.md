# Migrating overdue and unfinished tasks: patterns for Axenda

Research date: 2026-12-06. Network limits: direct fetches of todoist.com, sunsama.com and culturedcode.com failed in this session, and the GitHub API was blocked. Pages were read through Firecrawl search and scrape instead. Reddit could not be scraped. Star counts are given only where a page showed them.

## 1. How mainstream task apps handle overdue tasks (Todoist, Things 3, TickTick, Sunsama, Akiflow, Super Productivity, Amie, Structured)

### Takeaway
There are three families of design:
- **Bulk one-click reschedule:** Todoist, TickTick, Super Productivity.
- **Silent automatic carry:** Things 3 and Sunsama. Sunsama adds a visible rollover counter and auto-archives a task after N consecutive rollovers.
- **Return to an inbox for re-planning:** Akiflow-style.

The most bujo-compatible element is Sunsama's pair of "rollover counter" and "auto-archive after N days". The most efficient pattern for many tasks is Todoist's "Reschedule" button on the Overdue section header.

### Cited Findings
**Todoist**
- The Today view has an "Overdue" section. On web you click "Reschedule" to the right of the Overdue section header to reschedule all overdue tasks; on iOS and Android it is "Reschedule" at the top-right. The same button exists in the Upcoming view. — [Todoist Help: Plan your day with the Today view](https://www.todoist.com/help/todoist/get-started/plan-your-day-with-the-today-view-UVUXaiSs); [Todoist Help: Schedule a date and time](https://www.todoist.com/help/todoist/features/schedule-a-date-and-time-for-your-todoist-tasks-q7VobO)
- Overdue dates are shown in red. — [Todoist Help: Schedule a date and time](https://www.todoist.com/help/todoist/features/schedule-a-date-and-time-for-your-todoist-tasks-q7VobO)
- In the Today view you can drag overdue recurring tasks to the bottom of the list to postpone them to tomorrow. — [Todoist Help: Recurring dates](https://www.todoist.com/help/todoist/features/introduction-to-recurring-dates-YUYVJJAV)
- Todoist launched "Smart Schedule" in 2016. It was an ML feature: "Reschedule Overdue" suggested new dates for all overdue tasks in one click, spread across days according to upcoming load, and the user could accept or edit each suggestion. — [MacStories](https://www.macstories.net/news/todoist-launches-smart-schedule-an-ai-based-feature-to-reschedule-overdue-tasks/); [TechCrunch 2016](https://techcrunch.com/2016/11/16/todoist-uses-machine-learning-to-predict-your-task-due-dates/). Whether Smart Schedule still exists in the current help center was not verified. The current help pages above mention only "Reschedule".

**Things 3**
- Every to-do belongs to Today (with the optional This Evening section), Upcoming, Anytime or Someday. To-dos with a future start date "hibernate in Upcoming until their start date arrives. Then they automatically move over to Today." A start date means "when can I start", not a due date. — [Things Support: Scheduling To-Dos](https://culturedcode.com/things/support/articles/2803579/)
- Deadlines are separate from start dates. A to-do with a deadline stays active in Anytime, and the days remaining are shown next to it as a countdown. The date picker has shortcuts for Today, This Evening and Someday. — [Things Support: Scheduling To-Dos](https://culturedcode.com/things/support/articles/2803579/)
- Someday is "a holding space for vague tasks… encouraging occasional reviews". — [Things Support: Today, Upcoming, Anytime, Someday](https://culturedcode.com/things/support/articles/4001304/)
- A user thread notes that in Things "overdue items will be on top" of Today. — [r/thingsapp](https://www.reddit.com/r/thingsapp/comments/j5l77l/what_happens_in_things_if_you_dont_complete/) (snippet only; the thread could not be scraped).

**TickTick**
- The web changelog (2021-08-31) lists "Support for postponing overdue tasks to today". The same changelog adds "Won't Do", for throwing "meaningless or impossible tasks away without deleting them". — [TickTick changelog](https://ticktick.com/public/changelog/en.html)
- A Medium author notes that in TickTick overdue tasks "stay in place", and that its "Arrange tasks" function makes them easy to reorganise. — [Medium: How to Manage Your Overdue Tasks with TickTick](https://josephmavericks.medium.com/how-to-manage-your-overdue-tasks-with-ticktick-87874b5f8f20)

**Sunsama**
- "All tasks automatically roll over to the next day's task list if they are left incomplete at midnight." — [Sunsama: Task rollover basics](https://help.sunsama.com/docs/getting-started/basics/task-rollover-and-recurring-tasks-the-basics/)
- Incomplete tasks show a numbered circle indicator with the count of consecutive rollover days. — [Sunsama: Tasks basics](https://help.sunsama.com/docs/getting-started/basics/task-basics/)
- Auto-archive captures tasks that rolled over several consecutive days without completion activity. The default threshold is more than 4 days. The threshold is configurable or can be turned off. — [Sunsama: Archive](https://help.sunsama.com/docs/usage-guides/archive/)
- Archive UX:
  - A pink badge appears on the archive icon.
  - A message at the bottom of the list reads "N Tasks moved to archive".
  - The archive opens from the right panel (moon icon) or with Shift+A.
  - Tasks enter the archive only automatically.
  - Tasks stay there until moved, completed or deleted.
  - Archived tasks are searchable by an "Archived" tag.
  
  The stated purpose is "to help you declutter your task list of tasks you simply aren't doing". — [Sunsama: Task rollover basics](https://help.sunsama.com/docs/getting-started/basics/task-rollover-and-recurring-tasks-the-basics/); [Sunsama: Archive](https://help.sunsama.com/docs/usage-guides/archive/)
- Sunsama FAQ: "Unfinished tasks always move to the next day. To clear out tasks that keep rolling over, lower the number of days in your archive setting." — [Sunsama FAQ](https://help.sunsama.com/docs/faq/faq/)

**Akiflow**
- The Inbox holds unplanned tasks, kept separate from Today. Akiflow's guidance: do tasks under 2 minutes now, plan longer ones, and send non-urgent ones to "Someday". — [Akiflow: Your Inbox](https://product.akiflow.com/help/articles/5284502-your-inbox)
- Users have asked for unfinished tasks to "automatically move back to the inbox if not completed by the end of the scheduled day". Users have also asked for a recurring-task option "don't carry over if missed", where missed instances expire instead of going overdue. These are feature requests, so the behaviour is not confirmed as shipped. — [Akiflow feedback: auto-move to inbox](https://product.akiflow.com/p/automatically-move-unfinished-tasks-to-inbox); [Akiflow feedback: routines](https://product.akiflow.com/p/add-routines-recurring-tasks-overdue)
- Akiflow publishes an AI workflow: "If I have overdue tasks, propose a new time to work on them." — [Akiflow workflows](https://akiflow.com/workflows)

**Super Productivity (open source)**
- Super Productivity added an "Overdue" section. It has a single button that adds all overdue items to Today at once.
- Users complained that the button puts overdue items at the top, pushing today's new items down, and loses their manual ordering.
- Other users treated "Today" as a running list and did not want overdue semantics at all. The maintainer agreed to make overdue optional.
- [GitHub issue #4406](https://github.com/super-productivity/super-productivity/issues/4406)

### Inferences
- A one-tap "everything to today" is the cheapest pattern, but it defeats the bujo intent. Super Productivity users also report ordering problems, so moved items should go after today's own items, or the order should be preserved.
- Sunsama's counter, "N days carried", is the cleanest fit for Axenda. It makes the "pile of guilt" visible without blocking the user.

### Gaps
- **Amie and Structured:** no reliable source found on their overdue handling (only a comparison page).
- **Things 3:** an official statement that incomplete Today to-dos stay in Today indefinitely was not found. This is widely known behaviour but not confirmed by the pages read.
- **Todoist today:** the current state of Smart Schedule's AI suggestions was not verified.

## 2. Official Bullet Journal method, bujo apps, and triage UX

### Takeaway
Ryder Carroll frames migration as deliberate friction: rewriting forces you to ask whether a task is still worth doing. The official Companion app keeps that friction by making on-the-go entries expire after 72 hours. Users say this motivates them to migrate.

### Cited Findings
- Official definition:
  - Migration "lets you reassess whether a task is still relevant or if it's become unimportant".
  - If a task is irrelevant, strike out the whole line.
  - If it still needs attention, migrate it by turning "•" into ">".
  - "By migrating tasks, we get to see what once mattered and understand why that may no longer matter to us."
  
  The page also describes a review after roughly two months of journaling. — [bulletjournal.com: Migration 101](https://bulletjournal.com/blogs/faq/migration)
- The official site also describes yearly migration. — [bulletjournal.com: Yearly Migration](https://bulletjournal.com/blogs/bulletjournalist/yearly-migration)
- Bullet Journal Companion (official iOS app, about 4.5 stars from about 2K ratings): on-the-go entries disappear after 72 hours (one review says 48 hours). Users mark them "Migrated" when copied to paper. Reviews:
  - "The fact that they disappear in 72 hours actually motivates me to migrate them."
  - "Keeps me accountable."
  - Others call the expiry "annoying".
  
  [Reddit r/bujo](https://www.reddit.com/r/bujo/comments/1mpt158/bullet_journal_companion_app/); [App Store reviews](https://apps.apple.com/gb/app/1201419241?see-all=reviews&platform=iphone); [AppsHunter reviews summary 2026](https://appshunter.io/ios/app/bullet-journal-companion/id1201419241/reviews)
- The Elisi digital bujo guide describes migrating and reviewing "without redrawing layouts". — [Elisi guide](https://www.elisiapp.com/help/en/bullet-journal-guide/)
- A Reddit bujo user built a weekly grid for "a much quicker daily migration", with days across the top and tasks down the page. — [r/bujo](https://www.reddit.com/r/bujo/comments/aqunsq/does_anyone_follow_the_ryder_carroll_method/)

### Inferences
- Bujo intent keeps a decision per task, but each decision can cost one keystroke or one swipe instead of opening a menu. A triage mode keeps the "conscious decision" while removing the tedium.
- Expiry, as in Companion, is an accepted bujo-aligned forcing function. An Axenda analogue: after N days an unaddressed task goes to a "Someday / Algún día" pile, not to deletion.

### Gaps
- **Other bujo apps:** no reliable sources found on Lumen, Noteship or Rocketbook migration UX.
- **Keyboard triage:** no sources fetched on Superhuman-style triage. The general pattern (one item focused, J/K to move, one-key actions, auto-advance) is common knowledge and was not verified in this session.

## 3. Open-source implementations (Obsidian, Logseq, Super Productivity, Org-mode, bujo repos)

### Takeaway
Most OSS plugins do automatic full rollover:
- They copy or move every unchecked item to today when today's note is created or opened.
- They run once per day.
- Some offer a tag filter for opt-in or opt-out, and an undo.

None counts migrations. Org-mode is the reference for showing how long a task has been overdue.

### Cited Findings
**Obsidian "Rollover Daily Todos"** — https://github.com/lumoe/obsidian-rollover-daily-todos — 372 stars, 108 forks, MIT. [GitHub README](https://github.com/lumoe/obsidian-rollover-daily-todos)
- Takes incomplete todos from the closest earlier daily note, from the whole file regardless of heading, and puts them into today's note. It does nothing if today's note doesn't exist.
- Runs automatically when a new daily note is created. There is also a manual command, "Manual Rollover Todos Now".
- "Undo last rollover" works within 2 minutes, with a single level of undo.
- Settings:
  - disable automatic rollover;
  - template heading to insert under;
  - delete incomplete todos from the previous day (the default is to copy, leaving them unchecked in both notes);
  - remove empty todos;
  - roll nested children;
  - custom done markers (default x, X, -).
- A fork, "Rollover Plus", rolls to today or tomorrow, or moves the current selection to tomorrow. — [Obsidian community: Rollover Plus](https://community.obsidian.md/plugins/rollover-plus)

**Obsidian bujo migration plugin** — https://github.com/lwshaban/obsidian-bullet-journal-migration — 1 star, 0BSD, active Nov 2026. It migrates tasks between daily, weekly and monthly notes with BuJo-style markers. Source: GitHub search API result in this session (the description only was seen, not the code).

**Logseq "Migrate" plugin** — https://github.com/nnavnita/migrate — 0 stars, v0.1.5 (Jun 2026). The license was not shown on the page. [GitHub README](https://github.com/nnavnita/migrate)
- Runs on plugin load, on route change to a journal page and on graph switch, at most once per local day. A `lastMigratedDate` setting guards the once-a-day run.
- Scans all journal pages older than today for blocks whose marker is TODO, DOING, LATER or NOW, and moves them to the bottom of today's journal.
- `filterMode`:
  - `all`
  - `exclude-tagged`: a `#migrate`-style tag keeps a task on its original day.
  - `only-tagged`: conservative opt-in.
- `moveStyle`:
  - `move`: cut and paste.
  - `move-with-ref`: inserts a `((uuid))` reference where the block was.
- Manual commands: "/Migrate undone now" and "Migrate: run now".

**Other Logseq plugins**
- QWxleA/Unfinished-business migrates yesterday's unfinished tasks to today and is meant to run from a template. — https://github.com/qwxlea/Unfinished-business
- absorb-it/logseq-plugin-transfer-journal-todos moves all unfinished tasks from the last journal to the new one each time a journal is created. — https://github.com/absorb-it/logseq-plugin-transfer-journal-todos
- ehudhala/logseq-plugin-daily-todo — [Logseq marketplace listing](https://github.com/yoyurec/logseq-marketplace/blob/master/plugins.json)

**Omarchy bujo plugin** — https://github.com/IpastorSan/omarchy-plugin-bujo — MIT, 0 stars. "Tasks belong to a day; migrate what you didn't finish." Description only.

**Super Productivity** — https://github.com/super-productivity/super-productivity. Uses an Overdue section with an "add all to today" button; see question 1. Stars and license were not retrievable in this session (the GitHub API was blocked).

**Org-mode**
- The agenda shows tasks past their scheduled date on today's agenda with an "Sched. Nx:" prefix, where N is the number of days since the scheduled date. This is effectively an age counter. — [StackOverflow: what does "Sched. 5x" mean](https://stackoverflow.com/questions/39742318/org-mode-agenda-what-does-sched-5x-mean)
- The exact prefix format was seen only in a snippet.

### Inferences
- The common OSS logic is a good fit for a single HTML file:
  - Guard with "lastRolloverDate" in localStorage.
  - On opening today, collect open tasks from earlier days.
  - Copy each one to today and mark the original ">".
  - Keep an undo buffer.
- The "copy, not move" default from Rollover Daily Todos matches Axenda's model: the original stays in its day, marked ">".
- A tag filter, like Migrate's `exclude-tagged`, maps to an "anchored" flag for tasks that belong to a specific date.

### Gaps
- **Obsidian Tasks** (obsidian-tasks-group/obsidian-tasks): not researched in detail. It is a query plugin with due, scheduled and start dates, not a rollover tool. Its stars and license were not retrieved.
- **Org-mode configuration:** no source fetched on org-mode's carry-over settings (for example, org-agenda-skip-scheduled-if-done).
- **Stars and licenses:** several Logseq plugins' stars and licenses could not be retrieved.

## 4. Anti-patterns: the "pile of guilt" and how apps surface stale tasks

### Takeaway
Silent infinite rollover produces a growing, demoralising list. The apps that address it do so in three ways:
- **Counting:** Sunsama's rollover circle, org-mode's "Sched. Nx".
- **Auto-quarantining:** Sunsama's archive after more than 4 days, Companion's 72-hour expiry.
- **A guilt-free discard state:** TickTick's "Won't Do", Things' Someday, Akiflow's Someday.

### Cited Findings
- Sunsama's archive exists "to help you declutter your task list of tasks you simply aren't doing". Its FAQ recommends lowering the archive day threshold to clear tasks that keep rolling over. — [Sunsama: Rollover basics](https://help.sunsama.com/docs/getting-started/basics/task-rollover-and-recurring-tasks-the-basics/); [Sunsama FAQ](https://help.sunsama.com/docs/faq/faq/)
- Sunsama's best-practice advice: review archived tasks regularly, and adjust settings if important tasks keep getting archived. — [Sunsama: Archive](https://help.sunsama.com/docs/usage-guides/archive/)
- TickTick's "Won't Do" lets you "throw those meaningless or impossible tasks away without deleting them". — [TickTick changelog](https://ticktick.com/public/changelog/en.html)
- Ryder Carroll: migration shows "what once mattered and… why that may no longer matter". Striking out is a valid outcome. — [bulletjournal.com](https://bulletjournal.com/blogs/faq/migration)
- Super Productivity users pushed back on auto "Overdue" semantics for tasks that were never really dated. — [SP #4406](https://github.com/super-productivity/super-productivity/issues/4406)
- Akiflow users asked for recurring tasks to expire rather than pile up as overdue. — [Akiflow feedback](https://product.akiflow.com/p/add-routines-recurring-tasks-overdue)

### Inferences
- Axenda already has the data for a migration counter, derived without schema changes: count the chain of ">" copies of an item. It can also be stored explicitly as `item.mig` (an integer) plus `item.orig` (the first date).
- **Proposed bujo-style rule:** at 3 or more migrations, show the task as "stale" (for example, a small "×3" badge and muted colour), and in triage default its action to "Algún día / Descartar". Ryder's own heuristic is that a task migrated repeatedly isn't worth doing; that heuristic is widely quoted but was not verified here.

### Gaps
- No quantitative study found on rollover guilt or abandonment. The evidence is product docs and user complaints only.

## 5. Recommended designs for Axenda (vanilla JS, one HTML file, phone and PC, Galician UI)

### Takeaway
Combine three designs:
- **A:** multi-select with a bulk action bar.
- **B:** a one-card-at-a-time triage mode with keys and swipes.
- **C:** optional automatic rollover with a migration counter and a "stale" threshold that sends tasks to an "Algún día" list.

A and B together are the minimum. C is optional, and its threshold should be configurable, as in Sunsama.

### Cited Findings (basis for each design)
- **A. Bulk select + one action.** Precedent: Todoist's "Reschedule" on the Overdue section header ([Todoist Help](https://www.todoist.com/help/todoist/get-started/plan-your-day-with-the-today-view-UVUXaiSs)) and Super Productivity's add-all-to-today button ([SP #4406](https://github.com/super-productivity/super-productivity/issues/4406)).
- **B. Triage one at a time.** Precedent: the bujo requirement of a per-task conscious decision ([bulletjournal.com](https://bulletjournal.com/blogs/faq/migration)), with one-keystroke actions as in Things' ⌘S date picker shortcuts for Today, This Evening and Someday ([Things Support](https://culturedcode.com/things/support/articles/2803579/)).
- **C. Automatic rollover plus counter plus quarantine.** Precedent: Sunsama's midnight rollover, numbered circle and auto-archive after more than 4 days ([Sunsama](https://help.sunsama.com/docs/getting-started/basics/task-rollover-and-recurring-tasks-the-basics/)); Obsidian Rollover's once-per-new-note trigger and 2-minute undo ([lumoe](https://github.com/lumoe/obsidian-rollover-daily-todos)); Logseq Migrate's once-a-day guard and tag exclusion ([nnavnita/migrate](https://github.com/nnavnita/migrate)).

### Inferences: concrete specs

**Design A: "Seleccionar varias" in the "Por migrar" box**
- Each row gets a checkbox. Long-press on phone, or Shift-click on PC, enters selection mode. The header has "Todas" and "Ningunha".
- A sticky bottom bar offers: "→ Hoxe" (migrate, ">"), "Programar…" (one date picker for all, "<"), "Algún día" and "Descartar" (strike-through).
- Group the list by origin day ("Onte", "Hai 3 días"…) with a per-group "seleccionar grupo" action. This allows "carry all of yesterday, review the rest".
- Append migrated items after today's existing items and preserve their relative order. This avoids Super Productivity's ordering complaint.
- Show a 10-second undo toast ("12 tarefas migradas · Desfacer"). Implement it as a snapshot of the affected day docs before the batch write.

**Design B: "Modo revisión", one card at a time**
- One full-width card shows: task text, origin date, age ("hai 5 días") and migration count ("migrada 2×").
- Keys:
  - **→ / H** = Hoxe (">")
  - **P** = Programar: date picker with Mañá, Luns and +1 semana chips
  - **A** = Algún día
  - **X / ←** = Descartar
  - **Espazo** = Saltar
  - **Z** = Desfacer
- Swipes on phone: right = Hoxe, left = Descartar, up = Programar, down = Saltar. Use pointer events with a ~80px threshold, colour hints and auto-advance.
- A progress line ("4 / 17") and a final summary ("9 migradas, 5 descartadas, 3 programadas").
- Defaults:
  - Items with migration count ≥ 3 open with "Descartar / Algún día" highlighted.
  - Items from yesterday open with "Hoxe" highlighted.
- This keeps Ryder's conscious decision at roughly 1 second per task.

**Design C: optional automatic rollover with counter (setting "Migración automática")**
- On the first app open of a new day (guarded by `localStorage.lastRollover = 'YYYY-MM-DD'`):
  - Copy all open tasks from previous days into today, mark the originals ">", and set `mig = (mig||0)+1` and `orig = orig || sourceDate`.
  - Show the banner "N tarefas trasladadas automaticamente · Revisar · Desfacer".
- Show a "×N" badge on each item.
- When `mig` exceeds a threshold (configurable, default 3; Sunsama uses more than 4 days), do not roll the task. Send it to an "Algún día / Conxelado" collection and add one line to the banner: "3 tarefas levan moito tempo arrastradas → Algún día".
- An "ancorada" or "#non-migrar" flag excludes tasks tied to a specific date, as in Logseq Migrate's `exclude-tagged`.
- Recurring or habit items should expire, not roll. This follows the Akiflow request.
- Shrink the 60-day lookback, or cap it: anything older than the threshold goes straight into the "Algún día" pile on first run, so the user is not faced with a 60-day backlog.

**Hybrid recommendation**
- Default: show the "Por migrar" box with a primary button "Revisar (N)" that opens Design B, plus a secondary "Migrar todas as de onte" for A.
- Design C stays opt-in for users who prefer Sunsama-style flow. The counter and "Algún día" threshold apply in all modes.

### Gaps
- No user testing data on swipe direction conventions for "migrate" vs "discard". Gmail, Tinder and Superhuman conventions differ. Pick one and show the hints on screen.
