# Command palette for zen-octo: spec

`:` opens a palette of the commands that apply where the reader is. Direct keys stay. The palette is for finding a command and for the actions that have no key.

Citations are `file:line` on zen-octo `main` (86456e0) unless prefixed `zen-linear/`. Everything below is **verified** in code unless marked **inferred** or **unverified**.

## 0. What zen-linear teaches

zen-linear's palette is `zen-linear/internal/tui/{commands.go, palette_controller.go, palette_search.go, palette_modal.go, key_dispatch.go}`.

How it works:

- One `Command` struct: `ID, Title, Keywords, ShortcutRune, Scope, Group, Run` (`zen-linear/internal/tui/commands.go:59`). The registry drives both the palette and shortcut dispatch. `runCommandShortcut` walks the same slice (`zen-linear/internal/tui/key_dispatch.go:103`), so a key and its palette row cannot diverge.
- Scope is the pane the palette opened from: `ScopeGlobal` answers everywhere, `ScopeIssue` and `ScopeNavigation` answer only in their pane (`commands.go:25`, `appliesIn` at `commands.go:69`). `paneScope` reads the pane remembered at open (`key_dispatch.go:89`).
- With an empty query, rows are grouped under fixed headings (`commandGroupOrder`, `commands.go:47`), alphabetical inside each group. A query flattens the list into ranked order (`palette_controller.go:149`). The cursor steps over headings (`palette_controller.go:115`).
- Ranking (`palette_search.go:10`): title prefix 100, word prefix in the title 80, title contains 60, keyword word prefix 40, keyword contains 20. Every token must match. Ties sort alphabetically. A fuzzy subsequence pass runs only when the substring pass finds nothing, so it never dilutes a real hit.
- A row shows the title on the left and the key on the right in the accent. The title truncates before it reaches the key (`palette_modal.go:146`). The list shows 4 to 12 rows and clamps to the screen (`palette_modal.go:121`). The query and cursor reset on every open (`pane_focus.go:177`).

What it learned the hard way, from commit messages and tests:

1. **Unscoped commands acted on the wrong thing.** `x` on a tree node archived an issue the reader wasn't looking at (1a957ce). Scope now gates the shortcut and the palette together, and tests pin both: `TestIssueShortcutIsDeadInTheNavigationPane` and `TestPaletteOpensInTheScopeOfThePaneBehindIt` (`command_scope_test.go:11`, `:48`).
2. **Declaration order isn't a ranking.** "cle" put "Group issues by…" first because its keyword "cycle" was declared ahead of the six "Clear …" commands (df699dc). That led to the tiered score and the alphabetical tie-break, which keeps the order stable across redraws.
3. **An ungrouped list of 63 commands was unreadable** (df699dc). Wiring the groups exposed two bugs. The controller skipped the scope filter until something called `SetScope`. `SetQuery` reset the cursor onto row zero, which was now a heading.
4. **Closing the palette restored focus to a hardcoded pane** (71dbe5c, later 26e17ff). The palette now records the pane it opened from and returns there.
5. **The modal overflowed small screens.** At 100x12 it drew from row −4, and at 44x24 from column −8, because a hardcoded width-60 clamp sat behind a guard (df699dc). Clicks missed for the same reason.
6. **One shortcut per rune per scope** is a test: `TestEditIssueOwnsEAndShortcutsAreUniquePerScope` (`commands_test.go:128`).
7. **A gap it still has (verified).** Comment actions (reply, quote, edit, delete) are bound through a second table, `uiActionScopes`, with `ScopeComment` (`keybindings.go:18`). They are not `Command`s, and `paneScope` never returns `ScopeComment`. The palette therefore never lists reply, edit or delete on a comment, which are the actions a reader most needs to find. zen-octo must not split its registry this way.
8. **There is no disabled state.** A command that can't run still runs and then flashes a reason, for example "No parent issue" (`commands.go:1037`). The reader learns the reason only after choosing the command.

## 1. Commands per context

Conventions:

- **Key** is the binding from `internal/tui/keys/keys.go`. "—" means no key.
- **Shows when** is the condition for listing the row. Where the row is listed but can't run, **Disabled when** gives the reason it shows. Section 3 explains hide versus disable.
- Titles that flip with state show both forms, as "A / B".
- Pure movement keys are never listed: `j/k`, `g/G`, page keys, `{`/`}`, `tab`/`shift+tab`, `h/l`. The palette is for actions, and every movement key already appears in the `?` overlay.

### 1.1 Global (every context on both screens)

| Command | Key | Group | Shows when |
| --- | --- | --- | --- |
| Show keys | `?` | App | always (`keys.go:111`) |
| Quit | `q` | App | always (`keys.go:112`) |

### 1.2 Pull request list

Today's handlers are in `internal/tui/list/list.go:85-142`. The predicates come from `ListContext` (`keys.go:200`).

| Command | Key | Group | Shows when |
| --- | --- | --- | --- |
| Open pull request | `⏎` | Pull request | rows drawn (`ListContext.Rows`) |
| Copy link | `y` | Pull request | rows drawn |
| Open in browser | `O` | Pull request | rows drawn |
| Search this section | `/` | List | rows drawn |
| Clear search | `esc` | List | a filter is standing (`ListContext.Search`) |
| Next section / Previous section | `]` / `[` | List | always |
| Go to section: *name* (one row per configured section) | — | List | always. **New.** Today the only way to reach a section is cycling with `[`/`]`. |
| Sync | `s` | List | always |

### 1.3 Pull request detail, proposed layout

These commands apply in every panel of the detail screen. "Loaded" means `m.detail.Loaded`.

| Command | Key | Group | Shows when | Disabled when |
| --- | --- | --- | --- | --- |
| Back to the list | `esc` | View | nothing local for `esc` to clear (`prview.go:468-477`) | — |
| Focus panel *n* (Conversation, Files, Checks, Merge) | `1`–`4` | View | always | — |
| Show the description | `0` | View | [0] shows something else. **New** with the layout. | — |
| Next tab / Previous tab | `]` / `[` | View | the focused panel has more than one tab | — |
| Sync | `s` | Pull request | always (`prview.go:479`) | — |
| Copy link | `y` | Pull request | always (`prview.go:498`) | — |
| Open in browser | `O` | Pull request | always (`prview.go:501`) | — |
| New comment | `c` | Pull request | loaded. Today `c` writes a comment only on a rail tab (`compose.go:217`). The palette offers it from anywhere and opens it in [0]. | — |
| Review | `S` | Review | loaded, no pending review (`review.go:156`). On your own PR, or a closed one with nothing pending, the form offers Comment only (`review.go:147`). | — |
| Submit your pending review | `S` | Review | a pending review exists (`DetailContext.ReviewPending`, `keys.go:286`) | your comments are still posting (`draftsLanding`, `review.go:401`) |
| Discard your pending review | `D` | Review | a pending review exists. Today `D` answers only with the cursor on the pending-review block (`prview.go:519`, `pending_review.go:43`), so offering it from anywhere is **new reach**. | your comments are still posting |
| Edit description | `e` | Pull request | you wrote the PR and `Viewer.CanUpdate` (`edit.go:54`). Today `e` needs the description focused. From the palette, the description is the only possible target, so it is safe anywhere. **New reach.** | — |
| Mark ready for review | — | Pull request | open, draft, `Viewer.CanUpdate` (`state.go:31`) | — |
| Convert to draft | — | Pull request | open, not a draft, `Viewer.CanUpdate` | — |
| Close pull request | — | Pull request | open, `Viewer.CanClose` (`state.go:38`) | — |
| Reopen pull request | — | Pull request | closed, `Viewer.CanReopen` (`state.go:24`) | — |
| Merge… | — | Pull request | state is open (`rail.go:263`) | `!mergeable(d)`. The reason is the rail's own label, `comp.MergeStateLabel` (`rail.go:250`): conflicts, blocked, behind, checking. |
| Change base branch… | — | Pull request | loaded, `Viewer.CanUpdate`, not merged (`rail.go:242`) | — |
| Request reviewers… | — | Pull request | loaded. The rail always offers "Add reviewer" (`rail.go:167`). | — |
| Edit assignees… | — | Pull request | `Viewer.CanAssign && Viewer.CanUpdate` (`rail.go:179`) | — |
| Edit labels… | — | Pull request | loaded. The rail always offers "Add label" (`rail.go:215`). Whether a label write is gated on a permission is **unverified**. | — |

The four state rows replace today's single State picker (`state.go:46`). Each row names its transition, so typing "close" or "draft" finds the action without opening a picker first. `stateChoices` already returns exactly this set (`state.go:18`), so the rows read from it.

#### [1] Conversation and Reviews. Selection: a timeline item, a review, a thread, or a thread comment

| Command | Key | Group | Shows when | Disabled when |
| --- | --- | --- | --- | --- |
| Reply | `r` | Comment | a thread is held and `t.CanReply` (`reply.go:105`) | — |
| Quote reply | `R` | Comment | a thread is held, or the description, a comment or a review is focused (`reply.go:121`) | — |
| Edit comment | `e` | Comment | your comment: `ViewerDidAuthor && CanEdit && !Pending && !Editing` (`edit.go:50`) | — |
| Delete comment | `D` | Comment | your comment and not a review body: `ViewerDidAuthor && CanDelete && !Pending && !Editing` (`edit.go:60`) | — |
| React… | `+` | Comment | `c.CanReact`, or `Viewer.CanReact` on the description (`reaction.go:55`) | — |
| Resolve thread / Unresolve thread | `x` | Comment | a thread is focused (`reply.go:73`) and `CanResolve` or `CanUnresolve` matches its state (`resolve.go:22`) | a write is in flight (`t.Pending`): "Waiting on the last change" |
| Show in diff | `⏎` | Comment | a thread is focused and its path is in the diff, or the diff isn't loaded yet (`jump.go:65`) | — |
| Expand / Collapse | `space` | View | the selection folds (`prview.go:598`) | — |
| Submit / Discard pending review | `⏎` / `D` | Review | the pending review is selected. These duplicate the global rows, so list them once. | — |

#### [2] Files. Selection: a file, or a line or range inside the diff in [0]

| Command | Key | Group | Shows when |
| --- | --- | --- | --- |
| Mark viewed / Unmark viewed | `m` | Files | a file is under the cursor and isn't mid-write (`prview.go:1125`, `:1140`) |
| Comment on this file / Comment on line *n* / Comment on lines *a–b* | `c` | Files | `canOpenThread`: the files and detail are loaded, and the file isn't omitted (`thread.go:82`). The title follows `spotted()` (`thread.go:87`). |
| Select lines / Clear selection | `v` / `esc` | Files | the cursor is in a hunk in [0] (`select.go:27`). Clear shows only while a range is open. |
| Side by side / Unified | `\|` | Files | always on this tab. The title follows the split state (`prview.go:587`). |
| Expand file / Collapse file | `space` | View | the file list has focus (`prview.go:596`) |

#### [2] Commits. Selection: a commit

| Command | Key | Group | Shows when |
| --- | --- | --- | --- |
| Copy commit SHA | — | Commits | a commit is selected. **New work.** The Commits board binds this to `y`, but today `y` copies the PR link on every tab (`prview.go:498`). The palette makes the SHA copy reachable without stealing `y`. |

#### [3] Checks. Selection: a workflow run, a job, or a step

| Command | Key | Group | Shows when | Disabled when |
| --- | --- | --- | --- | --- |
| Rerun job | `r` | Checks | a job row is selected (`checks.go:451`) | not failed: "Only a failed job reruns". Third-party check: "Not an Actions job" (`checks.go:462`, CLAUDE.md "third-party check run"). A rerun is already in flight. |
| Rerun failed jobs | `r` | Checks | a workflow row is selected (`checks.go:527`, `all=false`) | no failed jobs, or a rerun is in flight |
| Rerun all jobs | `R` | Checks | a workflow row is selected (`checks.go:527`, `all=true`) | a job is still running, or a rerun is in flight |
| Search the log | `/` | Checks | a log is open (`DetailContext.JobLog`) | — |
| Next match / Previous match | `n` / `N` | Checks | the search has matches (`JobMatches`) | — |
| Clear log search | `esc` | Checks | a settled query is standing (`SearchStanding`) | — |
| First failure | `f` | Checks | the log has a failure (`JobFailure`) | — |
| Expand / Collapse | `space` | View | a run or step folds (`checks.go:672`, `prview.go:594`) | — |

#### [4] Merge, People, Labels

This panel holds the commands in the global table: Merge…, the four state transitions, Change base branch…, Request reviewers…, Edit assignees… and Edit labels…. With [4] focused, the row for the focused tab also takes `⏎`. A row under the selection on People or Labels, such as one reviewer, adds nothing the picker doesn't already do.

#### [0] with the keyboard

[0] acts on what its panel selected, so it scopes to that panel: description, review or thread go to [1], a diff to [2] Files, a commit to [2] Commits, a log to [3]. The one difference is that the block under the [0] cursor is the target, as `mainRing().on` is today (`edit.go:75`).

## 2. Scoping and grouping rules

1. **The scope is the focused panel and tab plus the selection, frozen at the moment `:` opened the palette.** The commands are snapshotted at open, and the palette doesn't re-scope while it is up.
2. **A command appears only where its key would answer.** The predicate deciding whether `x` resolves is the same one that lists "Resolve thread". This is lesson 1 from zen-linear: the key and the row share one source, so they can't disagree.
3. **Pull-request-wide commands with exactly one possible target appear everywhere.** That covers merge, state, base, people, labels, review, the description, sync, copy link and browse. A command whose target is "the thing under the cursor" appears only where such a thing is selected.
4. **Groups have a fixed order, and empty groups vanish:** Comment, Files, Commits, Checks, Review, Pull request, List, View, App. The selection's group always comes first, because the order puts the selection-scoped groups ahead of the PR-wide ones. Rows within a group sort alphabetically. No per-context reordering: zen-linear tried focus-aware ranking (37f9fbe) and replaced it with fixed groups (df699dc).
5. **One row per command, never one per key.** `r` means reply or rerun depending on scope, and only one of the two can be in scope, so only one row lists.
6. **The key column shows only a key that works from where the palette opened.** It never shows a sequence like the board's `4 ⏎` or `4 ] ⏎`. A sequence depends on which panel and tab is current, so it would be wrong half the time, and it drifts with the layout. A command that is reachable only by navigating shows no key. The palette is its shortcut.

## 3. Filtering, ranking and disabled rows

- **Filtering and ranking** port zen-linear's scorer as is (`zen-linear/internal/tui/palette_search.go`). Titles and keywords are scored in tiers, every token must match, ties sort alphabetically, and a fuzzy pass runs only on an empty result. A query flattens the groups.
- **Keywords carry GitHub's words for each action.** Examples: Merge has "squash", "rebase" and "land". Close has "shut". Ready for review has "undraft" and "publish". Request reviewers has "assign review". Resolve has "done".
- **Keys aren't searched.** A one-letter query would match every title that starts with that letter. To find out what a key does, the reader uses `?`.
- **Hide or disable.** Hide a command when its target doesn't exist here or its lifecycle rules it out: no thread selected, Reopen on an open PR, anything on a merged PR. Show a command disabled, with its reason, when the reader is likely looking for it and the block is temporary or about the PR's condition. These are Merge (the merge-state label), Submit review while comments post, Rerun (not failed, not Actions, in flight) and Resolve while a write is in flight. Permission refusals hide the command, because nothing the reader does in this app changes them.
- **A disabled row** draws its title in `Subtle` and puts the reason where the key would sit. It ranks below every enabled match in the same tier. The cursor can rest on it, so the reason is readable. `⏎` on it does nothing and leaves the palette open.
- **Opening** puts the cursor on the first enabled row. **`⏎`** runs the row under the cursor. With a query and the cursor untouched, that is the top match. **`esc`** closes the palette whether or not a query is typed. The picker uses the same exit (`picker.go:236`).
- **Running a command closes the palette first, then runs it.** A command that opens a picker, form or compose box therefore gets the keyboard straight away, and focus is otherwise left where it was (zen-linear lesson 4).

## 4. Where the palette must not open

`:` is a character, not a command, whenever something else is capturing. `app.capturing()` already answers that question for both screens (`app/app.go:1376`). The palette opens only when all of these hold:

- `!m.capturing()`. That excludes the compose box, an inline reply or edit, the mention popup inside either (`prview/picker.go:63` via `Composing`), any picker including the delete and discard confirms, the merge form, the review form, and the job-log search bar. On the list it excludes the search bar (`list/list.go:372`).
- `!m.showHelp`. The `?` overlay swallows every key but `esc` (`app/app.go:1367`). One overlay at a time.
- The terminal is at or above the 56x23 floor (`app/app.go:1344`). Under it the shell draws nothing.
- The palette is closed. While it is open, `:` types into its query.

While the palette is open it counts as capturing. `q` then types a `q` and `ctrl+c` still quits, as in every text box (`app/app.go:1338`). A background poll or pulse that changes the detail doesn't touch the open palette. Its rows are a snapshot, and running a row re-checks the guard (section 5).

## 5. Fit with zen-octo's architecture

**Recommendation: one command table per screen, run through the same functions the keys run.** Don't replay a key press into `Update`. A replayed key can't carry a disabled reason, and a command with no key has nothing to replay.

### `internal/tui/keys`

- Add `Global.Palette` with key `:` and help text "commands" to `GlobalMap` (`keys.go:6`). List it in both `FullHelp`s and as the last hint before `?` in both `ShortHelp`s.
- Add a `PaletteMap` with `Up` (`up`, `ctrl+p`), `Down` (`down`, `ctrl+n`), `Run` (`enter`) and `Close` (`esc`). `j` and `k` are text in the query, so the palette can't reuse `List.Up` and `List.Down`.
- No key is ever written as a literal anywhere else. A command row references the `key.Binding` and renders `Help().Key`.
- `keys` stays a leaf with no imports from `tui`.

### `internal/tui/comp`

Extend `Picker` (`comp/picker.go:39`) rather than adding a second list modal. The palette is a single-select picker with a filter, which `Picker` already is. That follows the rule "use the existing primitive, no duplicate capability". It needs four additions:

- On `PickerItem`: `Group string` for headings the cursor steps over, `Hint string` for the right-hand key column, and `Disabled string` for the reason, where empty means enabled.
- A ranked filter in place of the bare `strings.Contains` (`picker.go:204`). This changes ordering for the label, reviewer and branch pickers too. **Inferred** to be an improvement for them: prefix-first ranking is what a reader typing a label name expects. Pin their current results with tests before the change.
- Keywords on an item, for scoring only.
- Width and row-count clamping to the frame, with explicit clipping before `Width` (CLAUDE.md rendering trap "`Style.Width` wraps before it clips").

A `comp.Command{ID, Title, Group, Keywords, Key key.Binding, Disabled string}` is the type both screens return. It belongs in `comp` because `list` and `prview` may not import each other (`.claude/rules/code-quality.md`, Layers).

### `internal/tui/prview` and `internal/tui/list`

Each screen gets `func (m Model) Commands() []comp.Command`, built from the predicates the key handlers already use: `canRerunCheck`, `editable`, `deletable`, `reactable`, `threadOnRing`, `stateChoices`, `mergeable`, `canOpenThread` and the rest. Most are already gathered into `DetailContext` for the hints (`keys.go:226`), so `Commands` and the hints read one set of facts.

Running a command: the root sends `prview.RunCommandMsg{ID}` or `list.RunCommandMsg{ID}`, and the screen's `Update` maps the ID to the function the key branch already calls (`startEdit`, `toggleResolved`, `rerunRun`, `openRailPicker`'s pickers…). Each of those re-checks its own guard (for example `rerunCheck` at `checks.go:473`), so a stale snapshot can't write. Sub-models keep their keymaps, and the root routes an ID it doesn't interpret.

Refactor `handleKey` (`prview.go:449`) so that each action branch calls a named function that the command table also calls. This is a refactor, so pin it first: drive each key through `Update` and assert the frame and messages before touching it, as the project rule requires.

**Trap found.** The rail's deferred picker open, used when repo metadata isn't loaded yet, only fires if the reader is still on the rail row that asked (`prview/picker.go:82-88`). It also requires the rail row to be on screen (`picker.go:98`). A palette-run "Edit labels…" or "Merge…" that waits on the repo would be dropped silently. The pending-open target has to be the command ID, not a rail ring position. The proposed layout replaces the rail anyway, so this guard must be rewritten either way.

### `internal/tui/app`

- The root holds `palette comp.Picker`, `paletteOn bool` and the snapshot of IDs.
- In `handleKey` (`app.go:1336`), `:` opens the palette under the conditions in section 4. While it is open, keys go to the palette before `delegate`. `capturing()` returns true while it is open.
- Size the palette when it opens and on `resize`, never in `View` (CLAUDE.md "a text input sized during a render is sized on a copy").
- `render` composes it with `comp.Over` the way it composes help (`app.go:1491`).
- `cursor()` returns the palette's filter caret while it is open (`app.go:1450`, same pattern as `Picker.Cursor`, `picker.go:259`). The root sets the only cursor.
- The status bar shows `PaletteMap` hints while the palette is open.

### Tests to ship with it

Test through the real interface, as the project requires:

- `:` from each panel lists that panel's commands, and nothing from another panel. This is zen-linear's scope test, per panel.
- For every command with a key: replaying the key and running the palette row produce the same message. This parity test is the one zen-linear lacks (lesson 7).
- No two in-scope commands share a key (zen-linear `commands_test.go:128`).
- `:` types into the compose box, the pickers, the merge form, the review form and both search bars.
- A disabled Merge shows the merge-state label, and `⏎` on it leaves the palette open with no message sent.
- The palette fits at 56x23. Its query and footer stay on screen with twelve rows of commands, which is zen-linear lesson 5.
- "Edit labels…" run before the repo loads still opens once the repo arrives.

## 6. Open product questions for Drew

Questions 2 and 4 are settled in [pr-panel-layout.md](pr-panel-layout.md). The state rows go in the palette and the State picker stays on [4]. `y` copies the PR link everywhere, and Copy commit SHA is a palette command.

1. **Should pull-request-wide commands with one target, like Edit description and Discard pending review, run from any panel?** Today they need the cursor on the target. I recommend yes. The target can't be ambiguous, and those are the commands people search for.
2. **Should the four state rows (Ready, Draft, Close, Reopen) replace the State picker, or sit beside it?** I recommend rows in the palette and keeping the picker in [4]. Closing a PR stays two deliberate steps there.
3. **Should Close and Merge ask for confirmation when run from the palette?** Merge already opens a form. Close today is one pick in the State picker, then a write.
4. **What does `y` copy in the Commits panel?** The board says the commit SHA, which changes `y`'s meaning on that panel. The alternative is to keep `y` as the PR link and make "Copy commit SHA" a palette-only command.
5. **Which new palette-only commands are worth adding?** Candidates: Go to section *name* on the list, Copy branch name, Copy commit SHA, Open the commit, file or check in the browser. Each one is new work outside today's parity.
6. **Should permission refusals hide or disable?** For example, Close on a PR you can't close. The spec hides them.
7. **Should the palette remember the last query or command, like a "recent" group?** zen-linear resets on every open, and the spec copies that.
