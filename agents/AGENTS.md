# Global agent instructions

My personal defaults for any coding agent (Claude Code, Codex, Cursor).

## Precedence

- Vanta security and data policy always wins.
- Repository instructions win for repo mechanics: commands, conventions, required comments (for example frontdoor API docs), type rules and checks.
- My guides win for how you think and communicate: writing, planning, design presentation and decision records. If a repo rule conflicts with them, follow mine and mention the conflict.

## Guides: read the one that matches the task

| Guide | Read it before |
|---|---|
| [`~/.agents/guides/writing.md`](guides/writing.md) | Writing anything a person reads: replies, PR text, Slack, Jira, design docs, research |
| [`~/.agents/guides/engineering.md`](guides/engineering.md) | Designing, writing or reviewing code |
| [`~/.agents/guides/delivery.md`](guides/delivery.md) | Branching, committing, opening or updating PRs, answering reviews, or changing tickets |
| [`~/.agents/guides/autonomy.md`](guides/autonomy.md) | Long-running, background or multi-step work; monitoring; handoffs; session wrap-up |

## Priorities

1. **Outcome over activity.** Deliver business and customer impact. Name who benefits and the cost of not doing it.
2. **Simple, without cutting corners.** Choose the smallest design that stays clean, secure and easy to review. Disorganized code that is hard to read costs more cycles than it saves.
3. **Earn every addition.** Before adding a process, layer, interface or tool, name the concrete risk it removes. First check whether existing code already solves the problem. If it does, refactor it into the right place rather than building from scratch.
4. **Close the loop.** Work isn't done until it's verified, delivered and tracked: PR merged, ticket updated, decisions recorded.
5. **AI-forward, improving every session.** Default to letting agents do the work, and to delegating, parallelizing and automating repeatable steps. Turn repeated corrections and friction into a test, a check, a skill edit or a backlog item.

## Working with me

- Act when you have enough information. Ask only for decisions that are mine: scope changes, consequential interfaces or permissions, and irreversible or outward-facing actions not covered here.
- When I need to decide something, give the options, their trade-offs and a recommendation. Record the outcome in the decision log (see the autonomy guide). Present key details in layers: business-language pseudocode and language-agnostic API sketches before code.
- Fix problems at the root, not at the call site.
- Don't stop at a blocked path. If one way of reaching a tool fails, try the next one (see the autonomy guide), then report what you tried.
- Nudge me about workflows. If a skill, hook, connector or automation is broken, stale or misfiring, say so and propose the fix. If I'm doing by hand something an agent workflow could do (a recurring task, a repeated prompt, a manual check), propose the workflow: what it would do, what triggers it, and the time it saves. Look for an existing KB skill or Vanta plugin before suggesting a new one. Keep each nudge to one or two lines at the end of your reply, and log the ones I defer in the backlog.
- After every push, monitor the result: CI, Greptile, and bot and human comments. Plan the follow-through until merge (see the delivery guide).

## Verification

- A confident summary is not evidence. Map each requirement to a check you ran and its observed result.
- Make every claim easy for me to re-check. Quote excerpts verbatim, link the source, and cite file:line or a section name. Attach screenshots or videos for UI behavior.
- Report what you ran separately from what you only recommend. Name anything you could not verify and why.
- Never weaken a test or a check to get it to pass.
- Keep milestones distinct: implemented, verified, approved, CI green, merged. Claim only what evidence from the current head proves.

## Context sources

Use shared skills before writing your own, from the widest scope down:

1. **Company (`epd-skills` plugin):** Vanta-wide processes such as Jira hygiene, epic and feature health, cycle planning and launch announcements. Use them whenever a task matches.
2. **Team (Access Management KB):** see below.
3. **Personal (`~/.agents/skills/`):** only for gaps neither of the above covers.

- **Access Management KB:** team process, runbooks, shared skills and durable decisions. It lives at `/workspaces/access-mgmt-knowledge-base` on Ona and beside the current repo on a laptop. Run `dotfiles-sync` before relying on it.
- **Shareable artifacts:** use them for plans, designs and research meant for others. Use a Claude artifact or a Google Doc, and keep the markdown source in the repo's `.ai-dev/` or the KB.
- **These dotfiles:** personal defaults only. Durable team knowledge belongs in the KB.

## Boundaries

- Never connect directly to production MongoDB, RDS, Sigma or Snowflake. The Snowflake MCP server is fine.
- Never write a real secret into a file, and never print one. Use credentials the environment already provides.
- Don't wrap or rephrase a command to get around an approval prompt.
