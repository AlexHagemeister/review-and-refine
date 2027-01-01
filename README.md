<div align="center">

<img src="https://raw.githubusercontent.com/AlexHagemeister/review-and-refine/pictures/icon.png" width="88" alt="">

# Review and Refine

**Claude checks and fixes its own work before you see it**

A fresh reviewer goes over the work, Claude fixes what's worth fixing,<br>
then tries the result for real. It follows your project's own review rules too.

[![License: MIT](https://img.shields.io/badge/license-MIT-7a4fd0?style=for-the-badge)](LICENSE)
[![Claude Code plugin](https://img.shields.io/badge/Claude_Code-plugin-7a4fd0?style=for-the-badge)](#install)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-buy%20me%20a%20coffee-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/V1N723QW1K)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/AlexHagemeister/review-and-refine/pictures/example-dark.webp">
  <img src="https://raw.githubusercontent.com/AlexHagemeister/review-and-refine/pictures/example-light.webp" alt="After /refine ui, Claude reports what it fixed on a notes page: saved notes that never appeared, a button that deleted everything without asking, and a page too wide for phones. It says what it tested, what it couldn't check, and asks one question.">
</picture>

<sub>From a real report, shortened, on a small test page with its own review rules.</sub>

</div>

## Install

Paste this into Claude Code:

```
Install the Review and Refine plugin for me: https://github.com/AlexHagemeister/review-and-refine
```

Then start a new session, and type `/refine` after Claude makes something.

<details>
<summary><b>Install it yourself</b></summary>

**In the desktop app:** click **+** next to the prompt box, then Plugins. Choose Add marketplace, enter `AlexHagemeister/review-and-refine`, then choose Add plugin.

**In a terminal session of Claude Code:**

```
/plugin marketplace add AlexHagemeister/review-and-refine
/plugin install review-and-refine@review-and-refine
```

**Turn on updates.** They are off by default. In a terminal session, type `/plugin`, go to Marketplaces, choose `refine`, and turn on auto-update.

</details>

<details>
<summary><b>Make it your own</b></summary>

To add your own checks, you don't need to change the plugin. Write them in your project, as described [below](#it-follows-your-projects-rules).

To change how the plugin itself works, skip installing it, copy the [`review-and-refine/skills/refine`](review-and-refine/skills/refine) folder into `~/.claude/skills/`, and edit your copy. It won't update itself, so your changes stay.

</details>

<details>
<summary><b>Steps for Claude</b></summary>

If someone gave you this page and asked you to install the plugin:

1. Run these two. `${CLAUDE_CODE_EXECPATH:-claude}` finds Claude Code even when `claude` isn't on the path, as in the desktop app.

   ```sh
   "${CLAUDE_CODE_EXECPATH:-claude}" plugin marketplace add AlexHagemeister/review-and-refine
   "${CLAUDE_CODE_EXECPATH:-claude}" plugin install review-and-refine@review-and-refine
   ```

2. Run `"${CLAUDE_CODE_EXECPATH:-claude}" plugin list`. It should show `review-and-refine@review-and-refine` as enabled. If a step failed, show them the error.
3. Tell them it is installed, that it starts working in their next new session, and that they use it by typing `/refine` after you make something. Automatic updates are off unless they turn them on, as described above.

</details>

## How it works

1. **Claude writes down what the work has to do,** in your own words, and finds your project's review rules.
2. **A fresh reviewer checks it.** It's a separate Claude that sees your request and the work, but not the conversation, so it isn't inclined to agree.
3. **Claude confirms each problem and fixes what's worth fixing.** Unless something is broken or breaks one of your rules, the reviewer has to say what leaving it would cost, so you don't get a pile of nitpicks. Big changes of approach are suggested to you, not made.
4. **It tries the result the way a person would,** and tries to break it. Passing tests isn't enough.
5. **You get the work and a short report:** what was fixed, what was left and why, what was tested, and what couldn't be checked.

There's a checklist for [code](review-and-refine/skills/refine/SKILL.md#code-lens), one for [interfaces](review-and-refine/skills/refine/SKILL.md#ui-lens) and one for [plans](review-and-refine/skills/refine/SKILL.md#plan-lens). Interfaces are reviewed by using them while they run, not only by reading their code.

## It follows your project's rules

Review and Refine works on its own. If your project already says what a good review covers, it follows that too. It looks at your contributing guide, review checklist, style guide, pull request template, and instructions for agents. **Where they disagree with the plugin, your rules win.**

If you have nowhere to keep such rules, put them in a `REFINE.md` at the top of your project. A part of a project can have its own.

```markdown
# Review rules

- Required: every amount of money is in whole cents, and its name ends in `Cents`.
- Required: anything that deletes a person's data asks first.
- Don't report missing translations. We add them before each release.
- Before finishing, run `make check` and put its output in the report.
```

Rules can add checks or switch some off. They don't let it commit, publish, or change more than the level you chose. When you correct one of its calls, it offers to save that as a rule for next time.

## How much it covers

| Type | It looks at | It fixes |
|---|---|---|
| `/refine targeted` | the change and what it touches | what the change got wrong |
| `/refine` | that, and the work around it | that, and real problems nearby, old ones included |
| `/refine full` | the whole project or plan | real problems anywhere in it |

- **To pick the checklist yourself,** add `code`, `ui` or `plan`: `/refine targeted ui`.
- **To have something made and then refined,** add the task: `/refine add a dark mode to the settings page`.

It takes longer than a first draft and uses more of your Claude plan, because each reviewer is another Claude at work. Claude may also run it, or offer to, after bigger work, and then fixes only what it just made. If you'd rather it waited to be asked, say so in your instructions to Claude.

<details>
<summary><b>If something isn't working</b></summary>

- **`/refine` isn't there:** start a new session. Plugins load when a session starts.
- **Another plugin or skill is also called `refine`:** type `/review-and-refine:refine` to get this one.
- **It fixed too much or too little,** or anything else is off: [open an issue](https://github.com/AlexHagemeister/review-and-refine/issues) and say what you typed and what happened.

</details>

## What's in it

Instructions for Claude, in [one text file](review-and-refine/skills/refine/SKILL.md): the steps, three checklists, and a guide to testing. It has no code of its own and adds no connections to other services. Claude uses the tools and permissions you already gave it, and the plugin adds none.

## Support

Review and Refine is free and open source. If it catches something before you do, you can [buy me a coffee](https://ko-fi.com/V1N723QW1K).

MIT license. Made by [Alex Hagemeister](https://alexhagemeister.dev), who also makes [Let's Align](https://github.com/AlexHagemeister/lets-align), for making sure Claude understands you before it starts, and [Vault Editor](https://github.com/AlexHagemeister/vault-editor).
