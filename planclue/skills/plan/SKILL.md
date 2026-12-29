---
name: plan
description: Plan a software change or a new product before any code is written. Lists what the request leaves open and what Claude would build by default, lets the user correct it in one reply, then writes a plan.md, spec or PRD. Use when the user asks for a plan, a spec, a PRD or requirements for something to build, or asks what they forgot to say. Not for small fixes whose result is already clear.
argument-hint: "[what you want to build]"
---

# Plan before building

A request always leaves things out. Normally you fill the gaps yourself, and the user finds out once the code exists. Here they see your choices first.

While you follow this skill, the plan is the only file you create or change. Write no code.

## 1. Read what is already settled

Read the project's instructions, its README, and the code the request touches. Stop reading once you know where the change goes. In an empty folder, go straight on.

Whatever you find there is a fact. Don't ask about it.

- No request yet? Ask what they want to build, and stop.
- A small change that leaves nothing open? Say so in one sentence and offer to make it. Don't write a plan.

## 2. Find what is open

Go through the request with these in mind: who may do or see it, what happens to data that already exists, the same thing arriving twice, something failing halfway, limits, undoing and deleting, who is told about it, money, and what the first version leaves out.

Keep a point only if all of these are true:

- Neither the request nor the project answers it.
- Two good developers could build it differently, and the user would notice.
- It is about what the product does. Libraries, file names and code structure are yours to choose. One exception: in a new project, what it runs on (such as a web app or a phone app, and the main technology) is one of the points, unless the user already said it.

Put the ones that are hardest to change later first: stored data, permissions, money. Show at most 7.

## 3. Show them in one message, then stop

Use the user's language and this form:

```
You haven't said these. If you leave them, this is what I'd build:

1. **Who can export?** Every signed-in user. The code has no roles yet.
2. **What if the list is empty?** A file with only the header row.

Reply "ok" to keep them all, or just the numbers you want to change, like "1 only admins".
```

- Each point is a short question and your default, on one line. Add a reason only if it helps to decide.
- The default is what you would really have built, not the answer that sounds best.
- Write a plain list. Multiple-choice questions can't be accepted with one word.
- Leave out greetings, a summary of the code and anything you decided about structure.

End your turn there. Don't write the plan yet. Only if the user told you not to ask, write it straight away and list your defaults as "Not confirmed yet".

## 4. Take the answer

- "ok" accepts every default. If they change some, the others are accepted. Accepted ones go under "Defaults you accepted". Only what the user said in their own words goes under "You decided".
- If an answer contradicts the code or another answer, say so and ask about that one.
- If an answer opens something new that matters, send one more message in the same form with at most 3 points. After that, stop asking.

## 5. Write the plan

Save it where the user said. Otherwise use the folder where the project already keeps plans, or `plans/<short-name>.md`. Never overwrite another plan.

```markdown
# Plan: <what changes, in a few words>

Status: agreed | Last changed: <date>

## Goal
<Who has the problem, and what they can do afterwards.>
Done when: <a result somebody can see>.

## Decisions
Settled. Ask before you change one.

You decided:
- D1. <...>

Defaults you accepted:
- D2. <...>

Smaller things I chose without asking:
- D3. <...>

## Not in this change
- <what someone might expect, but was left out>

## Where it goes
- <file or part of the code>: <what changes there>

## Steps
- [ ] 1. <a piece that can be reviewed in one sitting> (D1). Check: <a test, or something to look at>.

## Open questions
Stop and ask before a step that depends on one of these.
- Q1. <question> Step <number>.
```

If the user asked for a PRD or a spec, write that instead of a plan. Save it as `PRD.md` or `spec.md`, with a short name added if that file exists. Say PRD or Spec in the title, and use these two sections in place of "Where it goes" and "Steps". Everything else stays the same.

```markdown
## Who it is for
- <kind of user>: <what they need to get done>

## Requirements
- R1. <one sentence that a test or a person can check> (D1).
```

- Leave out a section or a group of decisions that would be empty.
- Every decision is precise enough to test and is named in at least one step or requirement.
- Never present your own choice as the user's. If you notice another gap while writing, choose the obvious answer and list it under "Smaller things I chose without asking".
- An open question is only for something you can't sensibly choose, such as a price, a legal rule or an account that only the user has. Most plans have none.

## 6. Finish

Reply with the path of the file and how many smaller things you chose without asking. Then give any open questions in full. If two decisions together lead to something the user may not expect, say that in one sentence. End with the line to build it with, for example: `Build @plans/contact-export.md, one step at a time.` For a PRD or a spec, write "one requirement at a time".

In a chat without a project folder, that line would lead nowhere. Give the user the file, and say in one sentence that they can save it in their project and have their coding tool build from it.

Then stop. Start building only when the user asks.
