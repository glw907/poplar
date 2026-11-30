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

## Milestones

In the order they run. A milestone's spec sweeps its items at design.

## On touch

Items that wait for work on a named path or an event.

## Unplaced

Filed and not yet placed. A full sweep places each one.

- [ ] **#64** `reportStartupFailure` prints raw shutdown/startup errors to stderr with no log line `#bug` `#poplar` *(2026-08-18, pass 1b round-3 re-review)*
  `cmd/poplar/main.go`'s `reportStartupFailure` writes `err` (and a `uerr.Error`'s unwrapped cause) straight to `os.Stderr` via `fmt.Fprintln`, with no corresponding `slog`/`uerr` log write. A `reads.Close()` or `store.MarkCleanShutdown` failure on the shutdown path (`run`'s tail, `main.go:208-213`) reaches this function as a plain `errors.Join` value, never a `uerr.Error`, so it is user-visible on the terminal but leaves no trace in `~/.local/state/poplar/poplar.log`. Violates the log-every-visible-error rule. Fix needs an owner call on whether the shutdown-path errors get wrapped in `uerr.New` before reaching `reportStartupFailure`, or whether `reportStartupFailure` itself gains a log side effect for the non-`uerr.Error` case.
  Placement: unplaced.
- [ ] **#42** Native OAuth for Gmail / Outlook IMAP (BYO client ID) `#feature` `#poplar` `#v1` `#config` *(2026-05-10)* — **bundle with #27 first-run wizard**
  Today `internal/mailimap/auth.go` resolves the XOAUTH2 access token from `password-cmd` once at Connect and never refreshes — Gmail/Outlook tokens expire on ~1h timers, so any long-lived session hits `AUTHENTICATIONFAILED` mid-IDLE with no recovery path. The fix isn't "re-invoke password-cmd on auth failure"; the better UX is **native OAuth with BYO client ID**. Mainstream clients (Thunderbird, K-9) ship maintainer-verified OAuth clients, but Google's restricted-scope verification (Gmail IMAP qualifies) requires an annual third-party CASA audit that's not feasible for solo OSS. **aerc's pattern fits poplar**: user registers their own OAuth client in Google Cloud / Azure Portal (one-time, 5–10 min), pastes client ID + secret into config, then poplar handles the browser consent flow, refresh-token storage (encrypted at rest or via `go-keyring`), and proactive refresh before access-token expiry. `password-cmd` stays as the path for self-hosted IMAP, Fastmail JMAP (API token, no OAuth), and users who prefer their own secret manager. Bundles with #27 because the first-run wizard is the natural surface for the OAuth flow ("Sign in with Google" button) and because the wizard's mental model breaks if Gmail/Outlook setup means "go write a helper script." Touches `internal/mailauth/` (OAuth client + refresh loop), `internal/mailimap/auth.go` (cmd/idle goroutines re-resolve on `mail.ErrAuth`), `internal/config/` (`[[account.oauth]]` block with client_id / client_secret / token-store path), `internal/cache/` (refresh token storage + encryption), the wizard flow itself, and the OAuth-setup docs the user follows for BYO registration.
  Placement: unplaced.
- [ ] **#27** First-run setup wizard (v1) `#feature` `#poplar` `#config` `#v1` *(2026-05-02, extended 2026-05-03 / 2026-05-10)* — **scheduled: Pass 14 (must land before v0.9.0 freeze in Pass 16)**
  Interactive in-TUI flow for new users to configure their first account. Builds on the config infrastructure landed across Pass 8.5 / 9-series: pick provider from a list, prompt for email, prompt for password (or detect a secret manager and offer to use it), test the connection, write the `[[account]]` block into `config.toml`. The Pass 8.5 self-documenting TOML and template are the substrate; the wizard makes onboarding smooth without leaving the terminal.
  **Extension (2026-05-03):** the wizard handles the *missing* config case, but the *malformed/incomplete* case also needs work before beta. Today the validator emits terse messages like `account 0: name is required` with no pointer to which file/line is wrong or how to fix it. Wizard-adjacent scope: when `config.toml` exists but fails to decode or validate, surface a helpful error that names the offending field, shows the resolved config path, and (where possible) suggests the fix or offers to re-run the wizard for the broken account. Lands in Pass 14 alongside the wizard so the entire first-launch UX — missing, malformed, valid — is coherent before the v0.9.0 freeze.
  **Extension (2026-05-10):** Pass 14 ships the wizard against the auth paths available at that point — Fastmail JMAP (API token), self-hosted IMAP (host/port/password), and `password-cmd` for users who already have a secret-manager helper. **Pass 14.1 immediately follows with native OAuth for Gmail / Outlook IMAP (#42, BYO client ID).** Pass 14's provider picker is designed to accommodate native OAuth without re-shaping the wizard — provider rows for Gmail/Outlook are present from day one and route to a "Sign in with Google" flow once 14.1 wires it. Splitting the work avoids stapling OAuth client registration, refresh-token storage, and the consent flow onto an already-chunky wizard pass.
  Placement: unplaced.
- [ ] **#70** Terminal-background transparency escape hatch (`background: none` theme option) `#feature` `#poplar` `#ui` *(2026-08-19, pass 2 design research)*
  Poplar paints its `bg` token by design (QA-7 determinism and the UX-7 contrast assertions need a known ground; crush does the same with no transparency option). The pane-background research found a real, moderately sized user ask on the other side: people running transparent/blurred terminals resent an opaque paint-over (OpenCode #11866 with 22 reactions plus follow-ons; similar Codex CLI, Windows Terminal, and Warp threads). The fix users converge on is an escape hatch, not transparent-by-default. v1 ships no user configurability (vision), so this waits; when the config surface can carry it, a single theme option that skips painting `bg`/`bgPanel` (contrast assertions then degrade by name) covers the ask. Evidence: docs/poplar/research/2026-08-19-tui-pane-background-research.md part 2.
  Placement: unplaced.
- [ ] **#63** Flag-a-bad-render: user-submitted problem corpus for the rendering loop `#feature` `#poplar` *(2026-07-19)*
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
  Placement: unplaced.
- [ ] **#21** View raw message content `#feature` `#poplar` `#v2` *(2026-04-28)* — **scheduled: Pass 1.2 (post-v1)**
  Toggle in viewer to show the unparsed RFC822 source — headers, MIME structure, raw HTML/text body — instead of the rendered block view. Diagnostic / power-user feature; useful for debugging filter pipeline regressions and inspecting what the server actually sent. Post-1.0.
  Placement: unplaced.
- [ ] **#6** Neovim companion plugin for poplar `#poplar` `#v2` *(2026-04-10)* — **scheduled: Pass 1.1 (post-v1)**
  Email browsing within neovim (folder list, message list, viewer as buffers), telescope pickers, compose integration, poplar command passthrough. Requires IPC/RPC interface in poplar. Design when core client is stable.
  Placement: unplaced.
- [ ] **#78** Gate and toolchain repairs `#improvement` `#poplar` `#initiative:poplar-refounding` *(2026-10-14, from the retired roadmap)*
  Deferred by Geoff's triage of PR #1 (2026-10-11), each for a poplar session:
  - ~~The four darwin `internal/uerr` log tests expect the XDG state path where macOS resolves `Library/Application Support`; `master` is red until fixed.~~ Resolved 2026-10-17: `stateLogPath` (`internal/uerr/log.go`) follows the XDG layout on every OS, as ADR-0013 documents, instead of `xdg.StateFile`.
  - The local `perf` legs fail: `TestQA2Interaction` on its 51-109ms admission ceiling, and `TestQA1Startup` on the tmpfs user quota. One needs a looser or disk-aware ceiling, the other a corpus copy that fits the quota.
  - Take go1.26.9 (three `net/http` advisories in the nightly `govulncheck`) through `dependency-upgrade`, and add `effort` to `poplar-go-reviewer`.
  - Slim the 918-line STATUS to `pass-core`'s 60 lines.
  - Once the gate is green locally, run the adapter's end-to-end check in a fresh worktree.
  Placement: unplaced.
- [ ] **#77** Bubble Tea refactor pass `#improvement` `#poplar` `#ui` `#initiative:poplar-refounding` *(2026-10-14, from the retired roadmap)*
  Bring the UI to `elm-conventions` as infra sweep 2 left it: one top-level model, with components as plain structs that have imperative methods (`elm-conventions` `SKILL.md:36-72`; line 34 routes poplar's migration here). Its order against 2c's tasks 4 to 6 is decided during poplar development.
  - Convert the six nested `tea.Model` types beside `App`: `Confirm` (`confirm.go:44-199`), `HelpScreen` (`help.go:118-362`), and the four placeholders (`placeholder.go:160-375`).
  - Amend ADR-0011:17-19. Its `Screen` embeds `tea.Model` (`registry.go:20-23`) and registers into a package-level registry at init, against Rule 1's "no package-level mutable variables."
  - Re-home two rules from the deleted workstation doc `claude/.claude/docs/bubbletea-conventions.md` (removed in dotfiles 7d5bdd0; poplar's own copy went in 041eb329):
    - **JoinHorizontal padding** (§2, lines 161-169). `lipgloss.JoinHorizontal` right-pads every line to its block's widest line, so a ragged child is the child's bug. The generic half now lives in `elm-conventions` Rule 6. The pass records the lipgloss fact beside poplar's size contract.
    - **Icon width** (§8, lines 464-475, ADR-0084 on branch `legacy`). Nerd Font SPUA glyphs are undercounted, so `JoinHorizontal` is barred on SPUA rows. The re-founding design language already forbids private-use glyphs and keeps each fallback at its glyph's width (`2026-07-27-poplar-design-language.md:409-413`). The pass confirms that sentence as the rule's home rather than porting `displayCells`.
  Placement: unplaced.
- [ ] **#76** Placeholder pane composition is a per-screen-type special case, not a declared pane set `#improvement` `#poplar` `#ui` *(2026-08-20, pass 2 final fix round)*
  `internal/ui/app.go`'s `isPlaceholderScreen` type-switches on the four surface placeholders to decide `FullRegion` (spec C3's ruling: F1/F8's ratified wireframes say a placeholder owns no sidebar and no split, so `ComputeLayout`'s generic sidebar/split allocation is simply wrong for them this pass). The durable fix pass 3 owes: a `ScreenEntry` declares which panes it actually wants (a pane set alongside its keymap and pointer bindings), and `ComputeLayout` or `Render` allocates only what a screen asked for, so a screen's composition is data the registry carries rather than a type list `App.View` special-cases. Pass 3's first real content screen (the mail list, wanting a sidebar) is the natural trigger.
  Placement: unplaced.
- [ ] **#75** Outbox count bridge has no live poll while offline `#improvement` `#poplar` `#ui` *(2026-08-20, pass 2 final fix round)*
  `cmd/poplar/tui.go`'s `initialOutboxMsg` (correctness M2's ruling) fixes the startup half: a queued outbox row a previous run left in the store reaches the initial `ui.OutboxCountMsg` before `program.Run`, so an ST-2 offline session's quit gate (F7) does not lie about what the store already holds at launch. The live half stays open: while `startEnginesRetrying`'s connection is still down, nothing polls the outbox count again, so a change to the queue during that window (nothing can actually enqueue one yet, since pass 2 ships no UI-driven mutation) would not reach the running model until `startEngines` finally starts and `bridgeOutboxCount` takes over. Latent until pass 3 gives triage actions a route to enqueue while offline; the fix is a poll on `runDispatchLoop`'s own cadence, or an explicit retry-loop bridge call, once that gap is live.
  Placement: unplaced.
- [ ] **#71** `App.handleKey`'s quit check gates only on `len(a.stack) == 0`, not `front.SwitchState` `#bug` `#poplar` `#ui` *(2026-08-20, pass 2 task 8 fix round 1)*
  `internal/ui/app.go`'s quit branch (`if len(a.stack) == 0 { if key.Matches(msg, GrammarKeys.Quit) { ... } }`) fires on an empty stack regardless of `front.SwitchState`, the same gap F2 fixed for the undo consumption check (`u` now additionally requires `front.SwitchState == StateDigitsSwitch`). No currently registered root-level screen has a `StatePrintableEntry` or other non-`StateDigitsSwitch` root state, so the gap is latent; it becomes live once pass 2b's forms give a surface root a text-entry state, where `q` should type a literal `q` rather than quit. One-entry fix once such a screen exists: add the same `front.SwitchState == StateDigitsSwitch` conjunct.
  Placement: unplaced.
- [ ] **#74** Help overlay's registry-derived key list wants a "context-restricted" annotation `#feature` `#poplar` `#ui` *(2026-08-20, pass 2 consolidation)*
  Task 9's original help-overlay wireframe carried a "(at a surface root)" qualifier on `q`'s row, naming that quit only fires there; task 9 dropped the qualifier rather than inventing a one-off annotation mechanism, ruling that any general per-binding annotation (a row-level note distinct from the key/description pair `ScreenEntry.Keys`/`FooterPriority` already carry) routes to consolidation. This entry is that routing target: whoever designs it should cover every binding whose legality depends on more than `SwitchState` alone (quit's stack-empty gate, undo's open-window gate, help's toggle-vs-open split), not just `q`, so the mechanism does not need a second pass once a third case appears. `internal/ui/help.go`'s `helpKeyRowSegs`/`helpGlobalDesc` are the render-side seam an annotation column would extend.
  Placement: unplaced.
- [ ] **#73** HelpScreen's scrollable body has no scroll-position affordance `#improvement` `#poplar` `#ui` *(2026-08-20, pass 2 consolidation)*
  `internal/ui/help.go`'s `HelpScreen` scrolls its body via j/k, Space/b, Home/End, and a coalesced wheel gesture (`clampScroll`, `viewportHeight`), but renders no indicator of scroll position or that more content exists past the visible viewport. Task 9 ledgered this as "the scroll affordance" (F10) and deferred it without a design; whoever picks it up should decide the affordance's shape (a scrollbar column, a "more below" marker, a percentage in the footer) against the design language's spacing and glyph tokens, not a hand-placed literal.
  Placement: unplaced.
- [ ] **#72** "The state-gate change-detector" (task 7 deferral, never designed) `#improvement` `#poplar` `#ui` *(2026-08-20, pass 2 consolidation)*
  Task 7's review ledgered a deferred item named only "the state-gate change-detector," carried unelaborated through task 9's deferred list and into this consolidation pass; no surviving task-7 document describes what mechanism the name refers to. Whoever picks this up should start from the task 7 diff (`internal/ui/statusline.go`, `footer.go`, `registry.go`) and the task-7 review transcript, if still reachable, to reconstruct intent before designing anything; if intent cannot be reconstructed, this entry should close as moot rather than accrete a guessed design.
  Placement: unplaced.
- [ ] **#69** Checkpoint TRUNCATE policy: revisit the 50ms bound once real reader lifetimes exist `#improvement` `#poplar` `#store` *(2026-08-19, pass 1c final review)*
  `checkpointBusyTimeoutMS` caps a TRUNCATE checkpoint's wait at 50ms so a queued interactive job never sits behind it. Pass 1c's corrected measurement shows both SQLite drivers block that full `busy_timeout` and return `busy=1` under a live reader holding a snapshot over a non-empty WAL (ADR-0001 revision 3's condition 4; the benchmark's original ncruces arm was vacuous against an empty WAL). So the bound binds in practice, not just in theory: every idle window that overlaps a live reader burns 50ms and leaves the WAL unshrunk. `checkpoint()` now logs that outcome (`store: checkpoint could not drain the write-ahead log`), which is visibility, not a policy. Two questions to answer once the UI passes create real reader lifetimes and the log shows how often this actually fires: whether 50ms is still the right bound, and whether a run of busy TRUNCATEs should escalate (a longer timeout at deep idle, a forced retry) rather than silently deferring to the next window. A sibling gap rides along: a PASSIVE checkpoint that stops short of the log's end (measured 627 of 784 frames copied) reports `busy=0`, so the new warn cannot fire for it and a persistently short PASSIVE stays invisible; whatever escalation shape #69 lands should give PASSIVE's shortfall the same visibility.
  Placement: unplaced.
- [ ] **#68** 18-site `"sqlite3"` driver-name literal wants a `store.sqlDriverName` const `#cleanup` `#poplar` `#store` *(2026-08-19, pass 1c final review)*
  The driver name is written as a bare `"sqlite3"` literal at 18 sites, 3 in production code and 15 in tests. Pass 1c's driver swap (modernc.org/sqlite to ncruces/go-sqlite3, ADR-0001 revision 3) kept the same registered name, so the swap touched none of them; the next one would touch all 18. An unexported `sqlDriverName` const in `internal/store` collapses that to one line, and the test sites reach it the same way they reach `dsn`. Cheap and mechanical; worth doing in whichever pass next edits `internal/store`'s connection code.
  Placement: unplaced.
- [ ] **#67** R7 length-5 FTS5 prefix: unindexed and ~972ms, coverage question open `#bug` `#poplar` `#store` `#search` *(2026-08-19, pass 1c final review)*
  A length-5 FTS5 prefix query hits no declared prefix index (`message_fts` declares `prefix='2 3 4'`) and measured ~972ms at the full envelope, 10-20x over budget on both drivers alike, so it is a schema property rather than a driver difference (driver benchmark section 13). QA-2's typing draw deliberately caps at prefix length 4, which keeps the gate green and leaves the miss unmeasured by the suite. Three ways out, pending the pass gate's ruling: widen the declaration to `prefix='2 3 4 5'` and pay the index size; bound prefix length in the UI's incremental search so a length-5 prefix never reaches FTS5 unqualified; or rule that the corpus's 5-character term cardinality is unrealistic and the measurement over-states real use. The benchmark also notes the length-4-versus-length-5 cliff is observed rather than explained, so any ruling wants one probe per prefix length first.
  Gate ruling (Geoff, 2026-08-19, pass 1c gate): deferred to real-corpus evidence. The synthetic corpus's non-narrowing term density inflates the measured number; re-measure when pass 3's real mail corpus exists before choosing among the three ways out. The declaration stays `prefix='2 3 4'` for now, and pass 3's search screen should keep the UI-bound option (incremental search capping unqualified prefix queries at length 4) on the table when it designs search-as-you-type.
  Placement: unplaced.
- [ ] **#66** R5 body-read bytes/op: modernc copies ~2x what ncruces does for the same BLOB `#improvement` `#poplar` `#store` *(2026-08-19, pass 1c final review)*
  The driver benchmark's R5 body read measured modernc at ~29.9KB/op against ncruces at ~15.3KB/op for the same several-KB BLOB, with allocs/op close (18-19 versus 17). The artifact set does not explain the gap. It may be a genuine copy-count difference in the two drivers' `database/sql` BLOB-scanning paths, or an artifact of how each allocates for a `[]byte` `Rows.Scan` destination. It favors the driver poplar ships and it gates nothing (audit 4.5 does not name R5, and both drivers clear R10's budget), so this is a targeted look at the driver-boundary copy path if R5 ever becomes gating, not a defect to chase now.
  Placement: unplaced.
- [ ] **#60** `connectBackendCmd` uses `context.Background()` — quit during connect orphans the dial goroutine until timeout `#improvement` `#poplar` `#async` *(2026-05-17)*
  `App.Init` dispatches `connectBackendCmd(context.Background(), ...)`. If the user quits before connect completes the goroutine runs to dial-timeout (~30s) before exiting. Benign for single-user daily-driver use; no data loss. Fix: hoist a cancel func onto App and call it in the quit path. Revisit if real complaints surface.
  Placement: unplaced.
- [ ] **#50** Detoxify `ansix.spuaCellWidth` package global `#improvement` `#poplar` `#ansix` *(2026-05-11)*
  `internal/ansix/ansix.go:23` carries a mutable package-level `spuaCellWidth`, set by `SetSPUACellWidth` from `cmd/poplar/root.go` after the terminal probe and read by every `ansix.Width`/`Truncate` call. Works in production (set once at startup, never again), but makes the width-measurement substrate untestable across icon modes in a single `go test` run — order-dependent and racy whenever a future test wants to exercise both Simple and Fancy in the same process. Principled fix: make ansix value-bearing (`type Measurer struct { spuaCellWidth int }`, methods `Width` / `Truncate` / `TruncateEllipsis`) and thread a `*ansix.Measurer` from `cmd/poplar` into `internal/ui` alongside the `uicore.IconSet` it's already paired with. Touches every `ansix.Width(...)` / `ansix.Truncate(...)` callsite, but the change is mechanical. Pre-beta is when this is cheap.
  Placement: unplaced.
- [ ] **#47** Consolidate Levenshtein implementations `#improvement` `#poplar` *(2026-05-10)*
  Two two-row-DP Levenshtein implementations coexist: `internal/config/accounts.go::levenshtein` (provider-name typo hints) and `internal/catkin/spellcheck.go::editDistance` (SymSpell candidate verification, with a maxDist short-circuit). Pass 16b's modernization sweep modernized both in place but left the duplication. Right shape is a shared helper — likely `internal/strdist/` or fold it into a more general text-utility package. Decide the package boundary first (catkin is markdown-editor scoped, config is provider preset; neither imports the other); pre-beta is when this is cheap.
  Placement: unplaced.
- [ ] **#41** Add CONTRIBUTING.md with Vale install line and `make check` workflow `#improvement` `#docs` *(2026-05-07)* — **scheduled: v1.0 prep**
  Repo doesn't have a CONTRIBUTING.md yet. Doc-voice initiative (ADR-0174) introduced Vale as a build dep; contributors need to know to install it. Scope is bigger than just Vale: dev setup, branch policy, PR shape, issue templates, the `make check` gate (fmt-check + vet + vale + test), and the `simplify` review pattern for AI-authored changes. Brainstorm separately when v1.0 prep starts. Spec: `docs/specs/2026-05-07-doc-voice-design.md`.
  Placement: unplaced.
- [ ] **#40** GitHub Actions workflow for make check (with Vale install) `#improvement` `#poplar` *(2026-05-07)* — **scheduled: v1.0 prep**
  Repo isn't public yet and has no `.github/workflows/`. When the repo goes public, stand up CI: install Go toolchain, install Vale (`go install github.com/errata-ai/vale@latest`), run `make check` (fmt-check + vet + vale + test). Keep VALE_PATHS in the Makefile authoritative so CI mirrors local. Deferred from the doc-voice initiative — Pass A (`docs/plans/2026-05-07-doc-voice-pass-a-gate.md`) and Pass B (`docs/plans/2026-05-07-doc-voice-pass-b-sweep.md`); the design spec called out the CI install step. ADR-0174.
  Placement: unplaced.
- [ ] **#31** `has_attachments` hint on messages — gate `loadAttachmentsCmd` `#improvement` `#poplar` *(2026-05-04, refreshed 2026-05-10)*
  Pass 8.7 batches `loadAttachmentsCmd` on every viewer open. `cache.Account.Attachments` does not cache zero-length results, so attachment-free messages incur a backend round-trip per open. Plan: a future schema bump (cache is at v11 today, so this would be v12+) adds `messages.has_attachments INTEGER NULL`. JMAP path is cheap — `Email/get` already returns `hasAttachment` per RFC 8621, syncer just adds one property. IMAP path needs a decision: (a) leave NULL on IMAP and keep unconditional fetch there, or (b) populate lazily on first `Attachments()` call. UI gates `loadAttachmentsCmd` when the column is `0`. Touches `internal/cache/schema.go`, `internal/mailjmap/sync.go`, `internal/cache/syncer.go`, `internal/mail/types.go` (MessageInfo wire field), `internal/ui/account/`. ADR-0138 noted the deferral.
  Placement: unplaced.
- [ ] **#28** CONDSTORE-aware IMAP ChangeTracker `#improvement` `#poplar` *(2026-05-02)* — **scheduled: post-8.4c, after profiling**
  Current `internal/mailimap/changes.go` is scan-and-diff (`UID SEARCH ALL`, diff against prior maxuid encoded in the SyncToken). Modified UIDs are always nil, so flag-only changes round-trip through `Backend.FetchHeaders` for the affected set. Replace with `UID FETCH 1:* CHANGEDSINCE <modseq>` per RFC 7162, plus the CONDSTORE assertion at `finishConnect` (NOMODSEQ → fail Connect with a clear error). SyncToken is forward-compatible: bytes 0-3 reserved for uidvalidity, bytes 4-11 hold maxuid; add a third field (modseq) by re-laying the 12-byte token. Wire VANISHED detection so Removed UIDs aren't best-effort. ADR-0120.
  Placement: unplaced.

## Won't do

