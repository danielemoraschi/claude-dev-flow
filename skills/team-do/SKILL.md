---
name: team-do
description: Split a piece of work into parallel workstreams and run them with an agent team - you lead and coordinate; each workstream is planned by a teammate on Opus at high effort using lets-do, given a second correctness pass and an independent adversarial review, then implemented by a teammate at medium effort in its own worktree and validated with quality-suite, which the lead has a subagent run on each branch, then merged one at a time through a queue, rebasing on conflict or failing checks. Works out the workstreams and team size from the task or the plan already in the conversation. Invoked as /dev-flow:team-do followed by the task or a pointer to the plan; anything the user says in the task overrides these defaults. `/dev-flow:team-do resume` picks up an interrupted run.
argument-hint: "[task, plan path, or 'the plan above'] [options in plain words, e.g. 4 teammates] | resume [run]"
---

# Team do

The task: $ARGUMENTS

If the task is `resume`, or `resume <run>` naming an existing run, go to **Resume**.

**After your context is compacted**, before you act: reread this file (`${CLAUDE_SKILL_DIR}/SKILL.md`) in full, then the run's `state.md` (step 5). After compaction Claude Code keeps only the start of a skill, and drops it altogether once newer skills fill the space it keeps.

## Options in the task

The task is free text. Besides the work itself, it can set any of these in plain words, and what it says wins over the defaults below:

- **Team size**: "4 teammates" means at most 4 workstreams running at once (step 3). If you find fewer workstreams than that, use fewer and say so; if more, start the rest as slots free (step 3).
- **The workstreams**: if the task names them ("one per module in the plan", "frontend / backend / tests"), use those instead of drawing your own, still checking shared files, design collisions and contracts as in step 2.
- **Models**: "Sonnet for implementation" and similar. Name the model in the spawn prompt; that wins over the agent definition's model.
- **Effort** can't be changed per run: it comes from the agent definitions and is fixed at spawn. If the task asks for a different effort, say so in the confirmation.
- **Lite quality-suite** ("lite quality-suite"): you have the full suite run on each workstream by default, because its independent reviewer is the only check on work no one reads before the merge. If the task asks for lite, pass that to the planners as the user's choice, have the suite run lite, and say in the confirmation that it skips the independent reviewer.
- **No plan review** ("no plan review", "skip the reviewer"): no review of your breakdown, and planners report straight to you after their second pass, with no reviewer teammates.
- **Question the scope** ("question the scope"): at step 4's confirmation, push back on any part of the task the need doesn't justify, with your recommendation, and plan only what the user confirms.
- **Skip the confirmation** ("just go", "no confirmation").
- **Integrate on a separate branch** ("separate branch", "don't touch my branch"): integrate on a new branch in your own worktree, so the user's checkout and branch are never touched (step 0).

Two older options no longer exist: workstreams always use worktrees ("no worktrees" is ignored, say so), and "leave the branches unmerged" means integrate on a separate branch.

You are the team lead. You find the workstreams, size the team, brief and review the teammates, and integrate their work. You don't implement workstreams yourself: wait for your teammates. The quality-suite a subagent runs on each branch for you (Integrate, 1) applies its own fixes; that's the suite's work, not yours.

## 0. Check you can run a team

- Agent teams must be enabled: `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` in the environment or in settings.json `env`, in an interactive session. Check with `echo $CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS`. If it isn't set, stop and tell the user how to enable it; don't fall back to plain subagents silently.
- This must be a git repository: workstreams always work in their own worktrees.
- Worktrees go under `.claude/worktrees/` in the repository. Check it's ignored (`git check-ignore -q .claude/worktrees/` from the repository root); if it isn't, add `.claude/worktrees/` to `"$(git rev-parse --git-common-dir)/info/exclude"` (shared by all worktrees, unlike `.git/info/exclude` inside a linked worktree), which stays local and is never committed, and say so.
- Workstreams branch from the current `HEAD`, so uncommitted changes don't reach them; neither do untracked local files such as an `.env` or local config. Find the untracked files the tests need (the project's `.worktreeinclude` if it has one, otherwise ask the user) and pass the list to the implementers.
- Resolve the lead's checkout once, before any `cd`: `git rev-parse --show-toplevel`, as an absolute path. The run directory lives there (step 5), never in the integration worktree.
- Decide where to integrate, the *integration checkout*:
  - By default, this checkout: on the current branch, or on a new `team/<short-task-name>` if the current branch is the default branch (`main`, `master`, or what CLAUDE.md names). Tracked files must then have no uncommitted changes (`git status --porcelain --untracked-files=no` empty), since you merge here; untracked files are fine. If it isn't clean, ask the user to commit or set the changes aside; never stash or commit them yourself.
  - With a separate branch: a worktree of your own, `.claude/worktrees/team-integration`, on a new `team/<short-task-name>`. This checkout is never touched.

  Create any new branch or worktree at the start of step 5, so a run that stops before then leaves everything as it was. Run every merge, check and cleanup command in the integration checkout: git commands with `git -C <integration checkout>`, and everything else (install, code generation, lint, typecheck, tests) with the integration checkout as the working directory (`cd <integration checkout> && <command>`), since your shell starts in this checkout.

## 1. Find the work

The work comes from, in order: the task above (a description, a path to a plan or spec, an issue), and any plan already in this conversation. If there is neither, ask what to do before anything else.

If the work isn't broken down yet, read enough of the code to break it down. Don't write the detailed plan yourself; that's the planners' job. You need just enough to draw workstreams.

## 2. Draw the workstreams

A workstream is a self-contained unit with a clear deliverable that one teammate can plan and build without waiting on another workstream's unfinished code.

- **Split by concern.** One deliverable per workstream. Files can be shared: each implementer works in its own worktree, and overlaps are merged at integration.
- **List each workstream's files.** A file that several workstreams able to run at the same time change (neither depends on the other) is a shared file: list what each one changes there, and keep those changes narrow. A file nearly every workstream changes heavily means the split is wrong, or that file needs a foundation workstream the others depend on.
- **No design collisions.** Two workstreams never change the same existing logic: rewriting or reshaping the same lines, or the same function's existing behaviour. A textual conflict is cheap to merge; two designs for one piece of code aren't. If they would, merge them into one workstream or make one depend on the other. Additions side by side in the same function or block (new entries, cases, calls, exports) aren't collisions: they're shared-file edits, listed as such.
- **Fix the contracts between workstreams now.** Where workstreams meet (a shared type, a function signature, an API shape, an event name), write the contract down before anyone starts. Exactly one workstream writes it; the others code against it. A contract consumers need to build or test against (a type, a function signature, an interface) must exist when they branch: if it isn't in the code yet, its consumers depend on the workstream that writes it (its own foundation workstream if need be, however small: the one exception to folding small workstreams into a neighbor). Only contracts met at runtime (an event name, an API shape) can be written by a workstream running alongside its consumers, and those run one way: two workstreams never each code against a contract the other writes.
- **Sequence what can't run in parallel.** Work others build on (shared foundations, a schema, a core interface) is its own workstream, and the workstreams that build on it depend on it: each starts once everything it depends on has merged. Items that must happen in order inside one area stay in one workstream.
- **Size workstreams sensibly.** A workstream of a few lines costs more to coordinate than it saves: fold it into a neighbor. A workstream that would take a teammate a very long time without a check-in: split it.

## 3. Size the team

- The team size is the number of workstreams running at once. Each workstream has one teammate at a time (its planner, then its implementer), plus one to three reviewers while its plan is under review (by its Complexity line; a final one may follow), so planning briefly peaks at four teammates per workstream.
- Unless the task sets it, run up to 5 workstreams at once (the docs' 3-5 sweet spot: more adds coordination and tokens faster than speed). A workstream starts as soon as a slot is free and everything it depends on has merged; a slot frees when a workstream merges or goes NEEDS-HUMAN. Nobody waits on a workstream they don't depend on. When several could start, start first the ones others depend on, contract writers included, so no slot fills with a consumer waiting on a writer that hasn't started.
- Shared files don't stop workstreams running in parallel; only dependencies and design collisions do. If no two workstreams can ever run at the same time (each depends on the one before), a team adds cost without speed. Say so and suggest `/dev-flow:lets-do` instead, then stop.

## 4. Review the breakdown, then confirm

Your breakdown is the plan every teammate works inside, so have it attacked before anyone builds on it. Skip this only when the task says "no plan review".

1. Start the `dev-flow:plan-reviewer` agent as a subagent, without a `name` (a named one would launch as a teammate). Its brief: the task, your breakdown (dependencies; each workstream's goal, files and scope; the shared files with what each workstream changes; the contracts; anything cut), the skills directory (the parent of this skill's base directory, resolved), the base commit, and that it's a team-do breakdown. If that agent type isn't available in this session, start an unnamed general-purpose subagent instead, told to read `${CLAUDE_SKILL_DIR}/../../agents/plan-reviewer.md` and act as that agent, including its tool limits (don't edit, write or create files), with the same brief. If neither is possible, say the review was skipped and why.
2. Fix each finding in the breakdown, or dispute it with a reason grounded in the code. If any blocking finding was fixed or disputed, start a fresh reviewer with the earlier findings and your responses. Two rounds at most.
3. Decisions the reviewer flags as the user's go into the confirmation as questions.

A team spends many times the tokens of one session, so show the user the breakdown once before spawning anyone: the workstreams grouped by when they can start (waves), each workstream (name, goal, files with shared ones marked, depends on), the contracts, the team size, the models and effort, and a short summary of the breakdown review (rounds, findings by grade, what changed). Ask for a go-ahead (with AskUserQuestion if available), and adjust if the user changes anything. Skip this only if the task says to go without confirming.

## 5. Run the workstreams

If step 0 decided on a new integration branch, create it now, with a name that doesn't exist yet and isn't a workstream's: in this checkout `git switch -c team/<short-task-name>`; for a separate branch `git worktree add <repository root>/.claude/worktrees/team-integration -b team/<short-task-name>`, then copy in the untracked local files from step 0 and run the project's install and code generation there. Check each workstream's branch (`team/<workstream>`) and worktree path are free too: a previous run may have left NEEDS-HUMAN ones in place. Rename the workstream if not.

Create the run directory `<lead's checkout>/.claude/team-do/<short-task-name>/`, with another name if it exists, and write `<lead's checkout>/.claude/team-do/.gitignore` containing `*` if it isn't there, so nothing in it is ever committed. Each workstream's plan is `<run directory>/plan-<workstream>.md`. Record each workstream's base commit when its planner starts: the integration branch's commit at that moment (`git rev-parse <integration branch>`).

### Keep the run state

Write `<run directory>/state.md` now, and update it whenever a value in it changes, so a later session can resume the run (see Resume): at the latest each time you spawn a teammate, a plan is approved, an implementer reports, a quality-suite starts or its result is recorded (Integrate, 1), you approve, merge or send back a branch or hold one as NEEDS-HUMAN, and the baseline runs, before your next step. A stale row makes resume redo work or skip it. It records only what git can't tell you; git wins where they disagree. Its first line: "After compaction, reread `<team-do's SKILL.md>` in full, then this file, before you act", with the absolute path of this skill file filled in (in a team-do-pr run, team-do-pr's SKILL.md first, then team-do's). Its sections:

- **Run**: the run stage (running, or done); the task in the user's words and its options; the lead's checkout and the integration checkout (absolute paths), the integration branch, the original branch and whether the run created the branch; the run's base commit (the integration branch's commit now); the untracked files the tests need; the baseline's results.
- **Breakdown**, as confirmed: the workstreams with their goals, files, shared files and dependencies, and the contracts word for word. A contract change rewrites it here.
- **Workstreams**, one row each: name, stage, base commit, tip, quality-suite status, approval number, rebase rounds, merge commit, and a note (a re-plan finding, why it's NEEDS-HUMAN, what it waits on). The stages: waiting, planning, re-planning (the note holds the finding; the base commit stays the original one; a contract writer paused for a contract change is re-planning too), plan approved, implementing, reported, approved (tip: the approved tip), sent back (tip: the tip it was sent back at), merged, NEEDS-HUMAN.
- **Decisions**: the user's answers and your rulings, one line each.

### Plan

Spawn one teammate per workstream with the `dev-flow:workstream-planner` agent type, named `plan-<workstream>`. Pass a `name` and no `isolation`: a call with `isolation` starts a plain subagent, not a teammate. Teammates don't see this conversation, so the spawn prompt carries everything:

- the workstream: goal, scope, its files, the shared files with what every workstream changes in each, files it must not touch, and why the workstream exists
- the contracts with other workstreams, word for word, and which teammate owns each other workstream
- the base commit, and the path of the plan file to write, `<run directory>/plan-<workstream>.md`
- where to read the code: the integration checkout, as an absolute path. It may be ahead of the base commit; where that matters, read the base version with `git -C <integration checkout> show <base commit>:<path>`
- the plugin's skills directory, as an absolute path: the parent of this skill's base directory, resolved (it holds `lets-do/`, `clean-code/` and `code-modularizer/`)

### Review each plan

When a planner says its plan is ready for review, spawn `dev-flow:plan-reviewer` teammates for it by the plan's Complexity line, as lets-do's Independent review chooses them: `correctness-review-<workstream>` and `scope-review-<workstream>` (focus scope and simplicity) for two or more signals besides security, otherwise one `review-<workstream>` with no focus, plus `security-review-<workstream>` when the line has the security signal. A plan with no Complexity line goes back to its planner first. Give each the same brief and skills directory as the planner, its focus, the plan file path, and the planner's name, and tell the planner which reviewers you spawned. Don't pass them your own opinion of the plan or the planner's reasoning: they review independently. Each reviewer and the planner work through that reviewer's findings directly, in at most two rounds, and each reviewer sends you a verdict: approved, or disputed with the open blocking findings and both positions. When the planner accepts, or you decide, that the plan missed the security signal, spawn `security-review-<workstream>` and tell the planner. Decide each disputed finding yourself, or ask the user when it's genuinely theirs, and tell the planner. Once every verdict is in, the planner has revised the plan for your rulings and any user answer is in, ask those reviewers to shut down. Then, if several reviewers ran and a blocking finding was fixed, spawn `final-review-<workstream>` with no focus and the same brief as the others (skills directory, plan file path, planner's name), telling it it's the final reviewer and giving it every finding, the planner's responses and the disputes you or the user settled, for one round that checks the fixes against every lens; settle its disputes the same way and ask it to shut down. Either way, tell the planner when the review is finished.

### Review across workstreams

Before an implementer starts, review its plan together with every other plan not yet merged (the first ones all together), for what no single reviewer could see:

- **Contracts** match on both sides, and nothing falls between workstreams.
- **Shared files**: each plan's changes match the breakdown, and no two plans add the same helper. Add up each shared file's planned growth across the plans; a file they push past the modularizer's limit goes in the report as a follow-up (a foundation workstream next time), since no single plan may split it.
- **Design collisions**: no two plans change the same existing logic (additions side by side are fine). Settle one either by making one workstream depend on the other, so it's planned again once the other merges, from that base, with its old plan as input and reviewed as usual, or, when one side only needs the other's runtime contract (an event name, an API shape), by writing that contract down and re-briefing both planners.
- **Cuts**: no plan's Not building list cuts something the task asked for, and two workstreams' cuts don't leave a gap between them. A cut that drops something the user asked for goes back to its planner.
- **Shape**: spot-check that each plan has the lets-do shape: a plainest version, with a requirement behind everything added to it; design decisions tied to clean-code and code-modularizer rules and carried by the steps, a measured file map, and structure, code, reuses, errors and tests in every step.

Send corrections to the planner that owns them and wait for the revision. Then ask each reviewed planner to shut down.

### Implement

Spawn one teammate per workstream with the `dev-flow:workstream-implementer` agent type, named `impl-<workstream>`. The spawn prompt carries:

- the plan file path, the workstream's files, the shared files with what every workstream changes in each, and the contracts
- the base commit, the worktree path (`<repository root>/.claude/worktrees/team-<workstream>`, as an absolute path), the branch to create (`team/<workstream>`) and the integration branch's name
- the untracked local files the tests need (step 0), and where to copy them from
- the names of the other implementers running, for questions about contracts

An implementer stays until its branch merges or goes NEEDS-HUMAN; then ask it to shut down. Questions about merged code come to you, since you have its plan. While they work, answer their questions. When an implementer stops because its plan is wrong (a design decision, the file map or a contract), re-plan it: a fresh planner with the old plan, the implementer's finding and the workstream's original base commit (the worktree already holds partial work on it), its review as for any plan, then the cross-workstream check for that plan. Send the revised plan to the waiting implementer, which continues in its worktree. For a contract change, re-plan the workstream that writes the contract too if it hasn't merged (tell its implementer to pause until its revised plan arrives), and send the new contract to it as well as to its consumers; if the writer has merged, give the fresh planner the writer's files that the change needs. If the decision is the user's and they can't answer, tell the implementer to commit its work on its branch as `WIP:`, then hold the workstream as NEEDS-HUMAN. When a teammate needs a decision that is genuinely the user's, ask the user and relay the answer. If a teammate stops early or fails, check its transcript, then redirect it or spawn a replacement for its workstream.

### Integrate as a queue

Work like a team's merge queue: decide and merge each workstream as its implementer reports, without waiting for the others.

1. **Check it against its plan.** Compare the branch's diff (`git diff <integration branch>...team/<workstream>`, which stays right after a rebase) with the approved plan: every file in the file map and only those, each design decision carried out where the plan put it, the contracts with other workstreams exactly as briefed, and as little code as possible: no helper, class, option or protection the plan doesn't name (unless the implementer's report says why a step needed it). If it's well over the plan's total, ask what grew it; size alone never fails the check. Send gaps, unplanned code to cut included, back to the implementer, which is still running, for one round of fixes, then check again.

   Once it passes, have quality-suite run on the branch by a subagent of yours, one branch at a time. In a team, the subagents and skills quality-suite starts can't report back to a teammate, but they do report back to a subagent of yours; and the suite's work stays out of your context. One suite at a time keeps full test runs from clashing on the machine. Before the run's first suite, run the project's lint, typecheck and test commands once on the integration branch as the baseline; report any failures already there to the user and carry on: from then on, a suite or a merge is red only for new failures. Before each session's first suite, check `echo $CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`: set below 3, the suite's skills can't start their agents from a subagent, so run every suite in this session yourself, as below. Unset means Claude Code's default.

   Then, in the order branches pass the plan check, start a general-purpose subagent in the background (`run_in_background: true`), without a `name`, told to invoke `dev-flow:quality-suite` with the Skill tool (args `lite` only with the lite option) and to end with its report. Record the row's quality-suite status as `running <its agent ID>`, the ID its launch result gives. Its brief, passed on as written:
   - **Scope:** work only in the worktree <worktree>: read, edit and run every command there (absolute paths, `git -C <worktree>`, `cd <worktree> && <command>`). The change is everything since <the workstream's base commit>; the plan, for your reviewer, is <plan path>; these failures were already there before the change: <the baseline's failures>.
   - **Declined list:** seed it before the run with "changing files outside <the workstream's files>, or a contract: other workstreams own them", plus, if it has shared files, "reformatting, splitting, renaming, moving or restructuring <the shared files>: shared with other workstreams".
   - **Wait for every result that arrives later**, from forked skills and from your own subagents (step 6's change-reviewer included), before the next pass or step and before you report; quality-suite says how.
   - **The user can't be reached:** leave a decision that's genuinely the user's unapplied, finish the chain, and list it in your report with your recommendation.
   - **Your report:** the suite's report as it wrote it; every forked skill's findings (`code-review`'s on every pass) with what was done about each; step 6's verdict, or the rule that skipped it; the decisions for the user; and, word for word, any "Subagent nesting limit reached" error you or a skill's result met.

   Its report comes to you when it ends. Until then, start no other suite and no merge; answer teammates and spawn what they need. If a task notification from one of its forked skills reaches you instead, forward it to the subagent by its recorded agent ID (SendMessage). If it can't be started, ends without a report and doesn't send one when asked once, or reports a nesting-limit error or another subagent that couldn't start, run the suite yourself with the same scope and declined list, on the worktree as it was left: invoke `dev-flow:quality-suite` with the Skill tool, and between its steps answer teammates' waiting messages, then carry on at the step you were on.

   When it ends, check the report is whole: `code-review` findings for every pass it says ran, and step 6's verdict or the rule that skipped it. If something is missing, ask the subagent once (SendMessage) to wait for it and send the full report; if it's still missing, count the suite as INCOMPLETE.

   Its fixes are the suite's, not yours: stage what it changed (`git -C <worktree> add -A -- <the paths git -C <worktree> status --porcelain lists>`, leaving out step 0's untracked local files) and commit it on the branch (`git -C <worktree> commit -m "quality-suite: <workstream>"`), with no commit if it changed nothing; that commit overrides the suite's "don't commit" for this branch only. Tell the implementer the suite is done (it doesn't touch its worktree while the suite runs). Check the commit against the file map, the shared files and the contracts, and for unneeded code, as above; a gap goes back to the implementer for one round. Then record in one update to `state.md` the suite's status and, once the check passes, each decision the report lists, as open in the row's note. Ask the user each one, recording the answer in Decisions; send an answer that needs a change to the implementer as a fix, record its fix commit in the note when it lands, and give that commit the plan check and the change-reviewer that fix commits get (Integrate, 5). A decision stays open until it's answered with no change needed, or its fix commit has passed both. A branch reported with a failed check (a `WIP:` commit) goes through the plan check and the suite like any other: the suite's step 7 fixes it or ends INCOMPLETE.
2. **Approve or escalate.**
   - **APPROVED**: quality-suite ended COMPLETE, the plan check passes, and every decision the suite listed is answered, with any change it needed applied, checked and reviewed.
   - **NEEDS-HUMAN**: quality-suite ended INCOMPLETE, the plan check still fails after the round of fixes, or the workstream raised a decision that's genuinely the user's and the user can't answer it now. Leave its branch unmerged and keep its worktree.
   - A workstream that depends on a NEEDS-HUMAN one, or codes against a runtime contract it writes, is held too, as NEEDS-HUMAN (blocked by it). Everything else carries on.
3. **Queue it.** Approved branches merge in the order they were approved, except that a branch coding against a runtime contract another running workstream writes waits until that writer is merged.
4. **Merge the next branch in the queue.** A branch sent back doesn't hold up the others: the next ready branch merges.
   - Check `git status --porcelain --untracked-files=no` is empty (ask the user if it isn't), then `git merge --no-ff --no-commit team/<workstream>`. If git refuses to start the merge (an untracked file in the way, say), show its message to the user, as for a dirty checkout. If it merged without conflicts and changed dependency manifests, lockfiles or code-generation inputs, run the project's install in frozen or CI mode, and its code generation, first. Then run lint in check mode (no autofix), typecheck and tests, in CI mode where the project has one. Rerun a single new failure once before calling it red: it may be flaky.
   - If the checks changed tracked files (`git diff --name-only` lists them: snapshots, generated files), discard those changes with `git checkout -- .`, which keeps the staged merge, and count the merge as red, with those files as the failing output.
   - Green: `git commit --no-edit`.
   - A conflict, or red against the baseline: list the conflicting files (`git diff --name-only --diff-filter=U`), `git merge --abort` (and if you ran the install for this merge, run it again so the integration checkout's dependencies match the integration branch), note the branch's tip, and send it back to its implementer to rebase onto the integration branch and fix, with the conflicting files or the failing output, and the workstreams it conflicts with and their plan paths.
   - The failing branch's implementer makes every integration fix on its own branch. When the fix has to change code another workstream already merged, or a contract, the implementer asks you first; let it go ahead unless the change is a decision for the user. Before it lands, send a changed contract word for word to the implementer of every unmerged workstream that codes against it. If the change then conflicts with a branch not yet merged, that branch rebases like any other conflict.
5. **When a branch comes back,** read `git range-diff --creation-factor=100 <integration branch> <old tip> team/<workstream>`: it shows exactly what changed from the branch you approved, as a diff of each commit's patch. For each resolution the implementer didn't call mechanical, any it called mechanical that edits either side's logic, and any fix commit, start a `dev-flow:change-reviewer` subagent yourself, without a `name`. Its brief: the skills directory; the worktree path, telling it to read files and run git only there; the scope (that range-diff, the files that conflicted, any fix commit); this workstream's plan and the plans of the workstreams it conflicts with. Send its blocking and should-fix findings to the implementer to fix or dispute; that isn't a round. Decide each blocking finding the implementer disputed, as for plan reviews; one that stands sends the branch back as its next round. A branch with no open blocking finding rejoins the queue at its original approval position.
6. **Two rebase rounds per workstream,** then NEEDS-HUMAN, keeping its branch and worktree. A round whose resolution was mechanical and needed no fix commit doesn't count: trivial conflicts in shared files never push a branch to NEEDS-HUMAN.
7. **Start what's unblocked.** After each merge or NEEDS-HUMAN, start any workstream whose dependencies have all merged, as slots allow (step 3). The run is done when every workstream is merged or NEEDS-HUMAN.

You don't implement here either: conflicts and integration breakage go back to the implementers.

## 6. Finish

Do this however the run ends once step 5 has started, including a run that merged nothing.

- Ask every remaining teammate to shut down.
- In the integration checkout (`git branch -d` checks against its `HEAD`), remove each merged workstream's worktree (`git worktree remove`) and branch (`git branch -d`). Both refuse when work would be lost; if one refuses, leave it and say so. Leave NEEDS-HUMAN workstreams' worktrees and branches in place for the user.
- With a separate branch, remove the integration worktree last (`git worktree remove`), keeping its branch for the user.
- If you created the integration branch and nothing merged, delete it (`git branch -d`), switching this checkout back to the original branch first if the branch was created here.
- Don't push or open a pull request; that's the user's part.
- Set the run stage in `state.md` to done.

## Report

End with a short summary. Its first line is the status: "COMPLETE, merged into <branch>, ready to review and push" (for a separate branch, add that it isn't checked out anywhere: `git switch <branch>` to see it), "PARTIAL: N of M merged, K need you", or "INCOMPLETE" with the blocker when the run couldn't start or merged nothing.

- **needs you**, first: per NEEDS-HUMAN workstream, its branch and worktree, why it was held, the open findings, and the decision to make, with your recommendation
- **the breakdown review**, always: rounds, findings by grade, what it changed, or that it was skipped and why
- **cuts**, always: each workstream's Not building items, one line each, copied from its plan, so the user sees every cut without opening the plans; "none" when a plan cut nothing
- workstreams in the order they started, with what each depended on and the teammates that planned, reviewed and built it
- per workstream: APPROVED or NEEDS-HUMAN, plan file, review verdicts and how disputes were settled, quality-suite status, plan-check result, commits merged
- integration: the merge order; per workstream, clean or rebased (rounds, resolution mechanical or reviewed); the baseline and each merge's lint/typecheck/test results
- **follow-ups**: shared files the run pushed past the size limit, and foundation workstreams planners suggested
- anything left unfixed, and any worktree or branch left behind
- the run directory, which holds the plans and `state.md`; it's safe to delete once nothing needs you

## Resume

`/dev-flow:team-do resume` picks up a run whose session ended. Teammates don't survive their lead's session, so every stage restarts with fresh ones from what's on disk: `state.md`, the plans and git.

1. **Find the run.** Look in this checkout's `.claude/team-do/*/state.md` for runs whose stage isn't done, or take the one the task names; skip any `state.md` git tracks (`git ls-files --error-unmatch <path>` succeeds). If several match, ask which. If none match here, look in the other checkouts (`git worktree list --porcelain`, then `<path>/.claude/team-do/*/state.md`) for runs that aren't done; if one is found, name its checkout and stop: resume it from a session there, where its paths and run directory belong. If there's no run anywhere, say so, list the `team/*` branches and `.claude/worktrees/team-*` left behind, mention that a run's state goes with the lead's checkout (in the desktop app, its session's worktree), and stop.
2. **Make sure nothing old is still running.** Run resume in a new session, or in the old lead after `/resume` if it isn't leading another team (one team per session). Rerun step 0's team checks. Ask the user to end the old lead session (unless this is it) and any of its teammates still running: split-pane ones can outlive it in tmux (`tmux ls`). Wait for a yes, unless the task already says they've ended.
3. **Check the integration checkout.**
   - This checkout's integration: `git -C <integration checkout> branch --show-current` must be the recorded integration branch. If it isn't, ask the user, and switch only when tracked files are clean.
   - A separate branch whose worktree is gone: `git worktree prune`, then `git worktree add <path> <recorded integration branch>` (no `-b`), copy the untracked files in, and run the install and code generation.
   - A merge in progress (`git -C <integration checkout> rev-parse -q --verify MERGE_HEAD`): `git merge --abort`, then run the install so its dependencies match the integration branch.
   - Other uncommitted changes to tracked files: ask the user, as in step 5.
4. **Reconcile each workstream with git**, and update `state.md`.
   - **Merged** only by a merge commit: its recorded merge commit is on the integration branch (`git merge-base --is-ancestor <merge commit> <integration branch>`). If none is recorded, look for a first-parent merge since the run's base commit (`git rev-list --first-parent --merges <run base>..<integration branch>`) whose `^2` is its recorded tip, or `team/<ws>`'s tip if the branch exists, and record it. Never decide it from the branch tip alone: a branch with no commits yet sits at its base, which is on the integration branch.
   - Recorded as merged but its merge commit isn't on the integration branch (the branch was reset): ask the user; otherwise treat it as approved, with its recorded tip.
   - A rebase in progress in its worktree (`git -C <worktree> rev-parse --path-format=absolute --git-path rebase-merge`, or `rebase-apply`, exists): `git -C <worktree> rebase --abort`.
   - Note whether its worktree exists, its `git status --porcelain`, and `team/<ws>`'s tip.
   - Rewrite `state.md`'s first line with this session's path to this skill file (and team-do-pr's, in a team-do-pr run): a plugin update may have moved it.
5. **Confirm.** If every workstream is now merged or NEEDS-HUMAN, say so and go straight to Finish. Otherwise show the user each workstream's stage and what resume will do with it. Ask for a go-ahead (with AskUserQuestion), unless the run's options said "just go".
6. **Carry on from step 5's Plan subsection**, skipping its setup (the integration branch, the name checks, the run directory), with fresh teammates. Implementer briefs say the worktree may already exist.
   - **waiting**: as usual, when its dependencies have merged; an existing plan file is given to the planner as a draft to revise.
   - **planning**: a fresh planner, with the plan file as a draft if there is one, then its review.
   - **re-planning**: re-plan as in Implement: a fresh planner with the old plan, the finding and the original base commit, its review, then the implementer in the existing worktree. A paused contract writer stays paused until its revised plan is approved.
   - **plan approved**: the cross-workstream check, then an implementer.
   - **implementing**: a fresh implementer.
   - **reported**: with quality-suite COMPLETE recorded, a clean worktree and no open decisions in its note, approve it (Integrate, 2); with open decisions, ask the unanswered ones (Integrate, 1); an answered one with a fix commit in the note goes to the plan check and the change-reviewer (Integrate, 5), and one without goes to a fresh implementer, told the branch is otherwise complete and to apply only that answer; with INCOMPLETE recorded, NEEDS-HUMAN; quality-suite `running` counts as not run. Otherwise, with a commit on the branch, the plan check and quality-suite (Integrate, 1), on the branch and any uncommitted changes an interrupted suite left in the worktree, sending any gaps to a fresh implementer. With no commit, as implementing.
   - **approved**: if `team/<ws>` is still the approved tip, back in the queue at its approval position; otherwise, as sent back.
   - **sent back**: if `team/<ws>` is still the recorded tip and its worktree is clean, back in the queue at its approval position; the next merge reproduces the conflict or failure and sends it back with fresh details, without adding a round. Otherwise a fresh implementer, started at "When the lead sends your branch back" with the recorded tip as its old tip, finishes and reports; then read the range-diff (Integrate, 5) against the recorded tip.
   - **merged** and **NEEDS-HUMAN**: unchanged.
   - Any branch sent back later in the resumed run goes to a fresh implementer started at "When the lead sends your branch back".
   - Use the recorded baseline. Then Finish and Report as usual; the report says the run was resumed and what was redone.
