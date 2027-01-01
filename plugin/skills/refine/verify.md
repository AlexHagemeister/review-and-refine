# Verification

Verification is watching the change work where a user meets it, and capturing what you saw. That capture is the evidence. Nothing else is.

- **Tests and typechecks are not verification.** Run them while building. They show the code passes CI, not that the change works.
- **Do not import and call.** Calling an internal function from a script is a unit test you wrote. Whatever calls that function ends at a command line, a request, or a screen. Go there.

## Find the surface

| The change reaches | Surface | You |
|---|---|---|
| CLI or TUI | terminal | run the command, capture the output |
| Server or API | socket | send the request, capture the response |
| GUI or web page | pixels | drive it in a browser (see ui.md for which one), screenshot |
| Library | the public interface | call it the way an outside user would, through the package's exports |
| Prompt, skill, or agent config | the agent | run the agent on a case, capture what it did |
| CI workflow | the CI run | trigger it and read the run, if that takes no push; otherwise list it as not checked |

An internal function is not a surface: follow its caller out to one of these. If the change has nothing to run (docs only, types only), say so in one line, and verify by reading what it changes.

To find how to build and run the project, look for a skill the project has for running or verifying it (at its root and in the folders the change touches), then the README and the build files.

If the project's rules name their own verification steps, do those as well.

## Drive it

Take the smallest path that makes the changed code run. Changed a flag: run with it. Changed a handler: hit that route. Changed error handling: trigger the error. Go end to end through the real interface: if users click buttons, click buttons.

Verify the whole change, not only the fixes refine made.

**Destructive paths:** if the change deletes, publishes, sends, or writes outside the workspace and there is no dry run or safe target, do not drive it live. Verify around it, and report which path you did not exercise and why.

## Push on it

Confirming the happy path is half the job. Make at least one attempt to break it at the same surface:

- a new flag or option: empty, doubled, combined with a conflicting flag, misspelled
- a new route or handler: wrong method, malformed body, missing field
- changed error handling: the neighbouring errors it did not touch
- interactive: interrupt mid-operation, paste garbage, repeat the action fast
- state: do it twice, do it with stale state, do it from two places at once

Pick the probes the change points at. A probe that finds nothing still goes in the report: what you tried and what happened.

## Capture

Keep the output, the response body, the screenshot. Your memory is not evidence. If something unexpected happens, capture it and decide whether the change or the environment caused it. Unrelated breakage is a finding, not noise. Isolate shared state (ports, tmux sessions, temp folders) so you do not collide with the user's work.

## Plans

A plan has no runtime. Verify it by checking each fact it rests on against a primary source, and cite the source.

## Verdict

- **Pass:** you ran it, and it did what it should at its surface.
- **Fail:** you ran it and it does not, or it breaks something else.
- **Blocked:** you could not reach a state where the change can be seen. Say exactly where it stopped.
- **No surface:** nothing to run. One line on why.

No partial pass. When the output is ambiguous, call it a fail and attach the raw capture.
