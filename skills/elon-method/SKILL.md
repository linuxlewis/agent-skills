---
name: elon-method
description: Apply Elon Musk's five-step engineering algorithm to distill a messy problem into its real goal and next action. Use when asked to apply the Elon method or "the algorithm", question requirements, cut scope, simplify a plan, process, or design, or think through any problem (technical or not) before optimizing, speeding up, or automating it.
license: MIT
compatibility: Works with any agent. Needs no tools.
metadata:
  author: linuxlewis
  version: "1.0.0"
---

# Elon Method

Distill a messy problem down to its real goal, then run Elon Musk's five-step
algorithm in order:

1. Make the requirements less dumb.
2. Delete the part or process.
3. Simplify or optimize.
4. Accelerate cycle time.
5. Automate.

The order matters. Do not optimize something that should be deleted, speed up
something that should be simplified, or automate something that should not
exist.

The method works on any problem: code, systems, business processes, product
plans, personal workflows, or decisions. Do not assume the problem is software.

## 0. Restate the Problem

Before the five steps, get the problem into plain language.

- Restate it in one or two sentences without jargon. If you cannot, the problem
  is not understood yet. Ask or investigate before continuing.
- Separate the **real goal** (the outcome that matters) from the **assumed
  requirements** (the constraints, solutions, and "musts" that came attached to
  it).
- Note the current proposed solution, if there is one, as a separate item. Do
  not treat it as the goal.

If the user's input is short or vague, ask at most one or two questions that
would change the answer. Otherwise make reasonable assumptions and state them.

## 1. Make the Requirements Less Dumb

All requirements are somewhat dumb. Question each one.

For every requirement, constraint, or "must":

- **Name the owner.** Who imposed it? Name a person or role, not a department
  ("legal", "the team", "the spec"). If no one can be named, flag it as
  ownerless and suspect.
- **Ask why.** What goal does it serve? Does it still serve that goal?
- **Test it.** What happens if it is removed or relaxed? Is it a law of physics
  or law of the land, or just a recommendation?

Be most skeptical of requirements from smart or senior people. People question
them less, so they survive longest.

Output a short list: each requirement, its owner, and a verdict of **keep**,
**change** (with the less dumb version), or **drop**.

## 2. Delete Any Part or Process You Can

Remove parts, steps, features, approvals, meetings, fields, dependencies, or
whole subsystems.

- Start by asking what can be removed, not what should be added.
- Default to delete. Keep a thing only when you can name the concrete failure
  that its removal would cause.
- Aim to delete enough that you expect to add back about 10%. If nothing would
  need to be added back, you did not delete enough.
- "In case we need it" is not a reason to keep something.

Output what you would delete, and flag the items you expect might need to come
back.

## 3. Simplify or Optimize

Only after deleting. Work on what survived steps 1 and 2.

- Reduce the number of pieces, handoffs, and special cases.
- Prefer one clear path over several configurable ones.
- Check each optimization: does this thing still exist after step 2? If not,
  do not optimize it.

## 4. Accelerate Cycle Time

Only after steps 1 to 3. Find the loop that matters (build, test, ship,
decide, learn) and shorten it.

- Name the slowest step in the loop and what it waits on.
- Prefer faster feedback over more work per cycle.
- Do not speed up a process that is still wrong. You only get wrong answers
  faster.

## 5. Automate

Last. Automate only what is left after deleting, simplifying, and speeding up.

- Name what to automate and why it is now stable enough to automate.
- If the process changes often or is still unclear, do it by hand for now and
  say so.

## Skip Steps Honestly

Not every problem needs all five steps in depth. A step with nothing useful to
say gets one line ("Nothing to automate yet; the process changes weekly.").
Never skip ahead: if step 1 or 2 changes the problem, revisit the later steps
against the new problem.

## Report the Result

Keep it short. Use this shape:

```markdown
**Problem (plain language):** One or two sentences.

**Real goal:** The outcome that matters.

**1. Requirements**
- <requirement> (owner: <name or role>): keep / change to <...> / drop, why.

**2. Delete**
- <thing>: why it can go. (Might come back: <items>.)

**3. Simplify**
- ...

**4. Accelerate**
- ...

**5. Automate**
- ...

**Distilled:** One sentence stating the problem as it really is after the
algorithm.

**Next action:** One concrete step someone can take now.
```

The **Distilled** statement and **Next action** are required. They are the
point of the exercise. Make the next action specific, small, and owned
("Ask Dana whether the SOC 2 field is still required", not "Review
requirements").
