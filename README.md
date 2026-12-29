# dev-flow

A Claude Code plugin for planning and finishing changes.

| Command | What it does | Who starts it |
|---|---|---|
| `/dev-flow:lets-do` | Plans a task with clean-code and modularity built in, plus a quality-suite gate | You, or Claude when the work calls for it |
| `/dev-flow:team-do` | Splits work into parallel workstreams and runs them with an agent team | You, or Claude when the work calls for it |
| `/dev-flow:team-do-pr` | Like team-do, but opens one PR per workstream, stacking the ones that conflict or depend on each other, and keeps them up to date as you merge (`continue`) | You, or Claude when the work calls for it |
| `/dev-flow:quality-suite` | Runs the full pre-merge review chain on the branch, fixing as it goes | You, or Claude when you ask to get a change ready to merge |
| `/dev-flow:quality-suite-lite` | Same chain, one pass each and no independent reviewer: for small changes | You, or Claude when you ask for lite |
| `/dev-flow:clean-code` | Readability pass: naming, function size, comments, error handling | You, or Claude when relevant |
| `/dev-flow:code-modularizer` | Splits large or mixed-purpose files into small, focused modules | You, or Claude when relevant |

The short forms (`/lets-do`, `/team-do`, ...) usually work too, unless another skill has the same name. `/simplify`, `/code-review` and `/security-review`, which quality-suite runs, are built into Claude Code.

A typical change: `/dev-flow:lets-do` to plan it, implement the plan, `/dev-flow:quality-suite` to polish it, then commit and merge. For work that splits into independent pieces, `/dev-flow:team-do` does all of that in parallel, and `/dev-flow:team-do-pr` does it as one PR per workstream, stacked where they conflict.

## Install

In Claude Code:

```
/plugin marketplace add danielemoraschi/claude-dev-flow
/plugin install dev-flow@dev-flow
```

To get a newer version later: `/plugin marketplace update dev-flow`, then start a new session. To try local changes, add a clone instead: `/plugin marketplace add /path/to/claude-dev-flow`.

## lets-do

Plans the task the way you'd want it built. Before designing anything, Claude reads the clean-code and code-modularizer skills, on every run, and says so with their line counts. The plan then has a fixed shape, so the decisions are visible and a missing one stands out:

- the **plainest version**: the simplest design that does the job and its estimated lines, then the plan's own total, with what forces anything beyond it;
- **design decisions**: each clean-code and modularity decision, the rule it applies and the step it lands in, so you can see where the skills shaped the plan;
- **not building**: what the plan deliberately leaves out, one line each, so you can veto a cut;
- a **file map**: every new or changed file, the one concept it holds, its measured current size and its expected size, with any file that would grow too big split as part of the plan;
- **complexity**: which signals the plan hits (a public API, data or migrations; a security surface; a new module others depend on; wide reach; concurrency or state; a real design choice), which decides how it's reviewed;
- in **every step**: *structure* (files touched, what gets extracted), *code* (the functions and types, each named for one job), *reuses* (what it uses instead of writing new code, or "nothing to reuse" and what was checked), *errors* (how failures are handled and where) and *tests* (named for the behavior they prove).

Claude then checks the plan itself and has the `plan-reviewer` agent attack it (Opus, high effort), folding the fixes into the steps and adding a short review summary. A plan with two or more complexity signals besides security gets two reviewers in parallel, one on correctness and one on scope and simplicity; a simpler one gets a single reviewer covering everything; a plan that touches a security surface also gets a security reviewer. A second round, one reviewer covering everything, runs when a blocking finding was fixed or disputed, so a dispute is settled by a reviewer, not by the plan's author, and a fix for one focus is checked against the rest. If the agent isn't loaded yet (right after a plugin update, before a restart), a general-purpose subagent reads its file and acts as it. The review is skipped for trivial plans or with "no plan review". The plan ends with a quality-suite pass as the quality gate, which Claude runs by invoking `dev-flow:quality-suite`: lite when the plan is small and contained, the full suite otherwise or when the change is risky, with the reason given; you approve it with the plan.

```
/dev-flow:lets-do add CSV export to the reports page
/dev-flow:lets-do implement docs/specs/webhooks.md
/dev-flow:lets-do fix the race in the session token refresh
/dev-flow:lets-do split src/billing/invoice.ts by concern, no quality-suite
/dev-flow:lets-do add rate limiting to the public API; ignore code-modularizer
/dev-flow:lets-do rename the config loader, no plan review
/dev-flow:lets-do add CSV export, question the scope
```

- Anything in the task overrides the defaults: "ignore code-modularizer", "skip clean-code", "no quality-suite", "no plan review", "question the scope" (it pushes back on parts of the task the need doesn't justify before planning).
- Its first rule is as little code as possible (KISS, YAGNI), ahead of clean-code and code-modularizer. It starts from the plainest design that works and adds only what the task, the project's rules or safety force; protections for rare, harmless cases go in *not building*. For each piece it takes the first option that fully works (not building it at all, something already in the codebase, the standard library, an installed dependency, one line, and only then new code), while still reaching every caller, test and fixture the change breaks. It never cuts validation at trust boundaries, error handling that prevents data loss, security or accessibility, but builds them in their plainest form. It fixes root causes: a workaround only when the cause is out of reach or you agree, listed as a follow-up. And every plan tells whoever implements it to stop and get the plan revised (re-reviewed, with your OK) if the code shows a design decision, the file map or a contract is wrong.
- The project's CLAUDE.md wins over the generic advice (file-size limits, layering, naming).
- With no task, it asks what to do.

## team-do

Runs a piece of work as an [agent team](https://code.claude.com/docs/en/agent-teams), with your session as the lead:

1. The lead finds the work (your task, a plan file, or the plan already in the conversation) and splits it into **workstreams**, by concern, the way you'd split tickets across a team. Workstreams can share files, since each implementer works in its own worktree; two workstreams never rewrite the same existing logic (adding side by side is fine), and each can be built without waiting on another one's unfinished code. Work that others depend on runs first, and they start as soon as it's merged.
2. It writes down the contracts where workstreams meet, sizes the team, has `plan-reviewer` check the breakdown (every file covered, shared files listed, no design collisions, contracts complete, each workstream bounded), and shows you the breakdown with the review's summary before spawning anyone.
3. Each workstream gets a **planner** teammate (Opus, high effort). The planner follows lets-do for its workstream and gives the plan a second correctness pass.
4. **Reviewer** teammates (Opus, high effort) then attack each plan independently, chosen by its complexity as in lets-do (one reviewer, or correctness and scope reviewers, plus security when the plan touches a security surface): wrong assumptions about the code, missed edge cases, contract breaks, vague structure or names, over-engineering. Each works through its graded findings with the planner in at most two rounds; when several reviewed and a blocking finding was fixed, a final reviewer checks the fixes against every lens. The lead settles anything still disputed. The lead then reviews all the plans together for consistency across workstreams.
5. Each workstream then gets an **implementer** teammate (medium effort). The implementer builds the plan in its own worktree, checks it with lint, typecheck and the tests it touches, and commits on its own branch.
6. The lead checks each branch against its plan (file map, design decisions, contracts), then has a subagent of its own run quality-suite on it, one branch at a time, and commits its fixes: in a team, the subagents quality-suite starts can't report back to a teammate, a subagent of the lead's gets them back and keeps the suite out of the lead's context, and one suite at a time keeps full test runs from clashing. The lead merges the approved ones one at a time as they're ready, like a merge queue, testing each merge. A branch that conflicts or breaks the tests goes back to its implementer to rebase and fix, twice at most (trivial conflicts don't count). A workstream that can't be settled stays on its branch as **needs-human**, with the decision you need to make; the rest still merge. Pushing and opening a PR are left to you.

The planners, the plan reviewers and each branch's quality-suite all apply lets-do's as-little-code-as-possible rules, the lead sends back code a plan didn't name, and the report lists each workstream's cuts. "question the scope" makes the lead push back on parts of the task at the confirmation, before spawning anyone.

```
/dev-flow:team-do implement the plan above
/dev-flow:team-do docs/plans/billing.md
/dev-flow:team-do docs/plans/billing.md, 4 teammates
/dev-flow:team-do one workstream per module in the plan
/dev-flow:team-do add audit logging: frontend / backend / tests as workstreams, 3 teammates
/dev-flow:team-do the plan above; Sonnet for implementation, just go
/dev-flow:team-do the plan above, integrate on a separate branch
/dev-flow:team-do small refactor across three packages, no plan review
/dev-flow:team-do resume
```

The argument is free text: the work plus any options, in plain words.

- **Team size**: "N teammates" caps how many workstreams run at once (each runs a planner, then an implementer, plus one to three reviewers while its plan is reviewed, so up to four teammates per workstream for a while). Without it, the lead runs up to 5 at once and starts the rest as slots free. A workstream waits only for the workstreams it depends on, never for unrelated ones. If only one workstream can run at a time, it says a team isn't worth it and points you to lets-do.
- **Workstreams**: name them ("one per module", "frontend / backend / tests") and the lead uses yours instead of its own split.
- **Models**: name one per role ("Sonnet for implementation", "Opus for everything").
- **Effort** comes from the agent definitions in `agents/` and can't be changed per run. It applies to in-process teammates only; split-pane teammates use the lead's effort.
- **"no plan review"** drops the reviewers; plans go straight to the lead after the planner's second pass.
- **"just go"** skips the confirmation. **"integrate on a separate branch"** runs the merge queue in the lead's own worktree on a new `team/...` branch, so your checkout and branch are never touched; `git switch team/...` to see the result.
- **resume** picks up a run whose session ended. The lead keeps `state.md` and the plans in `.claude/team-do/<run>/` in its checkout (never committed), and rebuilds the run from them and git with fresh teammates, once you've ended any old session still running. Run it from that same checkout: reopen the old session, or start one there. Keep the lead session and its checkout (in the desktop app, the session's worktree) until the run is done: removing it removes the run's state.

Requirements and tips:

- Agent teams are experimental: set `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` (shell or settings.json `env`) and run Claude Code interactively. Without it, team-do stops and tells you.
- Run the lead at high effort. Your session is the lead, and it does the highest-judgment work in the run: splitting the work, fixing the contracts, reviewing the plans together and checking each branch against its plan. Split-pane teammates also take the lead's effort instead of their agent's.
- Workstreams branch from your current commit, and by default the lead merges into your checkout, so commit or set aside changes to tracked files first (untracked files are fine). Untracked local files the tests need (an `.env`, local config) are copied into each worktree: list them in `.worktreeinclude`, or the lead asks. Worktrees go under `.claude/worktrees/`. On the default branch, the lead creates a `team/...` branch to integrate on.
- Teammate permission prompts, and those of the subagent that runs each branch's quality-suite, show up in the lead's session: pre-approve common commands (tests, git worktree, git merge, git rebase, your build tool) before a long run.
- With `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` set below 3, the suite's review skills can't start their agents from a subagent, so the lead runs every quality-suite in its own context, which fills it faster.
- A team costs many times the tokens of one session; use it for work that genuinely splits.

For one PR per workstream instead of one integrated branch, use team-do-pr.

## team-do-pr

The same team, the other way teams ship: each workstream becomes its own pull request. You review and merge them on GitHub, and the lead keeps the rest up to date as you go.

1. It runs team-do as above, up to the merge queue. The queue is a private rehearsal on a branch that's never pushed: it proves the workstreams work together, conflicts resolved and tests green, before anything is published.
2. It rebuilds each workstream as a branch holding only its own commits. Workstreams whose changes would conflict, or that depend on each other, become a stack: each PR based on the one below it, carrying the rehearsal's conflict fixes, so nothing is resolved twice. The rest go straight on your base branch.
3. It shows you every branch, PR title and base, and asks before pushing anything. This confirmation can't be skipped, even with "just go".
4. It pushes the branches and opens the PRs, ready for review.

Say A and C change the same block of `routes.ts`, B depends on A, and D adds a route 200 lines away, which doesn't conflict. You get a stack, #11 A → `main`, #12 C → `team/a`, #13 B → `team/c`, and an independent #14 D → `main`. D merges any time. The stack merges bottom-up, and each PR only once its status line (at the top of its description) says **Ready**: after you merge #11, run `continue`, which retargets #12 to `main` and marks it Ready. Merged earlier, a stacked PR would land in its parent's branch, not in `main`; and GitHub may retarget it on its own when the parent's branch is deleted, which doesn't make it ready. A workstream that calls an endpoint or event another one adds depends on it, so it's stacked above it.

Stacked PRs may show no CI until they target `main`, if your CI only runs on PRs into it. The lead's local checks are their proof until then. When `continue` rebases a PR it retargets before pushing, so CI runs against `main`; when it only retargets one (after a merge-commit merge), it closes and reopens the PR, which starts CI.

Whenever a stack was formed by conflicts, the confirmation also offers **stack only on dependencies**, useful when one stack swallows most of the run: workstreams linked only by conflicts become independent PRs, and their conflicts get resolved again, at rebuild and by `continue`. Say **independent PRs** in the task for that from the start, with every PR on the base and stacked only on a single dependency (so a workstream can depend on at most one other). Choose it when you need to merge overlapping work in any order.

After you merge any of them, run `continue`. It finds the run's open PRs, retargets a stacked PR whose parent merged (rebasing it first after a squash merge), rebases the ones your merges left in conflict or with red CI, restacks their children, and runs the checks against a fresh baseline of your base branch, all locally. Real conflicts go to an implementer, as in team-do. Then it lists what it would force-push and retarget, and asks before doing it. The pushes use a lease: if anyone pushed to a PR branch meanwhile, that PR is reported to you instead. It updates each PR's status line and ends by saying which PRs are ready to merge now. It never merges a PR and never pushes to your base branch.

```
/dev-flow:team-do-pr docs/plans/billing.md
/dev-flow:team-do-pr add audit logging: frontend / backend / tests as workstreams
/dev-flow:team-do-pr docs/plans/billing.md, independent PRs
/dev-flow:team-do-pr continue
/dev-flow:team-do-pr resume
```

`resume` picks up an interrupted run the same way, up to publishing: if some PRs were already opened, it asks again and opens only the missing ones, then `continue` takes over.

It takes team-do's options, and needs:

- a GitHub remote, `gh` installed and authenticated, and git 2.40 or later;
- your base branch pushed: the current branch, with no unpushed commits, since they'd land in every PR. The PRs target it.

It doesn't assign reviewers or labels, answer review comments, or open PRs for workstreams that need you; those stay local, with the decision to make.

## quality-suite

Runs the pre-merge chain on the current branch's changes, end to end, without stopping between steps. The steps, in order:

1. code-modularizer
2. `/simplify`
3. `/security-review`, only when the diff touches auth, untrusted input, shell, SQL, network or dependencies
4. `/code-review high --fix`
5. clean-code
6. independent verification: a `change-reviewer` agent that didn't write the code looks for what the chain missed
7. lint, typecheck and tests, then, when the change is user-visible and the project can be run, a quick check that it works (a skipped or failed attempt doesn't block, wrong behaviour that can't be fixed does)

Steps 1–5 each run again while they keep finding material issues, up to 3 passes. Steps 1 and 5 can use fresh subagents for repeat passes and large diffs; simplify, security-review and code-review are always called by whoever runs the suite, never handed to a further subagent: their own agents already review with fresh eyes. Step 6 looks where a self-run, diff-focused review doesn't: claims in the plan, docs and copy against what the code does, tests that can't fail, effects on code the change didn't write, failure paths, duplication, and whether the findings the chain declined deserved it. You fix what it finds or dispute it; a second round runs when anything blocking or should-fix was fixed or disputed, and a blocking finding still held makes the run INCOMPLETE. It's skipped for trivial diffs or with "no verification". When it hands back, only commit and merge are left.

```
/dev-flow:quality-suite
/dev-flow:quality-suite only the last commit
/dev-flow:quality-suite against develop
/dev-flow:quality-suite what landed in a1b2c3d
/dev-flow:quality-suite small fix, no verification
```

Or just ask:

```
run the quality suite
polish this branch
get this ready to merge
```

- The scope defaults to everything on the branch since it left the base branch: commits, staged and unstaged changes, and new files.
- Running it on a commit that's already merged reviews just that change, and puts the fixes on a new short-lived branch.
- It asks you only for decisions that are genuinely yours, such as a change to public API or two designs with real trade-offs. Everything else it fixes.
- Fixes are kept as small as possible, and it declines fixes for rare, harmless cases that cost more code than they're worth. The report shows how much the run grew or shrank the change.
- The report starts with `COMPLETE` or `INCOMPLETE`, and shows how each step ran (which skill, how many passes). A core step (simplify, code-review, clean-code, verify, and security-review when the diff needs it) that wasn't run through its skill, because it's missing, failed or Claude did the work itself instead, makes the run `INCOMPLETE`. It never commits, pushes or merges.

### Lite, for small changes

`/dev-flow:quality-suite-lite` (or `/dev-flow:quality-suite lite`) runs the same chain with small-change settings:

| Step | Full | Lite |
|---|---|---|
| code-modularizer | always | only if a changed file is over the size limit |
| `/simplify`, `/code-review high --fix`, clean-code | repeat until they settle | one pass each |
| `/security-review` | when the diff calls for it | the same |
| independent verification | runs | skipped |
| lint, typecheck, tests, CLAUDE.md's gates | runs | the same |

Use it for small, contained changes: roughly under 100 changed lines, a handful of files, no new modules. On a bigger diff it says so and recommends the full suite, then runs what you asked for. When Claude starts quality-suite on its own, it always runs the full chain. lets-do can pick lite for a small plan (it runs `/dev-flow:quality-suite lite`, the same thing as `/dev-flow:quality-suite-lite`); if the finished change turns out bigger than planned, that lite run switches to the full suite. Naming one in the task ("use quality-suite-lite", "full quality-suite") always wins, and a lite you chose stays lite. team-do's lead runs the full suite on each workstream unless the task asks for lite.

```
/dev-flow:quality-suite-lite
/dev-flow:quality-suite-lite against next
/dev-flow:quality-suite lite
```

## clean-code and code-modularizer

The guidance lets-do and quality-suite build on. Both also work on their own, and Claude can pick them up when relevant.

```
/dev-flow:clean-code src/api/handlers/orders.ts
/dev-flow:clean-code review my uncommitted changes for readability
/dev-flow:code-modularizer src/components/Dashboard.tsx
/dev-flow:code-modularizer where should the new notifications code live?
```

```
this file is getting hard to manage, split it up
make this function readable
```

code-modularizer targets 100-200 lines per file and splits before about 300. Both defer to limits and conventions in your CLAUDE.md.

## The agents

dev-flow ships four agents in `agents/`:

| Agent | Model, effort | Job |
|---|---|---|
| `dev-flow:workstream-planner` | Opus, high | Plans one workstream with lets-do, second correctness pass, answers the reviewers |
| `dev-flow:plan-reviewer` | Opus, high | Attacks a plan independently, optionally with one focus (correctness, scope and simplicity, or security), including anything it builds that the task doesn't need, and reports a verdict; used by lets-do and team-do; read-only (no Edit or Write, except as a split-pane teammate or the fallback agent) |
| `dev-flow:change-reviewer` | Opus, high | Reviews a finished change for what the chain missed, including code that didn't need to exist; used by quality-suite; read-only (no Edit or Write, except as a split-pane teammate or the fallback agent) |
| `dev-flow:workstream-implementer` | lead's model, medium | Builds the approved plan in its own worktree, checks it, commits on its branch (the lead has quality-suite run on it), and rebases it when it conflicts; used by team-do and team-do-pr |

The planner and implementer are written as teammates for team-do. Each expects a brief from a lead (goal, files with shared ones marked, contracts, base commit, the plugin's skills directory, paths) and reports back to that lead. You can still use them directly as subagents if you give them that brief yourself:

```
use the dev-flow:workstream-planner agent to plan the export module: its files are src/export/,
must not touch src/reports/, base commit HEAD, skills directory <path>/skills,
write the plan to /tmp/export-plan.md
```

lets-do runs the reviewers for you on every non-trivial plan. You can also point it at any plan directly; when its brief names no planner, it runs standalone and returns its graded findings and verdict to you.

```
use the dev-flow:plan-reviewer agent on /tmp/export-plan.md: goal is CSV export
from the reports page, its files: src/export/, base commit HEAD, skills directory <path>/skills
```

For planning in your own session, lets-do is usually the better fit. The planner is lets-do run for one workstream of a larger split, on Opus at high effort, without talking to you, with a second correctness pass and a review round required. The implementer has no skill counterpart.

## Credits

The as-little-code-as-possible rules in lets-do and the reviewers are adapted from [ponytail](https://github.com/DietrichGebert/ponytail) by Dietrich Gebert (MIT).

## License

MIT, see [LICENSE](LICENSE).
