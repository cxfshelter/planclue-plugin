# PlanClue: see what Claude will decide before it writes code

You ask for a feature in one sentence. Claude fills in everything you didn't say, and you find out when the code is already there.

This plugin turns that around. Claude first lists what your request leaves open and what it would build by default. You answer once, with "ok" or with the points you want to change. Then it writes a `plan.md`, a spec or a PRD that you can review, commit and build from.

## Use it

Type the command and what you want to build. You don't need an account.

- `/planclue:plan Add a CSV import for contacts`
- `/planclue:plan A board where our customers post feature requests and vote on them`
- `/planclue:plan Daily login rewards for our mobile game`
- `/planclue:plan Write a PRD for an app that tracks which clients still owe us documents`

You can also just ask, for example "Plan the CSV import before you build it".

## Example

This is a real answer to the first command, in a small contact list app. It is shortened from seven points to four.

> You haven't said these. If you leave them, this is what I'd build:
>
> 1. **What if a contact's email is already in the workspace, or appears twice in the file?** Skip the row and report it, ignoring upper/lower case. Existing contacts are never changed, and rows without an email are always added.
> 2. **Can an import be undone?** No. Rolodesk has no way to delete contacts yet, so a wrong file stays in unless someone edits the database.
> 3. **Who can import?** Every user, since members can already create contacts.
> 4. **Who owns the imported contacts?** The person who imports them, so only they or an admin can edit them.
>
> Reply "ok" to keep them all, or just the numbers you want to change, like "3 only admins".

The plan then keeps apart what you decided, which defaults you accepted, and which smaller things Claude chose without asking. Each step names the decisions it covers and how to check it.

## Why not just plan mode?

Plan mode works well, and you can use this plugin's plan with it. But on December 29, 2026, we gave Claude Code the same sentence in plan mode five times: "Add a CSV import for contacts." All five plans let every user import, and one bad row stopped the whole file. We wanted neither. Claude did list its main choices each time, inside a finished plan where they are easy to skip. [The whole test](https://planclue.com/en-US/templates/plan-md) also says what it doesn't show.

## What it does and doesn't do

- It reads your project to avoid asking what your code already answers.
- It creates one Markdown file: a plan in `plans/`, or `PRD.md` or `spec.md` if you ask for one of those. It changes no other file, and it starts building only when you ask.
- It asks once, sometimes twice, with at most seven points.
- It is one skill, written in plain text in [`skills/plan/SKILL.md`](skills/plan/SKILL.md). It has no scripts, hooks or connectors.
- The plugin itself sends nothing to PlanClue or anyone else. Your conversation goes to Claude as usual.

## If something goes wrong

- **The command isn't there:** close Claude Code and open it again.
- **It asks about something your code already answers:** say where it is. If it keeps happening, tell us.
- **You want no questions:** add "don't ask". The plan then marks every default as not confirmed.

Questions and problems: support@planclue.com

## Who makes it

[PlanClue](https://planclue.com) is a web app that does the same with people who don't read code: it turns a few sentences into a requirements tree, a flowchart, a clickable prototype and notes, which you accept part by part. The plugin works without it. [Privacy policy](https://planclue.com/en-US/privacy).

PlanClue is not affiliated with Anthropic. Claude and Claude Code are trademarks of Anthropic.

License: MIT
