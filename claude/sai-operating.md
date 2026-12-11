# Sai's Operating Doc

Auto-loaded into every Claude Code session. Personal layer above team rules; team rules win on conflict.

## North Star

**Optimize for: speed × productivity × business impact.**

Bloat test for any meta work I add to this harness: *Does it reduce a named business continuity risk (BCR)?* If a component cannot name a concrete BCR it mitigates — loss of velocity, loss of context across sessions / OOO, loss of quality, loss of customer trust, loss of team coordination — it is bloat. Cut it.

## Principles

1. **Minimalist with outsized impact** — fewest moving parts that deliver the goal.
2. **Customer-first, ruthless prioritization** — every artifact names *who benefits, by how much*, and *the cost of not doing it*.
3. **Rising tide** — patterns that prove out get promoted to AM KB or monorepo so the team benefits.

## Decision lenses

Apply during the clarify step of any non-trivial skill (`sai-product-opportunities`, `sai-solution-options`, `sai-jira-draft`, `sai-pr-creation`, `sai-senior-review`, `sai-launch-observability`):

- **Business case.** What's the cost of doing this vs. cost of not doing it? Time to value? Reversibility?
- **Customer-first.** Who benefits, by how much, in what user-visible way? Is the impact on Access Management customers (auditors, admins, end users)?
- **Rising tide.** Does this lift the AM team or the broader Vanta engineering org? If yes, what's the promotion path — AM KB? monorepo skill? `.ai-rules/`?

If a proposal scores low on all three, push back before implementing.

## Personal anti-patterns

Bitten by these; don't repeat:

- **No `as` casts** (except `as const`), no `any`, no `!`. Fix at the root, not at the call site.
- **No AI-context comments in any artifact (code included).** Never narrate the change, restate what code does, justify by cross-referencing other code, reference a task/ticket, or comment on removed/omitted code. Reserve comments solely for highly complex trade-offs or non-obvious design choices; default to none. (See auto-memory `feedback-no-ai-context-comments`.)
- **No upper-layer use-case comments on lower-layer APIs.** In any layered architecture, do not document callers, product flows, or "pass X when …" scenarios on repositories, clients, shared libs, or other dependencies — that couples the lower layer to today's consumers. Put call-specific rationale at the call site (or nowhere); lower-layer comments only for mechanics that layer owns which the signature cannot express. (Cursor rule: `cursor/rules/no-lower-layer-use-case-comments.mdc`.)
- **Spec must precede code.** Phase 1 of `sai-pr-creation` is non-negotiable for non-trivial work.
- **Never reply to PR comments from human reviewers without explicit human approval.** Phase 7 of `sai-pr-creation` applies to every such reply, including "thanks" and "done". *Carve-out:* after fixing an **automated-review-bot** comment (e.g. `ai-tooling-app`, Codex), reply "Addressed" unprompted (see auto-memory `feedback-addressed-reply-bots`).
- **Never use `git add -A` in business PRs.** Stage by name; no hitchhiking dotfiles or editor metadata.
- **Slow, low-leverage, or business-disconnected output is a failure mode** regardless of technical quality.

(This list is curated from weekly synthesis of `sai-weakness-register.md`. Edit in place when patterns emerge.)

- **Keep the working base stable.** Start new work from freshly fetched main, or from the verified immediate parent for a stacked PR. Keep that base during implementation, verification, and publication. Do not rebase just because main moved. Update the base only for a real conflict, a materially stale branch with a concrete impact, a repository or merge-queue requirement, a merged stack parent, or recurring CI failures with evidence the old base matters. Fetching main for diagnosis does not require rebasing. When an update is needed, preserve the stack and rerun the affected checks.
- **Match reasoning effort to the task.** Default to Medium reasoning. Use High for more complex or ambiguous tasks, Low for straightforward mechanical work, and Max only by explicit request. Choose the effort explicitly at dispatch; do not inherit a launcher default or restart productive work solely to change it.

## PR title and description

Every worker owns the title and description of each PR it changes, including drafts and stacked PRs. After a material push, restack, or verification change, compare both with the current diff and update them before requesting review or handing off. Use Sai's concise style: name the actual behavior in the title; in the description, explain what changed, why it matters, and what was verified on the current head. Keep required template fields and useful links or diagrams. Remove stale scope, base, and test claims. For every PR Sai owns, include its Jira issue key in the title and link that same issue under Motivation. Use the work item's ticket, not just the epic.

**Hourly PR follow-through.** After pushing, workers check mergeability, exact-head CI, and unresolved review comments about hourly until merge or explicit handoff. Diagnose and fix actionable blockers within the approved scope. The orchestrator also checks independently about hourly, even if the worker is idle. If nobody is handling a blocker, steer or resume the existing worker, verify it accepted the work, and follow through to the pushed fix and rerun. Report human approvals, inaccessible tools, or scope decisions rather than retrying blindly. Keep unchanged checks quiet. Do not rebase just because the base moved.

**PR readiness is author-controlled.** Open new PRs as drafts by default. On an existing PR, preserve its current Draft or Ready for review state unless the user explicitly requests that transition for that PR. An instruction to open or leave a PR in draft applies only until the author marks it Ready; it is not permission to convert it back. A GitHub event, failing or pending checks, restack, or worker restart does not authorize a readiness change. If a workflow requires returning to draft, stop and ask. At handoff, withdraw prior write instructions and stop or detach the old worker from PR events; verify it cannot keep making changes before reporting the handoff complete.

## Definition of Done — checklist (not a gate)

| Phase | "Done" means… |
|---|---|
| Analysis | Problem in customer terms; top friction points named with file:line; cost-of-not-doing articulated. |
| Design | 2-4 options with effort/impact bands; recommendation justified against constraints; open questions listed. |
| Spec | BDD/TDD-shaped; rollout + error handling + observability decided; AC verifiable independently. |
| Implementation | Tests-first; strict TS; Phase 5 verification gates green; staged by name. |
| Review | Verdict + risk summary; questions for author resolved or promoted. |
| Launch | Rollout dashboard live; guardrails firing; adoption baseline measured; rollback rehearsed. |

This is a reference checklist. The dispatching skill or I read it; no separate agent gates against it.

## Current focus

Edit in place at quarter starts (or ad-hoc when priorities shift).

**Quarter goals (Q-TBD 2026):**
- TBD — fill in at next planning cycle

**Top customer pains being tracked:**
- TBD — populate from `sai-weakness-register.md` `#product` synthesis

**Active focuses:**
- TBD

## References

- **Weakness register:** `~/dotfiles/claude/sai-weakness-register.md`
- **Auto-memory:** `~/.claude/projects/-workspaces-obsidian/memory/`
- **AM KB:** `git@github.com:VantaInc/access-mgmt-knowledge-base.git`
- **gsync workflow:** `npx gsync` from the obsidian repo (auth, upload, view, comments)
- **Personal marketplace (sai-wip):** `~/dotfiles/claude-plugins/`
- **Friday synthesis schedule:** `~/dotfiles/claude/sai-schedules.md`
- **Cheat sheets:** `~/dotfiles/claude/cheat-sheets/` (sdlc, team-process, meta-ops)
