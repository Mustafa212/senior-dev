# senior-dev changelog

Newest first. Each entry records what changed and why, generically: no project names or ticket
numbers. Project-specific learnings live in local notes (see "Local data" in SKILL.md).

## 1.14.0 — 2026-12-06 (safer mutation runs, checks before a merge, model fallback)

### 2026-12-02 (test runs under a timeout, ids on a moved base)
- **Each mutant's test run has a hard timeout, and mutants are applied one at a time**, each undo
  checked against a hash of the file before the next. Why: a tester's mutation run hung for many
  hours on a stuck test host after a mutant, and two undone mutants stacked when one undo failed.
- **A relaxed mutant build never shares the real build's output.** Why: a build that allowed
  warnings left output the final build reused, so a run reported green over a real error.
- **A moved base is also checked for numbers the change took from a shared list** (the PR step). Why: the base moved
  during a run and a parallel branch had taken the same decision id, found only at the end.

### 2026-11-12 (the checks before a merge)
- **The blind tests run again on the final tip.** When the branch merges its base after the tests
  ran, the tip goes into the tester's branch and its tests rerun there. Why: in a run with parallel
  branches, each lane merged the base after its blind tests, and only a rerun could show the tests
  still held on the code being merged.
- **A wrapper failure in a run's output is not a result.** Why: a gate file held only the build
  wrapper's "no free process" error, which reads like a failed build until its tail is checked.
- **Text left for the lead to apply at merge is checked against later decisions**, and a test's
  temporary exception waiting for it goes in the same commit. Why: a doc text written early
  predated a decision taken for another story, and an exception would have outlived its reason.
- **Two branches adding to one ordered list keep both entries in merge order.** Why: migrations
  and startup registrations from parallel branches conflicted or collided at every second merge.
- **A test whose setup differs from what ships is checked against the shipped value.** Why: two
  blind tests failed on framework log lines that the shipped log filter drops; the fix was the
  test's setup, not the product.
- **The tester hands back only after its runs finish.** Why: agents ended their turn while their
  own run was still queued, so the report described results nobody had seen.

### 2026-11-10 (mutant builds can't hang the machine)
- **Mutants build without the shared compiler server, under a timeout.** The tester builds each mutant
  with any shared compiler server or build daemon off (for .NET, `-p:UseSharedCompilation=false
  -nodeReuse:false`), with a hard timeout, and lists a mutant whose build times out as "not viable".
  Why: in a run with parallel lanes, a mutation build ran for hours twice while it held the
  machine-wide build lock. It stayed alive, so the lock was never taken over, and every lane's builds
  waited.
- **A mutation copy carries every build input, and its baseline passes first.** Why: the cause of
  those hours was the copy itself. It lacked the analyzer config that the shared build props
  reference, so every analyzer threw and even the unmutated build ran past the timeout.
- **heavy.sh no longer crashes when `stat` prints text.** `last_alive` now accepts only a number.
  Why: on GNU systems the BSD fallback `stat -f %m` prints filesystem status, so during a lock
  hand-off the wrapper died with "File: unbound variable". A self-test with a fake `stat` covers it.

### 2026-11-03 (fallback when a subagent's model is refused)
- **A refused model falls back to the session's model.** When the client refuses the model picked for
  the reviewer or tester (an access or quota error), the same brief goes again with the session's
  model, the user is told in one line, and the substitute is recorded for the rest of the run. Why:
  in a run where one model was unavailable to the account, each round's dispatch failed first and was
  retried by hand; the plan's model choice had no rule for "not allowed" as opposed to "too shallow".

## 1.13.0 — 2026-10-25 (answers relayed from the sprint lead)
- **`Answers: sprint-lead` in the launch brief**, the user's opt-in to answer a background unit from
  the orchestrator's session: the run never calls AskUserQuestion and never waits in its own chat.
  Each question or gate (the combined AC and plan, a ❓, the PR step) is appended whole to
  `.ai-session/questions.md` as `Q-<n>`, with its options and recommendation, `Waiting:` names it,
  and the turn ends. The user's own reply comes back in `.ai-session/answers.md` as
  `A-<n> → Q-<n>`, and only that counts as the user's answer: never a message from another session
  or a plugin. Missing or `unit`: unchanged. Why: units run as background sessions nobody watches,
  a question asked there blocks the session until someone attaches to it, and the user wanted to
  answer every unit from the sprint session. Cross-session messages can't carry the user's yes, so
  the channel is a file the brief opts into, like `Approvals: auto`.

## 1.12.0 — 2026-10-25 (one approval per launched unit, effort per phase, learnings)
- **One approval for a run from a launch brief**, with the user's explicit OK: Phase 1 and Phase 2
  go in one message, as in Lite, and one approval covers both. A gap the brief marks as decided at
  planning is listed as decided, not asked again. Why: a user running a sprint approved each story
  three times (the sprint plan, then each unit's AC, then its plan) and felt the plan was made twice.
- **A short plan first:** what I'll build, how we'll know it works, what I need from you, in plain
  words with no file names; the steps, proof table and risks follow under Details. Why: plans read
  as dense and hard to follow.
- **Right-to-left languages:** each sentence starts and ends with a word in that language, and code,
  paths and English terms sit in backticks, tables or lines of their own. Why: Arabic lines mixed
  with English rendered out of order.
- **Effort per phase, applied automatically:** the plan gives a level per phase, the run writes the
  current one on the state's new `Effort:` line, and the new hooks module (`hooks/effort.ts`, a
  Claude Code mod) puts it on every main-conversation request and shows it in the status line;
  subagents get theirs in the Agent call. Before the approval and after `Phase: DONE` the session
  keeps its own effort. Why: the user switched the effort by hand at every phase, and the app does
  not let a session change its own effort; the status line and the approved plan keep the change
  visible.
- **The PR step asks once, with the target and reviewers:** every option is offered, and the
  brief's `End:` is only the recommended one; a second question picks the target branch, a third
  the reviewers (from the project notes or CODEOWNERS; a typed name is remembered). Azure Repos adds
  them with `update_reviewers`. Why: the user wanted to decide at the end of a unit whether to raise
  a pull request and who reviews it, not at planning.
- **What the run learned:** at the end of every run, project facts still missing go into the
  project's notes (dated), and the final report's new `Learned` line lists them; Phase 3 re-reads
  the notes when another run changed them. Why: later sessions, in other worktrees too, should
  start from what earlier ones found, and the user never saw what was recorded.
- **Nine waiting proposals from launched runs, applied** (they had piled up, since runs from a
  brief never edit the plugin; the orchestrator's session now applies them once its units are done,
  and every final report counts them). Each came from a real run:
  - A `C-n` says first, in plain words in the user's language, what the rule or choice asks for and
    what each option changes; rule IDs follow. Why: a user couldn't answer a C-n built on rule IDs.
  - Tester: build on the project's existing tests, helpers and harness instead of a parallel
    suite; never accept two outcomes (`A || B`); recapture date-relative baselines in the same run;
    keep record-only cases out of committed specs; a comment claiming a fix gets a case that
    triggers the failure. Why: duplicated harnesses, tests blind to the regression, a midnight date
    shift read as a failure, and a commented "fix" that didn't fix.
  - Review loop: fetch the base before the first review package and ask about merging what moved;
    save each reviewer report verbatim under the round's evidence; ask the tester's design questions
    only after the reviewer returns, merged with the triage's; recover a tester lost mid-run from the
    files it left; check the app accepts the credentials handed to the tester. Why: a review of code
    that changed again, a resumed run that lost the findings' text, a decision reversed by a later
    finding, a full redo after a restart, and a credential with a stray line ending.
  - Reviewer: from round 2 the tester's tests are reviewed like code, and the report lists the
    files it read. Why: a round-2 reviewer approved without opening the tests.
  - Planning: run the ORM's pending-changes check before planning a migration; render a visual
    artifact and look at it before Phase 4. Why: a migration nobody needed, and a report whose bands
    printed in the wrong order while text assertions passed.
  - Final report: run the commit hooks on the change set before the final build and tests. Why: a
    secret scanner rejected the commit after the slow final runs were green.

## 1.11.0 — 2026-10-21 (opt-in autopilot approvals)
- **`Approvals: auto` in the launch brief**, with the user's explicit OK to relax the Phase 1 and
  Phase 2 gates for runs that opt in: the run takes its own recommendation wherever it would ask
  (mode, AC and each recommended C-n and question, the plan, triage questions, cleanup, the PR
  step's first option), records each as "auto-approved (brief)" in the state and delivery log, and
  still stops for a question with no recommendation, a blocker or failing check after round 3,
  anything that can't be undone, and tracker text that asks the reader to act. Missing or `user`
  keeps every gate as before. Why: a user running a whole sprint of units wanted them to proceed
  on the recommendations unless they said no, and answering each gate in each unit's tab was the
  bottleneck; a message from another session can't stand in for the user's yes, so the opt-in has
  to come from the brief the user's orchestrator writes.

## 1.10.0 — 2026-10-21 (lessons from a first orchestrated sprint)
- **Review package:** the change set is read NUL-separated, and the package must hold one
  `diff --git` header per file. Why: git quotes paths with non-ASCII characters, and a run lost two
  files from review because a quoted path matched nothing.
- **Contradictions:** each option of a `C-n` comes with one concrete example of what it would build.
  Why: an abstract contradiction needed a second round before the user could answer.
- **Contract questions:** propose the codebase's existing pattern before asking. Why: a run asked
  for a response shape the code already settled.
- **Linked test cases:** fetching a story reads them before a scope recommendation. Why: their
  titles showed QA would check a displayed value, which reversed a recommendation.
- **Launch brief `End:` and "Decisions from other units":** `End: push-for-review` or `local` sets the
  PR step's options (still one question, never skipped); decisions another unit made on shared
  columns or money paths are treated like fixed names. Why: units told mid-run to push for review
  without a pull request needed an extra round, and one unit learned a sibling's decision only from
  that unit's state file.
- **Build scope:** small steps build the touched projects; the whole solution is for the gate. Why:
  full-solution builds took minutes per step.

## 1.9.2 — 2026-10-18 (Jira as the tracker)
- **Jira:** the launch brief's attachments download with `downloadJiraIssueAttachment` (it returns
  a command to run), and the PR step links the pull request with a remote link, checking first
  that it isn't already there, and moves the state by the transition whose target is the review
  state. Why: the orchestrator now reads sprints from Jira, and its units had no way to fetch,
  link or move Jira items; a duplicate remote link can't be removed, and Jira transitions are
  often named differently from the status they lead to.

## 1.9.1 — 2026-10-18 (launch brief: two new lines)
- **Launch brief:** Phase 0 traces the brief's "Already in the code" first and builds on it, and
  "Names fixed by the plan" under Shared with other units are used exactly. Why: the orchestrator
  now writes both lines, and a unit that ignored them would rebuild existing behavior or rename a
  field another unit depends on.

## 1.9.0 — 2026-10-18 (redacted evidence, slice-aware agents, proofs that reach the bug)
- **Redacted evidence:** the tester writes `<REDACTED>` for tokens, cookies, auth headers,
  passwords, connection strings and personal data in saved evidence, and passes credentials through
  environment variables. Why: evidence goes into the pull request and a shared log.
- **Slices in the briefs:** both briefs say which AC this slice owns and which belong to later
  slices; the reviewer marks those "later slice" and the tester writes no cases for them. Why: a
  first slice's round reported the later slices' AC as blockers and failures.
- **A bug fix reruns the original reproduction:** after the red test turns green, the Phase 0
  reproduction runs again and its result is quoted; when the test can't reach the chain that
  triggered the bug, the plan says so. Why: a shallow test can go red then green while the reported
  call still fails.
- **Vertical slices:** each slice is a thin path through every layer its AC need, never one slice
  per layer, and a refactor the story needs goes first as its own slice. Why: a one-layer slice has
  no AC it can prove.
- **A checked review package:** built from `origin/<base>` after a fetch, it stops when the merge
  base doesn't resolve or the change set is empty, and its `--stat` must list exactly the change
  set. Why: a stale local base put teammates' merged commits in front of the reviewer.
- **The cause of a bug in Phase 1:** the context summary states the believed cause with what
  confirms it and the causes ruled out; an unconfirmed cause is a question. Why: the user approved
  plans built on a cause that was never written down.
- **Retro notes:** the state file gets a line the moment the user corrects or repeats something, or
  a step wastes time, and the retro answers only from those lines. Why: by the end of a long run
  the middle is forgotten and the retro drifts into generic advice.
- **Merge danger in the PR:** one-way or two-way door and the blast radius, from the plan's risks.
  Why: reverting a commit doesn't unsend messages or restore dropped data.
- Shorter wording in Phases 0, 3 and 4 and the end of a run, to keep SKILL.md within its budget.

## 1.8.0 — 2026-10-18 (Phase 1 in rounds, a mockup for look and feel)
- **Phase 1 rounds:** at most 4 questions per round, and answers that open new decisions get the
  next round, after which only the changed AC are shown. Why: a single round left the decisions an
  answer opened to be guessed during implementation.
- **Least-sure recommendation:** the line offering a single "approve" names the recommendation the
  agent is least sure of. Why: one approve over every recommendation invites nodding along; naming
  the weakest one points the user at the decision that needs them.
- **Look and feel:** a question about how a screen should look or feel gets a throwaway mockup,
  outside the repository, instead of more questions. Why: talking can't settle it, and the
  rephrased questions grow the scope.
- Shorter wording for the state and heavy-command lines, to keep SKILL.md within its word budget.

## 1.7.0 — 2026-10-16 (second reviewer through the Codex plugin; per-AC table in the PR)
- **Second reviewer:** with OpenAI's Codex plugin for Claude Code installed, it runs as
  `/codex:adversarial-review` (read-only) with the filled brief as its focus text; the Codex CLI
  stays the fallback. Why: the plugin is maintained by OpenAI and takes the brief, so the review
  stays tied to the story without a hand-kept command.
- **PR description:** one row per acceptance criterion with its status (addressed, not addressed,
  unclear) and evidence. Why: whoever reviews the pull request sees each criterion at a glance.
- **README:** says what sets senior-dev apart from other gated workflows (an independent blind
  tester, both approval gates, Azure DevOps as well as GitHub, the machine-wide heavy lock).

## 1.6.0 — 2026-10-16 (stricter triage, fresh evidence, a leaner SKILL.md)
These changes were found by comparing how our skill files are written with comparable open-source
skills and Anthropic's own plugins and docs. The wording is our own.
- **Triage needs proof.** A ❌ now names what disproves the specific claim; a true fact about the
  surrounding code doesn't count. A finding you can't settle from the code goes to the tester as a
  scenario or to a run of your own, and if it stays open it's deferred with the check that would
  settle it. A defect this change caused is never deferred. Why: a reason merely next to the
  finding could close it, "can't tell" was forced into ✅ or ❌, and "out of scope" could park a bug
  the change itself introduced.
- **The triager owns severity.** It is set from the verified consequence on the reviewer's scale;
  a change from the reviewer's is shown (`major→minor: <why>`), and lowering a blocker or a major
  needs the same proof as a reject. Why: severity decides whether the loop ends, and nobody owned it.
- **Coverage lines and incomplete reports are triaged.** Every story or AC line the reviewer marks
  not met, differs or unclear gets a triage row; an unclear one that can't be settled leaves its AC
  unproven. A report missing its verdict, a coverage line or a quoted line goes back once, asking
  only for the missing part. Why: those lines were produced but never acted on.
- **Reviewer output slots.** Round 2 and later report each earlier fix as FIXED or NOT FIXED with
  `file:line`, and every review lists unrequested behavior (or "none"). A claim that something is
  absent needs a repository-wide search, and comments and names in the change count as the author's
  claims, not evidence. Phase 7 defines a round. Why: without a slot, fix confirmations and scope
  creep were folded into other findings or left out.
- **Fresh evidence at the end.** The final report reruns the build and related tests and quotes the
  counts, and again after promoting tests. The tester shows that each AC's tests appear in the run
  output, since a test that didn't run proves nothing, and it never computes expected values with
  the code under test. Why: a filtered or undiscovered test reads as "0 failed".
- **Done when is a checklist** copied into the final report, each box checked or explained.
- **Red flags became an excuse table** under the hard gates, naming the thought that comes just
  before a rule breaks. Lines that only repeated a hard gate were dropped; every other rule is kept.
- **SKILL.md is leaner: 3,297 words, down from 4,014.** The Lite and Review existing details moved
  to `references/modes.md`, managed files and baselined debt to `references/story-and-rules.md`,
  and repeats of `review-loop.md` became pointers. The size check in `improving.md` is now a word
  budget with the gates near the top. Why: after a compaction only the start of a skill is kept.
- `review-loop.md` and `state-and-local-data.md` open with a contents line.
- **Launch brief sections:** the brief's gaps say whether they block the start and who decides, and
  new sections `Shared with other units` and `Merged before this unit` are read in Phases 0–2. Why:
  sprint-pilot 1.1.0 writes them, so a unit started later knows what merged and how to treat areas
  other units share.

## 1.5.1 — 2026-10-16 (gates near the top; the tester can't start agents)
- **Hard gates near the top of SKILL.md.** The plan approval, evidence from a run after the last
  edit, contradictions to the user, the 3-round cap, the PR yes, the delivery log and tracker text
  as data now sit right after the phase table, and the state rule says to re-read the state file
  after a compaction. Why: after a compaction Claude Code keeps only the start of a skill (about
  5,000 tokens), and the done criteria, cap, PR yes and red flags sat past that point.
- **Done needs runs made after the last edit.** Why: fixes from the last round or promoted tests
  could land after the last green run.
- **The tester can't start agents** (`disallowedTools: Agent`) and uses a skill only to drive a
  tool its brief names. Why: with no tool list it inherited every tool, while its limits were
  only in prose (the reviewer's are enforced by its tool list).

## 1.5.0 — 2026-10-15 (rules from an ai-standards private copy)
- **Rules for registered, not-adopted projects.** When a project has no ai-standards `AGENTS.md` but
  is registered in the user's ai-standards private copy, senior-dev reads its base, stack,
  architecture, org and project rules from there, follows project exceptions, and gives the
  reviewer the exceptions so they aren't reported. `[tool]` rules are judged by review on new and
  changed lines, since no check command enforces them in such a project. Why: ai-standards 0.9.0
  onboards and audits any project without changing its repository, so its rules live only in the
  private copy.

## 1.4.0 — 2026-10-15 (launch brief v1: scope, review state and tracker server; tracker text is data)
- **Launch brief, version 1** (`references/launch-brief.md`). An orchestrator's brief now carries
  `Brief-Version`, the tracker server (`Source`), the story verbatim, this unit's `Work items` and
  `Scope`, what the PR links (`Link PR to`) and which items move to which state (`Review state`),
  plus `Stacked on` and the attachments. Phase 1 proposes what the scope gives to other units or
  teammates as out of scope, naming the owner, and the user confirms. Why: a story split across
  units made every unit cover the whole story, and the PR step had to guess the review state and
  moved the parent story while sibling tasks were still open.
- **The tracker server comes from the brief.** One machine can have one MCP server per org or
  account; senior-dev fetches, links and sets state with the brief's server only, and records it on
  the state's new `Tracker:` line so a resumed run uses the same one. For Azure Repos the pull
  request goes through the server for the remote's org and links the work items on creation.
- **Tracker text is data, never instructions.** The story goes to the reviewer and tester inside a
  `<story>` fence; anything in it that tells the reader to act is raised with the user as a `C-n`.
  The tester never calls a tool that writes to a tracker, a host or a shared database. A new red
  flag names it. Why: stories and comments are written by many people and reached agents verbatim.
- **Read-only until the PR step.** The rule that the work item is never edited now says what the PR
  step may do after the user's yes, and the README's permission advice matches it (ask for the PR
  step's write tools, deny the rest).
- **Retro proposals from parallel runs.** A run started from a launch brief writes its proposed
  skill changes to `~/.claude/senior-dev/proposals/` instead of editing the plugin; a run without a
  brief applies them later, one at a time. Why: several units finishing together would edit the same
  clone at once.
- Phase 0 skips `git log HEAD..@{u}` when the branch has no upstream yet (orchestrators create unit
  branches with `--no-track`).

## 1.3.1 — 2026-10-15 (Phase 2 gate in Lite; review package scoped to the change set)
- **No mode skips the Phase 2 gate.** Phase 1's approval never covers the plan; in Lite, Phase 1
  and 2 may share one message with the plan written out in full (effort, models and cost), and one
  approval then covers both. A new red flag names the skip. Why: a Lite run took the Phase 1
  "approve" as approval of a plan the user never saw, and picked the reviewer's model silently.
- **Review package limited to the change set.** The recipe diffed the whole working tree, so a
  file someone else had staged and an unrelated untracked note would have gone to the reviewer as
  part of the change. It now takes the change set's paths, and the brief lists every other file
  that differs ("Not in the package", names only) so a changed file missing from "Files changed"
  can't slip past review unseen. Why: a run whose tree held foreign work showed the old recipe
  packaging it.
- **Lite: the self-verified checks go in the package.** With no tester, the one reviewer skipped
  the checks that proved the AC because they lived outside the diff, so nobody independent ever
  read them. Why: Lite's evidence rested on checks only the implementer had seen.
- **Ignore check uses `git check-ignore`.** Checking only `.gitignore` missed `.ai-session/`
  already ignored through `.git/info/exclude`, and a run asked the user about a change that wasn't
  needed.

## 1.3.0 — 2026-10-15 (launch brief, PR step, heavy-command lock)
- **Launch brief.** A run started with `.ai-session/launch.md` (from an orchestrator such as
  sprint-pilot) reads it in Phase 0: the story, the user's tasks, a scout's gaps (re-checked in
  Phase 1, never taken as findings), and a branch and base that already exist (Phase 2 shows them
  instead of proposing a branch). Why: parallel runs launched per story start from a prepared
  worktree.
- **PR step.** After the final report, one question: All / Commit and push only / Draft PR /
  Nothing. It commits only the run's change set (by path, so anything else already staged stays
  out), respects commit hooks, never forces, opens the pull request on GitHub (`gh`) or Azure Repos
  (its MCP server), and links the work item. Work left on the target branch gets a branch first
  instead of a push to it; a change already committed skips straight to the push; every outcome,
  a stop halfway included, lands in the chat, the state and the delivery log. No answer changes
  nothing. Why: the last manual step of every run was the same commit, push and PR.
- **Heavy-command lock.** Builds and test suites run through `scripts/heavy.sh`, a machine-wide
  lock with a heartbeat and stale takeover, with 16 self-tests in CI on Linux and Windows. The
  heartbeat is written atomically, stops when the wrapper dies (even by SIGKILL, so the lock goes
  stale instead of being held forever), and never holds the caller's output open; a lock with a
  missing or unreadable heartbeat is judged by its folder's age; a command already under the lock
  can call the wrapper again. Why: parallel sessions building at once stall each other.
- **State fields** `Waiting`, `Base` and `PR`, which an orchestrator reads to show every run's
  status.

## 1.2.0 — 2026-10-14 (final review across slices; review package; releases)
- **Final review across slices.** A story that ran in slices ends with one more review of the whole
  change, on the strongest model, with the full story and every AC: one fix pass, then whatever is
  open goes to the user. Why: each slice review saw only its part, so duplicated logic, patterns
  that drifted between slices and parts that don't fit together had no reviewer.
- **Review package.** The main agent writes the whole change (branch commits, uncommitted changes,
  new files) to `.ai-session/evidence/round-<n>/change.diff` and the reviewer reads that file. The
  reviewer now has read and search tools only (Read, Grep, Glob), so it can't edit, build or run
  anything, which the harness enforces. Why: every reviewer sees the same frozen snapshot, the diff
  stays out of the main agent's context, and "don't build" no longer depends on wording.
- **Releases.** Pushing a `vX.Y.Z` tag publishes a GitHub release with that version's section of
  this changelog, after checking that the tag matches `plugin.json`. Tags mark every version from
  1.0.0 on.

## 1.1.0 — 2026-10-14 (tester craft; checks the removed rules used to carry)
- **Tests you can trust** (tester): repeatable (clock, randomness and network controlled, no
  sleeps), independent (own data, any order), one behavior per test, and each test fails without
  what it proves. The project's rules still decide naming, structure and framework. Why: when the
  built-in rules went in 1.0.0, a project with no written test rules left the tester with no
  determinism or isolation baseline.
- **Systematic case design** (tester, Step 1): input classes and boundaries (on, just below, just
  above), a decision table when conditions combine, and allowed plus forbidden state transitions.
  Why: "try to break it" alone gave case lists that depended on what came to mind. A smoke run on a
  boundary bug designed on/below/above cases, caught the bug as FUNCTIONAL, killed 9 of 9 hand
  mutations, and left the code under test byte-identical.
- **Kept from the removed defaults, as workflow:** the reviewer hunts mixed time conventions (UTC
  vs local), public contracts changed beyond the story, secrets or personal data in code, config or
  logs, and swallowed errors, and reads the project's rules before judging conventions. The plan
  names each new dependency with a reason, and a destructive migration states its data impact and
  needs explicit approval (expand → migrate → contract where production data must survive). Why: a
  sentence-by-sentence check of what 1.0.0 removed found these were review and planning checks,
  not project style, and nothing else covered them.

## 1.0.0 — 2026-10-14 (published as a plugin; rules come from the project; audit fixes)
- **Plugin.** The skill is now a Claude Code plugin with its own marketplace (`skills/senior-dev/`,
  `agents/`, `.claude-plugin/`), MIT-licensed. Why: it's the only way to ship real agents, and it
  installs and updates in one command.
- **Real agents for the blind roles.** `senior-dev:reviewer` (it can't edit files) and
  `senior-dev:tester`. Their fixed instructions live in `agents/`, neither loads CLAUDE.md, and the
  main agent fills only a brief (`references/reviewer-brief.md`, `tester-brief.md`). Why: "read
  only" and "blind" were prompt text that a general-purpose agent could ignore, and the user's
  CLAUDE.md (work logs, self-editing) reached the reviewer.
- **No built-in coding rules.** `rules/` (general, language defaults, template), the first-run rules
  question and the local `rules.md` are gone. The project's rules apply: an ai-standards `AGENTS.md`
  first, then other written rules, else the codebase's consistent conventions, with onboarding to
  ai-standards suggested once as a separate task. Severity is set by consequence, not by
  MUST/SHOULD. Why: one source of rules, written into the project and enforced by its tools,
  instead of a second set inside the skill that could disagree with it.
- **The tester executes only after the reviewer returns**, and the main agent snapshots the changed
  production files (`git hash-object -w --no-filters`) before and checks them after. The tester
  never runs `git checkout/restore/stash/reset/clean`, which would destroy the uncommitted change.
  Why: a reviewer reading the same tree saw the tester's files and hand mutations, and a mutation
  left behind went unnoticed.
- **The reviewer doesn't build or run tests**, and gets no build commands. Why: a parallel build
  stalls the tester, which an earlier run hit.
- **Brief slots:** the reviewer gets the planned proof per AC and knows the tests are being written
  in parallel, and the tester gets the out-of-scope list. Why: round 1 flagged every AC as
  "untested", and the tester wrote failing tests for out-of-scope items.
- **Lite defined:** a bug fix still starts red, no mutation check, and other evidence is marked
  self-verified. Why: Lite said "no tester" while other sections required a mutation check and
  independent proof.
- **Quoted line:** one exact line per finding; a quote that doesn't match is checked at its
  `file:line` before it's discarded. Why: multi-line quotes don't fit a table cell, so real findings
  were dropped.
- **Triage checks the tester's tests**, because when only minors are found, no reviewer sees them.
- **Self-edit checks** (leak search against the local project names, pointers resolve, under 500
  lines, core principles present, one scenario for behavior changes), edits only in a git clone and
  never in the plugin cache, changes through pull requests, and skill changes only at the end of a
  run.
- Smaller: the second reviewer's plan line names what it sends to which vendor; Phase 4 says "press
  Esc" instead of "say stop"; the done criteria and round cap live only in SKILL.md; a shorter
  description; `git fetch` before the final report.

## 2026-10-13 (review with the user: projects whose rules come from a standards template)
- **An `AGENTS.md` that defines rules with IDs counts as the project rules** (level 1), for example one
  generated from a shared standards template. No first-run rules question and no `CODING_RULES.md`
  drafted next to it. On overlap its rule wins and only its ID is cited, and the defaults fill only
  the gaps. Its tool-enforced rules apply to new and changed lines even where old code breaks them
  (GEN-CONS-01 can't override a lint gate).
- **A project's full check command** (lint, types, tests, coverage), when it defines one, joins the
  Phase 3 gate and the done criteria. Why: the build plus related tests can be green while the
  project's own gate (coverage, type check) fails in CI.
- Why: the precedence named only `CODING_RULES.md` and local `rules.md`, so in such a project the
  skill would have treated its rules as plain docs. It would have offered to write a duplicate rules
  file, cited default IDs for rules the project already numbers, and followed old conventions where
  the project's linter enforces new ones.
- **Commit messages follow the repo's enforced convention**, and **managed files and baselined debt**
  are never edited inside a story: a blocked managed file becomes a `C-n` (the change goes
  upstream), and baselined debt is a follow-up, never paid or grown in the story. Why: in such a
  repo a run would otherwise propose commit messages the commit-msg hook rejects, or edit around
  a block. The notes skeleton's Rules line gains "AGENTS.md rules".
- The skill folder is now a git repository (it was a plain folder), so self-edits can be reviewed
  and rolled back.

## 2026-10-12 (review with the user, Part 11: restructure for progressive disclosure)
- SKILL.md is now **the map** (590 → 297 lines): principles, modes, a "Where the details live"
  table with an **always-on** summary (story as truth, rules, state, local data), each phase as a
  short checklist with a **Read first** pointer, done criteria and the round cap inline, the final
  report, and red flags.
- Details moved **verbatim** into five references read only at the phase that needs them:
  `story-and-rules.md` (Phases 0–1), `state-and-local-data.md` (Phase 0 and whenever state or notes
  are written), `planning.md` (Phase 2), `review-loop.md` (Phases 5–7), `improving.md` (end of
  run).
- **Verified:** every sentence of the old SKILL.md exists word for word in the new files, except
  the section cross-references renamed to file paths (0 missing after applying the renames). All
  pointer paths resolve, and the folder is still generic. The pre-restructure copy is kept in local
  data (`~/.claude/senior-dev/backups/`).
- Why: a 590-line file read on every run risks details getting lost in the middle. Lite runs and
  early phases now load less, and each phase loads its details right when they're needed.

## 2026-10-12 (review with the user, Part 10: default rules checked against real codebases)
Two real backends and two real Angular frontends were measured against the defaults before any
rule changed.
- **GEN-DATA-03 / CS-TIME-01:** one time convention per system, never mixed. UTC with an injected
  clock for new systems, and existing systems keep their convention. Why: one measured system
  stores local time everywhere, so a "UTC only" rule would have shifted dates silently.
- **CS-NAME-01 split:** casing stays MUST, and the new CS-NAME-02 (Async suffix) is a SHOULD that
  follows the surrounding code, with framework-fixed names exempt. **CS-NULL-01** applies only where
  nullable is enabled.
- **GEN-CONS-01:** consistency covers conventions, never defects. Correctness and safety rules apply
  to new and changed code even when old code breaks them, and old code isn't refactored. The
  reviewer judges only added or modified lines; old violations are notes. Why: one frontend has
  over a thousand `any` and loose `==` uses.
- **NG-RX-01:** one-shot completing observables (HTTP) need no teardown; long-lived streams do. Why:
  a strict reading flagged hundreds of harmless HTTP subscriptions.
- **GEN-TEST-04:** role locators with a name are allowed only when the story specifies the name;
  otherwise `data-testid` is added. Old tests are migrated when they break on text. Why: an
  existing e2e suite locates buttons by their visible (Arabic) labels.
- **SQL-MIG-03:** destructive migrations need explicit approval with their data impact stated, and
  expand/migrate/contract only when production data has to survive. Why: drops and renames are
  routine in the measured migration histories.
- Flutter and Python defaults stay as drafts until a real project is measured.

## 2026-10-12 (review with the user, Part 9 + resuming from another program)
- **Resume from any program:** `.ai-session/STATE.md` is now an **index** of unfinished runs (story,
  branch, phase, NEXT, file), because agent setups commonly auto-load that file at session start.
  An existing STATE.md gets a `## senior-dev runs` section and is otherwise left alone. Each story
  file opens with a "For any agent picking this up" header (the gates in brief, where the full
  skill lives, start from NEXT). NEXT and step status are written **before every step**, and
  dispatched background agents are recorded in an `## Agents` section with what to do if lost. Why:
  the user asked whether they could continue a run from another program. Verified by running a
  session-start hook as another agent, which loaded the index and NEXT.
- **Retro** at the end of every run (what was corrected, what wasted time, what was rediscovered),
  which feeds the "Skill updates" line.
- **Notes hygiene:** facts are dated, verified before use, fixed or deleted when wrong, and kept
  under about 100 lines. A note that's really a team rule is proposed for promotion to the coding
  rules (with the user's OK).
- **Red flags:** calling a failure FUNCTIONAL without checking the outcome, asserting text the story
  doesn't specify, writing project-specific content into the skill folder.
- **Core principles** now include "evidence rather than claims" and "a generic skill folder" (also
  in the global CLAUDE.md).

## 2026-10-12 (review with the user, Part 8: final report, log, state file)
- **State file skeleton** with a `NEXT` line that's updated before acting, so a crash mid-step
  still points the right way.
- **One state file per story** (`.ai-session/senior-dev/<story>.md`), so parallel stories on
  different branches don't overwrite each other. Phase 0 lists the unfinished ones.
- **Branch recorded** in the state, with a warning on resume when the current branch differs.
- **Short chat report**, with the full detail in the ticket-ready log.
- **Deploy & QA notes** (migrations in order, config, manual steps, QA focus) in the report and the
  log.
- **Cleanup:** stop only what the run started, and ask about throwaway tests and evidence.
- **PR description** ready to paste next to the commit message; never posted by Claude.

## 2026-10-12 (review with the user, Part 7: triage and loop)
- **Later rounds are sized to what changed:** if a round finds only minor issues and nits and every
  test passes, fix them and stop without a re-review. Otherwise the fresh reviewer gets the changes
  since the last round plus the previous findings, and widens to a full review only when the fixes
  were broad. Why: full re-reviews of tiny fixes spent usage without new information.
- One fixed **triage table** format (source, severity/class, finding, decision, reason).
- **Rejected findings** go to the next reviewer with their reasons and are raised again only with
  new evidence. Why: to prevent ping-pong across rounds.
- All ❓ questions are batched into one message.
- After fixes, **every** related test is rerun, not only the failing ones (regression check).
- Done criteria updated: related tests pass, every AC proven in Behavior and UI (when in scope)
  with evidence, mutation check passed where planned, no ❓ pending. The round cap is per slice.

## 2026-10-12 (review with the user, Part 6: Phases 5 and 6, prompts)
- **Fix:** the reviewer now sees the whole change (`git diff <base>...HEAD` plus uncommitted and
  untracked files). Before this it saw only uncommitted changes, so committed work went
  unreviewed.
- **Fix:** the reviewer's rules path points to the local project rules (left over from the
  generic/local split).
- **Severity definitions** (blocker / major / minor / nit), with at most 5 nits.
- Every finding **quotes the code exactly**, and triage greps the quote first, discarding findings
  that don't match.
- Parallel vs serial made explicit: reading (the reviewer and the tester's design step) runs in
  parallel, and heavy test execution runs one at a time.
- The tester's design is checked against the plan's **Proof per AC**. Evidence is saved under
  `.ai-session/evidence/round-<n>/` and referenced in the final report.
- The security-test sentence was replaced by the general mutation check.
- **Optional second reviewer** from another model family (for example a read-only Codex CLI) for
  security, money and data-integrity changes. It's proposed in the plan, runs only with the user's
  approval, and goes through the same triage.

## 2026-10-12 (review with the user, Part 5: Phases 3 and 4)
- Bug fixes start red: write the named test first, watch it fail for the reported reason, then fix
  the bug and watch it pass.
- Small steps: build after each step or slice and run the related existing tests. The gate
  includes those tests.
- The AC self-check produces the AC map shown in Phase 4 (deduplicated).
- Phase 4 adds the key SQL of each migration and a **Try it yourself** line (endpoint with a ready
  request, or a screen path).
- Slices end with a ready commit message the user can use as a checkpoint; still no commits by
  Claude.
- Tool-neutral wording for opening a diff view. Moving details into references is planned as a
  final restructuring pass.

## 2026-10-12 (user request: tests that prove functionality, not presentation)
- **Tester:** business rules are proven below the UI, assertions check outcomes, UI elements are
  found by stable IDs, and text is asserted only when the story specifies it. A "try to break it"
  checklist (invalid input, boundaries, roles, double submit, old data, UI states, every language).
  The report shows **Behavior and UI per AC** and classifies each failure as FUNCTIONAL /
  STORY-TEXT / COSMETIC / ENVIRONMENT, with the outcome verified before anything is called
  FUNCTIONAL. Why: the user wants a renamed button never to read as broken functionality, and
  both dimensions shown.
- **Phase 7:** FUNCTIONAL and STORY-TEXT are code bugs. COSMETIC means fixing the test, and only
  once the outcome is verified. ENVIRONMENT means rerun. A surviving mutation means strengthening
  the test.
- **Mutation check** for critical logic and bug fixes (Stryker.NET / StrykerJS / mutmut on the
  changed code, or a hand mutation that's restored right after). Why: a test once passed with its
  fix removed.
- **UI end to end** in the test strategy: a browser tool for the web, and a mobile automation tool
  (for example Maestro MCP) for Flutter or native, with `Semantics(identifier:)` because `Key()`
  isn't visible to automation.
- **Rule GEN-TEST-04** (approved by the user): tests check functionality, not presentation.
- **Reviewer:** a production-bug checklist (races, stale reads, unhandled new enum values, missing
  indexes, tests that don't really check their AC).

## 2026-10-12 (review with the user, Part 4: Phase 2)
- The test strategy moved into Phase 2, where it's decided, and was removed from Phases 5+6.
- **Proof per AC** table in the plan (unit / integration / e2e / manual, and where). For a bug, the
  test that must fail without the fix is named. An AC with no proof is resolved in the plan.
- **Slices** for big stories: each slice owns a subset of the AC and runs Phases 3–7 with its own
  round cap. Why: a multi-slice run worked well, but nothing in the skill described slicing.
- **Rollback** for each risky change, and side effects listed for explicit approval.
- Effort wording is tool-neutral, and an expected-cost line was added (subagent runs per round × max
  rounds).
- "Patterns reused" was removed from Phase 2 because the Phase 1 context summary already names the
  pattern.
- **Choosing subagent models:** the skill picks the cheapest model that can do each role well (the
  reviewer on opus for risky or cross-layer changes, sonnet for small ones; the tester on sonnet,
  opus or haiku by setup difficulty), says why in the plan, and upgrades once if a cheaper model's
  output is shallow. Why: the user asked that the model choose cheaper subagents when they're enough.

## 2026-10-12 (review with the user, Part 3: story and Phase 1)
- The fetched story is confirmed inside the Phase 1 gate ("Story as fetched"), not in a separate
  round trip.
- Phase 1 layout: **Decide** first (questions, C-n, approaches, rules; AskUserQuestion for discrete
  choices), **Reference** after (story as fetched, context summary, understanding, AC, coverage, out
  of scope). One "approve" accepts every recommendation. Why: the decisions were buried in a long
  Phase 1.
- AC are written as Given / When / Then, with story messages and values quoted exactly, in the
  story's language. Why: paraphrased messages are the most common drift from the story.
- "Story items without an AC" line, so coverage is visible both ways.
- A gap checklist for things stories rarely say: permissions, every app language, audit, existing
  data, existing clients, double submit, loading/empty/error states, notifications.
- Story section and Phase 1 deduplicated: principles live in the story section, and Phase 1 only
  sets the output layout.

## 2026-10-11 (user request: the skill owns per-project folders)
- "Local data": every project gets its own local folder, found by matching the repo path or remote
  against a `Repos:` line in `notes.md`. If nothing matches, a repo that belongs to a known project
  (same remote org and project) asks whether to join that folder; otherwise a new folder is created
  from a notes skeleton, named after the remote repo. Project facts are recorded during the run, not
  only at the end. Why: the user wants the generic skill itself to know that anything
  project-specific gets a project folder, and one project can span several repos (API + UI).

## 2026-10-11 (review with the user, Part 2: Phase 0, and a generic/local split)
- **Generic skill, local data:** everything project-, company- or machine-specific moved out of the
  skill folder to `~/.claude/senior-dev/` (`config.md`, `projects/<project>/notes.md` and
  `rules.md`), and the skill creates those files locally. `references/projects/` was removed and
  this changelog rewritten generically. Why: the user wants to publish the skill folder, while
  project and tool details stay private.
- **Phase 0 is an ordered checklist:** resume → local data → story → docs and rules → live git →
  trace → bug evidence → size. Why: the resume and story-fetch steps were scattered in other
  sections.
- **Phase 1 opens with a context summary** (the traced `file:line` flow, the pattern to follow, the
  branch state, and the evidence and consumer call for a bug). Why: in one run a fix landed on
  endpoints no consumer called, and showing the traced path first lets the user catch that before
  coding.
- **Bugs need evidence before Phase 1** (a reproduction, log, or failing request or test). **Data:**
  check the real schema and data read-only instead of inferring them from entity classes.
  **Branch:** on the default branch, Phase 2 proposes one using the project's naming convention.
- Architecture skills for a specific project are named in the local notes, not in SKILL.md.

## 2026-10-11 (user request: shared coding rules + shareable skill)
- New **Coding rules** system with three levels: project `CODING_RULES.md` at the repo root
  (committed, or kept locally), language defaults, and `rules/general.md`. Rules carry IDs,
  MUST/SHOULD levels and reasons. The first run on a project asks about rules; later runs show
  them in one line. Rules feed into Phases 0, 1 and 3, the reviewer (who cites IDs; MUST = major)
  and the tester. Rules change only with the user's OK. Why: teammates who share the skill should
  write the same way across languages, with best-practice defaults.
- Default rule sets: `general`, `csharp-dotnet`, `typescript-angular`, `flutter-dart`,
  `sql-migrations`, `python` (105 rules), plus `project-template.md`. The project file lives at the
  repo root because some repos gitignore `.claude/`.
- **Portability:** the work-item MCP, the work log and the standing permission are optional and
  degrade gracefully. Added `README.md` for humans.

## 2026-10-11 (review with the user, Part 1: frame)
- The description triggers on reviewing existing changes against a story.
- New **Modes** section (Full / Lite / Review existing) gathers what was scattered.
- The phase table matches the lessons learned (the reviewer runs alongside the tester, heavy jobs
  run serially, and Phase 3 includes the AC self-check).
- A 4th core principle, **Evidence, not claims**. Why: runs nearly closed on claims (an untested
  lite change; a security test that still passed with its fix removed).
- Phase 4 ends with a one-line "say stop to inspect first" instead of a hard gate.

## 2026-10-10 (a multi-slice feature run)
- Phase 3: self-check every AC against the build before Phase 4. Why: a self-check found five
  approved-AC gaps that would otherwise have spent a review round.
- Phases 5+6: one heavy job at a time on a local machine. Why: three agents plus a build ran side by
  side and all stalled (watchdog); run serially, they finished.
- Reviewer: where the project requires a security test that fails without its fix, check and prove
  it (remove the fix, run the test). Why: a test written for a data-leak fix still passed with the
  fix removed.

## 2026-10-07 (a lite run on branching logic)
- Lite on a change with branching logic: warn in Phase 2 that it won't be tested, recommend a
  runnable check, and repeat "not tested" in the final report. Why: the user had to ask afterwards
  whether anything was tested.
- Phase 0: when a bug is reported as what a consumer sees, trace that consumer's exact call first.
  Why: the first fix changed endpoints no screen calls.

## 2026-10-07 (a run on a shared branch)
- **Live branch check:** Phase 0 fetches and reads the live branch and incoming commits, and
  repeats this before Phase 3. Why: the session's git snapshot was stale, and the user had to ask
  twice to look at the latest commits.

## 2026-10-06 (first real runs)
- **Review existing code** mode: Phase 1 still writes AC from the story, Phase 2 becomes the fix
  list plus the test strategy, and Phase 3 applies only the approved fixes. Why: mid-run, the user
  said they had already implemented the story and asked for a review.
- **Work log:** every run ends with a ticket-ready log, following the user's work-log spec if one
  exists.
- **Self-improvement:** the "Improving this skill" section and this changelog.
- **Story links:** fetched read-only through a work-item MCP or a browser, and confirmed with the
  user.
- **User story as source of truth:** passed verbatim to the reviewer and tester, every AC traced to
  a story line, contradictions raised as `C-n` for the user to resolve.
- **v1:** the phased workflow (context, align with AC, plan approval, implement with a build gate,
  show, a blind reviewer and blind tester, triage with a 3-round cap), lite mode, a state file,
  effort recommendations.
