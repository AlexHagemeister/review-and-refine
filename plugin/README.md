# Review and Refine

Claude reviews, fixes and tests its own work before it shows you. You see something ready for your judgment, not a first draft.

## How to use it

Type `/refine` after Claude has made something, or `/refine` followed by a task to have it made and then refined. You can also just say "refine this before you show me".

1. Claude writes down what the work has to do, in your own words.
2. A fresh reviewer checks it. The reviewer is a separate helper that Claude starts in the same session. It sees your request and the work, but not the conversation, so it isn't inclined to agree.
3. Claude confirms what the reviewer found and fixes what is worth fixing. Big changes of approach are suggested to you, not made.
4. Claude uses the result the way a person would, and tries to break it.
5. You get the work and a short report: what was fixed, what was left and why, what was tested, and what couldn't be checked.

There are checklists for code, for interfaces and for plans. An interface is reviewed by looking at it running, not only by reading its code.

## Some to try

- `/refine targeted` after Claude finishes a change, to have just that change checked and fixed.
- `/refine ui` after Claude builds a page, to have it tried the way a first-time visitor would.
- `/refine plan the move to our new booking system` to get a plan that has already been checked for wrong facts and missing steps.

## It follows your project's rules

Review and Refine works on its own. If your project already says what a good review covers, in a contributing guide, a review checklist, a style guide or its instructions for agents, Refine follows that too, and your rules win when the two disagree. If you have nowhere to keep such rules, put them in a file named `REFINE.md` at the top of your project. A part of a project can have its own.

Your rules can add checks or switch some off. They don't let it commit, publish, or change more than the level you chose below. And they don't replace trying the result, unless a rule says something must not be run.

## How much it looks at

- `/refine targeted` keeps to the change and what it touches.
- `/refine` also looks at the work around it, and fixes real problems it finds there, old ones included.
- `/refine full` covers and fixes the whole project or plan, in depth.
- Add `code`, `ui` or `plan` to choose the checklist yourself.

Claude may also run it, or offer to, after bigger work. It then fixes only what it just made. If you'd rather it waited to be asked, say so in your instructions to Claude.

Each reviewer is more work for Claude, so a refined result takes longer and uses more of your plan than a first draft.

## What's in it

One skill, made of written instructions for Claude: the steps, three review checklists, and a guide to testing. It has no code of its own and adds no connections to other services. Claude uses the tools and permissions you already gave it, and the plugin adds one: reading its own files without asking.

## If something isn't working

- If `/refine` isn't there, start a new session.
- If something else is also called `refine`, type `/review-and-refine:refine` to get this one.
- For anything else, [open an issue](https://github.com/AlexHagemeister/review-and-refine/issues) and say what you typed and what happened.

MIT license. Made by [Alex Hagemeister](https://alexhagemeister.dev).
