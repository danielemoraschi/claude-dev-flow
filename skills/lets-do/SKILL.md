---
name: lets-do
description: Start planning a new piece of work with the user's standing defaults - the clean-code and code-modularizer skills read up front and applied throughout the plan, and a /quality-suite pass as a quality gate. Invoked as /dev-flow:lets-do followed by the task; anything the user says in the task overrides these defaults.
---

# Let's do

The task: $ARGUMENTS

If no task is given, ask what to do before anything else.

## First: read the two skills, every time

Your first tool calls, before reading any project code, read these two files in full:

- `${CLAUDE_SKILL_DIR}/../clean-code/SKILL.md`
- `${CLAUDE_SKILL_DIR}/../code-modularizer/SKILL.md`

Do this on every run, even if you read them earlier in this conversation: earlier reads may have been compacted into a summary, and a summary isn't the guidance. Read them as guidance while planning; don't invoke them as skills or run their workflows on the existing code now. (The quality gate later invokes them as steps of the quality suite, which is different.)

Then say in one line that you read them, with each file's line count, so the user can see it happened. If a file can't be read, stop and say so instead of planning without it.

## As little code as possible

This comes before everything else here, clean-code and code-modularizer included: do the whole job with as little code as possible, in the simplest design that works (KISS, YAGNI).

- **Scope first.** Before designing, list where the change must reach: callers, tests, fixtures, config, exports, and what it could break for users (data lost or exposed, callers that stop working). That's the scope; extra features aren't.
- **Start from the plainest version.** Before any structure, work out the simplest design that does what was asked, often a function and a query rather than a set of classes, and estimate its lines. That is the plan. Add to it only what the task, the project's own rules or the never-cut list below forces.
- **For each piece, take the first option that fully works:**
  1. Does it need to exist? If nobody asked for it, it goes in Not building.
  2. Is it already in this codebase (a helper, component, service, pattern)? Use it the way the surrounding code does.
  3. Is it in the standard library or the platform? Use it, unless the project has its own.
  4. Is it in a dependency that's already installed? Use it. Never add a dependency for a few lines.
  5. Can it be one line a reader gets at a glance? One line.
  6. Otherwise, the minimum code that works.
- No abstraction, wrapper, option, configuration or "for later" code nobody asked for, and no class or layer that only passes a call along: it goes in its caller. Keep the structure the codebase already has, with as few pieces as it allows. Deleting beats adding. Between options of equal size, take the one that's correct on edge cases.
- Be lazy about the solution, never about the change: every caller, test and fixture the change breaks is part of the plan.
- Fix the cause, not the symptom, when the cause is in reach (inside the files and scope the task allows). A workaround that hides a failure (a special case, a swallowed error, a retry around a bug) only when the cause is out of reach or the user agrees; then list the workaround in the plan, with the real fix in Not building as a follow-up. Handling at a boundary that is the right place for it (validation at a trust boundary, a retry for a genuinely unreliable network call) isn't a workaround. In a team-do workstream, a cause outside your files goes to the lead.
- **Rare cases earn their code.** Before adding a protection (a retry, a lock, a limit, a fallback), ask what happens without it and how likely that is. If it's rare and the harm is minor or recoverable, leave it out and list it in Not building.
- Never cut validation at trust boundaries, error handling that prevents data loss, security, accessibility, or anything the user asked for. Build each in its plainest form: the fewest checks that close the hole.

## Build the plan with them embedded

Their content should shape the plan itself, and the plan should show where it did. A line saying "follow clean-code" or "apply code-modularizer" applies nothing; a plan that's merely tidy doesn't show the skills were used either. Give the plan this shape, so the decisions are visible in it and a missing one shows:

- **Plainest version**, first: the simplest design that does the job, in two or three lines, with its estimated new lines of code; then this plan's own total (the file map's growth, source and test lines counted separately). For everything that makes the plan bigger, one line: what it adds, roughly how many lines, and what forces it (the task, a project rule or the never-cut list). If nothing does, cut it.
- **Design decisions**, next: the clean-code and modularity decisions this plan makes, one per line, each with the rule it applies (from the skill, in a few words) and the step where it lands. For example:
  - *`options.ts` split out of `map.ts`, so `map.ts` stays composition only*: code-modularizer, one concept per file. Step 2.
  - *`checkAttachable` renamed `resolveAttachable`, since it now returns the element*: clean-code, a name says what it does. Step 1.
  - *Invalid options throw `invalid-input` at the boundary, not a `TypeError` deep inside*: clean-code, handle errors in one clear place, with context. Step 2.
  - *Options reported through the existing `fail.ts` helpers instead of a new validator*: as little code as possible, reuse what exists. Step 2.

  Cover every file the change creates or grows, the main new functions and types, and the error handling. A decision listed here with no step carrying it, or a step making a structural choice not listed here, means the plan isn't finished. Keeping something in one place is a decision too, and a plain plan may have only one or two.
- **Not building**, after the design decisions: what the plan deliberately leaves out (features, options, flexibility, "for later" code, rare cases with what happens when one occurs), one line each, so the user can veto a cut. Write "nothing" if nothing was cut.
- **File map**, before the steps: every new or changed file, with the one concept it holds, its current size (measure existing files with `wc -l`, don't guess) and its expected size after the change. Any file that would pass the modularizer's limits gets split as a step of this plan, not afterwards.
- **Complexity**, after the file map: the signals this plan hits, each with the step it comes from, or "none". It decides how the plan is reviewed (Independent review). The signals:
  - a public API, data or migrations;
  - a security surface (quality-suite step 3's list, kept in step with it: auth, permissions, sessions or secrets; untrusted input; shell, file paths or query building; network; new or upgraded dependencies, build or CI configuration);
  - a new module other code will depend on, or a new public entry point, abstraction or contract;
  - wide reach (many files or callers);
  - concurrency, lifecycle or state;
  - a real design choice the plan makes (two reasonable options with trade-offs; not one the user already settled).
- **Each implementation step** says, besides what it does:
  - *Structure*: which files it creates or changes, and what it extracts or keeps out of each one.
  - *Code*: the functions and types it adds or changes, named intention-revealingly, each doing one thing, with few arguments and no boolean flags or hidden side effects.
  - *Reuses*: what the step uses instead of writing new code (an existing helper, component or pattern in the codebase, a standard-library or platform feature, an installed dependency), each named with where it lives; or "nothing to reuse" and what it checked. A step that writes something the codebase already has isn't planned yet.
  - *Errors*: how the step's failure cases are handled and where, in the project's idiom.
  - *Tests*: the tests that prove the step, named for the behavior they check.
- **Carrying out this plan**, after the steps and before the quality gate, word for word, so it's in front of whoever implements the plan: "While carrying out the steps above (not during the quality gate, which follows its own rules): write as little code as possible, and add no helper, class, option or protection this plan doesn't name unless a step can't work without it. If the code shows this plan is wrong in a way that changes a design decision, the file map or a contract, stop and get the plan revised before continuing. In a team-do workstream, message the lead and wait. Otherwise, revise the plan, have a fresh `dev-flow:plan-reviewer` subagent with no focus review the revision, plus one with focus security if the revised Complexity line has the security signal (brief: the task, the revised plan, what changed and why, the skills directory `${CLAUDE_SKILL_DIR}/..` and the base commit; fix or dispute its findings), and get the user's OK. Smaller deviations: adapt in the plan's spirit and note them in your final report."

A step whose structure, code or reuses line is vague ("clean up as needed", "helpers", "a utils file", "reuse where possible") isn't planned yet. Where the project's CLAUDE.md sets its own rules (file-size limits, layering, naming), those win over the skills' generic advice.

## Second pass

Go over the plan again against the code, as a reviewer rather than its author, and fix what you find in place:

- Every file, function, type and command the plan names exists, or is clearly marked as new.
- The design decisions name each clean-code and modularity decision with its rule and step, and every step's structural choices appear there.
- The file map is measured, and no file in it passes the modularizer's limits or holds more than one concept.
- Every step has concrete structure, code, reuses, errors and tests lines.
- Each step is small enough to implement and verify on its own.
- The Complexity line lists every signal the plan hits.
- The plan can't be made smaller: for each new class, file, function, layer and protection, imagine it gone. If everything the task asked for still works, and nothing on the never-cut list is lost, cut it. Then bring the Plainest version totals up to date.
- Each step's Reuses line names what it reuses, and nothing a step writes already exists in the codebase, the standard library or an installed dependency (search before you accept "nothing to reuse"); Not building names the cuts; every caller, test and fixture the change breaks is in a step.

## Independent review

Then have the plan attacked by someone who didn't write it. Skip this only when the task says "no plan review", or the plan is trivial (one small step in one file, with no new functions or types); say which.

1. Start `dev-flow:plan-reviewer` agents as subagents, each without a `name` (with agent teams enabled, a named subagent launches as a teammate), all in one message so they run in parallel. Choose them by the plan's Complexity line: two or more signals besides security get one with focus *correctness* and one with focus *scope and simplicity*; fewer get one with no focus; and either way, the security signal adds one with focus *security*. Each brief: its focus (or none), the task in the user's words plus the decisions made so far, marking which ones the user made, the full plan (its text, or the plan file's path), the skills directory `${CLAUDE_SKILL_DIR}/..`, and the base commit (`git rev-parse HEAD`). If that agent type isn't available in this session (a plugin update only loads agents after a restart), start an unnamed general-purpose subagent in its place, told to read `${CLAUDE_SKILL_DIR}/../../agents/plan-reviewer.md` and act as that agent, including its tool limits (don't edit, write or create files), with the same brief. If neither is possible, say the review was skipped and why.
2. For each finding, fix it in the step it concerns (and in the design decisions and file map if they change), or dispute it with a reason grounded in the code. "Not worth its code" is such a reason for a rare case whose harm is minor or recoverable: say what happens and how likely it is, and list it in Not building. Fix with as little code as possible, and update the Plainest version totals when a fix grows the plan. Never add fixes as notes at the end: the steps stay the only source of truth. With several reviewers, fix a problem they share once; when two findings conflict, choose one and dispute the other with the reason.
3. If any blocking finding was fixed or disputed, start one fresh reviewer the same way, with no focus, adding every round-1 finding and your response to each, so a disputed one is judged by a reviewer rather than by you, and a fix for one focus is checked against every lens. Two rounds at most. Whenever you accept, or a reviewer upholds, that the plan missed the security signal and no security reviewer has run yet, start one with focus *security*: with round 2 if it's still to come, otherwise as an extra pass, after which a blocking finding you dispute goes to the user. If the user asks for another review pass, start a fresh reviewer whose brief says the user asked for it, with the earlier rounds' findings; it's extra to the two rounds, and a blocking finding you dispute after it goes to the user.
4. End the plan with a short **Review** section: rounds run, the reviewers and their focuses, findings by grade, what changed, and anything you disputed and why.

## Quality gate

Add a quality-suite pass to the plan's quality gates (add a quality-gates section if the plan has none), to run on the finished change before it's committed and merged. This one is a gate to run, not guidance to embed. Write it in the plan word for word, so it survives after this skill has left the context: "Invoke `dev-flow:quality-suite` with the Skill tool on the finished change (args `lite` for the lite gate, plus "chosen by size" or "the user's choice" as this plan marks it). Doing its steps yourself isn't the gate; don't say the change went through the quality suite until that run reports COMPLETE."

If the task names one ("use quality-suite-lite", "full quality-suite"), use it and write the gate as **the user's choice**. Otherwise choose from the plan itself, write the gate as **chosen by size**, and give the reason in one line:

- **lite** (`dev-flow:quality-suite` with args `lite`) when the file map shows a small, contained change: roughly under 100 changed lines, a handful of files, and no new modules.
- **full** (`dev-flow:quality-suite`) otherwise, and always when the change is risky whatever its size: a public API, data or migrations, or anything the user calls critical.

The user approves the choice with the plan. If lite was chosen by size and the finished change turns out bigger than planned, the lite run switches to the full suite on its own; lite as the user's choice stays lite.

## Overrides

The user's own words win. If the task says to drop or change any default (e.g. "ignore code-modularizer", "no quality-suite", "use quality-suite-lite", "full quality-suite", "skip clean-code", "no plan review", "question the scope"), follow that instead. "Question the scope" means: before planning, push back on any part of the task the need doesn't justify, as questions to the user with your recommendation, then plan what they confirm.
