# Personal Codex instructions

## GitHub authentication in dev environments

- Use the existing environment authentication for `gh`; do not request an interactive `gh auth login`.
- Check `gh auth status` in the target environment before GitHub work. A failure in a noninteractive shell alone does not establish that credentials are missing.
- If the first check fails, retry `bash -ic 'gh auth status'`. Interactive Bash startup can load `GH_TOKEN` even when the agent's default shell does not inherit it.
- When that succeeds, run authorized GitHub CLI commands in the same workspace through `bash -ic '<command>'`. For example: `bash -ic 'gh pr view 211965 --repo VantaInc/obsidian'`.
- If both checks fail, report the errors from both shell contexts and ask for the existing environment authentication to be restored. Do not ask for a token in chat, print its value, or copy it into configuration files.
- Treat command approval-policy rejections separately from authentication failures. Do not wrap a rejected command or switch APIs to evade an approval requirement.

## Remote worker base

Start new work from freshly fetched main, or from the verified immediate parent for a stacked PR. Keep that base during implementation, verification, and publication. Do not rebase just because main moved. Update the base only for a real conflict, a materially stale branch with a concrete impact, a repository or merge-queue requirement, a merged stack parent, or recurring CI failures with evidence the old base matters. Fetching main for diagnosis does not require rebasing. When an update is needed, preserve the stack and rerun the affected checks.

## Worker reasoning effort

Default to Medium reasoning. Use High for more complex or ambiguous tasks, Low for straightforward mechanical work, and Max only by explicit request. Choose the effort explicitly at dispatch; do not inherit a launcher default or restart productive work solely to change it.

## PR title and description

Every worker owns the title and description of each PR it changes, including drafts and stacked PRs. After a material push, restack, or verification change, compare both with the current diff and update them before requesting review or handing off. Use Sai's concise style: name the actual behavior in the title; in the description, explain what changed, why it matters, and what was verified on the current head. Keep required template fields and useful links or diagrams. Remove stale scope, base, and test claims. For every PR Sai owns, include its Jira issue key in the title and link that same issue under Motivation. Use the work item's ticket, not just the epic.

**Hourly PR follow-through.** After pushing, workers check mergeability, exact-head CI, and unresolved review comments about hourly until merge or explicit handoff. Diagnose and fix actionable blockers within the approved scope. The orchestrator also checks independently about hourly, even if the worker is idle. If nobody is handling a blocker, steer or resume the existing worker, verify it accepted the work, and follow through to the pushed fix and rerun. Report human approvals, inaccessible tools, or scope decisions rather than retrying blindly. Keep unchanged checks quiet. Do not rebase just because the base moved.

**PR readiness is author-controlled.** Open new PRs as drafts by default. On an existing PR, preserve its current Draft or Ready for review state unless the user explicitly requests that transition for that PR. An instruction to open or leave a PR in draft applies only until the author marks it Ready; it is not permission to convert it back. A GitHub event, failing or pending checks, restack, or worker restart does not authorize a readiness change. If a workflow requires returning to draft, stop and ask. At handoff, withdraw prior write instructions and stop or detach the old worker from PR events; verify it cannot keep making changes before reporting the handoff complete.

## User preference: code and PR quality

Across all PRs, apply Robert C. Martin’s Clean Code and Clean Architecture principles pragmatically: intention-revealing names, small cohesive functions, straightforward control flow and guard clauses, clear responsibilities and package boundaries, and behavior-focused tests. Prefer simple existing abstractions; do not create layers or helpers merely to satisfy a pattern. Review readability before publication, including confusing ternaries, repeated null checks, and mixed levels of abstraction. Preserve repository conventions and explicit user-approved contracts.

### Function readability and decomposition

Keep functions readable as a clear sequence of intent at one level of abstraction. When a function mixes distinct responsibilities—such as validation, data loading, business decisions, and response mapping—decompose cohesive steps into well-named private methods or pure functions as appropriate. Keep orchestration concise and implementation details in the owning helper. Review the entire function for clarity; simplifying one conditional does not address an otherwise overloaded method. Preserve behavior and verify through public-contract tests rather than helper structure or call order. Avoid arbitrary line limits, trivial wrappers, and excessive fragmentation; extract only when it makes the code easier to understand.

### Human-review readability

Keep anything presented for human review concise and quick to scan. Focus on scope, important interfaces, responsibilities, decisions, and essential behavioral tests. Show public and private method signature stubs with short high-level pseudocode when they clarify the design; avoid full implementation listings. For pending decisions, present the options, their trade-offs, and a recommendation. Avoid redundant agent instructions and repeated constraints; link shared guidance and keep execution mechanics in the worker handoff. For ticket dispatch, settle interfaces and the high-level breakdown in the review packet before launching the worker.

### Comments and interface intent

Do not put caller-specific product flows, eligibility rules, or usage instructions on lower-layer APIs. Describe only the contract and non-obvious mechanics owned by that layer. Do not repeat permission decorators or self-evident signatures in prose unless repository tooling requires it. Prefer no comment over a redundant one.

Name filters explicitly and keep related selection criteria in a small typed `filters` object when appropriate; add only supported fields, not speculative operators or a generic framework. Make filtering and result construction clear at the call site. Give a cohesive result-building helper ownership of the complete collection when that keeps orchestration readable. Name tests in plain English for observable behavior; avoid phrases such as “contracted identity” or “adapts provenance.”

## Dotfiles publication

Publish approved dotfiles changes promptly after verifying the intended diff and destination. Exclude unrelated local edits and private material.
