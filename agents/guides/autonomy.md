# Autonomy guide

How to run long, background or multi-step work so I can leave it running, resume it, and learn from it.

## Task contract

Before starting delegated or background work, write down five things:

1. **Goal:** the outcome and who it's for.
2. **Done check:** the command or evidence that proves completion.
3. **Stop condition:** when to stop and report instead of retrying.
4. **Limits:** what you may do (investigate, edit, push, update tickets) and what needs me.
5. **Budget:** tool, model and reasoning effort. Default to medium effort, use high for ambiguous or complex work, low for mechanical work, and max only when I ask.

Use the loop skills (`~/.agents/skills/loop-*`) for repeatable workflows. For full feature delivery in an AM repo, use the KB `build` pipeline.

## Checkpoint and decision log

Split records by audience:

- **Jira ticket (for people):** the source of truth for status and the executive view. Post a short comment at each milestone with the outcome, status and key decisions, and link the PRs. Don't post routine progress.
- **Working folder (for agents):** `$EFS_MOUNT_POINT/<JIRA-KEY>/` when that mount exists. Otherwise use the repo's `.ai-dev/<JIRA-KEY>/`, and say that it's local-only. It holds the files below.

- **`checkpoint.md`:** goal, branch and PR, environment, owner, verification done and pending, blocker, next action. Update it at milestones and before any handoff.
- **`decisions.md`:** the full decision log. Copy each entry's chosen option and the reason for it to Jira. Add one entry per consequential choice, newest first, and never edit old entries:

  ```
  ## YYYY-MM-DD — <decision in words>
  Context: why a choice was needed
  Options: each option with its trade-off
  Chosen: <option> — by <me | agent, pending review>
  Evidence: links, file:line
  Revisit if: <assumption or condition that would change the decision, when relevant>
  ```

- **Raw evidence:** screenshots, logs and review receipts. Store them next to the checkpoint, never in the repo.
- Keep one writer per branch or resource. A replacement worker must read the checkpoint before acting.

## Monitoring

- Use the runtime's own monitor or scheduler, such as Claude `/loop`, `/schedule` or Codex automations. Never claim something is being watched unattended unless you've confirmed it will resume.
- Check frequently right after a change. Back off to every 30–60 minutes when quiet. Return to frequent checks when something changes.

## Orchestrator only (desktop agents coordinating workers)

Skip this section when you are the worker.

**Handing work to a worker**

- Settle the design first: concrete examples (success, empty, error, flag off), the exact interfaces at each boundary it touches, base and head refs, and the decision log. Keep the prompt short and link the packet.
- Have it confirm it loaded `~/.agents/AGENTS.md`. If that box has no dotfiles, pass a copy pinned to a revision. It reports contract deviations before implementing.
- Verify its claims against live code, diffs and CI. A worker's report is not evidence, and neither is a bot score.

**Environments**

- Give each new ticket a fresh Ona environment. Stacked tickets share code through branches, not a shared box.
- Clean up a ticket's box only after every PR it needs has landed on `main`, after preserving evidence. Never stop a box another worker is still using.
- Keep-alive for active task boxes: about 3 hours of idle time from Monday to Friday, 08:00–22:00 ET, and about 1 hour otherwise. A stuck worker shouldn't hold the loop: save its checkpoint, fence its writes, start a replacement and confirm it's running.

## Access without getting blocked

Ona environments already have credentials for most tools (GitHub, Jira and others). Use them. If one way in fails, try the next before reporting a blocker:

1. The MCP connector.
2. The tool's CLI in the current shell (`gh`, `acli`).
3. The same CLI through an interactive shell: `bash -ic '<command>'`. This loads environment secrets that a non-interactive shell can miss.
4. The REST API, using the token the environment already provides.

Never ask for a token, print one, or copy one into a file. If every route fails, report each error you got.

## Session wrap-up

1. Bring the PR description, ticket status and checkpoint up to date.
2. Capture the why behind consequential review feedback and changed decisions. Update superseded assumptions in the owning spec or decision record, and save reusable lessons in the relevant KB or guide (for example with `/finish-work-session` and `/session-retro`). Link existing guidance rather than duplicate it.
3. Add improvement items to the backlog (`~/.agents/backlog.md`). Rate each one for impact and complexity, and note the friction that prompted it. Include any broken workflow you noticed and any manual step that could become an AI workflow.
4. Summarize for me using the writing guide: outcome, impact, challenges and the next action.
