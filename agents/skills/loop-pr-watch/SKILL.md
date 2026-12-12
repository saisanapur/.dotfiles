---
name: loop-pr-watch
description: Monitor one or more pushed PRs until they merge or close, triaging CI, Greptile, bot and human feedback and fixing what's in scope. Use after any push, or for "watch this PR", "babysit PR", "follow this through", "check my open PRs". In an AM KB build flow, use the `shepherd-pr` skill instead.
---

# Watch a PR through to merge

Follow the delivery guide's "After every push" and "Answering review comments" sections. This skill adds how to run the loop.

## Each check

1. Read the live state of the current head: CI, mergeability, Greptile score, new or edited comments, review decision and Ready/Draft status.
2. Compare it with the last check recorded in `checkpoint.md`. If nothing changed, record the check time and stay quiet.
3. For each new signal, decide whether it's caused by this change, whether it's actionable, and who owns it. Record a disposition for each finding.
4. Fix what's in scope, push, and update the PR description. Reply and resolve where the delivery guide allows it.
5. Mark the PR Ready once the delivery guide's conditions hold.
6. Record the state, the next action and the next check time.

## Scheduling

- **Claude, in a session:** `/loop` with the PR list.
- **Claude, beyond the session:** `/schedule`.
- **Codex:** an automation.
- **Otherwise:** check at each turn.

Check every 10–15 minutes after a push. Back off to 30–60 minutes when quiet. Confirm the schedule will actually resume before you say the PR is being watched.

## Stop when

- The PR merges or closes. Then update the ticket and do the session wrap-up.
- I pause it.
- A decision needs me: a consequential design point, or scope beyond the ticket. Report it and keep watching for everything else.
