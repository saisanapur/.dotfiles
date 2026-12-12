---
name: loop-deliver
description: Take one change from request to merged PR and updated ticket, working autonomously between checkpoints. Use for "implement X", "fix this bug", "ship this", "work on <JIRA-KEY>" when the change fits one or a few stacked PRs. For multi-layer feature delivery in an Access Management repo, use the AM KB `build` skill instead.
---

# Deliver a change

The rules live in the guides. This skill is the order of work and the stop points. Read `~/.agents/guides/delivery.md` and `~/.agents/guides/engineering.md` first.

## 1. Frame

- Write the task contract from the autonomy guide: goal, done check, stop condition, limits and budget.
- Restate the behavior: one example before and after, what must stay the same, and what's out of scope. Cite the code that shows the current behavior.
- If it's risky, agree on error handling, rollout and observability now.
- **Stop for me** when there are consequential decisions or the requirements are unclear. Present them with the writing guide's high-level/low-level template, or as a stub PR. Record what I choose in `decisions.md`.

## 2. Build

- Work on a fresh branch from `main` (see the delivery guide).
- Write or extend tests first for new behavior. For a bug, reproduce it with a failing check before fixing it.
- Check in widening rings: the changed code, then its package, then packages that depend on it. Use the repo's own commands.
- Run the `code-review-and-quality` skill on your own diff. For complex work, get a review from the other model.

## 3. Publish

- Open the PR with the repo's PR skill or template (for example `commit-and-pr`), following the delivery guide.
- Move the ticket to its real status and post a milestone comment.

## 4. Follow through

Run `loop-pr-watch` until the PR merges or closes. Then close the ticket if every PR it needs has landed, and do the session wrap-up from the autonomy guide.

## Stop and report when

- A requirement or interface would have to change.
- The same check fails twice with no new evidence.
- The setup or permissions block verification.
