# Beads Agent Workflow: Supervisor, Workers, Refinement, Day and Night Work

A portable guide for setting up a multi-agent software workflow on top of **Beads** (`bd`), the
dependency-aware issue tracker for coding agents. It is distilled from a production setup that
has run daily for weeks with several machines, several concurrent agent sessions and unattended
overnight runs. The original project was a game; everything here is written for **any** software
project.

> **To the LLM applying this guide:** read it end to end once before changing anything. Then work
> through section 14 ("First-week rollout") in order, asking your user each decision marked
> **DECIDE** as a multiple-choice question with your recommendation first. Do not adopt Night Work
> (section 6) until Day Work (section 5) has run cleanly on at least a handful of items. Concepts are
> tool-neutral; lines marked **In Claude Code:** show how the original setup implemented them.

---

## Contents

0. Vocabulary at a glance
1. Core ideas
2. Backend: Dolt, start local, grow to a server
3. Roles and model choices
4. Refinement: turning ideas into buildable beads
5. Day Work: one lead, one bead at a time
6. Night Work: the unattended supervisor
7. The merge guard
8. Proof of work: what counts as evidence
9. Token economy: summary files and short reports
10. Pseudocode
11. Skills: templates and marketplace recommendations
12. Optional board: Bead Me Up, Scotty
13. Lessons learned, turned into rules
14. First-week rollout checklist
15. Appendix: templates (rules file, PRIME text, worker brief, reviewer brief, digest)

---

## 0. Vocabulary at a glance

| Term | Meaning |
|---|---|
| **Bead** | One issue in Beads (`<prefix>-<id>`, e.g. `acme-4f2`). The unit of work. |
| **Slice** | The code change that implements one bead. One branch, one worktree, one merge. |
| **Lead** | The top-level, interactive agent session working with the user during the day. |
| **Supervisor** | The top-level session running Night Work. It judges; it does not build. |
| **Worker** | A sub-agent with fresh context, briefed with one bead, working in its own worktree. Ends with the bead. |
| **Reviewer** | A fresh sub-agent that grades a finished slice from evidence, never from the worker's report. |
| **Refinement** | Turning an `idea` / `needs_user` bead into a decision record plus acceptance criteria, then `open`. |
| **Acceptance** | The bead's contract: what to build, the decisions in short, the tests, the evidence to show. |
| **Ready queue** | `bd ready`: `open` beads with no open blockers. |
| **Claim** | Atomically take a bead (`in_progress`, assignee = actor). Only top-level sessions claim. |
| **Actor** | Who holds the claim: `<host>/lead` by day, `<host>/night` by night. |
| **Gate** | A check a slice must pass before merging (G1 verify, G2 scan, G3 review, G4 evidence). |
| **Park** | Give up on a bead for now: `needs_user` + a one-line why + branch + evidence paths. |
| **Digest** | The morning report of a night: what landed, what parked, why, tokens used. |

---

## 1. Core ideas

### 1.1 Beads is the single source of truth for work
- Every piece of planned work is a bead. Plans, questions to the user, discovered bugs, follow-ups:
  all beads, never TODO lists in Markdown, never "remember to…" in chat.
- Beads stores issues with **dependencies** (`blocks`, `parent-child`, `discovered-from`, `related`),
  so `bd ready` can answer "what can be worked on right now?" without a human.
- Agents read Beads at session start (`bd prime` prints the workflow text plus stored memories)
  and write back to it as they work (notes, status, close reason).

### 1.2 Statuses carry the approval model
Beads ships standard statuses (`open`, `in_progress`, `blocked`, `deferred`, `closed`). Add custom
ones so status alone tells an agent whether it may act:

| Status | Meaning | May an agent build it? |
|---|---|---|
| `idea` | Recorded; nobody has planned it. Never in `bd ready`. | No |
| `needs_user` | Waiting on a human decision, approval or answer. | No |
| `open` | **Planned and approved.** Any agent may take and build it without asking. | **Yes** |
| `in_progress` | Claimed; assignee names the machine and role. | Only the holder |
| `blocked` | Has an open dependency. | No |
| `review` *(optional; the original used `playtest`)* | Built and verified; a human must look before it lands. Use it only for the narrow class of work a machine can't judge. | No (waits for human) |
| `deferred` / `closed` | Parked / done. | No |

The single most important rule: **`open` means approved**. Only a refinement in which the user
answered every question may set a bead to `open`. An agent that claims an `open` bead whose
acceptance is too thin (fewer than three lines and no plan link) sets it back to `needs_user` with
the question instead of guessing.

### 1.3 The acceptance is a contract
A worker builds from the acceptance **without** the conversation that produced it. So the
acceptance names: the files or modules, the concrete numbers, the decisions in short, the tests
to add (by name where possible) and the evidence to show (test names, screenshots, logs). The
reviewer later grades each acceptance bullet against evidence.

### 1.4 Small, rolling slices
- No bead bigger than one worker session (S or M). Split anything larger **before** claiming it.
- Big epics roll: the plan doc holds the whole route, but only the next 2–3 children exist as
  `open` beads at a time. When one merges, the lead files the next from the doc.
- Every bead ends with something visible or testable. A pure refactor ships alone, labelled.

### 1.5 Day and night
- **Day Work:** the user is present. A lead claims one bead, delegates the build to a worker,
  reviews and merges. Questions go to the user.
- **Night Work:** the user is away. One supervisor drains the ready queue with up to N parallel
  workers, grades each result through hard gates, merges passes, parks failures, and writes a
  digest. It never asks questions; anything needing a human is parked.
- Refinement is the bottleneck that feeds both. A night can only drain what the day refined.

---

## 2. Backend: Dolt, start local, grow to a server

### 2.1 Why Dolt rather than the local JSON/JSONL file
Beads can keep issues in a git-tracked JSONL file, or in **Dolt** (a MySQL-compatible SQL database
with git-style versioning). Recommend Dolt:

| Concern | JSONL in the repo | Dolt server |
|---|---|---|
| Two agents claim at once | Both edit the file; merge conflicts or a double claim | Atomic SQL update; the loser gets a clean "already claimed" |
| Several worktrees / machines | Each has its own copy until someone commits and pulls | One live database everyone reads and writes |
| History / audit | Git history of a file | Per-row history, diffs, branches, `dolt log` |
| Backup | Comes with the repo | `dolt push` to a remote; restore drills |
| Noise in code review | Tracker churn in every diff and merge | None; code history stays code |
| Unattended runs | Night commits mix tracker and code changes | Tracker writes are independent of git |

JSONL is still useful as an **import/export format** (bulk-loading an existing backlog, backups you
can read), not as the live store.

### 2.2 Phase A: a local Dolt server (start here)
One machine, one Dolt SQL server on `127.0.0.1`, Beads in server mode.

1. Install pinned releases of `bd` and `dolt` (download from the GitHub releases, check the
   SHA-256, never `curl | bash`). Keep the versions and hashes in a committed file
   (e.g. `tools/beads/versions.env`). bd vendors a specific Dolt library version: pin the
   external `dolt` binary to a release at or just after it.
2. Start a Dolt SQL server bound to localhost with a dedicated SQL user. Keep the password out of
   the repo (environment variable or a git-ignored `secrets/` dir).
3. In the repo: `bd init` in server mode against that server, with your issue prefix
   (check `bd init --help` for your version's flags; the original used
   `bd init --server --external … --prefix <prefix>`).
4. Add your custom statuses: `bd config set status.custom "idea:frozen,needs_user:frozen,review:wip"`
   (category `frozen` keeps them out of `bd ready`). Verify with `bd statuses` and a probe bead.
5. Override the default workflow text with your own `.beads/PRIME.md` (template in section 15.2),
   so `bd prime` prints **your** rules.
6. Hook `bd prime` into session start (**In Claude Code:** a `SessionStart` hook running
   `bd prime --hook-json`; `bd setup claude` writes it). If bd is unreachable, the hook prints
   "beads unavailable, tracking off" rather than failing.

### 2.3 Phase B: a central server (when a second machine or a night runner joins)
- Move the Dolt server to an **always-on** host. Every workspace on every machine talks to it.
  Reach it over a VPN or SSH tunnel; never expose the Dolt port to the internet.
- Bind the server so it starts without depending on the tunnel; filter the port with the host
  firewall instead.
- **Backups:** a nightly `dolt push` to a separate private backup repository using a deploy key
  scoped to that repo only; a weekly **restore drill** on another machine (clone, count issues,
  compare). An untested backup is not a backup.
- **Never on a shared server:** `bd migrate`, `bd init` in an initialised workspace,
  `bd dolt push/pull` from an agent. A newer bd migrating the shared schema locks every other
  client out. Pin bd and upgrade all clients together, deliberately.
- One database per project on the same server is fine (`--prefix` selects it).

### 2.4 When the server is unreachable
Stop tracking and tell the user. If told to keep working, the commit message (bead ID, test
counts, evidence paths) is the only record; never write tracker state into Markdown files. The
next session with the server up replays it as a note.

---

## 3. Roles and model choices

| Role | Model | Why |
|---|---|---|
| **Lead** (day, interactive) | **Opus** | Talks with the user, reviews slices, decides merge or send-back. |
| **Refiner** (runs the refinement skill) | **Opus** | Judgement-heavy: separating facts from decisions, reading code to see what exists, writing a contract a worker can build from cold. |
| **Supervisor** (night) | **Opus** (the original setup uses its top-tier model here; use the strongest you have) | Every merge / retry / park call is made here. Its token share is small next to the workers'. |
| **Worker** (general coding) | **Sonnet** | Most slices are well-specified; Sonnet is fast and cheap enough to run several in parallel. |
| **Worker** (high-risk areas) | **Opus** | Name your risky areas up front (network protocol, auth, data migrations, concurrency, shaders, public API). |
| **Retry worker** | One tier up from the first attempt (Sonnet → Opus) | A second Sonnet try at the same failure rarely differs. |
| **Reviewer (G3)** | **Opus**, fresh context | Independence matters more than speed. |
| **Red-team reader** | **Opus**, fresh context | A second, adversarial read for the high-risk areas only. |
| **Explore / search helper** | Sonnet or Haiku | Wide read-only sweeps whose conclusion is all you need. |

A low-resource machine can pin every worker and retry to one model (the original's weaker laptop
runs Sonnet only, one worker, no GPU-heavy beads).

**In Claude Code:** the Agent tool's `model` parameter picks the model per sub-agent; workers run in
the background (`run_in_background`) so the supervisor is re-invoked when each ends instead of
polling.

---

## 4. Refinement: turning ideas into buildable beads

Refinement turns an `idea` or `needs_user` bead into a **decision record** an agent can later build
without asking. It is not code and not a design walk-through in chat. Output goes to two places:
a section in a plan doc (the **why**) and the bead's acceptance (the **what**).

### 4.1 Steps
1. **Sync.** Pull the latest main (other sessions push in parallel).
2. **Gather.** `bd show <id>`, its parent epic, its dependencies. Open the plan doc it links
   (`--external-ref doc:<path>#<anchor>`). Read every recorded decision; **a recorded decision is
   settled: never re-ask it.** If a new choice contradicts one, say so in the question.
3. **Check the code.** Plans drift: grep for the nouns in the bead, read the module headers, note
   existing patterns the slice should copy. (The original once planned a feature that was already
   built.) For a bug, find the cause first: the refinement of a bug is cause + fix plan + tests.
4. **Separate facts from decisions.** Facts (function names, schema keys, the test list, which
   module to hook) the refiner decides and lists. Decisions (intent, scope, priority, taste, what
   "done" means) only the user can make.
5. **Ask the whole frontier at once,** as multiple-choice questions, 2–4 options each, the
   recommended option first and labelled "(Recommended)" with its why. Usually 3–5 questions. List
   the facts you assumed so the user can overrule them. "Take all recommendations" is a common,
   valid answer.
6. **Check nobody else refined it meanwhile.** Right before writing: pull again, check the plan doc
   has no uncommitted changes you didn't make, re-read `bd show <id>` and compare. If it changed,
   stop and show the user.
7. **Record in the plan doc:**
   ```markdown
   ## <slice code> <name>: refinement (user YYYY-MM-DD, final)
   What exists (checked YYYY-MM-DD): <facts that shaped the questions>.
   | # | Decision | Choice | Why | Revisit when |
   |---|---|---|---|---|
   | X-R1 | <title> | <chosen option, concrete numbers> | <one clause> | <trigger or —> |
   Taken as given (facts, not asked):
   - <each fact decided>
   ```
   Then fix every other place in the plan the answers change.
8. **Update the bead:** `--external-ref doc:<plan>#<anchor>`, `--acceptance` (3+ bullets: build
   what, decisions in short, tests, evidence), `--append-notes "<date> (user): refined, <answers>"`.
9. **Status:** every question answered → `open` (queued for any agent). A question left open →
   `needs_user`. "Park it" → `deferred`.
10. **Commit the plan doc** by explicit path on main and push.

### 4.2 Labels refinement sets
Labels steer pickers. Typical ones: `host:<name>` (must run there), `area:<x>`, `risk:high`
(Opus worker + red-team read), `needs:review` (human must look, see `review` status),
`daytime` (night may not take it: needs credentials, purchases, manual steps), `quiet-host`
(benchmarks: only on an idle machine), `migration` / `proto:bump` (only one in flight at a time).

---

## 5. Day Work: one lead, one bead at a time

### 5.1 Claim
- Pull main first, always.
- Pick from the queue with your machine's pull command
  (`bd ready --claim --actor <host>/lead --exclude-type epic --exclude-label host:<other> … --json`),
  or claim a named bead with a **guarded** update that fails if someone else got there first:
  `bd update <id> --if-status open --status in_progress --assignee <host>/lead`.
- **Only top-level sessions claim.** Workers receive the bead ID and the `bd show` text in their
  brief; they never run `bd ready --claim` or write to Beads.

### 5.2 Build (delegated to a worker)
- Worktree per bead (`.worktrees/<prefix>-<id>`) on branch `<prefix>-<id>-<slug>` from current main.
  If the worktree already exists, another session holds it: stop and tell the user.
- The worker gets the brief (section 15.3): worktree, branch, bead text, project rules, the
  verify command, "commit with explicit paths, no push, no merge", and a **report of at most
  150 words**.
- The worker **merges main into its branch before its final verify**, so the one who wrote the
  change resolves the conflict.
- No plan proposal in chat for an `open` bead: it is already approved.

### 5.3 Verify per slice (targeted, not the full suite)
- A per-slice verify script runs format, lint, type-check, then a **contract set** (always-blocking
  unit tests and guard tests) plus the tests **selected from the diff**, cut to a time budget,
  and prints one fixed summary block (exact counts, the deferred list in a file).
- The full suite runs once per night on main and its pass is what a release is cut from (a
  `green-<sha>` tag). Running the full suite for every slice costs more than it catches once
  several sessions run in parallel.
- Every new or changed test must pass alone.

### 5.4 Lead review, then merge
The lead re-runs the verify (never trusts the worker's numbers), reads the diff against the
acceptance, looks at the evidence (screenshots, logs), optionally gets a second reader (an API
diff review), and only then merges (section 7.2). Then: `bd update <id> --append-notes "merged <sha>"`,
`bd close <id>`, file the epic's next slice if fewer than 2–3 are open, remove worktree and branch.

### 5.5 Discovered work
- Fixed inside this slice: create it `in_progress`, assigned to yourself, close it with the slice.
- Otherwise: create it `needs_user`, never `open`.
- Always `--deps discovered-from:<id>`.
- **Search before every `bd create`** (title words, the failing test name, the module), across
  `idea`, `needs_user`, `open`, `in_progress`, and check git log for a fix already merged. A match
  gets a note ("seen again …"), not a duplicate.

### 5.6 Memories
- `bd remember "<fact>"` when an agent on **another machine** would act differently without it.
- The agent harness's own memory for how this user likes to be asked or told.
- The rules file (`AGENTS.md` / `CLAUDE.md`) for rules.
- **Never the same fact in two places.**

---

## 6. Night Work: the unattended supervisor

One supervisor session drains the refined queue while nobody is there to answer questions. Its
job is **judgement, not building**: pick, dispatch, grade, merge or park, and keep a record the
user can read over coffee.

### 6.1 Shape (decisions that held up)
- **One supervisor session**, no cron, no heavyweight orchestration framework. Native agent
  sub-agents do the work.
- **Straight to main:** each slice that passes the gates is merged, pushed by sha and closed at
  once, so dependents and other machines see it immediately.
- **What waits for the human:** only the narrow class a machine can't judge (the original: music
  and long audio). Everything else that passes lands; anything off gets filed as a bug later.
- **No dollar cap:** run until the queue is empty, the user says stop, or a safety stop fires.
  The digest reports tokens.
- **No stop hour:** a clock rule fired at the wrong time more often than it helped.
- **Hard guards, not model judgement:** a pre-push hook keyed to the verified sha and a coarse
  deny hook, both armed only while the night's state file exists (section 7).

### 6.2 State
- Beads (claims, notes, labels) plus a git-ignored `.night/state.json`: night date, actor, max
  workers, worker-model override, per-bead phase (`claimed → dispatched → reported → g1 → g2 → g3
  → merged | parked | review`), worktree, branch, retries, process group IDs, token counts.
- Record every phase change through one command (`night phase <id> <phase> [k=v…]`), never only in
  the supervisor's head. After a crash or context compaction, the session-start hook prints the
  state, and the supervisor resumes each non-terminal bead from its phase. Never re-claim a bead it
  already holds; never re-dispatch one whose branch already has the worker's commit.
- **Leases:** if your Beads version has claim leases with a short fixed TTL, run a heartbeat loop
  (e.g. every 120 s) for the whole night, and make `bd reclaim` a user-only command.

### 6.3 Pick
A script, not the model, applies the pick rules and prints why each ready bead was dropped:
- epics; `daytime`, `quiet-host`, other hosts' labels;
- acceptance under 3 lines (not refined enough to build without asking);
- a second bead of a serialised kind while one is in flight (`migration`, `proto:bump`);
- anything claimed by another actor or already in this night;
- on a weak machine: resource-heavy beads.

Claim the top one through the same script (it claims, creates the worktree and branch with the
correct name, records `claimed`). Hand-built branch names go wrong. At most N workers in flight
(3 default; fewer while a resource-heavy bead runs).

### 6.4 Dispatch
One background worker per bead, fresh context, the model from section 3. Brief as in 15.3.
Record `dispatched`.

### 6.5 Grade, when a worker reports
Grade from evidence the supervisor produces, **never from the worker's report**: a worker can't
grade itself.

- **G1, verify on current main.** In the worktree: merge current main into the slice (a conflict
  the worker didn't see means a retry), then run the per-slice verify with the test sets named in
  the acceptance's "Tests:" line (not the sets the worker chose). Output to `.night/<id>-g1.txt`;
  read the summary block only. Every red blocks.
- **G2, the deterministic scan** (a script, no model). Exit 2 = **hard park**: the diff touches a
  path a night slice may never change (CI config, release scripts, the night's own guards, secrets,
  lockfiles, migrations without the label…). Exit 1 = **flags** the reviewer must answer by name:
  deleted test functions, fewer asserts, new skip/pending markers or platform guards in tests,
  large generated-file hunks without the generator script, new third-party files without a licence
  entry, strings that look like keys, edits to shared test helpers, a protocol/schema version bump
  without its label.
- **G4, the evidence check.** If the acceptance has an "Evidence:"/"Shots:" line and the worker left
  no evidence file, park. Look at each screenshot once and store its path. Optionally run an
  automated claim checker (a vision model asked "does this image show X?").
- **G3, the review.** A fresh Opus reviewer gets the diff, the acceptance, the test function names,
  G1's counts and G2's flags, **never the worker's report**. It rates each acceptance bullet
  **met / partial / unmet**. "Met" must cite a test function or an evidence file; code reading
  alone is "partial". It answers every flag. High-risk beads also get a separate red-team read.
  The block (`bullet: rating: evidence`) goes to `.night/<id>-g3.txt`.

**Pass** = G1 green, G2 not 2, every bullet met (partials only where the bullet is design-level and
a test covers its behaviour), every flag soundly answered.

### 6.6 Retry once, then park
- First failure: a fresh worker one model tier up, briefed with the failing bullet and the evidence,
  told to **write a test that fails before its fix**.
- Second failure: **park**: `needs_user` + "night <date>: parked; <why>; branch <b> @ <sha>;
  evidence .night/<id>-*.txt". Remove the worktree; keep the branch for the user.

### 6.7 Merge
Check local main equals origin/main (never merge past another session's unpushed work), then run
the merge script (section 7.3). Landed: note `merged <sha>` + the G3 block in 2–3 lines, label
`night:<date>`, close, remove worktree and branch. `review`-class beads go to `review` instead.

### 6.8 Stop conditions
After every verdict run a check script. Stop on: queue empty (nothing passes Pick), user says stop,
3 parks in a row, 2 workers in a row ending with no commit (the usage-limit signature), Beads or
origin unreachable twice, low disk, a shared resource lock held too long. A **stall** (phase older
than 60 min and the worktree untouched as long) is a warning: look at that worker, resume or park.

On stop: dispatch nothing new, let in-flight workers finish and grade them, kill stuck jobs only by
the process-group IDs recorded in the state file.

### 6.9 Queue done: the full run
When the queue is empty and no safety stop fired: run the **whole** test suite once at origin/main
in a temporary worktree (sharded), rerun each red shard once, then either tag and push
`green-<sha>` (the only other push the night may do) or file one `needs_user` bug per red test
(after the duplicate search). Releases are cut only from a green tag, never from HEAD.

### 6.10 Never unattended
No push but the verified sha (and the green tag). No release. No `bd reclaim` / force-unclaim. No
setting a bead `open`; no filing the next epic slice (note it for the morning). No downloads of
third-party assets or dependencies. No system settings. No extra worker past the limit. No killing
processes by name. No other session's bead. **No revert:** file a bug. If a hook denies something,
the hook is right: record it in the digest rather than working around it.

### 6.11 Digest and off
Write `.night/<date>-<HHMM>.md`: the full run's result first, parked beads with their evidence,
then per bead: sha, verdict, partials, evidence paths, the first G3 lines; worktrees left; the
token tally; every auto-answered permission prompt. Then switch the night off: stop the heartbeat
by its recorded process group, remove the state file, restore normal git hooks so daytime sessions
aren't armed. Final message: the digest path, `bd list --label night:<date>`, one line per parked
bead.

### 6.12 Stall guards (an unattended agent stuck on a prompt for 11 hours)
- **Permission-request hook:** while the night is armed, answer the harness's permission dialogs
  by policy: allow only when every path a file-changing command touches resolves inside the night's
  worktrees or `.night/`; deny anything unresolvable. Log each answer.
- **Terminal watchdog** (when the night runs in tmux): a prompt with the same text on two
  heartbeats in a row gets the policy's answer as a keypress. Never kills anything.
- **No-progress check:** the stall warning in 6.8.
- **`rm` needs a literal path** (`rm -f .night/x/*`, never `rm -f $D/*`): enforced by the deny hook
  day and night; an empty variable must never become `rm /*`.

### 6.13 Two machines
A second machine can run its own half of the night (its own actor `<host2>/night`, its own limits,
its own merges, the first machine's stop flag). Serialised kinds (protocol bumps) need a renumber
step at merge when both machines bumped to the same number: the one already on origin keeps it.

---

## 7. The merge guard

The guard exists because **a model alone shouldn't be the last line of defence at 4 a.m.**

### 7.1 Principles
- **main never carries a broken merge.** Verify the *merged tree*, not just the branch.
- **Only a slice that already contains current main merges.** Otherwise merge main into the slice
  in its worktree, re-verify there, and come back.
- **One merge at a time,** push between them.
- **Push your own commit by sha** (`git push origin <sha>:main`), never a bare `git push origin main`:
  other sessions commit in the same checkout, and a bare push sends their unverified work too.
- **Never force-push, never rebase** (`git pull --no-rebase`), so slices stay intact for bisect.
- **A merged tree that fails is undone, not fixed on main:** `git reset --merge <pre>`, fix on the
  slice branch, start again.
- **Pre-existing reds:** a selected test that fails on the merge and *also* on the pre-merge commit
  is reported with its bug ID and does not block. Contract-set reds and the slice's own tests
  always block.

### 7.2 Day merge (the lead, by hand or by script)
1. Look: `git status`, `git log origin/main..HEAD` (another lead's unpushed merge would ride along).
   Never stage files you didn't create; never `git add -A`.
2. Optional second reader: an API diff review of the branch; confirmed findings go back to the slice.
3. Pull; note `pre=$(git rev-parse HEAD)` as the undo point.
4. Check `git merge-base --is-ancestor main <branch>`; merge `--no-ff`.
5. Resolve conflicts keeping both sides' intent.
6. Run the per-slice verify in `--merged` mode (contract set + both sides' selection + baseline
   rerun of non-contract reds at `pre`).
7. Red → undo to `pre`, fix on the slice.
8. Pull again; check `git log --first-parent origin/main..<mine>` lists only your merge; push by sha.
9. Note + close the bead; roll the next slice; remove worktree and branch (`git branch -d`; if it
   refuses, look, don't `-D`).

### 7.3 Night merge: script + hooks
- `merge.sh <id> <branch> --select <sets>` does steps 3–8 as a script and prints one summary block
  with exit codes (0 landed, 1 verify/merge failed and main reset, 3 main/origin out of step or push
  rejected, 5 slice lacks current main).
- It records `verified_sha` in the state file, then pushes.
- **Pre-push hook** (git `core.hooksPath` pointed at the night's hooks while armed): refuses any
  push whose sha is not the recorded verified sha (or the full run's green tag with a green summary
  file). Chains to the project's normal hooks.
- **Agent pre-tool deny hook:** while armed, denies every `git push` typed by the agent (only the
  merge script may push), edits to the guards themselves, `rm` with non-literal paths, killing
  processes by name, and the never-unattended list.
- A daytime lead merging during a night lands through the same script; never leave an unpushed
  merge on local main during a night (night workers merge local main into their branches and would
  carry it out unverified).

---

## 8. Proof of work: what counts as evidence

The supervisor (and the day lead) **requires proof before merge**. A worker's claim is a pointer to
evidence, never evidence itself.

| Counts as proof | Does not |
|---|---|
| A test function name that the supervisor's own verify run shows passing | "All tests pass" in the worker's report |
| The verify summary block the supervisor produced on the merged tree, with exact counts | A count the worker typed |
| A screenshot / log / recording file at a path, looked at once by the grader | "It looks right" |
| A test that failed before the fix and passes after (required on retries) | A fix with no test |
| A G3 rating of "met" citing a test or evidence file | "Met" from reading the code (that is "partial") |
| A bead note: `merged <sha>; <G3 block>` | A closed bead with no note |

Report exact counts, never "all green". A skipped step gets its reason on its own line.

---

## 9. Token economy: summary files and short reports

Context is the scarcest resource in a long run: compaction mid-night with workers in flight is the
main way a night goes wrong. Habits that cut tokens and keep the supervisor sane:

1. **Every long output goes to a file.** `cmd > .night/<id>-<step>.txt 2>&1`. Scripts end their
   output with a fixed marker (`===== SUMMARY =====`) and the reader reads only that block
   (`sed -n '/===== /,$p' file`).
2. **Workers report at most 150 words:** commit sha, files changed, the verify summary block, token
   count. Nothing else. Details go into the commit message and files.
3. **Reviewers read diffs; the supervisor does not.** Never paste a diff or a full test log into
   the supervisor's context.
4. **Look at each screenshot once,** store its path, refer to the path from then on.
5. **Scripts decide, the model judges.** Pick rules, gate scans, merge steps, stop checks are
   scripts with exit codes and one-line reasons. The model reads exit codes and summary lines.
6. **Wait through notifications.** Background tasks re-invoke the supervisor when they end. No
   foreground sleep, no poll loops, no waiting on a process by name.
7. **Fresh context per bead.** Workers end with their bead; they don't accumulate history.
8. **Wide searches go to a cheap read-only helper** that returns the conclusion, not the file dumps.
9. **Keep rules in one place** and point to them ("read X rule 6") instead of restating them in every
   brief and skill.
10. The digest reports tokens per bead, so expensive bead shapes become visible.

---

## 10. Pseudocode

Language-neutral. `sh(...)` runs a command and returns `(exit, summary_block)`; `agent(...)` starts
a sub-agent in the background and the caller is re-invoked when it reports.

### 10.1 Claim (day)
```
function claim(bead_id = null):
    sh("git pull --no-rebase origin main")
    if bead_id:
        ok = sh("bd update {bead_id} --if-status open --status in_progress --assignee {HOST}/lead")
        if not ok: return "taken by another session"
    else:
        bead_id = sh("bd ready --claim --actor {HOST}/lead --exclude-type epic {HOST_EXCLUDES} --json").first.id
        if none: return "nothing ready"
    bead = bd_show(bead_id)
    if lines(bead.acceptance) < 3 and not bead.external_ref:
        sh("bd update {bead_id} --status needs_user --append-notes 'acceptance too thin: <question>'")
        return "sent back"
    if exists(worktree_path(bead_id)): stop("another session holds it")
    sh("git worktree add {worktree_path(bead_id)} -b {PREFIX}-{bead_id}-{slug(bead.title)} main")
    return bead
```

### 10.2 Refine
```
function refine(bead_id):
    sync()
    bead, epic, deps = bd_show(bead_id), parent(bead_id), deps(bead_id)
    plan = read(bead.external_ref.path) if bead.external_ref else null
    settled = recorded_decisions(plan)
    exists = check_code(nouns(bead))               # a few greps; wide sweeps to a helper
    if bead.type == bug: cause = debug(bead)       # cause first, then fix plan
    facts, decisions = split(open_points(bead, plan, exists), settled)
    show_user(exists, facts)                        # short, "not asked because these are facts"
    answers = ask_multiple_choice(decisions, recommended_first = true, per_call = 4)
    sync(); if changed(bead_id) or dirty(plan.path): stop("someone else refined it; ask user")
    write_refinement_section(plan or new_plan(bead), answers, facts, exists)
    sh("bd update {bead_id} --external-ref doc:{plan}#{anchor} --acceptance '{acc}' --append-notes '{date} (user): refined, ...'")
    status = all_answered(answers) ? "open" : "needs_user"
    sh("bd update {bead_id} --status {status}")
    commit_paths([plan.path], "{bead_id}: refine ..."); push_by_sha()
```

### 10.3 Worker (runs inside the sub-agent)
```
function worker(brief):
    cd(brief.worktree)
    read(project_rules); read(brief.bead_text)
    write_failing_test_first_if(brief.retry)
    implement(brief.bead_text.acceptance)
    sh("git pull --no-rebase origin main")          # bring main in; resolve own conflicts
    result = sh("tools/slice_verify {brief.select_sets} > {brief.out} 2>&1")
    if result.red: fix and repeat (bounded)
    capture_evidence(brief.evidence_dir)            # screenshots/logs named in acceptance
    sh("git add <explicit paths>; git commit -m '{id}: ...'")   # never push, never merge, never bd writes
    return report(max_words = 150, sha, files, summary_block(brief.out), tokens)
```

### 10.4 Grade (supervisor)
```
function grade(id):
    if no_new_commit(branch(id)): phase(id, "no-commit"); return retry_or_park(id, "no commit")
    phase(id, "reported")
    # G1
    if not sh("git -C {wt} merge --no-ff main").ok: return retry_or_park(id, "conflict with main")
    g1 = sh("tools/slice_verify --select {acceptance_tests(id)} > .night/{id}-g1.txt")
    phase(id, "g1"); if g1.red: return retry_or_park(id, g1.summary)
    # G4 (before G2 so the scan can read its result)
    if acceptance_wants_evidence(id) and empty(evidence_dir(id)): return park(id, "no evidence")
    # G2
    g2 = sh("tools/gate_scan main {branch(id)} --bead {id} > .night/{id}-g2.txt")
    phase(id, "g2"); if g2.exit == 2: return park(id, g2.park_lines)
    # G3
    review = agent(model = OPUS, fresh = true,
                   input = [diff(main, branch(id)), acceptance(id), test_names(id), g1.counts, g2.flags])
                   # never the worker's report
    if risk_high(id): redteam = agent(model = OPUS, fresh = true, input = same)
    save(".night/{id}-g3.txt", review.block)
    phase(id, "g3", partials = review.partials, evidence = review.evidence)
    if all_met(review) and flags_answered(review, g2.flags): return merge(id)
    return retry_or_park(id, review.unmet)

function retry_or_park(id, why):
    if retries(id) == 0:
        phase(id, "retry", retry = 1)
        dispatch(id, model = tier_up(model_of(id)), extra = [why, "write a test that fails before the fix"])
    else: park(id, why)

function park(id, why):
    sh("bd update {id} --status needs_user --append-notes 'night {date}: parked; {why}; branch {b} @ {sha}; evidence .night/{id}-*.txt'")
    phase(id, "parked"); remove_worktree(id)          # branch stays
```

### 10.5 Merge script (merge.sh)
```
function merge(id, branch, select):
    fetch(); if rev(main) != rev(origin/main): exit 3
    pull_no_rebase(); pre = rev(HEAD)
    if not is_ancestor(main, branch): exit 5
    merge_no_ff(branch, message = "Merge branch '{branch}': ...")
    v = slice_verify(merged = true, select = select, baseline = pre)
    if v.blocking_red: reset_merge(pre); exit 1
    state.verified_sha = rev(HEAD)
    if not push("{rev(HEAD)}:main"): reset_merge(pre); exit 3     # pre-push hook checks verified_sha
    note_and_close(id, rev(HEAD)); remove_worktree(id); delete_branch(id)
    exit 0
```

### 10.6 Night loop (supervisor)
```
function night():
    sync(); state = load_or_create(".night/state.json"); arm_hooks(); start_heartbeat_loop()
    for id in state.nonterminal(): resume(id)       # from its recorded phase
    loop:
        if stop_requested() or check().stop: break
        while in_flight() < MAX_WORKERS:
            pick = sh("night pick --why")
            if pick.exit == 4: break loop             # queue empty
            if pick.exit == 3: break                  # max in flight
            id = pick.top; sh("night claim {id} {slug}")
            dispatch(id, model = model_for(id))      # background
        wait_for_notification()                       # worker / verify / review / merge ended
        on worker_report(id): grade(id)
        on merge_done(id, code): handle(code)        # 0 close, 1 retry_or_park, 3 rerun later, 5 back to G1
    finish_in_flight(); if not safety_stop: full_run()   # green tag or bugs
    digest(); night_off()                            # stop heartbeat, remove state, restore hooks
```

### 10.7 Heartbeat and stall check
```
every 120 s while state exists:
    for id in state.in_flight(): sh("bd heartbeat {id} --actor {HOST}/night")
    watchdog_answer_stuck_prompts(policy)
function check():
    stops = []
    if parks_in_a_row >= 3: stops += "3 parks"
    if no_commit_in_a_row >= 2: stops += "usage limit?"
    if disk_free < LIMIT: stops += "disk"
    for id in in_flight(): if age(phase(id)) > 60m and untouched(worktree(id), 60m): warn("STALL {id}")
    return stops
```

### 10.8 Gate scan (G2, deterministic)
```
function gate_scan(base, head, bead):
    files = diff_names(merge_base(base, head), head)
    for f in files: if matches(f, NEVER_AT_NIGHT): print("PARK {f}: {why}")
    for t in deleted_test_functions(): print("FLAG deleted test: {t}")
    if assert_count_down(): print("FLAG asserts down")
    if new_skips_or_guards_in_tests(): print("FLAG new skip")
    if generated_file_hunks_without_generator(): print("FLAG hand-edited generated file")
    if new_third_party_without_licence_entry(): print("FLAG licence")
    if looks_like_secret(added_lines()): print("FLAG secret")
    if version_bump() and not has_label(bead, "proto:bump"): print("FLAG unlabelled bump")
    exit 2 if any PARK else 1 if any FLAG else 0
```

### 10.9 Duplicate-safe create
```
function file_bug(title, keywords, from_id):
    for s in [idea, needs_user, open, in_progress]:
        m = sh("bd search '{keywords}' --status {s}")
        if m: sh("bd update {m.id} --append-notes '{date} ({actor}): seen again ...'"); return m.id
    if sh("git log --oneline -S'{symbol}' origin/main"): return "already fixed"
    return sh("bd create '{title}' -s needs_user --deps discovered-from:{from_id}")
```

---

## 11. Skills: templates and marketplace recommendations

### 11.1 Which skills the original uses
**No Beads-specific marketplace skills were used.** The four workflow skills are the project's own
and are reproduced here as generic templates. The marketplace plugins that support the workflow:

| Plugin (marketplace) | Used for | Recommendation |
|---|---|---|
| **superpowers** (`claude-plugins-official`) | `brainstorming` (before new features), `writing-plans`, `subagent-driven-development`, `dispatching-parallel-agents`, `using-git-worktrees`, `test-driven-development`, `systematic-debugging` (bug refinements: cause first), `verification-before-completion` (evidence before claims), `requesting-code-review` / `receiving-code-review`, `finishing-a-development-branch` | **Install.** It is the closest off-the-shelf match to this workflow's discipline. Let the project skills below override it where they differ (e.g. no plan proposal in chat for an `open` bead). |
| **skill-creator** (`claude-plugins-official`) | Writing and testing the project skills, tuning their trigger descriptions | **Install** while you build your own versions of the skills below. |
| A domain plugin (the original had a game-engine one) | Domain patterns | Look for one that matches your stack; not required. |

Non-Claude harnesses: put the skill texts in your tool's equivalent (Cursor rules, Codex
`AGENTS.md` sections, prompt files) and reference them from the rules file.

### 11.2 Project skill templates (write these yourself, adapted)
Each is a Markdown file with a name, a **trigger description** (the phrases that should fire it,
"even if the user doesn't say the word"), and an ordered list of steps that **point to** the rules
rather than restating them.

**`bd-refine`**: *Use when the user says "refine <id>", "plan <id>", "what does <id> still need", or
asks to make a needs_user/idea item buildable.* Steps = section 4.1. Output: plan-doc refinement
table + bead acceptance + status.

**`slice-verify`**: *Use at the end of every slice before committing, and right after a merge
(merged-tree mode).* Runs the per-slice verify script, adds the judgement the script can't make
(which extra test sets, screenshots), prints the fixed report block with exact counts. Never the
full suite.

**`lead-merge`**: *Use when the user says "merge <id>", "land it", or when a slice passes the lead's
review.* Steps = section 7.2, then the rolling-wave step, then a fixed report:
```
merged <id> <slice> as <sha> (pushed | NOT pushed: <why>)
conflicts: <files or none>
tests on merged tree: <set>: <passed>/<total>
bead: <id> closed (merged <sha>)
next slice: <id> <title> (<open|needs_user>) | none: <why>
worktree + branch removed | <what is left and why>
```

**`night-work`**: *Use when the user says "night work", "work through the queue while I'm away",
"drain the ready queue", or a session resumes where `.night/state.json` exists.* Steps = section 6.
Keep it an order of moves; the design rationale lives in a plan doc.

### 11.3 Hooks worth having (In Claude Code: `.claude/settings.json`)
| Event | Hook | Purpose |
|---|---|---|
| SessionStart | `bd prime --hook-json` (fallback message if bd missing) | Load workflow + memories |
| SessionStart (compact/resume) | print `.night/state.json` if present | Resume a night after compaction |
| SessionStart | setup drift check | One line per missing tool/version |
| UserPromptSubmit | session-title hook | Rename session to `<host>:<id> <title>` when a prompt takes/refines/reviews a bead; peek the queue on "take the next bead" |
| PreToolUse (Bash, Edit/Write) | deny hook | Literal-path `rm`; while a night is armed: no agent push, no guard edits |
| PermissionRequest | night policy | Answer prompts by policy while armed; log each |

---

## 12. Optional board: Bead Me Up, Scotty

**Bead Me Up, Scotty** (`github.com/brendan-appstart/bead-me-up-scotty`) is a small web Kanban board
that reads a Beads Dolt database. Not required (the terminal has `bd ready`, `bd list`, `bd graph`),
but pleasant for a human who wants to see the queue at a glance.

If you're curious:
- Pin a commit (the original runs v0.4.0) and check the tarball's SHA-256.
- Custom statuses need a small patch to the board's status schema and column list so they show as
  lanes (the original's order: Idea, Needs user, Ready, In Progress, Blocked, Review, Backlog, Done)
  and are accepted by its update API. Keep the patch as a committed `.patch` file applied with
  `git apply --check` first.
- It serves one database per instance; a second project needs a second instance on its own port.
- It has no login. Bind it to localhost and put a TLS proxy in front (the original uses Caddy with a
  private, name-constrained CA), and restrict who can reach the port with the firewall/VPN.

---

## 13. Lessons learned, turned into rules

| What happened | Rule it produced |
|---|---|
| Two sessions on two machines filed the same bug three times in one week. | **Search before every create**, across all live statuses and the git log; a match gets a note. |
| A bare `git push origin main` sent another lead's unverified merge to origin. | **Push your own sha** (`git push origin <sha>:main`); check `origin/main..<mine>` lists only yours. |
| A night's unpushed day merge rode out inside a night worker's push, unverified. | **Never leave an unpushed merge on local main during a night;** day merges go through the night's merge script. |
| A hand-typed branch name doubled its prefix on the trial night. | **Scripts create worktrees and branches;** the model never spells them. |
| Context compaction mid-night lost track of in-flight workers. | **State in a file + Beads, phases recorded by command;** long outputs to files; summary blocks only; a resume hook. |
| A worker sat 11 hours on a permission prompt; the heartbeat kept its claim alive. | **Stall guards:** permission policy hook, terminal watchdog, no-progress warning; **`rm` only with literal paths**. |
| Another session refined the same bead while this one waited on the user's answers; its edits were swept into this commit. | **Re-read the bead and check the plan doc for others' uncommitted edits right before writing.** |
| A plan asked for a feature that already existed. | **Refinement reads the code first;** "What exists (checked <date>)" opens every refinement. |
| A clock-based stop hour fired two minutes after a late start. | **No stop hour;** stop on queue empty, user stop or safety signals. |
| Workers' "all tests pass" didn't match reality. | **Grade only from evidence the grader produced;** reviewers never see the worker's report. |
| Two parallel ~50-minute full suites per slice cost more than they caught. | **Targeted per-slice verify + one nightly full run;** release only from a green tag. |
| Worktrees filled the disk. | **The supervisor removes its own worktrees at landing or parking;** disk is a stop condition. |
| Two branches bumped the same protocol version number. | **One bump-labelled bead in flight per machine;** at merge, origin's number wins and the other renumbers. |
| Killing a process by name killed another session's job (and the waiting shell). | **Track processes by PID/process group;** kill only what you started. |
| A test run reset the user's own app settings. | **Isolate per-user data dirs in automated runs** (e.g. a temp `XDG_DATA_HOME`). |
| A reviewer rated bullets "met" from reading code. | **"Met" must cite a test or evidence file;** code reading alone is "partial". |
| Questions in chat text got skimmed or half-answered. | **Every decision question is multiple choice, recommended option first.** |

---

## 14. First-week rollout checklist

**Day 1: tracker**
1. **DECIDE** issue prefix, custom statuses (does the project need a `review` gate, and for what
   narrow class?), labels (areas, risk, hosts).
2. Install pinned `bd` + `dolt`; local Dolt server; `bd init` in server mode; set `status.custom`;
   verify with a probe bead.
3. Write `.beads/PRIME.md` (15.2) and the rules-file section (15.1). Hook `bd prime` into session start.
4. Import the existing backlog as JSONL (give each line an `id`, or a re-import duplicates it), all
   as `idea` or `needs_user`. Nothing starts `open`.

**Day 2–3: refinement + day work**
5. Write the `bd-refine` skill. Refine 3–5 small beads with the user to `open`.
6. Write the per-slice verify script with a fixed summary block and exact counts (contract set +
   diff-selected tests). **This is the prerequisite for everything after.**
7. Write `slice-verify` and `lead-merge` skills. Run Day Work on the refined beads: claim → worker
   (Sonnet) → lead review (Opus) → merge → close → roll.

**Day 4–5: guards**
8. Pre-tool deny hook (literal `rm`, no name-based kill). Duplicate-safe create habit.
9. Backups: `dolt push` to a private backup repo + a restore drill.

**Week 2: night**
10. **DECIDE** max workers, risky areas (Opus workers), the never-at-night path list for G2, what
    waits for a human.
11. Build the night scripts: state + phase command, pick, claim, gate scan, merge, check, digest,
    heartbeat, pre-push hook, arm/disarm. Each with exit codes and a summary block. Test them with
    fake inputs.
12. Write the `night-work` skill. **Trial night on 3 safe beads** with the user nearby; read the
    digest together; fix what it shows.
13. Add the full run + green tag once nights are routine.
14. Optional: Bead Me Up, Scotty; a second machine; Phase B central server.

**Pitfalls for first-time Beads users**
- `bd ready` only shows `open` beads without open blockers: if the queue is empty, check for
  forgotten `blocks` dependencies and beads stuck in `needs_user`.
- `bd import` keys on `id`; JSONL lines without one import again as duplicates.
- Use `--status deferred` to park, not a defer date that later wakes the bead up as `open`.
- `bd close` may refuse when the assignee is a different actor: pass that `--actor`.
- Pass the actor on every claim (`--actor <host>/<role>`); otherwise the assignee is the shared
  git user name and you can't tell machines apart.
- Never let an agent run schema migrations or `bd init` against a shared server.
- Keep secrets (DB password) in environment variables or a git-ignored dir, never on a command line.

---

## 15. Appendix: templates

### 15.1 Rules-file section (`AGENTS.md` / `CLAUDE.md`)
```markdown
## Work tracking (Beads)
- Backlog lives in Beads (`bd`, prefix `<p>`); workflow text in `.beads/PRIME.md` (printed at session start).
- An `open` bead is an approved plan: build it on `<p>-<id>-<slug>` in a worktree, run the per-slice
  verify, commit `<p>-<id>: …`. The lead reviews (verify re-run, diff vs acceptance, evidence) and merges.
- Per slice: `tools/slice_verify [--select <sets>]` (contract set + diff selection). Never the full suite;
  the nightly full run tags `green-<sha>`; releases come only from a green tag.
- Sync: `git pull --no-rebase origin main` before any work and before every push. Never rebase, never force.
- Push your own commit by sha: `git push origin <sha>:main`.
- Workers: fresh sub-agent per bead, report ≤150 words, long output to files, never `bd` writes, never push.
- Questions to the user: multiple choice, recommended option first.
- Processes: track by PID/process group; `rm` only with literal paths; isolate user data dirs in automated runs.
- Models: Opus lead/refiner/supervisor/reviewer; Sonnet workers (Opus for <risky areas>).
```

### 15.2 `.beads/PRIME.md` skeleton
```markdown
# <Project>: Beads workflow
Tracker: `bd` (database `<p>`), Dolt server at <where>. This text replaces bd's default workflow.

## Statuses
<table from section 1.2>
An `open` bead carries a plan path or an acceptance of 3+ lines. Claimed one without it: back to
`needs_user` with the question.

## Rules
1. Session start: this text is `bd prime` output; read it and the memories below.
2. Claim with the pull command for your host (table below) or the guarded update.
3. Only a top-level session claims. Workers get the bead text in their brief.
4. Build in a worktree on `<p>-<id>-<slug>`; existing worktree = someone holds it: stop.
5. Finish: lead review → merge → `--append-notes "merged <sha>"` → close. `review`-class beads wait.
6. Discovered work: search first; fixed now → in_progress + close with slice; else needs_user;
   always `--deps discovered-from:<id>`; never leave a bead you created `open`.
7. Memories: `bd remember` only for facts another machine needs.
8. Server unreachable: stop tracking, tell the user; commit message is the record.
9. Never: migrations, `bd init` on the shared server, setting `open` outside refinement, `bd reclaim`.
10. Night actor: `<host>/night`.

## Per-host pull table
| hostname | label | pull command |
|---|---|---|
| <host> | host:<host> | `bd ready --claim --actor <host>/lead --exclude-type epic --exclude-label host:<other> --json` |

## Labels
<list>
```

### 15.3 Worker brief
```
You are a worker for bead <id>. Work only in <worktree> on branch <branch>.
Bead (from bd show; do not run bd yourself):
<bead text with acceptance>
Rules: read <rules file> and the slice-verify skill. Tests to run: <sets from the acceptance's Tests: line>.
<If retry: The previous attempt failed: <bullet + evidence>. First write a test that fails before your fix.>
Before your final verify: git pull --no-rebase origin main (resolve conflicts yourself).
Write long outputs to files; save evidence (<what>) to <evidence dir>.
Commit with explicit paths, subject "<id>: …". Do not push, do not merge, do not write to Beads.
Report in at most 150 words: commit sha, files changed, the verify summary block, your token count.
```

### 15.4 Reviewer brief (G3)
```
You are an independent reviewer. You have NOT seen the worker's report and must not ask for it.
Inputs: the diff (git diff main...<branch>), the acceptance, the test function names, the verify counts, the scan flags.
For each acceptance bullet output: `<bullet>: met|partial|unmet: <evidence>`.
"met" must cite a test function or an evidence file path. Code reading alone is "partial".
Answer every scan flag by name with a one-line judgement.
Return only that block (≤ 25 lines).
```

### 15.5 Digest skeleton
```markdown
# Night <date> (<host>), started <HH:MM>
## Full run
green-<sha> tagged | bugs filed: <ids> | not run: <why>
## Parked
- <id> <title>: <why>; branch <b> @ <sha>; evidence .night/<id>-*.txt
## Landed
- <id> <title>: merged <sha>; partials: <none|bullets>; evidence: <paths>
  G3: <first 3 lines>
## Worktrees left
## Stalls (auto-answered prompts)
## Tokens
supervisor ~<n>; workers <sum>; per bead: …
```
