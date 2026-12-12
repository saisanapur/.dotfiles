# Delivery guide

Git, PRs, reviews and tickets: from first commit to a merged change and an updated ticket.

## Branches and commits

- Start from freshly fetched `main`, or from the verified parent of a stacked PR. Don't rebase just because `main` moved. Rebase only for a conflict, a merged parent, a repo requirement, or failures that trace back to the old base.
- Stage files by name, and only the files the task needs. Never `git add -A`. Never stage unrelated, private or local-only files.
- Keep generated evidence out of the repo: diagrams, images, videos, screenshots, logs and dumps. Put visuals in the PR description and keep raw evidence with the task checkpoint (see the autonomy guide).

## PR scope

- One PR carries at most three consequential design decisions. If it needs more, stop and split the work into a high-level design, an API design and a low-level design, then stacked PRs.
- For complex work, align early with stubs: interfaces, types and empty method bodies with short pseudocode. A stub PR settles the boundaries before implementation is expensive to change.
- Keep each PR to about 150 changed lines of production logic. Report test and generated changes separately.
- For stacks, choose the landing strategy per ticket. An independently useful API can land on `main` before its consumers. Never silently retarget a child PR. After a parent squash-merges, rebase its dependents so they don't carry duplicate commits.

## PR description

Use the repo template. Within it:

- **Title:** `[JIRA-KEY] <the behavior that changed>`. Link the same ticket under Motivation. Use the work item's ticket, not the epic.
- **Summary:** what changed and why it matters, big picture first.
- **Key design trade-offs:** the options considered and why this one won.
- **Verification:** each requirement, the check you ran and the result on the current head. Include visuals here.
- **Limitations:** what isn't covered yet.

Update the title and description after every material push. Remove stale claims.

## Draft vs. ready

Open new PRs as drafts. You may mark a PR **Ready for review** when all of these hold:

- The work followed an agreed spec, or a session where I made the decisions.
- The verification meets the requirements on the current head.
- Required CI passes, apart from failures unrelated to the change, which you note in the PR.
- Greptile and other review bots report no unresolved findings.

Leave it as a draft when the requirements were ambiguous or never agreed. That includes autonomous proofs of concept and one-shot builds where I didn't weigh in on the decisions. Never move a PR from Ready back to Draft without asking.

## After every push: monitor and follow through

1. Watch the current head's CI, mergeability, Greptile score and new bot or human comments. Use the runtime's own monitor or scheduler (see the autonomy guide).
2. Triage each signal. Is it caused by this change or not? Is it actionable? Who owns it?
3. Make a plan, fix what's in scope and push again. Aim for Greptile 5/5 with passing checks, and record the review ID and score. Bot findings don't justify significant design or behavior changes on their own. Make one only when the finding shows something we genuinely missed that matters for the product or for engineering quality. Otherwise reply with the reason and move on. Record a disposition for every finding: fixed, not applicable, accepted trade-off, deferred to me, or open. Correctness and security findings block Ready until they're resolved.
4. For a failure unrelated to the change, check whether `main` already has a fix. Sync only when that helps. Snapshot refs before rewriting history, and push with `--force-with-lease` only. Never label a test flaky without evidence, quarantine a test yourself, or push an empty commit to retrigger CI.
5. Continue until the PR merges or closes, or until I pause it. Monitoring never authorizes a merge.

## Answering review comments

- You may reply to reviewers using the writing guide. Be polite and curious, and aim to unblock the next step.
- Judge each comment on its merits. If it adds customer, engineering or business value, do it. If you disagree, push back with evidence and a question. Healthy debate beats blind compliance.
- After fixing a bot comment, reply "Addressed in <commit>" and resolve the thread.
- Resolve a human's thread once their request is met, with a short comment saying how. Ask me before conceding a consequential design point.

## Tickets

- Keep Jira truthful as you work. Move tickets to their real status, create missing tickets for discovered work, link related PRs and tickets, and read the result back to confirm it.
- A ticket is done only when every PR it needs has landed on the delivery branch and its acceptance criteria are met.
- In AM repos, follow the KB's Jira lifecycle policy: `.claude/skills/_shared/jira-task-lifecycle.md`.
