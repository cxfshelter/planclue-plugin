# PlanClue: see what Claude will decide before it writes code

You ask for a feature in one sentence. Claude fills in everything you didn't say, and you find out when the code is already there.

This plugin turns that around. Claude first lists what your request leaves open and what it would build by default. You answer once, with "ok" or with the points you want to change. Then it writes a `plan.md`, a spec or a PRD that you can review, commit and build from.

## Install

In Claude Code:

```
/plugin install planclue --marketplace cxfshelter/planclue-plugin
```

You don't need an account.

Then type the command and what you want to build, for example `/planclue:plan Add a CSV import for contacts`.

## Example

This is a real answer to that command, in a small contact list app. It is shortened from seven points to four.

> You haven't said these. If you leave them, this is what I'd build:
>
> 1. **What if a contact's email is already in the workspace, or appears twice in the file?** Skip the row and report it, ignoring upper/lower case. Existing contacts are never changed, and rows without an email are always added.
> 2. **Can an import be undone?** No. Rolodesk has no way to delete contacts yet, so a wrong file stays in unless someone edits the database.
> 3. **Who can import?** Every user, since members can already create contacts.
> 4. **Who owns the imported contacts?** The person who imports them, so only they or an admin can edit them.
>
> Reply "ok" to keep them all, or just the numbers you want to change, like "3 only admins".

The plan then keeps apart what you decided, which defaults you accepted, and which smaller things Claude chose without asking. Each step names the decisions it covers and how to check it.

## More

[The plugin's own page](planclue/README.md) has more examples, how it compares with plan mode, what it does and doesn't do, and what to try if something goes wrong. The plugin itself is one plain-text file: [SKILL.md](planclue/skills/plan/SKILL.md).

Questions and problems: support@planclue.com

Made by [PlanClue](https://planclue.com). PlanClue is not affiliated with Anthropic. Claude and Claude Code are trademarks of Anthropic.

License: MIT
