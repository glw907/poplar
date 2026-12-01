# BACKLOG

> Project issue tracker, grouped by when work happens. `/log-issue` files an item and
> `standards:backlog-sweep` checks it against the code. Closed items are in `BACKLOG-ARCHIVE.md`.
>
> Every open item ends with one `Placement:` line that matches its section: `now`, `milestone
> <name>`, `on touch <path>`, `trigger <event>`, or `unplaced`. File a new item under `## Unplaced`
> unless its placement is plain, and number it past the highest id here and in the archive. Close
> an item by moving it to the top of `BACKLOG-ARCHIVE.md`.

## Now

Live defects, worked before the next milestone.

- [ ] **#78** Gate and toolchain repairs `#improvement` `#poplar` `#initiative:poplar-refounding` *(2026-10-14, from the retired roadmap)* *(swept 2026-11-30)*
  The darwin log-path bullet is fixed (37aeaff3). Still open:
  - The `perf` test ceilings: `TestQA2Interaction` on its 51-109ms admission ceiling (`internal/store/perf_qa2_test.go:83`), and `TestQA1Startup` on the tmpfs user quota (`cmd/poplar/perf_qa1_test.go:43`).
  - A toolchain line in `go.mod` (`go.mod:3`), taking go1.26.9 through `dependency-upgrade`, and `effort` on `poplar-go-reviewer`. Check whether the nightly `govulncheck` warnings still fire.
  - Slim the 920-line STATUS to `pass-core`'s 60 lines.
  - Once the gate is green locally, run the adapter's end-to-end check in a fresh worktree.
  Placement: now.

## Milestones

In the order they run. A milestone's spec sweeps its items at design.

1. pass 2c
2. pass 2b
3. pass 3

### pass 2c

- [ ] **#74** Help overlay's registry-derived key list wants a "context-restricted" annotation `#feature` `#poplar` `#ui` *(2026-08-20, pass 2 consolidation)* *(swept 2026-11-30)*
  Task 9's original help-overlay wireframe carried a "(at a surface root)" qualifier on `q`'s row, naming that quit only fires there; task 9 dropped the qualifier rather than inventing a one-off annotation mechanism, ruling that any general per-binding annotation (a row-level note distinct from the key/description pair `ScreenEntry.Keys`/`FooterPriority` already carry) routes to consolidation. This entry is that routing target: whoever designs it should cover every binding whose legality depends on more than `SwitchState` alone (quit's stack-empty gate, undo's open-window gate, help's toggle-vs-open split), not just `q`, so the mechanism does not need a second pass once a third case appears. `internal/ui/help.go`'s `helpKeyRowSegs`/`helpGlobalDesc` are the render-side seam an annotation column would extend.
  Placement: milestone pass 2c.

### pass 2b

- [ ] **#27** First-run Fastmail token flow, config errors you can act on, and ST-5 re-auth `#feature` `#poplar` `#config` `#v1` *(2026-05-02, extended 2026-05-03 / 2026-05-10)* *(swept 2026-11-30)*
  Requirements ST-1, ST-3 and ST-5 (`requirements.md:247-290`), assigned to pass 2b. The `config.toml` and `[[account]]` framing came from the archived client.
  Placement: milestone pass 2b.

### pass 3

- [ ] **#21** Build RD-3's raw-source mode in the reader `#feature` `#poplar` `#v2` *(2026-04-28)* *(swept 2026-11-30)*
  RD-3 (a MUST, `requirements.md:390-395`) cycles markdown, plain text and raw. The raw view shows the unparsed RFC822 source: headers, MIME structure and body.
  Placement: milestone pass 3.
- [ ] **#77** Bubble Tea refactor pass `#improvement` `#poplar` `#ui` `#initiative:poplar-refounding` *(2026-10-14, from the retired roadmap)* *(swept 2026-11-30)*
  Bring the UI to `elm-conventions` as infra sweep 2 left it: one top-level model, with components as plain structs that have imperative methods (`elm-conventions` `SKILL.md:36-72`; line 34 routes poplar's migration here). Its order against 2c's tasks 4 to 6 is decided during poplar development.
  - Convert the six nested `tea.Model` types beside `App`: `Confirm` (`confirm.go:44-199`), `HelpScreen` (`help.go:118-362`), and the four placeholders (`placeholder.go:160-375`).
  - Amend ADR-0011:17-19. Its `Screen` embeds `tea.Model` (`registry.go:20-23`) and registers into a package-level registry at init, against Rule 1's "no package-level mutable variables."
  - Re-home two rules from the deleted workstation doc `claude/.claude/docs/bubbletea-conventions.md` (removed in dotfiles 7d5bdd0; poplar's own copy went in 041eb329):
    - **JoinHorizontal padding** (§2, lines 161-169). `lipgloss.JoinHorizontal` right-pads every line to its block's widest line, so a ragged child is the child's bug. The generic half now lives in `elm-conventions` Rule 6. The pass records the lipgloss fact beside poplar's size contract.
    - **Icon width** (§8, lines 464-475, ADR-0084 on branch `legacy`). Nerd Font SPUA glyphs are undercounted, so `JoinHorizontal` is barred on SPUA rows. The re-founding design language already forbids private-use glyphs and keeps each fallback at its glyph's width (`2026-07-27-poplar-design-language.md:409-413`). The pass confirms that sentence as the rule's home rather than porting `displayCells`.
  Placement: milestone pass 3.
- [ ] **#76** Placeholder pane composition is a per-screen-type special case, not a declared pane set `#improvement` `#poplar` `#ui` *(2026-08-20, pass 2 final fix round)* *(swept 2026-11-30)*
  `internal/ui/app.go`'s `isPlaceholderScreen` type-switches on the four surface placeholders to decide `FullRegion` (spec C3's ruling: F1/F8's ratified wireframes say a placeholder owns no sidebar and no split, so `ComputeLayout`'s generic sidebar/split allocation is simply wrong for them this pass). The durable fix pass 3 owes: a `ScreenEntry` declares which panes it actually wants (a pane set alongside its keymap and pointer bindings), and `ComputeLayout` or `Render` allocates only what a screen asked for, so a screen's composition is data the registry carries rather than a type list `App.View` special-cases. Pass 3's first real content screen (the mail list, wanting a sidebar) is the natural trigger.
  Placement: milestone pass 3.
- [ ] **#75** Outbox count bridge has no live poll while offline `#improvement` `#poplar` `#ui` *(2026-08-20, pass 2 final fix round)* *(swept 2026-11-30)*
  `cmd/poplar/tui.go`'s `initialOutboxMsg` (correctness M2's ruling) fixes the startup half: a queued outbox row a previous run left in the store reaches the initial `ui.OutboxCountMsg` before `program.Run`, so an ST-2 offline session's quit gate (F7) does not lie about what the store already holds at launch. The live half stays open: while `startEnginesRetrying`'s connection is still down, nothing polls the outbox count again, so a change to the queue during that window (nothing can actually enqueue one yet, since pass 2 ships no UI-driven mutation) would not reach the running model until `startEngines` finally starts and `bridgeOutboxCount` takes over. Latent until pass 3 gives triage actions a route to enqueue while offline; the fix is a poll on `runDispatchLoop`'s own cadence, or an explicit retry-loop bridge call, once that gap is live.
  Placement: milestone pass 3.
- [ ] **#67** R7 length-5 FTS5 prefix: unindexed and ~972ms, coverage question open `#bug` `#poplar` `#store` `#search` *(2026-08-19, pass 1c final review)* *(swept 2026-11-30)*
  A length-5 FTS5 prefix query hits no declared prefix index (`message_fts` declares `prefix='2 3 4'`) and measured ~972ms at the full envelope, 10-20x over budget on both drivers alike, so it is a schema property rather than a driver difference (driver benchmark section 13). QA-2's typing draw deliberately caps at prefix length 4, which keeps the gate green and leaves the miss unmeasured by the suite. Three ways out, pending the pass gate's ruling: widen the declaration to `prefix='2 3 4 5'` and pay the index size; bound prefix length in the UI's incremental search so a length-5 prefix never reaches FTS5 unqualified; or rule that the corpus's 5-character term cardinality is unrealistic and the measurement over-states real use. The benchmark also notes the length-4-versus-length-5 cliff is observed rather than explained, so any ruling wants one probe per prefix length first.
  Gate ruling (Geoff, 2026-08-19, pass 1c gate): deferred to real-corpus evidence. The synthetic corpus's non-narrowing term density inflates the measured number; re-measure when pass 3's real mail corpus exists before choosing among the three ways out. The declaration stays `prefix='2 3 4'` for now, and pass 3's search screen should keep the UI-bound option (incremental search capping unqualified prefix queries at length 4) on the table when it designs search-as-you-type.
  Placement: milestone pass 3.

## On touch

Items that wait for work on a named path or an event.

- [ ] **#64** `reportStartupFailure` prints raw shutdown/startup errors to stderr with no log line `#bug` `#poplar` *(2026-08-18, pass 1b round-3 re-review)* *(swept 2026-11-30)*
  `cmd/poplar/main.go`'s `reportStartupFailure` writes `err` (and a `uerr.Error`'s unwrapped cause) straight to `os.Stderr` via `fmt.Fprintln`, with no corresponding `slog`/`uerr` log write. A `reads.Close()` or `store.MarkCleanShutdown` failure on the shutdown path (`run`'s tail, `main.go:208-213`) reaches this function as a plain `errors.Join` value, never a `uerr.Error`, so it is user-visible on the terminal but leaves no trace in `~/.local/state/poplar/poplar.log`. Violates the log-every-visible-error rule. Fix needs an owner call on whether the shutdown-path errors get wrapped in `uerr.New` before reaching `reportStartupFailure`, or whether `reportStartupFailure` itself gains a log side effect for the non-`uerr.Error` case.
  Placement: on touch `cmd/poplar/main.go`.
- [ ] **#42** Ship native OAuth with a user-supplied (BYO) client ID when the Gmail backend lands `#feature` `#poplar` `#v1` `#config` *(2026-05-10)* *(swept 2026-11-30)*
  Gmail with OAuth returns as a horizon-2 backend behind the `Credentials` seam (`internal/backend/jmapsource/credentials.go:23-45`; vision `docs/specs/2026-07-27-poplar-vision.md:112,124`). There is no IMAP backend. The aerc pattern still fits: the user registers their own OAuth client, and poplar handles consent, refresh-token storage and proactive refresh.
  Placement: trigger horizon-2 Gmail backend begins.
- [ ] **#70** Terminal-background transparency escape hatch (`background: none` theme option) `#feature` `#poplar` `#ui` *(2026-08-19, pass 2 design research)* *(swept 2026-11-30)*
  Poplar paints its `bg` token by design (QA-7 determinism and the UX-7 contrast assertions need a known ground; crush does the same with no transparency option). The pane-background research found a real, moderately sized user ask on the other side: people running transparent/blurred terminals resent an opaque paint-over (OpenCode #11866 with 22 reactions plus follow-ons; similar Codex CLI, Windows Terminal, and Warp threads). The fix users converge on is an escape hatch, not transparent-by-default. v1 ships no user configurability (vision), so this waits; when the config surface can carry it, a single theme option that skips painting `bg`/`bgPanel` (contrast assertions then degrade by name) covers the ask. Evidence: docs/poplar/research/2026-08-19-tui-pane-background-research.md part 2.
  Placement: trigger post-v1 theme option.
- [ ] **#63** Flag-a-bad-render: user-submitted problem corpus for the rendering loop `#feature` `#poplar` *(2026-07-19)* *(swept 2026-11-30)*
  A keybinding in the reader to flag a message whose markdown render failed, saving the raw
  MIME locally into a known-problems corpus. That corpus feeds the same offline
  improve loop Phase 1 is spiking (ideals, rule derivation, regression grading), so the
  renderer improves from real failures over time. Contingent on the rendering bet landing
  viable; candidate for the Phase 2 knowable-horizon register so the architecture keeps a
  seam for it (local corpus store plus a raw-source capture path). Collection needs a small,
  secure, hosted endpoint (Geoff, 2026-07-19), and submission is strictly opt-in twice over:
  the feature is off by default, and each flagged message gets a show-exactly-what-leaves
  review before anything is sent, because flagged mail carries third parties' content, not
  just the flagger's. Poplar's likely user base is highly security conscious, so the
  explanation must be careful and concrete: what is captured, what is stripped (attachments
  and non-flagged headers by default), where it lands, retention. Local-only flagging must
  remain useful without ever opting in. Submission UX (Geoff, 2026-07-19): effortless,
  with a one-key submit (house style: modifier-free single key in the reader) plus an
  optional "what is wrong" note the user can skip with a keypress. The one-key path and
  the show-what-leaves review reconcile at opt-in time: the enrollment flow is where the
  careful explanation and consent live, and it lets the user choose the fast path (one-key
  sends immediately) or the review path (one key opens the preview, one more sends). Rule
  evolution depends on volume, so friction budget is near zero for enrolled users. The
  note stays strictly optional because the raw message plus its bad render is sufficient
  data on its own: the Phase 1 steering loop diagnoses defects from exactly that pair with
  no human notes, so an unannotated flag is a full-value submission, and a note is bonus
  signal, never the price of admission.
  Placement: trigger post-1.0.
- [ ] **#71** `App.handleKey`'s quit check gates only on `len(a.stack) == 0`, not `front.SwitchState` `#bug` `#poplar` `#ui` *(2026-08-20, pass 2 task 8 fix round 1)* *(swept 2026-11-30)*
  `internal/ui/app.go`'s quit branch (`if len(a.stack) == 0 { if key.Matches(msg, GrammarKeys.Quit) { ... } }`) fires on an empty stack regardless of `front.SwitchState`, the same gap F2 fixed for the undo consumption check (`u` now additionally requires `front.SwitchState == StateDigitsSwitch`). No currently registered root-level screen has a `StatePrintableEntry` or other non-`StateDigitsSwitch` root state, so the gap is latent; it becomes live once pass 2b's forms give a surface root a text-entry state, where `q` should type a literal `q` rather than quit. One-entry fix once such a screen exists: add the same `front.SwitchState == StateDigitsSwitch` conjunct.
  Placement: trigger first surface root with a non-digit root state.
- [ ] **#73** After the help popover lands, decide whether a position indicator is still needed `#improvement` `#poplar` `#ui` *(2026-08-20, pass 2 consolidation)* *(swept 2026-11-30)*
  Pass 2c adds hints that show only when help overflows (`internal/ui/help.go:142,198,206`), but no scroll position. If an indicator is still wanted, pick its shape against the design language's spacing and glyph tokens, not a hand-placed literal.
  Placement: trigger pass 2c task 4 lands.
- [ ] **#69** Checkpoint TRUNCATE policy: revisit the 50ms bound once real reader lifetimes exist `#improvement` `#poplar` `#store` *(2026-08-19, pass 1c final review)* *(swept 2026-11-30)*
  `checkpointBusyTimeoutMS` caps a TRUNCATE checkpoint's wait at 50ms so a queued interactive job never sits behind it. Pass 1c's corrected measurement shows both SQLite drivers block that full `busy_timeout` and return `busy=1` under a live reader holding a snapshot over a non-empty WAL (ADR-0001 revision 3's condition 4; the benchmark's original ncruces arm was vacuous against an empty WAL). So the bound binds in practice, not just in theory: every idle window that overlaps a live reader burns 50ms and leaves the WAL unshrunk. `checkpoint()` now logs that outcome (`store: checkpoint could not drain the write-ahead log`), which is visibility, not a policy. Two questions to answer once the UI passes create real reader lifetimes and the log shows how often this actually fires: whether 50ms is still the right bound, and whether a run of busy TRUNCATEs should escalate (a longer timeout at deep idle, a forced retry) rather than silently deferring to the next window. A sibling gap rides along: a PASSIVE checkpoint that stops short of the log's end (measured 627 of 784 frames copied) reports `busy=0`, so the new warn cannot fire for it and a persistently short PASSIVE stays invisible; whatever escalation shape #69 lands should give PASSIVE's shortfall the same visibility.
  Placement: trigger pass 3 list holds live read snapshots.
- [ ] **#68** 18-site `"sqlite3"` driver-name literal wants a `store.sqlDriverName` const `#cleanup` `#poplar` `#store` *(2026-08-19, pass 1c final review)* *(swept 2026-11-30)*
  The driver name is written as a bare `"sqlite3"` literal at 18 sites, 3 in production code and 15 in tests. Pass 1c's driver swap (modernc.org/sqlite to ncruces/go-sqlite3, ADR-0001 revision 3) kept the same registered name, so the swap touched none of them; the next one would touch all 18. An unexported `sqlDriverName` const in `internal/store` collapses that to one line, and the test sites reach it the same way they reach `dsn`. Cheap and mechanical; worth doing in whichever pass next edits `internal/store`'s connection code.
  Placement: on touch `internal/store/dsn.go`.
- [ ] **#41** CONTRIBUTING.md covering the toolchain, Vale, `make check`, `scripts/gate.sh` and the pull request shape `#improvement` `#docs` *(2026-05-07)* *(swept 2026-11-30)*
  There is still no CONTRIBUTING.md (`Makefile:68` holds the gate). The docs the old item cited predate the re-founding.
  Placement: trigger 1.0 prep / repo goes public.

## Unplaced

Filed and not yet placed. A full sweep places each one.

- [ ] **#79** Take the workstation-refinement gate and doc changes: accept `--fresh` in `scripts/gate.sh`, set `run: allow-serial-runners: true` in `.golangci.yml`, and drop the Go and terminal-check sentences in `CLAUDE.md` `#improvement` `#poplar` `#initiative:workstation-refinement` *(2026-11-11)*
  The workstation's `rules/go.md` now loads the Go and Bubble Tea skills when a `.go` file is in play, and `tui-visual-verify` has a one-screenshot spot check, so the `CLAUDE.md` sentences that carry both are redundant. Without `--fresh` the workstation's fresh gate call is refused here. Rides poplar's next pass. Refiled 2026-12-01 from an unpushed commit (d71cde3a) that predated the backlog's adoption.
  Placement: unplaced.

## Won't do

- **#6** Neovim companion plugin for poplar: the vision rules out external-editor integration and any non-terminal UI (`vision.md:107-108,113`) (Geoff, 2026-11-30)
- **#72** "The state-gate change-detector" (task 7 deferral, never designed): no record of what it meant survives, and `internal/ui/switchtable_test.go` already pins the state gating (Geoff, 2026-11-30)
- **#66** R5 body-read bytes/op: modernc copies ~2x what ncruces does for the same BLOB: modernc is no longer a dependency, so there is nothing to compare against (`internal/store/dsn.go:9`) (Geoff, 2026-11-30)
- **#50** Detoxify `ansix.spuaCellWidth` package global: `ansix` and its global are gone, and the design language bans private-use glyphs (`2026-07-27-poplar-design-language.md:411-412`); #77 covers general cleanup (Geoff, 2026-11-30)
- **#47** Consolidate Levenshtein implementations: no edit-distance code remains in the tree to consolidate (Geoff, 2026-11-30)
- **#28** CONDSTORE-aware IMAP ChangeTracker: no IMAP backend or change tracker exists, and generic IMAP is a v1 non-goal (`vision.md:112`); a later backend is designed behind the backend seam (ADR-0004) (Geoff, 2026-11-30)
