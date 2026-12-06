# Spec: panel layout for the PR view

The behaviour the PR detail view will have once this epic ships, and the tickets that deliver it. Nothing here describes the app as it is today. Fold what ships into `docs/guide.md` and `docs/keys.md`, then delete this file when the epic closes.

Design: https://claude.ai/artifact/FwAjU5ByA5WdRbV2XZxo6R, page "Lazygit layout". The link is private to Drew. The command palette spec is [command-palette.md](command-palette.md).

Citations are `file:line` on `main` at 86456e0.

## Layout

Replace the four top-level tabs, the details rail and the `d` drawer with fixed panels:

| Panel | Tabs | Drives [0] with |
| --- | --- | --- |
| [0] main | none | whatever the focused panel selects; the description by default |
| [1] | Conversation, Reviews | the conversation stream |
| [2] | Files, Commits | the selected file's diff, or one commit's diff |
| [3] | Checks | the job log |
| [4] | Merge, People, Labels | merge readiness, the merge form, staged edits |

No panel has more than 3 tabs.

## Behaviour

These rules are settled. A ticket implements them and doesn't reopen them.

1. **The conversation is a continuous stream in [0]. Files shows one file at a time.** In the conversation, scrolling [0] moves the [1] selection, and selecting a row in [1] jumps [0] to that item. Today's page already renders as one stream, and the ring already maps offsets to items (`conversation.go:58-78`). Files keeps today's one-file view (`files.go:746-779`): the tree selection picks the file, and `tab` steps to the next one from [0]. A diff stream across every file was considered and dropped, because its render cost was unmeasured and `tab` already moves between files in one key.
2. **The description is [0]'s home.** `0` returns [0] to it. There is no outline tab, summary box or description row in the list.
3. **`esc` steps out one layer at a time:** from [0] to the panels, then from the panels to the PR list. Clearing a selection or a log search still comes before both (`prview.go:467-477`).
4. **`y` copies the PR link everywhere**, Commits included. Copy commit SHA is a palette command.
5. **State changes are palette rows** (Ready, Draft, Close, Reopen), and the State picker stays on [4] Merge.
6. **Palette-only commands are new work, accepted:** Convert to draft, Close, Change base branch, Copy commit SHA, Go to section.
7. **Direct keys stay.** The palette is for discovery and for commands with no key, never the only path for a frequent action.
8. **Narrow terminals follow lazygit.** At up to 84 columns with 46 or more rows, the panels stack over [0] (portrait). Otherwise the panel column sits beside [0] at a third of the width. Either way the focused panel takes the spare height and the others shrink to one row. `+` and `_` screen modes are not adopted, since `+` is react.
9. **The merge form opens only once GitHub will merge**, as today (`rail.go:256-274`, `merge.go:155-157`). [4] Merge lists what blocks it.
10. **Labels stay a staged set.** `space` toggles, `⏎` applies once, `esc` discards. This keeps today's single write and its revert (`picker.go:236-245`).

## Keymap

Taken from the board hints in `gen_lazy.py`.

| Where | Keys |
| --- | --- |
| Any panel | `1`-`4` panel, `0` description, `[`/`]` tab, `esc` PR list, `:` palette, `y` copy link, `O` browser, `s` sync, `?` help |
| [1] Conversation | `j/k` item, `⏎` into [0], `r` reply, `R` quote, `x` resolve, `+` react, `space` fold, `c` comment, `S` review |
| [1] pending review row | `⏎` submit, `D` discard |
| [0] conversation | `j/k` scroll, `{/}` item, `space` expand, `r` `R` `e` `D` `+` `x` on the comment under focus, `⏎` show in diff, `esc` panels |
| [2] Files | `j/k` file, `⏎` into the diff, `m` viewed |
| [0] diff | `j/k` line, `v` select, `c` comment, `{/}` hunk, `tab` file, `m` viewed, `\|` split, `esc` panels |
| [2] Commits | `j/k` commit, `⏎` into the diff |
| [3] Checks | `j/k` check, `⏎` into the log, `space` fold, `r` rerun, `R` rerun workflow |
| [0] log | `j/k` line, `/` search, `n/N` match, `f` first failure, `space` step, `tab` check, `r` rerun, `esc` panels |
| [4] Merge | `j/k` row, `⏎` on the merge row opens the form, `⏎` on the state row opens the picker |
| [4] Labels | `space` toggle, `⏎` apply, `esc` discard, `/` filter |
| Merge form | `ctrl+s` merge, `j/k` method, `tab` next field, `space` delete branch, `esc` close |

Keys whose meaning changes from today, for the docs and release notes:

- `1`-`3` focused panes by position (`keys.go:160`). `1`-`4` now name fixed panels.
- `[`/`]` cycled top-level tabs (`keys.go:150`). They now cycle the focused panel's tabs.
- `d` toggled the rail (`keys.go:161`). It is unbound.
- `h`/`l` stepped panes. They are unbound outside the side-by-side diff.
- `tab` keeps stepping files and checks, but only from [0].

## Delivery

### Tickets

Sizes: S is about a day, M two to three days, L about a week. All sizes are estimates.

#### 0. Pin today's keys (S)

Depends on nothing. Do it first.

- Drive every action key in `handleKey` (`prview.go:449`) through `Update`, and assert the frame and the messages it sends.
- Tickets 1 and 14 both rewrite `handleKey`. CLAUDE.md requires behaviour pinned before a refactor, and a typecheck is not a pin.

Done when every key branch in `handleKey` has a test that fails if its action breaks.

#### 1. Panel shell and focus model (L)

Depends on 0. It blocks everything else.

- Replace the tab strip and rail with panels [0] to [4]. The focused panel takes the spare height.
- Focus: `1`-`4`, `0`, `⏎` into [0], and the `esc` chain from decision 3.
- `[`/`]` act on the focused panel's tabs.
- Rewrite `FocusPane`, `NextTab`/`PrevTab`, `ToggleRail` and `DetailContext` (`keys.go:47-66`, `:245`).
- Panels may show placeholders for content from later tickets.

Done when:

- Every panel is reachable by its key, and `esc` from [0] reaches the list in exactly two presses.
- Digits still type into a compose box. Boxes own the keyboard first (`prview.go:452-464`).
- Tests drive keys and assert frames at 160 by 48 and at the 56 by 23 floor.

Could split into 1a, the layout and focus, and 1b, deleting the rail and drawer.

#### 2. Keymap, help and docs (M)

Depends on 1.

- `?` overlay and status-bar hints per panel, from the keymap table above.
- Rewrite `docs/keys.md` and `docs/guide.md`.
- List the changed keys in the release notes.

Done when the help for each panel matches the keymap table, and the docs describe only what ships.

#### 3. Narrow and portrait layouts (M)

Depends on 1.

- Apply decision 8. In portrait, the panels stack over [0]. Below portrait, the column is a third of the width, and unfocused panels shrink to one row.
- Panel titles show only the active tab when space is short.
- Rows clip before the pane sees them (CLAUDE.md, "A pane clips overflow silently").
- Re-justify `minWidth` in `app/floor.go:13`, which exists for the rail.

Done when frame tests at 56 by 23, 80 by 46 and 84 by 46 match the LazyNarrow and LazyPortrait boards.

#### 4. Conversation list in [1] (L)

Depends on 1.

- Add a list model with one row per comment, review, commit run and event. Reviews expand to thread rows. Today the ring is built from rendered card offsets (`conversation.go:58-78`), and there is no list model.
- Add the Reviews tab.
- Show the pending review as a row with `⏎` submit and `D` discard, and a "1 pending" header badge.
- Keep the truncation note: "N older comments on GitHub" (`conversation.go:126-134`).

Done when the list matches LazyConversation, LazyReview and LazyPending for the mockup fixture.

#### 5. [0] conversation stream, synced both ways (L)

Depends on 4.

- [0] renders the whole conversation, as today. Scrolling moves the [1] selection, and selecting in [1] jumps [0].
- The scroll-to-row lookup reads the ring's existing offsets (`conversation.go:58-78`). The jump reuses today's jump code.
- Jumps land the item on the top row unless it already fits whole on screen. Threads land a few lines above, per the CLAUDE.md scroll rules.
- `{/}` walks items. `space` expands `<details>` and resolved threads, as today (`prview.go:857-899`).
- Keep the compose split at the outermost block, and keep `showOpenedBox`/`showCaret`.

Done when:

- Tests at an odd content height prove offsets land on item boundaries.
- A thread taller than the window opens on its heading.
- The per-keystroke cost while composing on a 140-comment thread is not worse than today's 7.0ms.

#### 6. Act on [1] rows without entering [0] (M)

Depends on 4.

- `r`, `x` and `space` on a [1] row act on that row's thread.
- Drop the `answerable()` on-screen gate (`reply.go:100`) for list-driven actions.
- `r` on a review row is a no-op today (`reply.go:141`). Either answer its single thread or drop the hint.

Done when each key works from the list with [0] scrolled elsewhere, and the hint shows only where the key answers.

#### 7. Description home and new comment (S)

Depends on 1 and 5.

- `0` resets [0] to the description. `e` edits it in place when you wrote the PR and `Viewer.CanUpdate` holds (`edit.go:54`).
- `c` from [1] or the description opens a new comment in [0], under the last two timeline items.

Done when the frames match LazyConversation, LazyEditDescription and LazyComment.

#### 8. Files panel driving the one-file diff (M)

Depends on 1.

- The tree in [2] picks the file [0] shows. `⏎` moves the keyboard into the diff. This keeps today's one-file view (`files.go:746-779`).
- `tab` and `shift+tab` step files from [0], and the tree selection follows.
- The tree shows open-thread counts per file ("1 open").
- The footer shows "3 of 5 · 0 viewed".
- "2 more files on GitHub" ends the tree.

Done when frames match LazyFiles and LazyDiffFocus, with LazyDiffFocus showing one file rather than a stream.

#### 9. Checks panel and log in [0] (M)

Depends on 1.

- Group checks by workflow (▾ ✗ Build 2), as today (`checks.go:238-252`).
- The log opens at the first failure. `f` goes to the first failed step.
- `r` and `R` work on the panel. `R` works on a workflow row.
- `tab` steps checks from the log.

Done when frames match LazyChecks and LazyLogFocus, and the rerun tests still pass.

#### 10. Fetch and poll policy without tabs (M)

Depends on 1, 8 and 9.

- Today the checks poll and the timeline correction run only for the tab on screen (`app/poll.go:104,112,176`). The diff is fetched lazily on first open (`prview.go:793-799`).
- Gate each leg on what [0] or a panel shows instead.
- Keep one poll chain: `armPoll` only from `Init` and the tick handler.
- `s` refetches the detail plus the legs on screen.

Done when:

- A test proves a single chain survives panel switches.
- The payload per beat with all panels visible is measured against today's.

#### 11. [4] Merge tab (M)

Depends on 1.

- List what blocks the merge: failing check names, behind count, approvals and requested reviewers. Derive it from `Rollup`, `Reviewers`, `BehindBy` and the merge state. Today there is one label (`comp/badge.go:147-169`).
- The state row opens the existing State picker.
- The merge row opens the form once `mergeable()` holds. Keep the bypass and pending-review warnings.
- `f` from [4] jumps to the first failing check's log.

Done when frames match LazyMerge and LazyMergeForm, and a blocked PR's form stays closed for a non-admin.

#### 12. [4] People and Labels (M)

Depends on 1.

- People: reviewers and assignees, with "+ Add reviewer" and "+ Add assignee". Assignees need `Viewer.CanAssign && Viewer.CanUpdate` (`rail.go:179`).
- Labels: an inline staged checklist with a `/` filter and an "N changes" count. `⏎` writes once, and `esc` discards.
- Rewrite the deferred picker open. It drops the open when focus isn't on the rail row that asked (`picker.go:82-98`). Key the pending open by target, not by rail position.

Done when:

- Frames match LazyLabels.
- An open requested before repo metadata loads still opens once the metadata arrives.
- Writes keep their revert branch.

#### 13. Commits panel (S)

Depends on 1 and 10.

- `⏎` shows the commit's diff in [0]. `y` copies the PR link.

Done when the frame matches LazyCommits.

#### 14. Command palette (L)

Depends on 1, 11 and 12. The spec is [command-palette.md](command-palette.md).

- Extend `comp.Picker` rather than adding a modal. It needs `Group`, `Hint`, `Disabled` and `Keywords` on items, a ranked filter, and frame clamping.
- Add a `comp.Command` type and `Commands()` on `prview` and `list`. Running a command is `RunCommandMsg{ID}` into the same function the key calls.
- `:` opens it on the list and the detail screens. It opens only when `!capturing()`, help is closed and the terminal is above the floor.
- Pin `handleKey` (`prview.go:449`) with tests before refactoring it into named actions.

Done when:

- A parity test proves that, for every command with a key, the key and the palette row send the same message.
- Scoping is tested per panel.
- Keys are unique per scope.
- `:` types into every text box.
- A disabled Merge shows its reason.
- The palette fits at 56 by 23.

### Order

Ticket 0 goes first, then 1. After 1, 3, 4, 8, 9, 11 and 12 can run in parallel. Ticket 5 follows 4, and 10 follows 8 and 9. Ticket 14 goes last, because it reads the predicates the others settle. Ticket 2 closes the epic.

The estimate is 4 L, 8 M and 3 S, about 7 to 9 weeks serial.

The riskiest is 5, where the CLAUDE.md scroll traps apply. It builds on rendering and offsets that exist today, so it needs no spike.

## Open questions

The palette questions are from [command-palette.md](command-palette.md) section 6. Decision 5 answered its question 2, and decision 4 answered its question 4.

1. Should one-target commands run from any panel? Examples: Edit description, Discard pending review. Recommended: yes.
2. Should Close ask for confirmation from the palette? Merge already opens a form.
3. Should a permission refusal hide the row or disable it? The spec hides it.
4. Should the palette keep a "recent" group? The spec resets on every open, like zen-linear.
5. Which extra palette-only commands are worth adding? Candidates: Copy branch name, and open the commit, file or check in the browser.
6. The LazyPalette board shows the key sequence `4 ] ⏎` for Request reviewers. The spec says the palette shows only keys that work from where it opened. Recommended: the spec, and fix the board.
7. Should the panel layout ship behind a config switch, such as `layout: panels`, until ticket 2? That lets each ticket merge to `main` while today's view stays the default, and ticket 2 deletes the switch and the old layout together. It is a temporary second path, against the no-shims rule. Recommended: yes, given the epic's length.

## Linear

When the tickets are filed, file them as a finite epic project named for what it delivers, for example "Panel layout for the PR view", with one ticket per section under Tickets. Not yet filed.
