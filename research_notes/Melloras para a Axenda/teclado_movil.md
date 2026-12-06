# Keyboard-first and cross-device (phone + PC) UX patterns for Axenda

Research date: 2026-12-06. Note on method: direct WebFetch to vendor sites was blocked by the session network policy; pages were retrieved through Firecrawl scrape/search instead. GitHub API access was not available, so library maintenance data comes from the npm registry (publish dates, licenses, versions) and from the package READMEs. jsDelivr/unpkg could not be reached to measure bundle sizes directly; sizes below are the authors' own claims.

## 1. Keyboard schemes of reference apps (comparative table)

### Takeaway
There is a clear de-facto standard for web productivity apps: single-letter keys act on the focused item, `j/k` + arrows move focus, `g` + letter sequences (Gmail lineage) or `Cmd/Ctrl+1..n` switch views, `Cmd/Ctrl+K` opens a command palette that shows each command's shortcut, and `?` opens a searchable cheat sheet. Native Mac apps (Things) use modifier chords instead of bare letters. Letter meanings for item actions differ between apps (complete is `E` in Todoist, `C` in Sunsama, `D` in Amie, `Cmd+K` in Things), so there is no universal "complete" key.

### Cited Findings

**Todoist (web/desktop)** — [Todoist help: Use keyboard shortcuts](https://www.todoist.com/help/todoist/features/use-keyboard-shortcuts-in-todoist-Wyovn2)
- Quick Add `Q`; search `/` or `F`; Quick Find / command `Cmd/Ctrl+K`; show shortcuts `?`; toggle sidebar `M`; undo `Cmd/Ctrl+Z` (only while the undo toast is on screen).
- Focus navigation: `J`/`↓` down, `K`/`↑` up, `←/→` left/right; `Tab`/`Shift+Tab` move focus between elements of the task view.
- View navigation: `G` then `I` Inbox, `G` then `T` Today, `G` then `U` Upcoming, `G` then `L` labels, `G` then `P` projects, `H` home; `O` then letter opens panels (settings, theme, help). Desktop apps also: `Cmd/Ctrl+1` Inbox, `+2` Today, `+3` Upcoming, `+4` Filters & Labels. Back/forward `Cmd+[`/`Cmd+]` (mac), `Alt+←/→` (Windows).
- Task actions on the focused task: complete `E`; open `Enter`; edit `Cmd/Ctrl+E`; set date `T`; remove date `Shift+T`; priority `1`–`4`; cycle priority `Y`; comment `C`; label `L`; move to... `V`; more actions `.`; select `X`; multi-select toolbar `,`; delete `Cmd+Delete` / `Shift+Delete`.
- Task creation: `A` adds at bottom of list, `Shift+A` at top; in the editor `Enter` saves and creates a new one below.
- Inline capture syntax in Quick Add: `p1`–`p4` priority, `#` project, `/` section, `@`/`%` label, `!` reminder, `{date}` deadline.
- Global (desktop app, OS-wide) Quick Add: `Option+Space` (mac) / `Ctrl+Space` (Windows); not supported on Linux.
- Undo works only while the confirmation toast is visible, including after drag and drop.

**Things 3 (Mac)** — [Things: Keyboard Shortcuts for Mac](https://culturedcode.com/things/support/articles/2785159/)
- Quick Entry (global) `Ctrl+Space`; new to-do `Cmd+N`; new to-do below selection `Space`; paste multiline text creates one to-do per line.
- Open selected `Return`; save and close `Cmd+Return`; complete `Cmd+K`; cancel `Opt+Cmd+K`; duplicate `Cmd+D`.
- Selection: `Shift+↑/↓` extend, `Opt+↑/↓` first/last, `Cmd+A` all.
- Move: `Shift+Cmd+M` move to another list; `Cmd+↑/↓` reorder; `Opt+Cmd+↑/↓` to top/bottom.
- Dates: `Cmd+S` When; `Cmd+T` Today; `Cmd+E` This Evening; `Cmd+R` Anytime; `Cmd+O` Someday; `Ctrl+]` / `Ctrl+[` start date +/-1 day; `Ctrl+Shift+]`/`[` +/-1 week; `Shift+Cmd+D` deadline; `Ctrl+.`/`Ctrl+,` deadline +/-1 day.
- Views: `Cmd+1` Inbox, `Cmd+2` Today, `Cmd+3` Upcoming, `Cmd+4` Anytime, `Cmd+5` Someday, `Cmd+6` Logbook; `Shift+Cmd+O` navigation popover; `Cmd+←` back.
- "Type Travel": just start typing a list/tag name and press Return to jump; search `Cmd+F` but typing alone opens search.
- Tags: `Shift+Cmd+T` edit tags; user-assignable per-tag shortcut keys (`Ctrl`+key toggles that tag on the selected item).

**Linear** — secondary sources; the official docs URL `linear.app/docs/keyboard-shortcuts` returned 404 at time of research. [keyshortcuts.net Linear cheat sheet (2026)](https://keyshortcuts.net/linear-shortcuts); [shortcuts.design Linear](https://shortcuts.design/tools/toolspage-linear/)
- Command menu `Cmd/Ctrl+K`; search `/`; create issue `C`; `j/k` or arrows move; `Enter` opens; `Cmd+Enter` save and close.
- Single-letter pickers on the focused issue without opening it: `S` status, `P` priority, `A` assignee, `L` label, `Shift+D` due date; `Backspace` delete.
- `G` then letter navigation (e.g. `G I` inbox, `G P` projects, `G C` cycles). Caveat: the two secondary sources disagree on some letter assignments (e.g. what `G A` and `G M` open), so treat letters as indicative.
- Cheat sheet: keyshortcuts.net lists `Cmd/Ctrl+/`; Linear also shows `?` in-app — not verified from primary source.

**Superhuman (mail)** — [Superhuman help: Keyboard Shortcuts](https://help.superhuman.com/hc/en-us/articles/46005701270541-Keyboard-Shortcuts-in-Superhuman-Mail); [Superhuman help: Remind Me](https://help.superhuman.com/hc/en-us/articles/46005666142733-Remind-Me); [KeyCombiner Superhuman collection](https://keycombiner.com/collections/superhuman/)
- "The first shortcut to remember is Cmd+K" — Superhuman Command shows each action's shortcut on the right "making it easy to learn as you go"; the full list is reached via `Cmd+K → Shortcuts`.
- `E` mark done (archive), `Shift+E` not done, `H` remind me (snooze), `G` then `H` go to reminders, `X` select, `Shift+J/K` extend selection, `Z` undo, `/` search, `?` shortcuts, `C` compose.
- Mobile: Superhuman Command on phone is opened by pulling down from the top of the inbox and then swiping right ("L" gesture).

**Sunsama** — [Sunsama: Keyboard Shortcuts](https://help.sunsama.com/docs/usage-guides/keyboard-driven-actions/keyboard-shortcuts/); [Sunsama: basics](https://help.sunsama.com/docs/getting-started/basics/keyboard-shortcuts-the-basics/); [Sunsama: Global Add Task](https://help.sunsama.com/docs/usage-guides/keyboard-driven-actions/global-add-task/); [Sunsama: Command Palette](https://help.sunsama.com/docs/usage-guides/keyboard-driven-actions/command-palette/)
- `?` opens a *searchable* list of all shortcuts; `Cmd+K` command palette shows each command's shortcut on the right; the palette also returns top-5 matching tasks.
- Shortcuts can be turned off entirely in Settings (`Cmd+K` keeps working).
- Views: `H` board, `J` calendar, `T` Today, `N` This week, `P` daily planning, `O` daily shutdown.
- Date navigation: `Shift+Space` jump to today; `Shift+←/→` previous/next day.
- Task (hover/focused): `C` complete, `D` snooze one day, `Z` move to backlog, `Space` start timer, `F` focus mode, `Cmd+Enter` open, `Cmd+Delete` delete.
- Global add (desktop) `Cmd/Ctrl+Shift+A`; capture directives `#` channel, `~` planned time, `@` start date, `!` priority, `$` weekly objective; `Enter` save and return, `Cmd+Enter` save and open, `Esc` discard.

**Akiflow** — [Akiflow: Keyboard Shortcuts](https://product.akiflow.com/help/articles/7262522-keyboard-shortcuts); [Akiflow: Command bar](https://product.akiflow.com/help/articles/6483573-command-bar); [Akiflow feature request: direct priority keys](https://product.akiflow.com/p/keyboard-shortcut-to-set-task-priority-directly)
- Views: `I` Inbox, `T` Today, `U` Upcoming (also `Cmd/Ctrl+1/2/3`); pressing the same view key again toggles the task list; `G` "go to" picker; `/` or `Cmd+F` search.
- `J/K` or arrows previous/next task; `Cmd+↑/↓` reorder; `Shift+F` filters; `Shift+S` sort; `F` focus mode.
- Calendar: `Cmd/Ctrl+T` back to today; `-` / `=` previous/next period.
- Command bar `Cmd/Ctrl+K` in app (`Cmd+E` global on desktop); `Esc` while typing cancels natural-language date detection so "Today" stays literal text.
- Users have requested direct priority keys because `!` opens a picker requiring an extra selection — evidence that one-keystroke priority is valued.

**Amie** — [Amie docs: Tasks & Todos](https://amie.so/documentation/features/tasks); [Amie docs: Quick Start](https://amie.so/documentation/getting-started/quick-start)
- `Enter` new todo, `D` mark done, `H` schedule todo, `P` priority, `L` move to list/label, `Backspace` delete, `I` Inbox, `C` Calendar.

**Notion Calendar (Cron)** — [Notion help: Notion Calendar keyboard shortcuts](https://www.notion.com/help/notion-calendar-keyboard-shortcuts)
- The help page documents only that `?` pulls up a searchable list of all shortcuts, plus customizable system-wide shortcuts (menu bar, join meeting). Individual keys were not listed on the page.

**Gmail** — secondary sources only (Google support page not retrieved): [EmailAnalytics 2026 list](https://emailanalytics.com/101-gmail-keyboard-shortcuts-and-hotkeys-every-gmail-user-needs-to-know/); [Qualtir](https://qualtir.com/blog/gmail-keyboard-shortcuts)
- Origin of the `g` + letter "jump" convention (`g i` Inbox); `j/k` older/newer; `o`/`Enter` open; `u` back to list. Two-step shortcuts are sequences: press `g`, release, then the letter.

#### Comparative table

| Function | Todoist | Things 3 (Mac) | Linear* | Superhuman | Sunsama | Akiflow | Amie |
|---|---|---|---|---|---|---|---|
| In-app capture | `Q` (`A`/`Shift+A` inline) | `Cmd+N`, `Space` below sel. | `C` | `C` (compose) | (add task UI) | via `Cmd+K` | `Enter` |
| Global capture (desktop app) | `Opt/Ctrl+Space` | `Ctrl+Space` | — | — | `Cmd/Ctrl+Shift+A` | `Cmd/Ctrl+E` | — |
| Command palette | `Cmd/Ctrl+K` | `Shift+Cmd+O` / type-to-travel | `Cmd/Ctrl+K` | `Cmd/Ctrl+K` | `Cmd/Ctrl+K` | `Cmd/Ctrl+K` | n/f |
| Search | `/`, `F` | `Cmd+F` or just type | `/` | `/` | `Cmd+F` | `/`, `Cmd+F` | n/f |
| Move focus | `j/k`, arrows | arrows | `j/k`, arrows | `j/k` | arrows (n/f j/k) | `j/k`, arrows | n/f |
| Open / edit | `Enter` / `Cmd+E` | `Return` | `Enter` | `Enter` | `Cmd+Enter` | n/f | n/f |
| Complete | `E` | `Cmd+K` | (`S` status) | `E` (done) | `C` | n/f | `D` |
| Schedule / date | `T` | `Cmd+S`, `Cmd+T` today | `Shift+D` | `H` remind | `D` snooze 1 day | n/f | `H` |
| Shift date ±1 day | — | `Ctrl+]` / `Ctrl+[` | — | — | `D` (+1) | — | — |
| Move to list | `V` | `Shift+Cmd+M` | — | — | `Z` backlog | `Cmd+I` inbox | `L` |
| Priority | `1`–`4`, `Y` cycle | — | `P` picker | — | — | `!` picker | `P` |
| Select | `X` | `Shift+↑/↓` | `X` | `X` | — | `Cmd+A` | — |
| Reorder | — | `Cmd+↑/↓` | — | — | — | `Cmd+↑/↓` | — |
| View switch | `G`+letter, `Cmd+1..4` | `Cmd+1..6` | `G`+letter | `G`+letter | `H J T N P O` | `I T U`, `Cmd+1..3` | `I`, `C` |
| Today / date nav | `G T` | `Cmd+2` | — | — | `Shift+Space`, `Shift+←/→` | `Cmd+T`, `-`/`=` | — |
| Cheat sheet | `?` | Help menu | `Cmd+/` (2nd src) | `?`, `Cmd+K→Shortcuts` | `?` (searchable) | n/f | n/f |
| Undo | `Cmd+Z` while toast | `Cmd+Z` | `Cmd+Z` | `Z` | n/f | n/f | n/f |
| Disable shortcuts | n/f | n/a (chords) | n/f | n/f | Yes (Settings) | some customizable | n/f |

\* Linear from secondary sources. "n/f" = not found in sources consulted; "—" = not offered per source.

### Inferences
- The strongest convergence is: `Cmd/Ctrl+K` palette, `?` cheat sheet, `j/k`+arrows, `Enter` open, `Esc` close, `/` search, `x` select. These are safe to adopt.
- For view switching, two coexisting conventions exist: `g`+letter sequences (web apps with many views) and `Cmd/Ctrl+digit` (desktop apps). In a browser, `Ctrl+1..9` is taken by browser tab switching, so bare digits or `g`+letter are safer for a web app in an iframe.
- Sunsama's `D` "snooze one day" and Things' `Ctrl+]`/`[` "±1 day" are the closest analogues to a bullet-journal "migrate" action.
- Palettes that display the shortcut next to each command (Superhuman, Sunsama) are explicitly positioned as the learning path for shortcuts.

### Gaps
- Linear's official shortcut page was 404; Gmail's Google Support page and TickTick's shortcut list were not retrieved (TickTick search results returned only tutorials). Notion Calendar's page does not list individual keys.
- Amie key list comes from Amie's own docs but they are brief; no date-navigation keys found.

## 2. Command palette and hotkey libraries usable from a CDN

### Takeaway
For a no-build vanilla-JS app, the pragmatic choice is a tiny hotkey binder (tinykeys, actively maintained in 2026, ~1 KB, supports `g d` sequences) plus a hand-rolled palette built on the existing `<dialog>` search (Ctrl+K). ninja-keys is the only ready-made framework-free palette, but it has not been published since July 2022 and pulls in Lit and an old hotkeys-js. cmdk and kbar are React-only.

### Cited Findings
| Library | Type | Latest version / date (npm) | License | Size (author claim) | Notes |
|---|---|---|---|---|---|
| tinykeys | key binder | 4.0.1, published 2026-09-25 | MIT | "~1KB" | Sequences like `"g a"`, each press within 1000 ms; if `g a` and `a` both bound, typing `g a` only fires `g a`; by default ignores events from `input`, `textarea`, `select` unless they are the `currentTarget`; CDN on unpkg exposes `window.tinykeys`. — [npm registry: tinykeys](https://registry.npmjs.org/tinykeys) |
| hotkeys-js | key binder | 4.1.4, published 2026-11-24 | MIT | ~8 kB, 3.8 kB gzipped | Scopes (`setScope`, only one active scope besides `all`), filter for inputs; links UNPKG/jsDelivr builds (`hotkeys-js.min.js`, ESM). — [npm registry: hotkeys-js](https://registry.npmjs.org/hotkeys-js) |
| Mousetrap | key binder | 1.6.5, last published 2020-01-23 | Apache-2.0 WITH LLVM-exception (per npm metadata) | ~2 kB min+gz, 4.5 kB min | Gmail-style sequences; on cdnjs. Effectively unmaintained (no release in ~7 years). — [npm registry: mousetrap](https://registry.npmjs.org/mousetrap) |
| ninja-keys | palette web component | 1.2.2, published 2022-07-01 | MIT | n/f | Lit-based web component; CDN: `<script type="module" src="https://unpkg.com/ninja-keys?module">`; deps `lit 2.2.6`, `hotkeys-js 3.8.7`, `@material/mwc-icon`; events `change`/`selected`; CSS custom properties and `::part()` theming. Author built it because alternatives were "too framework specific, like ... React only (kbar)". — [npm registry: ninja-keys](https://registry.npmjs.org/ninja-keys) |
| cmdk | palette | 1.1.1, published 2025-03-14 | MIT | n/f | React component — unsuitable without a build step/React. — [npm registry: cmdk](https://registry.npmjs.org/cmdk) |
| kbar | palette | 1.0.0, published 2026-08-10 | MIT | n/f | React — unsuitable. — [npm registry: kbar](https://registry.npmjs.org/kbar) |

### Inferences
- tinykeys is the best fit: tiny, current, supports sequences and modifier syntax (`$mod+KeyK` for Cmd/Ctrl), and its default input-ignoring behavior suits a capture field. hotkeys-js is the alternative if "scopes" (e.g. different keys while the palette or an editor sheet is open) are wanted out of the box.
- A hand-rolled palette (filter an array of `{id, title, keys, run}` commands with simple fuzzy match into a `role="listbox"` inside the existing search `<dialog>`, using `aria-activedescendant` from a `combobox` input) is ~100–150 lines and avoids loading Lit; it also lets UI strings be Galician without fighting a component's defaults.
- ninja-keys is usable but stale (4+ years without release, old Lit 2) — risky for a long-lived app.

### Gaps
- Could not measure actual gzipped CDN bundle sizes (jsDelivr/unpkg unreachable from this session); figures are README claims.
- GitHub stars/open issues/archived status not retrieved (GitHub API blocked).

## 3. Focus management and accessibility for keyboard list navigation

### Takeaway
Use either roving `tabindex` (move real DOM focus between rows; browser auto-scrolls) or `aria-activedescendant` (focus stays on container/input; suits a palette's input+listbox). Single-letter shortcuts must be switchable off (WCAG 2.1.4), and shortcuts must augment, not replace, normal Tab/arrow access.

### Cited Findings
- APG: a composite widget should have only one element in the tab sequence; other keys (arrows) move within it. — [W3C APG: Developing a Keyboard Interface](https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/)
- Roving tabindex algorithm: active item `tabindex="0"`, all others `-1`; on arrow key swap the values and call `element.focus()`. "One benefit of using roving tabindex rather than aria-activedescendant ... is that the user agent will scroll the newly focused element into view." — [W3C APG](https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/)
- `aria-activedescendant`: only the container is focusable; set its value to the id of the active item, draw the visual focus indicator and scroll into view yourself. The referenced element must be a DOM descendant, be in `aria-owns`, or (for `combobox`/`textbox`/`searchbox`) be inside the element named by `aria-controls` — exactly the palette pattern. — [W3C APG](https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/)
- Where focus lands on re-entry: grids return to the last-focused element; listboxes/tabs go to the selected element. — [W3C APG](https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/)
- Shortcut behavior: when acting on the focused item (e.g. move/delete), "keep focus in the listbox" so a screen reader user hears the new position or the next item and can repeat the command. — [W3C APG](https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/)
- "Do not use keyboard shortcuts as a substitute for access via navigation"; too many shortcuts create cognitive load; choose mnemonics, and consider localization effects on mnemonics and conflicts with AT/browser/OS. — [W3C APG](https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/)
- WCAG 2.1.4 Character Key Shortcuts (Level A): if shortcuts use only printable characters, provide a way to turn them off or remap them (or make them active only when the component has focus), because they are easily triggered by speech-input and keyboard users. — [W3C Understanding SC 2.1.4](https://www.w3.org/WAI/WCAG22/Understanding/character-key-shortcuts.html)

### Inferences
- For Axenda's day/week lists: roving tabindex on rows (`role="listbox"`/`option` or simply list with focusable `li`) is simplest and gives free scrolling. When the user moves into a new day column (week view), use `←/→` to move between day columns and `↑/↓`/`j/k` within.
- After "complete"/"migrate" keep focus on the same row (or the next row if the item leaves the list), per APG advice.
- Bind bare-letter shortcuts only when focus is in the list region (not globally), which itself satisfies 2.1.4; also add a settings toggle like Sunsama.
- Galician mnemonics (e.g. `f` "feito", `h` "hoxe", `m` "migrar/mover", `p` "programar") are allowed by APG's localization guidance, but conflict with the English-derived conventions users know from other apps; a palette that shows keys mitigates this.
- Show `aria-keyshortcuts` on buttons and visible key hints in tooltips/palette (inference from APG's "exposing key assignments" section; that sub-section text was not fully retrieved).

### Gaps
- The APG subsection on exposing/documenting shortcuts and on aria-keyshortcuts was not fully extracted.

## 4. Mobile patterns: swipe, bottom sheets, long-press, FAB vs capture bar, quick-add

### Takeaway
Leading task apps put "complete"/"schedule" on row swipes (Todoist lets the user configure both directions; Things uses swipe-right for When and swipe-left for select), use long-press for drag, and a big add button (Things' draggable Magic Plus). NN/g warns swipes are hidden and should be consistent and not the only path. On iOS Safari the `contextmenu` event does not fire on long-press, so long-press menus need a timer-based Pointer Events implementation.

### Cited Findings
- Todoist mobile: swipe left/right configurable to Complete, Schedule, Delete, Reminders, or Select (Android only). — [Todoist: How to change your swipe actions](https://www.todoist.com/help/todoist/features/how-to-change-your-swipe-actions-D5DQOQz6)
- Things iPhone: swipe a to-do **right** to bring up **When** (scheduling); swipe **left** to select (then bulk toolbar at bottom); after a selection, drag a finger down the right edge to select a range; tap-and-hold to drag and reorder; in Upcoming drag-and-drop reschedules; drag the Magic Plus Button to a position in the list to insert a new to-do there, or onto the Inbox target in the bottom-left; pull down in any list for Quick Find (search/navigation); pull down in the date picker to type a natural-language date. — [Things: Using Gestures](https://culturedcode.com/things/support/articles/2803582/)
- NN/g on contextual swipe: buried actions are hard to discover; most users expect swipe for destructive actions; keep swipe meaning consistent across the app (don't vary by state/location); don't let row swipes conflict with swipe-to-navigate between pages. — [NN/g: Using Swipe to Trigger Contextual Actions](https://www.nngroup.com/articles/contextual-swipe/)
- NN/g: swipe gestures "are not deployed consistently in all lists, so people don't always think to use them" — contextual menus should have visible triggers too. — [NN/g: Contextual Menus](https://www.nngroup.com/articles/contextual-menus/)
- Material Design 3 lists swiping a list item to reveal additional actions and swiping horizontally to switch peer views as standard gestures. — [Material Design 3: Gestures](https://m3.material.io/foundations/interaction/gestures)
- iOS Safari does not fire `contextmenu` on long-press (only shows the touch callout); workaround is a timer to detect long-press. — [WebKit bug 213953](https://bugs.webkit.org/show_bug.cgi?id=213953); [React issue #21812](https://github.com/react/react/issues/21812)
- Superhuman mobile opens its command palette with a pull-down then swipe-right gesture. — [Superhuman: Remind Me](https://help.superhuman.com/hc/en-us/articles/46005666142733-Remind-Me)
- SortableJS (latest 1.15.7) has `delay` + `delayOnTouchOnly` (delay drag start only on touch), `touchStartThreshold` (px movement that cancels a delayed drag — needed on sensitive phones), and `handle` (drag only from a grip). — [npm registry: sortablejs README](https://registry.npmjs.org/sortablejs)
- Vanilla swipe libraries: **swiped-events** 1.2.0 (2024-04-27, MIT, "1k script" adding bubbling `swiped-left/right/up/down` CustomEvents — detects a finished swipe, no drag-follow/reveal animation) — [npm: swiped-events](https://registry.npmjs.org/swiped-events); **Hammer.js** latest 2.0.10 with 2.1.0 release candidates published Dec 2026 via GitHub Actions after years of dormancy (MIT) — [npm: hammerjs](https://registry.npmjs.org/hammerjs); **@use-gesture/vanilla** 10.3.1 (2024-03-21, MIT) — [npm: @use-gesture/vanilla](https://registry.npmjs.org/@use-gesture/vanilla).

### Inferences
- For swipe-to-reveal rows that follow the finger (with color background and threshold), a ~60–100 line Pointer Events implementation (`pointerdown/move/up`, `touch-action: pan-y` on rows, horizontal-intent lock after ~10 px, commit at ~35–40% width) is preferable to a library; swiped-events only fires after the gesture so it cannot animate a reveal.
- Coordinate with SortableJS: on touch use `delay: ~250ms, delayOnTouchOnly: true, touchStartThreshold: ~5` so a quick horizontal swipe goes to the swipe handler and a press-and-hold starts reordering; or restrict Sortable to a `handle` on phones.
- Long-press menu: implement with a ~500 ms pointer timer cancelled on movement; on desktop also listen to `contextmenu` (right-click) and a `.`/`Shift+F10` key to open the same menu — one menu, three triggers.
- Bottom sheet editor: a `<dialog>` styled as bottom sheet (`showModal()`, slides from bottom on narrow viewports, centered on wide) works in a sandboxed iframe and replaces `alert/confirm`; it gives `Esc` and focus trapping for free.
- FAB vs bottom capture bar: Axenda already has a capture input; on phones a sticky bottom capture bar (thumb zone, always visible, supports bullet-journal signifiers typed inline) is more consistent with its "rapid logging" model than a FAB; a FAB adds a tap before typing. This is a design judgement, not sourced.
- PWA app shortcuts (manifest `shortcuts`) and global capture keys require an installed app/desktop wrapper; inside a sandboxed iframe with no service worker they are not available. Use a URL hash (e.g. `#capturar`) that opens the capture bar on load as the substitute for home-screen quick-add. (Inference; not verified against a source.)

### Gaps
- No primary source retrieved on bottom-sheet usability research or FAB vs bottom-bar comparisons.
- TickTick gesture documentation not retrieved.
- Could not verify whether Hammer.js 2.1.0 RC line represents a durable revival (only npm metadata seen).

## 5. How keyboard and touch coexist in apps used on both

### Takeaway
The same action set is exposed through three channels: visible buttons/menus (discoverable), keys on the focused item (desktop speed), and gestures (phone speed); the command palette/search doubles as the cross-device hub (Things' Quick Find = pull-down on phone, Cmd+F/type on Mac; Superhuman Cmd+K = pull-down+swipe on phone).

### Cited Findings
- Things maps the same concepts across devices: When = `Cmd+S` on Mac / swipe right on iPhone; select = `Shift+arrows` / swipe left; reorder = `Cmd+↑/↓` / long-press drag; search/navigation = type-to-travel or `Cmd+F` / pull down. — [Things Mac shortcuts](https://culturedcode.com/things/support/articles/2785159/); [Things gestures](https://culturedcode.com/things/support/articles/2803582/)
- Todoist keeps one action vocabulary (Complete, Schedule, Delete, Select) across keyboard keys (`E`, `T`, `X`) and configurable swipes; its mobile apps also support hardware-keyboard shortcuts (e.g. `Ctrl+N` quick add, `Ctrl+1/2/3` views on Android with keyboard). — [Todoist shortcuts](https://www.todoist.com/help/todoist/features/use-keyboard-shortcuts-in-todoist-Wyovn2); [Todoist swipe actions](https://www.todoist.com/help/todoist/features/how-to-change-your-swipe-actions-D5DQOQz6)
- Superhuman and Sunsama palettes list each command's shortcut, so mouse/touch users learn keys progressively. — [Superhuman](https://help.superhuman.com/hc/en-us/articles/46005701270541-Keyboard-Shortcuts-in-Superhuman-Mail); [Sunsama](https://help.sunsama.com/docs/usage-guides/keyboard-driven-actions/keyboard-shortcuts/)
- Todoist undo is bound to the undo toast's lifetime, for both key and drag actions. — [Todoist shortcuts](https://www.todoist.com/help/todoist/features/use-keyboard-shortcuts-in-todoist-Wyovn2)

### Inferences
- Define actions once in a command registry (`id`, Galician label, keys, icon, `run(item)`), then render: palette entries, row "⋯" menu / long-press menu, swipe mapping and `?` cheat sheet from the same registry. This keeps phone and PC consistent and is cheap in a single-file app.
- Detect input modality with `matchMedia('(pointer: coarse)')` / `(hover: none)` only to change affordances (show swipe hints, larger targets, hide key hints), not to disable either channel — many phones/tablets get Bluetooth keyboards.
- Every swipe or long-press action must also be reachable by tap (row menu) to meet WCAG pointer-gesture/dragging alternatives (inference consistent with NN/g discoverability advice; WCAG 2.5.1/2.5.7 pages not retrieved).

### Gaps
- WCAG 2.5.1 Pointer Gestures and 2.5.7 Dragging Movements Understanding pages were not fetched in this session.

## 6. Recommended shortcut map and gestures for Axenda

### Takeaway
Adopt the de-facto web standard (j/k, Enter, Esc, x, `/`, Ctrl+K, `?`, `g`+letter) plus bullet-journal-specific keys for complete/migrate/schedule, active only when the list has focus and switchable off; on phone, swipe right = complete, swipe left = migrate/schedule sheet, long-press = reorder, tap "⋯" = full action menu, sticky bottom capture bar.

### Cited Findings
- Basis for each choice is in sections 1–5 (Todoist `E`/`T`/`V`/`X`/`1-4`, `g`+letter, `?`; Sunsama `D` snooze-one-day, `Shift+Space`/`Shift+←/→` date nav; Things `Ctrl+]/[` ±1 day, `Space` new below, type-to-travel; Todoist/Things swipe mappings; APG focus guidance; WCAG 2.1.4).

### Inferences (proposed map — design proposal, not sourced)

**Global (work anywhere except while typing in a field)**
| Key | Action (Galician label) | Precedent |
|---|---|---|
| `n` or `c` | Focus capture bar ("Nova entrada") | Todoist `Q`/`A`, Linear `C` |
| `Ctrl/Cmd+K` | Paleta de comandos (merge with existing search) | Todoist, Linear, Superhuman, Sunsama, Akiflow |
| `/` | Buscar (opens palette in search mode) | Todoist, Linear, Superhuman, Akiflow |
| `?` | Axuda de atallos (searchable, generated from registry) | Todoist, Sunsama, Notion Calendar, Superhuman |
| `g d` / `g s` / `g m` / `g f` / `g e` | Ir a Día / Semana / Mes / Futuro / Etiquetas | Gmail/Todoist/Linear `g`+letter |
| `1`–`5` (alt.) | Same five views by position | Things/Todoist `Cmd+1..n` (bare digits avoid browser `Ctrl+digit`) |
| `t` or `Shift+Space` | Ir a hoxe | Sunsama `Shift+Space`, Akiflow `T`/`Cmd+T` |
| `[` / `]` (or `Shift+←/→`) | Período anterior / seguinte (day/week/month) | Sunsama `Shift+←/→`, Akiflow `-`/`=` |
| `Ctrl/Cmd+Z` | Desfacer (while undo toast visible) | Todoist |
| `Esc` | Pechar folla/diálogo, limpar selección | universal |

**On focused entry (list has focus; roving tabindex)**
| Key | Action | Precedent |
|---|---|---|
| `j`/`↓`, `k`/`↑` | Next / previous entry | Todoist, Linear, Akiflow, Gmail |
| `←`/`→` (week/month) | Previous / next day column | Todoist `←/→` focus |
| `Enter` | Editar (inline or bottom sheet) | Todoist, Things, Linear |
| `x` or `Space` | Marcar feito (complete) — choose `x` = bullet-journal "X" signifier | BuJo; Todoist uses `E` |
| `>` or `m` | Migrar a mañá/próxima (BuJo ">" signifier) | Sunsama `D` snooze 1 day |
| `<` | Programar no futuro (BuJo "<" signifier) → date sheet | Things `Cmd+S` When |
| `s` | Programar data (date picker sheet) | Todoist `T`, Amie `H` |
| `Alt+↑/↓` | Reordenar | Things/Akiflow `Cmd+↑/↓` (Cmd/Ctrl+arrow conflicts less in Alt) |
| `1`/`2`/`3` (if priority exists) | Prioridade | Todoist `1–4` (conflicts with view digits — pick one use) |
| `#` | Etiquetas | Todoist label via `#`/`@` |
| `Shift+↑/↓`, `Shift+x` | Extend selection / select | Things, Superhuman `x` |
| `Delete`/`Backspace` | Borrar (undo toast, no confirm) | Linear, Amie |
| `.` | Menú de accións da entrada | Todoist `.` |

Using BuJo signifiers as keys (`x` done, `>` migrate, `<` schedule future, `-` note, `o` event, `*` priority) makes the map mnemonic and language-independent, and mirrors what users type in the capture bar.

**Implementation notes**
- Library: tinykeys from unpkg/jsDelivr (`window.tinykeys`), with `$mod+KeyK` and sequences `"g d"`; register handlers on the list container for item keys. Skip when `event.isComposing` or target is editable.
- Settings toggle "Atallos dunha tecla" (default on) for WCAG 2.1.4.
- Command registry drives palette, `?` sheet, row menu and long-press menu; palette rows show the key on the right.

**Mobile gestures**
| Gesture | Action | Precedent |
|---|---|---|
| Swipe right on row | Feito (green), undo toast | Todoist configurable Complete |
| Swipe left on row | Migrar / programar → bottom sheet with Mañá, Próxima semana, Futuro, data | Things swipe-right When; Todoist Schedule |
| Long-press (~250–400 ms, touch only) | Start reorder drag (SortableJS `delayOnTouchOnly`) | Things tap-and-hold drag |
| Tap "⋯" / long-press without moving (~500 ms) | Action bottom sheet (same as `.` menu) | NN/g: visible trigger needed |
| Tap row | Edit in bottom sheet (`<dialog>`) | — |
| Swipe left/right on header area only (not rows) | Previous/next day/week | M3 swipe between peer views; NN/g: avoid conflict with row swipes |
| Pull-down on list top / search icon | Palette/search | Things pull-down Quick Find |
| Sticky bottom capture bar (signifier-aware) | Rapid logging | Things Magic Plus / Todoist quick add |
| URL hash `#capturar` | Open with capture focused (substitute for PWA shortcuts) | — |
- Make swipe directions configurable (Todoist precedent) if cheap; otherwise keep fixed and consistent everywhere (NN/g).

### Gaps
- No user-testing evidence for BuJo-signifier keys vs Todoist-style letters; the map is a reasoned proposal.
- Potential conflicts with Galician/Spanish keyboard layouts (e.g. `[`, `]`, `<`, `>` positions, dead keys) were not researched; tinykeys matches `event.key` and `event.code`, which should be tested on a Spanish ISO layout where `<`/`>` sit on their own key next to left Shift.
