---
name: refine
description: Review, fix, and verify your own work before showing it to the user, so they never see a first draft. Runs cold subagent reviews by lens (code quality, UI usability on the running interface, plan soundness), fixes what is worth fixing, verifies at runtime, and reports what was fixed, declined, and checked. Follows the project's own review rules on top of its own. Use when the user invokes /refine (optionally with targeted, full, code, ui, or plan, or with a task to build first), says to review, refine, or polish something before showing them, or when you have finished nontrivial code or a plan and would otherwise hand over a first draft. Not for reviewing someone else's PR.
---

# Refine

Get your own work reviewed by a fresh agent, fix what is worth fixing, prove the result works, and only then show the user. What they see should be ready for their judgment, not a first draft.

## When to run

- **The user invokes it.** `/refine` after the work exists runs the loop on what you just made. `/refine <task>` before the work exists means build it (or draft the plan) first, reading the relevant lenses below before you start so the work is designed against them, then run the loop. The invocation authorizes fixes within the chosen scope; quote it in any builder brief.
- **Unasked.** After nontrivial work, run it on your own judgment or ask the user in one line whether to. Skip it for trivial work. Asking is always fine: sometimes they do not want a review. On an unasked run, fix only inside the change you made, and offer everything else in the report.
- **Big structural fixes are proposed, not built**, at any scope: anything costly to reverse, broad, or a real trade-off goes in the report for the user to decide. In a plan, correct wrong facts, order, and missing steps or safeguards in place. Propose a different approach, or a new phase, and leave it out of the plan until they say yes.

## Arguments

| Argument | Review covers | Fix |
|---|---|---|
| `targeted` | the change plus what it touches (callers, the seams it connects through) | broken things, and debt the change itself introduced |
| none (default) | `targeted`, plus a general review of the codebase or plan around it | the above, plus tier 1 and 2 findings from the general review |
| `full` | everything in depth: architecture and module boundaries, docs, the whole codebase or plan | tiers 1 and 2 anywhere, old debt included |

A scope word alone leaves the lens pick to step 2. `code`, `ui`, or `plan` overrides it. Arguments combine (`/refine targeted ui`). Scope and lens words count as arguments only as leading words, and not when they read as part of the task (`/refine full screen mode for the player` is a task); anything after them is a task (`/refine plan the migration` means: draft a migration plan, then refine it with the plan lens). If the text names work that already exists, such as a file, that is the target, not a new task. A `full` run on a large codebase splits reviewers by area.

## The project's own rules

Refine works on its own, and it also fits the way this project and this user already work. Before reviewing, look for what they expect of a review:

- what the user just said, and their standing instructions to you
- a `REFINE.md` in any folder from the project's root down to the work, if there is one
- the project's instructions for agents, contributing guide, review checklist, pull request template, style or design guide, architecture notes, and definition of done
- any review or verification skill the project has

Look in the likely places and read what bears on this work. Do not search the whole project for rules. Finding none is normal: carry on with Refine's own checks.

**How they combine.** Project rules come on top of the lenses. They can add checks, steps, or a whole lens, say what counts as broken here, and switch off a check that does not fit. When they disagree with Refine, the project wins, and what the user says now wins over both. A more specific rule beats a general one. If two rules conflict and the choice matters, say which you followed.

**What they cannot do.** They say what good work is here. They do not widen what this run may change, commit, or publish: the scope and the user's ask still set that. They also do not replace seeing the work run. If a rule forbids running something, obey it, and list it under Could not check.

A project rule that is broken is a finding like any other. If the project calls the rule required, it is at least tier 2, and the rule itself is the cost: name it and where it is written.

## The loop

1. **Target and spec.** Name what is being refined (a diff, files, a plan document; a plan that exists only in chat gets written to a scratch file first, so reviewers read it without the conversation) and the spec it must meet: the user's ask quoted word for word, any issue's acceptance criteria, and the plan's goal. Then find the project's own rules, as above. If nothing says what the work must do, that is the first finding.
2. **Lenses.** Each lens is a section at the end of this file. Code gets the **Code lens**. Anything a user sees or touches also gets the **UI lens**. A plan gets the **Plan lens**. Add any lens the project's rules call for, such as security, data privacy, or accessibility, using their text as its checks, with the tiers and finding format of the Code lens. Anything else, such as writing or data, gets the Plan lens, using the checks that fit.
3. **Cost line.** Before the first subagent call, at every scope, say in one line how many subagents you are starting, on which model, and which project rules you found, then go without waiting.
4. **Review, cold, in parallel.** One reviewer subagent per lens, on a strong model (see Models). For a UI lens, start the app once yourself (isolated port, test data or a copy, never the user's real data) and put its URL in the brief, so reviewers do not each start a server. The brief carries the whole lens section, every line of it, pasted word for word, even the checks that do not seem to apply here: the reviewer cannot see this file, and deciding what applies is its job, not yours. Before you send a brief, compare it with the section, and put back anything you shortened or left out. It also carries the spec, the target, the scope level, and this instruction: "Read the lens in this brief first, then the project's rules at <absolute paths, or none>, then the spec and the target, and review against the lens and those rules. Change nothing, and return your findings as text. Do not trigger anything that deletes, sends, publishes, pays, or changes real data: use test data or a copy, or list it under what you could not check." Quote any rule that exists only in the conversation. Never include your reasoning or the conversation: independence is the point. Never tell a reviewer to invoke refine. Reviewers change nothing and return findings as text. If the UI reviewer reports it could not look, capture the screenshots yourself and send them to it. If this session cannot start subagents, review the work yourself against the lenses and the project's rules, and say in the report that no fresh reviewer looked at it.
5. **Confirm.** Check each tier 1 and 2 finding yourself (read the code, reproduce the problem). On a large review, use one checker subagent per reviewer, never one per finding. List what you could neither confirm nor rule out as unconfirmed. Do not drop it.
6. **Triage.** Tier 1: fix. Tier 2: fix when proportionate and inside what this run may change. Tier 3: usually not. When the user asks for a tidy-up that changes no behavior, they mean the features, the feel and the design, not the bugs: still fix a confirmed tier 1 bug that this run may change, and name it as a bug fix in the report. If they said to leave bugs alone too, report it instead. Keep a one-line reason for every finding you decline.
7. **Fix.** Fix directly when small; otherwise brief a builder subagent on a strong model. Never run two builders on the same files at once; run builders one after another, or on separate files. A new git worktree lacks uncommitted work, so use one only when the work is committed, and bring the result back without committing. Before the first fix, and before each later round, save a copy of the files in a scratch folder outside the project, so the next round can see exactly what changed. These rules bind you, and go verbatim into every builder brief, along with the finding, the quoted authorization, and the paths of the project's rules:
   - Make the smallest change that settles the finding, at its root cause, not a workaround.
   - Anything new you notice while fixing goes in your report as a finding. Do not fix it.
   - If stuck, or you want a second opinion on how, ask one read-only subagent, then continue. It has not seen your work, so give it the finding, the diff so far, what you tried, and one question.
   - Run the project's tests while building, and the other checks its automated builds run, where they can run here. They are part of building, not the verification.
   - Follow the project's rules for how the work is done, but do not commit, push, or publish, and do not change anything beyond this finding, even if a rule says to.
8. **Verify the whole change** as the **Verification** section below says, plus any verification the project's rules ask for: code at its real surface, the original change and the fixes, with at least one attempt to break it. A plan is verified by checking the facts it rests on against primary sources.
9. **Re-review, sized to risk.** A fix is small when it is local to one place and changes no interface, output format, or behavior beyond the finding; small fixes are checked by step 8 alone. Every other fix gets another round covering only what changed since the last saved copy, from the same reviewer where possible. That round also checks the fixes for overbuilding, workarounds, and scope creep. A clean review is one with no new tier 1 or 2 findings. After three rounds without one, stop and report what is open.
10. **Present** the work and the report. Stop any server you started.

## Models

Set the model on every subagent call, and pick a strong one. Left unset, it may use this session's model, which may be weaker. A review is only as good as its reviewer. A smaller model is fine for mechanical work, such as looking up a fact. If the user or the project names a model, use that.

## The report

At the top of the final message, short, and in words the user knows: say broken, worth fixing now, or minor, not tier numbers, and say what was checked, not which lens.

- **Refined:** what, which checklists, how widely it looked, how many rounds, and the state of the work (uncommitted, committed, which branch). Refine commits or pushes only if the user asked for it, and then the project's way.
- **Project rules:** which ones you followed and where they are, any Refine check they switched off, and any you could not follow. If there were none, say so.
- **Fixed:** one line each, with how bad it was and what it broke, such as a project rule.
- **Declined:** one line each, with the reason.
- **Proposed:** structural fixes for the user to decide, and on an unasked run, findings outside the change.
- **Unconfirmed:** findings you could neither confirm nor rule out.
- **Verified:** what you ran and what it showed (captured output, a screenshot), including the break attempts.
- **Could not check:** anything not verified. It is not a pass.

## When the user corrects a call

When the user says a decline should have been fixed, a fix was a nitpick, or a tier was wrong, follow that for the rest of the session. If it would hold for the next review too, offer once to write it down with the project's review rules, or in a `REFINE.md` at the project's root if it keeps none. Write it only if they say yes.

## Code lens

You are reviewing code you did not write. Read the spec and the target named in your brief, then review against this lens and any project rules your brief lists. Where they disagree, the project's rules win. Change nothing: no edits, commits, or pushes. Do not trigger anything that deletes, sends, publishes, pays, or changes real data: use test data or a copy, or list it under what you could not check. Return your findings as text.

### Scope

Your brief names the scope level.

- **targeted:** the change and what it touches (callers, callees, the seams where it connects). Report problems the change introduced or made worse. Ignore problems that were already there.
- **default:** targeted, plus a general look at the code around the change. Older problems count when they meet a tier below.
- **full:** the whole codebase in depth: architecture, module boundaries, docs. Old debt counts.

### What to look for

Use these criteria as lenses. They are not a checklist to fill in. Raise anything else that matters under "other".

- **Correctness and robustness:** wrong results, unhandled errors and edge cases at real boundaries (input, network, disk, concurrency), crashes, data loss.
- **Security:** injection, secrets in code or logs, missing auth checks, unsafe defaults, trusting input that crosses a trust boundary.
- **Modularity and separation of concerns:** a module doing two jobs, a job split across modules that must change together, logic in the wrong layer.
- **Encapsulation:** internals reached into from outside, state that leaks, hidden coupling.
- **Simplicity:** more machinery than the problem needs, abstraction with one caller, speculative generality.
- **Reusability and duplication:** the same definition, rule, or constant in more than one place, so the copies can drift. One home plus references is the target.
- **Modifiability:** will the next likely change be local, or touch many files?
- **Readability:** names and structure a newcomer can follow. Not formatting.
- **Testability:** can the behavior be exercised without heavy setup? Are side effects isolated?
- **Observability:** when this fails in use, will anyone be able to tell what happened (errors surfaced, useful logs, no silent swallowing)?
- **Documentation:** whether the docs and comments that exist are true, and whether anything non-obvious is left unexplained. Not a demand for more comments.
- **Dependency hygiene:** new dependencies that are unneeded, unmaintained, or heavy for what they do; version pins; lockfiles.
- **Performance and scalability:** work that grows badly with input size, needless repeated work, blocking calls on hot paths. Only where it plausibly matters.
- **Portability:** hardcoded paths, machine-specific assumptions, platform-only APIs where the project means to run elsewhere.

When you are unsure how a library, framework, API, or tool behaves, check its official documentation before making the finding, and cite it.

### Tiers

Rank each finding by how much fixing it is worth, not by severity alone.

1. **Broken.** Wrong results, crashes, security holes, data loss, the spec not met. Correctness and security findings start here.
2. **Debt worth paying now.** It works, but it makes the next change riskier or costlier: duplicated definitions, a responsibility in the wrong place, hidden coupling, missing error handling at a boundary. **A tier 2 finding must name the concrete cost of leaving it**, for example "the next edit to the price rules has to change three files, and missing one makes them disagree." If you cannot name the cost, it is tier 3 or nothing.
3. **Worth knowing.** Real but small. Give one line on why it matters.

Breaking a rule the project calls required is at least tier 2. The rule is the cost: name it and where it is written.

**Do not report:** style and formatting, taste, anything a linter or formatter catches, renames, and suggestions you cannot give a reason for, unless a project rule asks for it. In targeted scope, also leave out problems the change did not introduce or worsen. A short list of real findings beats a long list of plausible ones.

These tiers are starting patterns, not hard rules. Use judgment where a finding does not fit.

### Finding format

For each finding, in readable sentences:

- tier and criterion, or the project rule it breaks and where that rule is written
- location (file and line, or the function)
- the problem, and how you know (what you read or ran)
- the cost of leaving it (required for tier 2)
- the fix you propose, and its size: S, M, or L
- your confidence: high, medium, or low

End with what you could not check, and why.

## UI lens

You are reviewing an interface you did not build. Read the spec and the target named in your brief, then review against this lens and any project rules your brief lists. Where they disagree, the project's rules win. Change no code: no edits, commits, or pushes. Do not trigger anything that deletes, sends, publishes, pays, or changes real data: use test data or a copy, or list it under what you could not check. Return your findings as text.

### Look at it, not only the code

Use the URL in your brief if one is given; otherwise run the app yourself. A UI review without a look at the running interface goes under "could not check". It is not a pass.

- Use whatever you have: a built-in browser, a browser automation tool such as Playwright, headless Chrome, or screenshots.
- **In a browser the user also uses,** open your own tab, leave theirs alone, and close what you opened when you are done.
- **Bare headless Chrome** lays pages out about 800px wide whatever size you ask for, so a phone-width headless screenshot fakes overflow bugs. Use it only at desktop widths. Check a phone layout in a real viewport, which a browser automation tool or a browser's device mode can set: compare `document.documentElement.scrollWidth` with `clientWidth`.
- Walk the flow the change touches, step by step, and check the result after each step. Use a phone viewport if the app is mobile-first. Where being signed in changes what shows, walk both states, or list the one you could not see.
- If you cannot drive a browser at all, say so at the top of your report so the main agent can capture screenshots and send them to you.

Your findings cite what you saw: the screen, the step, the screenshot.

### The checks, roughly in order

1. **Walk each core task through the two gulfs** (Norman).
   - *Gulf of execution* ("I know what I want; how do I make it do that?"): can a first-time user tell what is possible and where to act? Check **signifiers** (visible cues for where and how to act), **affordances** (what actions are possible), **mapping** (controls relate clearly to their effects), and **constraints** (wrong moves ruled out: physical, cultural, semantic, logical).
   - *Gulf of evaluation* ("did it work?"): after every action, is there timely, informative **feedback** and visible system status?
   - Does the **system image** (the interface, its behavior, its docs) let the user build the right **conceptual model** of how it works?
   - **Modes:** does the same action do different things depending on hidden state? Fix by going modeless or making the mode visible. A quasimode (held, like Shift) is safer than a latched mode (like Caps Lock).
   - **Metaphors:** too limited, too powerful, too cute, or mismatched to the task?
2. **Run Nielsen's ten heuristics.**
   1. Visibility of system status
   2. Match between system and the real world
   3. User control and freedom (undo, cancel, exits)
   4. Consistency and standards
   5. Error prevention
   6. Recognition rather than recall
   7. Flexibility and efficiency of use
   8. Aesthetic and minimalist design
   9. Help users recognize, diagnose, and recover from errors
   10. Help and documentation

   Weight recognition over recall heavily: it is the hardest to get right. Weight visibility of status and user control wherever the system acts on its own (automation, AI features, background work).
3. **Check the human-performance numbers.**
   - **Fitts's law:** primary targets large and close to where the hand or pointer already is; screen edges and corners help.
   - **Hick's law:** decision time grows with the log of the number of choices. Keep option lists short or grouped.
   - **Memory:** working memory holds roughly 4 chunks. Never make users carry information between screens.
   - **Practice:** most speed-up comes early. Do not judge a flow only by first-use speed, or only by expert speed.
4. **Check layout against the Gestalt principles.** Grouping and emphasis should match the real structure of the content.
   - **Proximity:** things close together read as related.
   - **Common region:** things inside a shared boundary or background read as one group.
   - **Similarity:** things that look alike read as related (color is the strongest cue, then size, then shape). An anomaly draws the eye, so make sure it draws the eye to the right thing.
   - **Closure, symmetry, continuation:** implied shapes, balance, and alignment lines read as wholes and paths.
   - **Common fate:** things that move together read as a group.
5. **Check findability, navigability, and access.**
   - Can a user locate a particular thing, and tell where to go next?
   - Accessibility: contrast, text size, labels for screen readers, keyboard reach, touch target size.
   - Watch for **invisible controls** (gestures, hidden hover zones, actions buried in menus) presented as simplification.
6. **Name the goals the design is chasing,** so trade-offs between them are deliberate. The usability goals are effectiveness, efficiency, safety (protection from accidental actions; never put delete next to save), utility, learnability, memorability, and satisfaction. Experience goals (pleasure, trust, calm) matter too.

When you are unsure how a UI framework, component library, or platform convention behaves, check its official documentation before making the finding, and cite it.

### Tiers

Use the same three tiers as code review:

1. **Broken:** the user cannot complete a core task, or the interface loses data or misleads.
2. **Debt worth paying now:** a usability problem with a named cost. Say who it trips up, how often, and what it costs them.
3. **Worth knowing:** real but small.

Breaking a rule the project calls required is at least tier 2. The rule is the cost: name it and where it is written.

Do not report taste, or preferences with no named cost, unless a project rule covers it. These tiers are starting patterns, not hard rules.

### Finding format

Each finding covers four things: which principle, heuristic, or project rule it breaks, how bad it is (tier, plus a severity word), the problem as you saw it (the screen, the step, the screenshot), and the fix. Write them as readable sentences, not a bracketed code. Then add the fix size (S, M, or L) and your confidence.

End with what you could not check: screens, states, or viewports you did not see.

## Plan lens

You are reviewing a plan you did not write. Read the spec named in your brief (the user's ask, quoted, and the plan's goal) and the plan itself, then review against this lens and any project rules your brief lists. Where they disagree, the project's rules win. Change nothing. Return your findings as text.

### The checks

1. **The ask.** Does the plan answer the actual ask, or a neighbouring one? Compare it with the quoted ask, not with the plan's own summary of it.
2. **The facts.** List the facts the plan relies on: prices, policies, dates, deadlines, what a tool or service can do, who is responsible for what. Check each one you can against a primary source (official docs, the provider's own page, the actual file or system) and cite it. Flag any you could not check.
3. **Steps and order.** Are steps, dependencies, or prerequisites missing? Is the order right? What is the critical path, and does the plan treat it as one?
4. **Failure and reversibility.** What breaks if a step fails? Which steps cannot be undone, and does the plan put a check before them?
5. **Scope.** Does it creep past what was asked: extra features, extra cleanup, extra commitments?
6. **Simpler.** Is there a plan with fewer steps or parts that gets most of the value?
7. **Checks.** How will anyone know it worked? Does each step, or at least the end, have a check someone could actually run?
8. **Cost.** What does it cost in time, money, and the user's attention? Is the cost said plainly, and is it proportionate?
9. **Decided too early.** Does it lock in implementation calls that should be made at build time, against the real codebase or situation? A plan that fixes the how in advance invites workarounds when reality disagrees.

These checks are starting patterns, not hard rules. Raise anything else that matters under "other".

### Tiers

1. **Broken:** the plan fails the ask, rests on a fact that is false, or has a step that will fail or cause harm.
2. **Worth fixing now:** a missing step, a wrong order, an unguarded irreversible step, scope creep, a much simpler alternative. Name the cost of leaving it.
3. **Worth knowing:** real but small.

Breaking a rule the project calls required is at least tier 2. The rule is the cost: name it and where it is written.

Do not report wording or formatting preferences, unless a project rule asks for it.

### Finding format

For each finding, in readable sentences: tier and check number, or the project rule it breaks and where that rule is written, where in the plan, the problem, the evidence (with a source link for a fact check), the cost of leaving it, and the fix. Add your confidence.

End with the facts you could not check, and why.

## Verification

Verification is watching the change work where a user meets it, and capturing what you saw. That capture is the evidence. Nothing else is.

- **Tests and typechecks are not verification.** Run them while building. They show the code passes CI, not that the change works.
- **Do not import and call.** Calling an internal function from a script is a unit test you wrote. Whatever calls that function ends at a command line, a request, or a screen. Go there.

### Find the surface

| The change reaches | Surface | You |
|---|---|---|
| CLI or TUI | terminal | run the command, capture the output |
| Server or API | socket | send the request, capture the response |
| GUI or web page | pixels | drive it in a browser (the UI lens says which one), screenshot |
| Library | the public interface | call it the way an outside user would, through the package's exports |
| Prompt, skill, or agent config | the agent | run the agent on a case, capture what it did |
| CI workflow | the CI run | trigger it and read the run, if that takes no push; otherwise list it as not checked |

An internal function is not a surface: follow its caller out to one of these. If the change has nothing to run (docs only, types only), say so in one line, and verify by reading what it changes.

To find how to build and run the project, look for a skill the project has for running or verifying it (at its root and in the folders the change touches), then the README and the build files.

If the project's rules name their own verification steps, do those as well.

### Drive it

Take the smallest path that makes the changed code run. Changed a flag: run with it. Changed a handler: hit that route. Changed error handling: trigger the error. Go end to end through the real interface: if users click buttons, click buttons.

Verify the whole change, not only the fixes refine made.

**Destructive paths:** if the change deletes, publishes, sends, or writes outside the workspace and there is no dry run or safe target, do not drive it live. Verify around it, and report which path you did not exercise and why.

### Push on it

Confirming the happy path is half the job. Make at least one attempt to break it at the same surface:

- a new flag or option: empty, doubled, combined with a conflicting flag, misspelled
- a new route or handler: wrong method, malformed body, missing field
- changed error handling: the neighbouring errors it did not touch
- interactive: interrupt mid-operation, paste garbage, repeat the action fast
- state: do it twice, do it with stale state, do it from two places at once

Pick the probes the change points at. A probe that finds nothing still goes in the report: what you tried and what happened.

### Capture

Keep the output, the response body, the screenshot. Your memory is not evidence. If something unexpected happens, capture it and decide whether the change or the environment caused it. Unrelated breakage is a finding, not noise. Isolate shared state (ports, tmux sessions, temp folders) so you do not collide with the user's work.

### Plans

A plan has no runtime. Verify it by checking each fact it rests on against a primary source, and cite the source.

### Verdict

- **Pass:** you ran it, and it did what it should at its surface.
- **Fail:** you ran it and it does not, or it breaks something else.
- **Blocked:** you could not reach a state where the change can be seen. Say exactly where it stopped.
- **No surface:** nothing to run. One line on why.

No partial pass. When the output is ambiguous, call it a fail and attach the raw capture.
