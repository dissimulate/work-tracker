# Changelog

The changes a user of the plugin sees, per release. How to add one: CLAUDE.md.

## Unreleased

### Added

- `tracker blocks <names>` chooses the blocks of the view's page and their order, for every tracker: `tracker blocks actions decisions prs current sequence` puts the open decisions under your actions and hides the rest. `tracker blocks` prints the choice, and `--reset` puts the page back.
- The view has an Open PRs block: each draft or open PR the tickets name, once, with its state, title, tickets and whose move it waits on. It shows once `tracker blocks` names `prs`.

### Changed

- `tracker open` run in a Herdr terminal shows the tracker's tab in that terminal's space, not in the space on screen, and a tab of the same tracker in another space stays where it is.

## 0.33.0 - 2026-11-26

### Added

- `tracker sync --quiet` syncs and prints nothing: what a session's hooks run in the background, whose changes the session then hears as news.
- `tracker check` reports a damaged event file.
- `tracker check` warns about an open decision a human must answer that has fewer than two options or none recommended, with the command that adds what is missing.
- `tracker watch --as coordinator`: a session takes the coordinator role for a tracker. An open decision with no owner is then the coordinator's move, and a human's again when no coordinator is watching.
- `tracker submit` hands a ticket's plan or built code to its reviewer, and `tracker review` records the verdict and its numbered findings, each as an event on the ticket.
- Each time a session waits on you for a permission or an answer, the tracker records when the wait started and how long it lasted. They are not in `log.md`, and `tracker history` shows them only when `--kind` names them.
- A ticket whose plan or built code was submitted, todo or under way, is its reviewer's move until reviewed: the coordinator's while one watches, else yours. Findings of a review not yet fixed are the ticket's own move. A todo ticket also has the move of a decision it waits on. A full watch that catches up from before this version prints a `move:` line once for each todo ticket with an open submission, findings or question.
- The watch, the view's data and `tracker check` show as stuck a submission or a question that the coordinator or a session left unanswered past its deadline (30 min by default; `TRACKER_DEADLINE_SUBMISSION` and `TRACKER_DEADLINE_QUESTION` set them, in seconds), or whose ticket is under way with no session on it, and a wait on you longer than 30 s. Nothing has to be running for this to be worked out.
- `tracker history --kind` filters the log by kind of event.
- Each review of a PR that approves it or requests changes is in the log, once, with its time on GitHub and whether a bot wrote it, also those of a PR that merged. A review that only comments is not. The first sync of a PR that already has reviews logs those among its last 50 reviews (every reply in a review thread counts as one), and the watch says them as one line.
- `tracker check` warns of a PR that a session on the tracker opened with `gh pr create` and that no ticket claims, and says how to claim it with a `PR:` link. Each PR a session opens that way is logged.
- `tracker check` warns of each open ticket with no `Issue:` link, once any ticket of the tracker has one. `tracker set tracker issues=required` makes it an error for every open ticket.
- `tracker data` lists each PR the tickets name, once, with its title, state, move, tickets and history.
- At your next message, a session is also told what other sessions, a terminal, you in the view or GitHub wrote on its tickets since it last looked: a note, a step, a review or submission, a PR's new state or review, your answer to its question. At most the newest 5, with a count of the rest and the command that shows them. Never what the session did itself, but for a hand edit of a tracker file, which counts only the edited record's own facts: what it changes on other records (a dependency it adds, say) and the move it makes are told once; nor what a sync showed it: the one after its own `git push` or `gh pr` command, or its own `tracker sync`, which also say what the session was not told yet of the tickets the sync changed.
- A session's tickets, which it is told about and woken for, are the ones it started on and the ones it later ran `use`, `step`, `submit`, `review --fixed` or `set` (status or next) on, wherever it works. They stay its own until they close, todo tickets included.
- `tracker start` on the tracker a session is on adds to its tickets, and `--on` narrows its brief to the tickets it names while news still comes on the others. A start on another tracker starts afresh there.
- `/clear` keeps a session's tickets and what it was told, also for a session that names its tracker in `TRACKER`.
- A session holds its tickets on one tracker at a time. When its `TRACKER` names another tracker, even for one command, it starts afresh there. Back on the first, it has the tickets of its checkout again: the tickets it joined by a command, news not yet told and the waits it was asked about are gone, and the notice after `/clear` can name the other tracker.
- Any other session with no tickets yet, such as one that names its tracker in `TRACKER`, gets the tickets of the branch it works on at its first hook there. `tracker start --clear` in a `TRACKER` session leaves it on none.
- A session that was running when the plugin updated, and had run `tracker start`, keeps the still open tickets of its last brief, and is told what changed on them, at its first message, turn end or command after the update. A `/clear` or a new `tracker start` first gives it the tickets of its checkout or of that start instead.
- `tracker watch --mine`: an agent session watches only its own tickets, and is woken when another session, a terminal, you in the view or GitHub changes them: a move that became its own, a review, a note, a PR's state. What the watch printed is not repeated at your next message, and the other way round, but for a change both read at the same moment, which can come twice. None is lost, as long as the host passes on what was printed, but for an event file restored from an older copy (README "Data"), a change another session makes to a record in the instant between your hand edit of it and its hook, and a ticket's end that a PR merge made since the session's last message when the session then edits that ticket's file by hand. It says once when a GitHub sync fails, and once when it works again. It watches the session's tickets wherever the session works, and ends by itself when none is open or the session leaves the tracker.
- A resolution entered on your word can cite your message: the session keeps the start of the last 5 things you said in it (messages and, in Claude Code, answers to its questions), and `tracker decide D-<n> --resolve "..." --by <name> --cite "<a few words you said>"` copies the one that holds those words into the log. Only a cited message reaches the log. A quote that no kept message holds is refused.

### Changed

- When a session ends its turn while one of its tickets, todo ones included, waits on someone else (a review, a decision, a person) and no watch of it runs, the turn-end hook holds it back once per wait and asks it to start `tracker watch --mine`, so it is woken when that changes. Not after you stopped its watch with `tracker watch --stop`, in an unattended session, or on a host that does not say whether the hook already holds the turn.
- A decision's move reads `human`, a person's name, `<ticket>'s session` or `coordinator`. `!` in the watch marks what needs a human, now also a question a human must answer, and a decision passed to a person (`tracker decide D-<n> --owner`) is logged. A decision's owner is no longer changed with `tracker set`, and takes no ": " or ")", since the view gives it as who decided.
- A decision's resolution now says who decided and how it was entered: a human in the view, a human through an agent, an agent from a named source (`--source`), or unattributed from a terminal. An agent that resolves a decision must pass `--by` or `--source`.
- A tracker's log is now kept as typed events in `events.jsonl`, each with a time, the session and the plugin version that wrote it, and how it was entered: in the view, by an agent, or at a terminal. `log.md` reads the same as before and is written from the events; editing it by hand no longer changes what `tracker history` shows.
- A tracker that cannot be brought to the current format (a README with a key twice, say) now takes no write until it can: its commands refuse before they change anything and say to run `tracker check`, which names what to fix (a README is yours to fix by hand), and its hooks write nothing, say so once (again after compaction or /clear) and neither offer nor make a new link to it. Commands that only read still run, and `tracker here` and a bare `tracker start` say so after the brief.

### Fixed

- The watch no longer reports an agent session that waits on its own watch as idle and waiting on you, or as busy with nothing recorded: its first lines show it as `watching`. One that asks you for a permission or an answer is still reported.
- A session that still runs an older plugin version no longer writes its format into a tracker that a newer version migrated. Its commands refuse and say to use the newer version: update the plugin, then reload it or restart the session. Its hooks write nothing, say so once (again after compaction or /clear) and neither offer nor make a new link to such a tracker. 0.32.0 and earlier do not refuse: restart sessions that run them.
- A write to a tracker whose folder is a link now ends with what it unblocked and whether `check` found new problems, as in any other tracker.
- The view's tracker menu says "No trackers yet" when there are none, and "Reading trackers…" while it loads, instead of opening as an empty strip.
- In a Herdr layout, the view follows an agent you started from a shell (a tab opened as a shell, then `claude` or `claude --resume` run in it) to its tracker, instead of saying that the focused agent has none. With two or more agents under that shell it still says none. Not on Windows.

## 0.32.0 - 2026-11-17

### Added

- `tracker install-window` downloads what the view's own window needs, on macOS, x86-64 Linux and x86-64 Windows, with no change to your PATH. `tracker open --window` opens that window also when Herdr is open.
- `tracker install-mod` installs the view as a Herdr mod, on macOS, Linux and Windows. Each later plugin version updates the mod you installed, at its first session on a tracker or `tracker open`. When `tracker open` shows the window and Herdr is installed with no mod, it says so.
- The view's own window has a title bar: drag the header to move the window, and the window's buttons no longer cover the header.
- A ticket can have several PRs, all equal. `tracker sync` reads those from the ticket's branch and its `PR:` links; the ticket counts as merged only once none is open, and its move is the most urgent of its open PRs'.
- A session's status comes from the tracker's hooks on any host, and adds "needs you" while any of its agents asks for a permission or an answer. In the view, each Current row's dot is red for that, green while working, yellow while idle, and a grey ring with no session. `tracker watch` reports an agent that has asked for 30 s.
- The view's colours mean one thing each, on any host and in any part: red needs you, yellow waits on someone else, green is moving, blue can start, grey has nothing to do. Closed tickets are now grey, and a `todo` ticket shows its blocked or stacked colour everywhere. A move of `draft` or `no PR yet` is still yours, but is grey: red is for a move that has stopped to wait for you.
- A ticket under way with a `PR:` link that `sync` has not read now has the move `PR not synced`, or `PR in <repo>` for a repo `sync` does not read, in place of `no PR yet`.
- A ticket whose PR merged is now `done`: one status for finished work, set by `sync` or by you. The PR's own state stays `merged`, as in `PR #12 merged` in the log.
- The view's Refresh (`tracker refresh`): pull PR state now, and have the next session prompt read the issue fields again.
- In a Herdr layout, the view follows the focused agent: it shows that agent's tracker, or says that there is none, with the switcher still there. A tracker you pick stays until the agent or its tracker changes. An agent on another Herdr machine shows its tracker from that machine.
- Issue updates: with `tracker set tracker issue_updates=on`, the agent writes a linked ticket's status, its summary once it closes, and each decision settled on it to the ticket's issue with its own tool for the issue tracker, then records it with `tracker issue <id> --written`. `tracker issue` lists what is due, and the agent is asked right after the change, in the brief, and at your next message when a new update is due. Off by default.
- The view shows a spinner in its centre while it loads, when it opens and when it changes to another tracker or agent, in place of an empty page or a short "No tracker open".
- `tracker new <ID> --plan -` takes the ticket's Plan when it creates the ticket, so no `tracker put <id> plan -` has to follow.
- `Code` is a link label in every tracker, for a place in the code: `- Code: [title](url) — why`. `tracker add --help` lists the labels.
- `tracker watch --only <kinds>` prints only those kinds of change, and `--hold <seconds>` prints the changes that do not need you as one batch (a `!` line still comes at once). The watch also says when an agent ends its turn.
- `tracker agents` lists the agent sessions on a tracker: status, tickets, branch, folder, its Claude Code session name and Herdr terminal when it has them, and its transcript file.
- An open decision in the view lists its options: click one to answer with it, or write your own answer in the box below them.
- `tracker decide --option "<choice> — <what it costs>"` adds a choice to a decision, and `--recommend "<choice>"` marks the one recommended.

### Changed

- A decision's ## Options holds only its choices, one line each. `tracker decide --note` and `tracker attach` now write to a new ## Notes section. Existing decisions migrate: a dated line, an evidence link, prose or a bullet with nested lines moves from Options to Notes.
- A tracker in an older format now migrates itself, archived ones too, the first time a command or hook of this version runs. It backs up first to `$TRACKER_HOME/.backups/<slug>-schema<n>/` and adds a log line. Restart a session that still runs an older plugin version.
- The live view is now native: a tab in Herdr, or its own window through `gpui-shell`. `tracker open` shows it. It needs Herdr with the mod installed (`tracker install-mod`) or `gpui-shell` 0.9.0; without them `tracker open` says so, and `tracker index` and `tracker context <id>` still show the same facts.
- An opened ticket, decision, action or Current row shows in a modal over the page, not inside its row. A press outside it, Escape or Close closes it. An empty section of a record does not show, and an opened ticket has a row for each of its PRs.
- The view has a new look: its header holds the tracker's status, its name as a dropdown, its owner and its date; actions, decisions and Current items are rounded cards with status pills, and their ids line up. An action's Done and Drop are green and grey pills, and a section's heading is only its title, with no counts.
- The sequence's columns are Status, Priority, Size, Group, Waits on and Unblocks, and a narrow view leaves them out from the right as they stop fitting: Priority and Size now stay longest.
- The sequence's filters are `blocked` and each status, and turn on and off together; with none on, all tickets show. Its columns fit their content, and the title takes the rest.
- Links in a record open only `http` and `https`: a `mailto:` link no longer opens.
- One hook runs after every tool, in place of four, and starts Python only when the tool needs it. A Bash command whose output, not the command, names `git commit` or `gh pr` no longer starts it.
- In Herdr, the view runs the `tracker` CLI only when its tracker, or a session on it, changes: another tracker's sessions no longer make it read again. Its own window waits the same way.
- The `blocked` filter's count is the number of tickets it shows.
- The watch skill's command is `/work-tracker:watch` (`$work-tracker:watch` in Codex): a bare `/watch` may be another plugin's.
- Only a ticket's `next` has a length limit (400 characters): every brief prints it whole. A log line (`tracker log`, a `step` message, `--why`), a summary, a Carry forward bullet, an action and an action's note take a text of any length.
- A session on a tracker starts without waiting for GitHub: the PR state sync runs in the background, and your next message reports what it changed on the session's tickets. The brief no longer has a `Synced PR state` line.
- A session with no ticket under way gets the state line ("No ticket in progress…") only when there is work since the branch's mark, not on every 5th message.
- A migration's backup leaves out the tracker's `evidence/` folder, which no migration changes.
- The watch skill keeps one `tracker watch` running under Claude Code's Monitor, in place of a new run after each batch, and sends the changes that do not need you at most once a minute.
- `tracker watch` goes on reading the tracker and its agents while a GitHub sync runs.
- A watch is no longer read-only or one per tracker. The watching session writes to the tracker and can be on one; several sessions can watch one tracker, one watch each; and an agent starts a watch when you, or a skill or instruction of yours, tell it to. The watch skill has no task of its own: give it one, as in `/work-tracker:watch payments tell me when a review comes back`. `tracker watch --stop` ends a session's watch.

### Fixed

- `tracker watch` sees an agent change branch: it read each worktree's branch only once.
- On Windows, new tickets, decisions, actions and log lines end their lines with LF, as the tracker's other writes do.
- With the macOS system Python, each hook and command starts about three times faster: Python compiled the plugin's code again at every start. It now keeps the compiled code in `$TRACKER_HOME/.pycache/`, on macOS and Linux.
- A write to a ticket of another tracker (`tracker step <slug>:<id> ...`, or an id found only in another tracker) now reports what it unblocked and the `check` problems it added in that tracker, not in the session's tracker.

### Removed

- The browser page and its local server, with the `TRACKER_VIEWER_IDLE` and `TRACKER_VIEWER_PORT` settings and `tracker open --no-browser`. Bookmarks to `http://127.0.0.1:7316/` no longer work. A viewer of 0.31.1 or earlier that still runs stops at the first command or hook of this version, as it would write the old format.
- The sort in the address (`?sort=`): the view starts in dependency order.
- `tracker migrate`: migration is automatic. The first session on a tracker of this version removes the backups it made (`$TRACKER_HOME/.backups/<slug>-<date>-<time>/`), each a whole copy of a tracker with its evidence; the backups of this version (`<slug>-schema<n>`) stay.
- The settings `TRACKER_VIEWER_SYNC` and `TRACKER_WATCH_SYNC`: use `TRACKER_SYNC`.
- `tracker pause "<text>"`: use `tracker step <id> "..." --pause "<text>"`.
- `tracker synced`: run `tracker step` with no arguments, which now does the same.

## 0.31.1 - 2026-10-12

### Changed

- Viewer: the Now section is now called Current.

## 0.31.0 - 2026-10-12

### Added

- Viewer: a tracker menu (top left) lists every tracker; pick one to open it. Its ⋯ menu archives it, or deletes it to the system's trash after a confirm. A tracker with an agent session or a watch on it cannot be archived or deleted.
- `tracker delete <slug>` moves a tracker to the system's trash from a terminal. It refuses in an agent session.
- `tracker archive <slug>` puts a tracker away: no list, lookup, hook or sync reads it, and the viewer still opens it. `tracker unarchive <slug>` brings it back, and `tracker list --archived` lists them. The viewer's tracker menu lists the archived trackers in a closed section at its bottom.
- Viewer: a page whose tracker was deleted says so instead of reloading.
- Actions: tasks for you that the agent cannot or should not do, such as a follow-up with a coworker. The agent asks before it adds one (`tracker act`), and closes it when you say it is done. `tracker actions` lists the open ones, and `tracker show A-<n>` prints one with its notes, one line per fact. An action's id works wherever a record's id does: `tracker context A-<n>`, `tracker history --ref A-<n>`, `tracker open A-<n>`.
- An action can have a due day (`tracker act --due`); the open actions list the soonest due first.
- Viewer: a Your actions section above Now lists the open actions, one line each with its due day and Done and Drop buttons, opening to its notes. Reference lists the closed ones beside the closed decisions.
- `tracker watch` marks a new action as one that needs you.
- `tracker act A-<n> --title` gives an action a new text.
- A ticket can have a size from 1 (XS) to 5 (XL): `tracker new --size` and `tracker set <id> size=<n>`. The agent takes it from the issue's estimate when it has one (`tracker issue --size`), or else gives its best estimate, and leaves it empty when it cannot estimate it reliably. The viewer shows it in a Size column.
- A tracker's README can hold `## Instructions`: standing rules for the agent on this work, such as an action to add when a kind of ticket's PR opens. Every session's brief prints it.
- Any ticket or decision can have a due day, like an action: `tracker new --due`, `tracker set <id> due=<YYYY-MM-DD>`. The agent sets one only when you or the issue tracker give it; `tracker issue --due` records the issue's.
- Tickets, decisions and actions keep when they closed (`closed_at`), and a ticket when it was added (`created_at`).
- An action can block tickets, as a decision can: `tracker act "<text>" --blocks <ids>`, `tracker act A-<n> --blocks <ids>` or `tracker wait <id> on A-<n>`. A ticket under way that waits on one shows it as your move, and closing the action names the tickets it no longer blocks. The brief and the viewer show what each open action blocks. `tracker act A-<n> --unref <ids>` drops ids from what it concerns.

### Changed

- **Upgrade in this order:** update the plugin in every host that shares your trackers (such as Claude Code and Codex), then run `tracker migrate` in each tracker. An older version does not refuse the new format: it writes the old key names into it. Lines marked **Breaking** below change a format, a flag or a setting.
- Viewer: the Step column draws the dependency graph instead of a number: a dot per ticket in the column of its step, and a line to each ticket that waits on it, routed beside the other dots. A line that a longer chain already implies is left out. It is drawn again for any sort or filter.
- Viewer: the graph shows the status that row colours showed before: a dot is blue when ready, amber when under way or stackable, red when blocked, and a ring when closed; a faded line is red while it blocks, amber while the ticket waited on is under way and green once it is closed. Ticket titles are plain text, and a ticket's id takes its dot's colour. Hover a row to see only the chains it waits on and unblocks.
- Viewer: the sequence starts in a depth-first dependency order, so a chain of tickets stays together; Step puts it back.
- Viewer: the sequence has no Time column. An opened ticket gives its wait and cycle time on its first line.
- Viewer: a hovered sequence row takes a fainter fill.
- Viewer: the toolbar (tracker menu, Refresh, theme) stays at the top as the page scrolls.
- Viewer: the Status column comes before Group.
- Viewer: a closed ticket's row is dimmed in every column but Step, not only its title.
- Viewer: a status has one colour everywhere, its tag's: in its tag, as text (a dependency, a decision), as a ticket's id and in the graph.
- **Breaking:** a new session on a feature branch that a ticket of one tracker names, in a repo that tracker names, links to that tracker by itself, without the question. On a default branch such as `main`, in a repo the tracker does not name, or when the match is less sure, the session still asks. To undo, tell the agent the session is not that work. `/work-tracker:watch` in a session that linked by itself unlinks it, and the session watches.
- After `/clear`, the new session stays on the tracker of the session it replaces, with its `--on` ticket. No need to link again.
- `tracker start --decline` also unlinks a session that linked by itself.
- The brief is shorter. It lists more than 3 closed tickets of a branch as a count (`also 9 done`). It gives the README's Context documents without their URLs (`tracker show tracker --section context` has them). It shows `check` warnings only for this session's tickets and the README, and errors as a count; `tracker check` has the rest.
- Issue fields: an open ticket's fields are read once, not again each day. The viewer's Refresh still has them read again. The request in the brief is one line, with this session's tickets first; `tracker issue` says how to record them.
- Viewer: the server keeps one port (7316, `TRACKER_VIEWER_PORT`), so bookmarks and open pages keep working: `http://127.0.0.1:7316/` lists the trackers.
- Viewer: after a plugin update, the next hook stops the viewer of the older version and starts one on the new version.
- PR sync asks GitHub only for the PRs of the started tickets, in one call, not for the repo's newest 300 PRs. A sync takes about half the time, so a session's start and the hook after `git push` or `gh pr` wait less.
- Viewer: a tracked agent session starts the server, and the server runs while an agent session is on a tracker; no need to ask the agent to open a page first. A page reloads itself when the server is back.
- **Breaking:** every time the tracker writes is UTC to the second, in a key that ends `_at`: `updated` is now `updated_at`, `opened` and the README's `created` are now `created_at`, and `issue_created` is now `issue_created_at`. Run `tracker migrate` to rename them (format 3). It also has the agent read each open ticket's issue again, for its size and due day. The views show each time as its day.
- **Breaking:** `tracker issue` with no id lists the tickets whose issue fields are to read (before: `tracker issue --due`). `--due` now records the issue's due day.
- The agent maps an issue's priority and estimate by what they mean on that issue tracker's scale, not by a raw number from its API. A value that means none ("No priority") leaves the ticket's value empty. A size is an amount of work (XS an hour or two to XL more than a week), so a time estimate maps too.
- Each write logs what the history needs, so the agent runs no `tracker log` after one. A status change through `tracker set` or `tracker step --done` writes its own log line. `tracker add`, `put` and `drop` take `--why`, which logs why a section changes; a started ticket's Plan changes only with it.
- Any write that leaves a ticket with nothing to wait on says so, `tracker wait <id> off` too. A write no longer ends with "log line written".
- `tracker index`, `tracker context` and the viewer give what a record waits on, blocks and touches in the same words, each with its state: `waits on`, `stacks on`, `unblocks`, `blocks`, `touches`. An opened action lists its dates as a ticket does.
- `tracker context`, the brief and `tracker ready` show a ticket's priority and size, and the viewer's opened ticket lists them with its other facts. `tracker ready` lists the most urgent first. In `tracker context` and the brief, a ticket's branch, repo, priority, size and due day share one line.
- `TRACKER_SYNC` sets how often an open viewer page or a watch syncs with GitHub. It replaces `TRACKER_VIEWER_SYNC` and `TRACKER_WATCH_SYNC`, which still work for now, but the first one set gives both intervals. The least value is 30 seconds.
- The brief, `tracker index` and the hooks say "PR" where they said "GitHub": `Synced PR state`, `Whose move (PRs read 5 min ago)`.
- `tracker watch` writes a move as `tracker context` does: `move: you — checks failing`.

### Fixed

- An agent session that ended without its end hook (its terminal closed, or Claude Code cut the hook short) no longer shows as open in the viewer and the watch for up to a day.
- A setting that is not a whole number, such as `TRACKER_SYNC=2m`, no longer stops every `tracker` command and hook: it gives a warning and uses the default.
- Viewer: after a PR sync fails (`gh` missing, offline or rate-limited), the server tries again after `TRACKER_SYNC` (2 min), not every 10 s while a page is open.
- On a branch with commits that wait for a ticket to start, the hooks look for new commits once per HEAD, not at each message and each turn's end. Those hooks take about half the time.
- Viewer: a tracker that spans repos lists them under its title as `a/x, b/y`, not as a Python list.
- A repo in a nested group (GitLab's `group/sub/name`) matches the tracker that names it; only its last two parts did.
- `tracker issue --created` takes a UTC time that ends in `Z` on Python 3.9 and 3.10 too, such as the macOS system Python.
- The command help, `tracker rules` and the brief describe the CLI correctly: a title, a name or a link cannot be `-`, `tracker --help` says what the tool is, and `index`, `rules`, `sync`, `put` and `find` list all they do.

## 0.30.0 - 2026-10-08

### Added

- Viewer: a sun/moon button switches themes and saves the choice locally; the system theme is the default.
- `tracker history` prints the log's last lines, filtered by `--ref` and `--since`; `tracker show log` prints the same.
- `tracker attach <name> --append -` adds text from stdin to an evidence file and logs it.
- `put` and `add` make a README section of the work's own when no section has the name.

### Changed

- A ticket's priority is a number from 0 (most urgent) to 4 (least), the same for every issue tracker; the agent maps an issue's level onto it. Any ticket can have one: `tracker new --priority` and `tracker set <id> priority=<n>`. Run `tracker migrate`: it turns the words recorded before into numbers, and an unknown word is read again.
- Viewer: sequence columns fit their visible contents, leaving the remaining width for ticket titles.
- Viewer: clearer spacing and headings, charcoal dark surfaces, and consistent solid pastel status tags without dots.
- Viewer: a red move tag marks your turn instead of a blue left border; narrow layouts and reduced motion are improved.
- Each write ends with one line that says what it did: the log line it wrote and the `check` result.
- `step`, `log` and `add carry` take longer text: 400 characters for `next`, a summary and a log line, 600 for a Carry forward bullet.
- `tracker context <tracker name>` prints the tracker's open work.
- The slash command takes a tracker name as `start`, and `view` as `open`.
- A closed ticket asks for its issue fields only once, and only when it has a recorded start.
- A session hears of a change to its own tickets only when the ticket becomes its own or ends.
- The brief, the skill and the hook lines say that a `step` message leaves out pushes, merges, review rounds and test runs.
- Viewer: wait and cycle time share a Time column, and waits on and unblocks share a Deps column. The columns hide by the table's width.
- Viewer: every field is escaped by default.

### Fixed

- Viewer: long live-status text no longer crowds the toolbar controls; hover over it to read the full status.
- Tracker updates and attachments no longer write through destination or temporary-file symlinks.
- File replacements preserve existing permissions; new replacement files and copied attachments are owner-only.
- In Codex, a hand edit of a tracker file with `apply_patch` counts as the session's own: the edit hook now runs for it.
- The hooks log only a branch's own commits, not those that a merge from the default branch brings in.
- `put` runs as a write: under the lock, with its `check` line, and not in a watching session.

## 0.29.0 - 2026-10-08

### Added

- Wait time (issue created to started) and cycle time (started to PR merged), in `tracker index` and in the viewer's
  sortable columns. The first `set status=in-progress` from todo records `started_at`.

## 0.28.0 - 2026-10-08

### Added

- `tracker issue <id> --priority ... --created ...` records a ticket's issue fields; `tracker issue --due` lists the
  tickets whose fields are due, and the brief asks for them.
- Viewer: a Priority column, and a Refresh button that pulls PR state and asks the next prompt for issue fields.

## 0.27.0 - 2026-10-08

### Added

- Viewer: sort the sequence by any column. The sort is in the address, so a reload or a shared link keeps it.

## 0.26.0 - 2026-10-05

### Added

- Codex support: host-aware session ids, command prefixes and session-end handling.
- The CLI and the viewer find the sessions running now from recent hook activity.

## 0.25.2 - 2026-09-29

### Fixed

- `sync`: a fork's PR from a branch with a ticket's branch name no longer becomes the ticket's PR.
- A tracker slug is one folder name in the tracker home, never a path.
- An edit after a section heading in other case no longer adds a second section.

## 0.25.1 - 2026-09-29

### Fixed

- Viewer: a URL inside a link can no longer add attributes to the page (stored XSS). Pages send a CSP, and
  cross-site requests get 403.
- Python starts with `-I`, so a module in the user's project cannot replace a stdlib module.

## 0.25.0 - 2026-09-29

### Added

- First release: Markdown tickets, dependencies and decisions, a live browser viewer, and hooks that keep the model
  reading and updating the tracker.
