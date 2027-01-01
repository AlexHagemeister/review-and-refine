---
name: refine
description: Review, fix, and verify your own work before showing it to the user, so they never see a first draft. Runs cold subagent reviews by lens (code quality, UI usability on the running interface, plan soundness), fixes what is worth fixing, verifies at runtime, and reports what was fixed, declined, and checked. Follows the project's own review rules on top of its own. Use when the user invokes /refine (optionally with targeted, full, code, ui, or plan, or with a task to build first), says to review, refine, or polish something before showing them, or when you have finished nontrivial code or a plan and would otherwise hand over a first draft. Not for reviewing someone else's PR.
allowed-tools: "Read(/${CLAUDE_SKILL_DIR}/**)"
---

# Refine

Get your own work reviewed by a fresh agent, fix what is worth fixing, prove the result works, and only then show the user. What they see should be ready for their judgment, not a first draft.

## When to run

- **The user invokes it.** `/refine` after the work exists runs the loop on what you just made. `/refine <task>` before the work exists means build it (or draft the plan) first, reading the relevant lens files before you start so the work is designed against them, then run the loop. The invocation authorizes fixes within the chosen scope; quote it in any builder brief.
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
2. **Lenses.** Code gets [code.md](code.md). Anything a user sees or touches also gets [ui.md](ui.md). A plan gets [plan.md](plan.md). Add any lens the project's rules call for, such as security, data privacy, or accessibility, using their text as its lens file, with the tiers and finding format in [code.md](code.md). Anything else, such as writing or data, gets [plan.md](plan.md), using the checks that fit.
3. **Cost line.** Before the first subagent call, at every scope, say in one line how many subagents you are starting, on which model, and which project rules you found, then go without waiting.
4. **Review, cold, in parallel.** One reviewer subagent per lens, on a strong model (see Models). For a UI lens, start the app once yourself (isolated port, test data or a copy, never the user's real data) and put its URL in the brief, so reviewers do not each start a server. The brief carries the spec, the target, the scope level, and this instruction: "Read <absolute path to the lens file> first, then the project's rules at <absolute paths, or none>, then the spec and the target, and review against the lens file and those rules. Change nothing, and return your findings as text. Do not trigger anything that deletes, sends, publishes, pays, or changes real data: use test data or a copy, or list it under what you could not check." Take the lens path from this skill's base directory. Quote any rule that exists only in the conversation. Never include your reasoning or the conversation: independence is the point. Never tell a reviewer to invoke refine. Reviewers change nothing and return findings as text. If the UI reviewer reports it could not look, capture the screenshots yourself and send them to it. If this session cannot start subagents, review the work yourself against the lens files and the project's rules, and say in the report that no fresh reviewer looked at it.
5. **Confirm.** Check each tier 1 and 2 finding yourself (read the code, reproduce the problem). On a large review, use one checker subagent per reviewer, never one per finding. List what you could neither confirm nor rule out as unconfirmed. Do not drop it.
6. **Triage.** Tier 1: fix. Tier 2: fix when proportionate and inside what this run may change. Tier 3: usually not. Keep a one-line reason for every finding you decline.
7. **Fix.** Fix directly when small; otherwise brief a builder subagent on a strong model. Never run two builders on the same files at once; run builders one after another, or on separate files. A new git worktree lacks uncommitted work, so use one only when the work is committed, and bring the result back without committing. Before the first fix, and before each later round, save a copy of the files in a scratch folder outside the project, so the next round can see exactly what changed. These rules bind you, and go verbatim into every builder brief, along with the finding, the quoted authorization, and the paths of the project's rules:
   - Make the smallest change that settles the finding, at its root cause, not a workaround.
   - Anything new you notice while fixing goes in your report as a finding. Do not fix it.
   - If stuck, or you want a second opinion on how, ask one read-only subagent, then continue. It has not seen your work, so give it the finding, the diff so far, what you tried, and one question.
   - Run the project's tests while building, and the other checks its automated builds run, where they can run here. They are part of building, not the verification.
   - Follow the project's rules for how the work is done, but do not commit, push, or publish, and do not change anything beyond this finding, even if a rule says to.
8. **Verify the whole change** per [verify.md](verify.md), plus any verification the project's rules ask for: code at its real surface, the original change and the fixes, with at least one attempt to break it. A plan is verified by checking the facts it rests on against primary sources.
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
