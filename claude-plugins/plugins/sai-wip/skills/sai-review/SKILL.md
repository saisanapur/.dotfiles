---
name: sai-review
description: Read-only, multi-dimension review of a code diff, branch, commit or PR, or of a spec or design doc (including AI-written ones), tuned for the Obsidian monorepo. Use when asked for a Sai review, code review, pre-PR feedback, a design or spec review, or to look for frontdoor, domain-driven-design, bounded-context and test-practice smells. Does not run tests, edit files, or post comments unless asked.
---

# Sai review

Review the target across the dimensions below. Report what matters, in my writing style. Stay read-only: do not edit, commit, or post comments unless I ask.

## Pick the mode

- **Code mode** (default): the target is a diff, commit, branch or PR. Follow "Before you review" and the "Findings" format.
- **Design mode**: the target is a spec, design doc, plan or proposal (a file, a link, or pasted text). Follow "Design mode" at the end. Use the same dimensions, read as questions about the proposal, and return the scorecard.

Adapted from addyosmani/agent-skills `code-review-and-quality`. The testing workflow is removed on purpose. Test *smells* are still in scope (see Dimension 8).

## Approval standard

Approve a change that clearly improves code health, even if it is not how you would write it. Block only on correctness, security, authorization, data integrity or a broken repo contract. Do not rubber-stamp: if you did not read it, say so.

## Before you review

1. Resolve the target. Default is `origin/main...HEAD`. For a PR, read its body and labels. For a stacked branch, use the parent as base.
2. Read the repo's own guidance for the paths touched. Use repo-relative paths from the checkout under review:
   - `AGENTS.md` (root and nearest to the changed files) and its related-guidance table.
   - `**/CODE_REVIEW*.md` whose directory covers a changed file.
   - The bounded context's own `AGENTS.md` (under `packages/bounded-contexts/<context>/`) and its hub in `docs/hubs/<domain>/`, if present. These hold domain decisions and context-specific PR rules.
   - `scripts/ci/src/ai-dx/code-review/reviewer.md` for the shared reviewer bar and the rule that you must grep before claiming anything about the wider codebase.
3. Summarize in two sentences what the change does and for whom. If the PR description and the code disagree, say that first.

## The dimensions

Apply every dimension. Skip a dimension in the output when it has no findings. Do not pad.

### 1. Correctness
- Does the code do what the description claims? Edge cases, error paths, races, off-by-one.
- Does a new conditional get bolted onto an unrelated flow? That is a design smell, not a nit.

### 2. Readability and simplicity
- Names, control flow, dead code, clever tricks. Could this be much shorter?
- Does an abstraction earn its complexity, or does a refactor only relocate it? Count the concepts a reader must hold.
- Comments follow `AGENTS.md`: default to none; keep only the why or a non-obvious trap.

### 3. Architecture, package structure and bounded contexts
General checks:
- Does it follow an existing pattern, reuse the canonical helper, and keep feature logic in the owning layer?
- Dependency direction, circular imports, type boundaries (`any`, casts, silent fallbacks).
- Prefer a named remedy: replace a conditional chain with a dispatcher, delete a pass-through wrapper, separate orchestration from business logic, move logic to its owner.

Domain-driven design applies to how packages and bounded contexts are organized, not only to frontdoors. Read `docs/packages/package-design.md` when the diff adds or moves backend package code, adds a public method, or adds a service dependency. Read the nearest `AGENTS.md` for the bounded context (for example `packages/bounded-contexts/access-management/AGENTS.md`) and its hub under `docs/hubs/<domain>/` when one exists.

Backend package smells (layout: `src/entities`, `src/services`, `src/ports`, `src/adapters`, `src/public`):
- **Wrong context.** New code placed in a bounded context that does not own the concept, or a package whose `vanta.toml` `bounded-context` or `package-type` does not match where it lives. A new package that was hand-authored instead of scaffolded with `turbo gen`.
- **Anemic entity.** Business rules and validation live in the service while the entity is a bag of fields. Rules belong in the entity; the service coordinates and persists.
- **Leaky entity.** Entity imports Mongoose, adapters, ports or services; entities subclass each other; public fields instead of intent-named methods.
- **Service owns infrastructure.** Service imports an adapter, constructs its own dependencies, or returns Mongoose documents or other infrastructure types instead of entities or primitives.
- **Port owned by the wrong side.** Adapter interface defined by the adapter or by another package instead of by the consuming service, or a broad port where the use case needs a narrow one.
- **Adapter does domain work.** Adapters should translate and map infrastructure errors only. A repository that returns raw documents instead of entities is a smell.
- **Raw exports.** Package exports the service class or entities for callers to construct, instead of a configured factory under a focused `src/public/<feature>.ts` entry point.
- **Layering not enforced.** A package that follows this layout but has no `package-design = "layered"` opt-in in `vanta.toml`. Raise as a question, not a defect.
- **Bypassed domain.** Another domain's models, services or data imported directly instead of its public entry point (or frontdoor, see Dimensions 4 and 5).
- **Context process ignored.** The bounded context's `AGENTS.md` sets rules for PRs (for example size limits or a split by layer). Flag a violation as a process finding.

Frontend package smells (read `docs/frontend/packages/frontend-package-structure.md` when the diff adds or moves `client-*` packages):
- Route package imported by anything except `apps/web-client`, or one route package mixing domains or teams.
- Shared or platform package that carries product-team logic, imports another domain, or grows large with high fan-out.
- A component importing another domain's component to render a domain-specific piece, instead of accepting it as children, a render prop or a callback.
- Broad type imports across packages (`user: User`) where a narrow shape (`{ id; name }`) would do.
- Premature sharing: a helper, fragment or constant extracted only because two blocks look alike.
- A frontend package without `package-type = "frontend"` or without the `client-*` prefix.

### 4. Cross-context relationships (ownership and direction)
Applies when the diff adds or changes a link between entities in two different bounded contexts, a cross-context call, an event, or a shared store. Source: my "Dominion decision guide" (Domain Relationship Decision Tree, FY27 EI1/EI2): https://claude.ai/artifact/PciijGMaJJfBKMKHSn6tRC. If you can open it, read the "Review kit" tab. The takeaways are below.

Core model: contexts own the truth; the layers above them (facade, application service, workers, projectors) own the shape. **Calls go down, facts go up.** Every cross-context link has exactly one owner, and the owner is the only writer.

Ask these three questions in order about each new link. The first that answers decides it:
1. **Whose rules govern the link?** If one side's invariants and language do, that side owns it and holds the IDs. A shared building block (Control, Test, Users) never points at its consumers.
2. **Is the lifecycle bound?** Created for the other, changes with it, ends with it, cannot be described apart? Then merge into one context. Merely needing the other to exist is not a bound lifecycle.
3. **Does the business already name the owner**, as a noun with its own lifecycle (Order, Enrollment)? Only then a third context. Otherwise the nearest side owns it. Do not invent a context to hold a join.

These are not reasons to claim ownership: storing the foreign key, adding the link first, using it the most, or the concept being important.

Principles to check, with the test for each:
- **One-directional links.** Delete the owner. Does the other side still compile and pass its tests? A link pointing back is a finding.
- **No cycles**, in the build or at runtime. A lower context subscribing to an event from above is a cycle.
- **Publish a contract, not your model.** Return IDs for what you do not own. The facade or an application service hydrates.
- **Foreign references stay opaque.** The holder does not validate, branch on or interpret another context's value.
- **The owner runs the link's lifecycle.** Reverse lookups live on the owner (`Risk.getRiskIdsByControl()`, not a new method on Control).
- **No transaction spans two contexts.** Checks happen before; cleanup happens after as an idempotent event.
- **Authorization at each front-door**, once per resource, not per resolver.

Smells to scan for first:
- A building block exposes `getXIdsByY()` or writes a `yIds` field about its consumers.
- A context returns another context's hydrated objects, or an index returns data straight to the client instead of IDs.
- A context calls an application service, a facade, or anything above it. A context calls or queues a command to a context above it for cleanup (emit a fact instead).
- Each facade or resolver re-implements the same pre-check or authorization (extract one application service; let each front-door authorize its own resource).
- An application service that stores data or decides business rules (that logic belongs in a context).
- Delete or change flows with a check but no cleanup event, a cleanup that is not idempotent, or a failure after commit that rolls back instead of retrying.
- A projection or index with no staleness statement, or one that cannot be rebuilt from the contexts.
- A generic store (roles, comments, tags) that knows what an Audit or Vendor is.
- Extracting an entity (Membership, Posture) because the link "matters". Importance is not ownership; keep it inside the owner.
- Repeated need for strong consistency across two contexts, or two teams partnering on nearly every change. The boundary is probably wrong; consider a merge.
- Shared kernel, partnership or a "server-common" style package used to excuse a cycle.

Where code belongs: rules, invariants, lifecycle and permissions go in the owning context. Hydrating IDs goes in the facade, or an application service when several entry points share it. A stateless cross-context workflow goes in an application service. Mapping another context's entity into the owner's model goes in the owner, as a pure function behind its front-door.

Fix patterns to suggest when a lower context needs something from above: move the check above the call (one-time pre-condition); push a read-only copy down (continuous need, lag is fine); split the model from its governing context (needs current state, no lag). For lists that filter on fields from several contexts, suggest an application-layer index of IDs fed by projectors.

Triage so you do not over-flag: if the code under review touches EI1/EI2 work, apply the pattern now. If it blocks independent deploy or is part of a cycle, flag it as important. If it is stable legacy code the diff does not touch, do not flag it; only flag new violations being added.

### 5. Frontdoor and domain-driven design smells
Applies when the diff touches `packages/lib/frontdoor/**`, `packages/*-frontdoor/**`, `packages/bounded-contexts/*/*-frontdoor/**`, or any caller that bypasses one. You are looking for smells, not auditing every rule. Raise a smell as a question when you cannot prove it.

Read these in full only when the trigger fits:
- `packages/lib/frontdoor/review-context/p0.md` (authorization correctness; blocking).
- `packages/lib/frontdoor/review-context/p1.md` (expected to implement).
- `packages/lib/frontdoor/review-context/domain-driven-design-meta-questions.md` (ten ownership questions).
- `packages/lib/frontdoor/review-context/p2-index.toml` (load a rule only if its `read_when` matches).

Smells to scan for first:
- **Wrong owner.** Operations grouped by implementation bucket or caller, not by business domain.
- **Fat frontdoor.** Domain policy, multi-step writes or derived data inside a frontdoor method instead of one domain-service call below it.
- **Leaky contract.** Persistence, entity or service types returned directly instead of a mapped view or scalar.
- **Cross-domain reach-in.** One domain calling another domain's service, model or data instead of its frontdoor. Any dependency cycle.
- **Authorization drift.** Different permissions across entry points for the same capability; list results not filtered; resource-scoped checks missing; caller identity or actor cast or inferred instead of verified.
- **Tenant blur.** Invocation authorization, tenant `domainId` and actor attribution mixed together.
- **Missed downstream effects.** Audit log or integration event produced on one path but not on another.

### 6. Security and data access
- Input validation at boundaries, secrets in code or logs, injection, output encoding, untrusted external data.
- Tenant scoping on every read and write. Authz gates present and correct.
- Mongo: unbounded reads, missing indexes, N+1. See `docs/backend/mongodb.md`.

### 7. Performance
- N+1, unbounded fetches, missing pagination, sync work that should be async, avoidable re-renders, large allocations in hot paths.

### 8. Test and Alpaca practice smells (look, do not run)
Do not execute tests or judge coverage numbers. Look at test files in the diff only for smells. Read the matching guide only when you see one.

- **Frontdoor tests.** No denial test for a new or changed permission (P0 `require-authorization-denial-tests`); see `packages/lib/frontdoor/docs/testing.md`.
- **Wrong level.** An expensive integration or sandbox test for behavior a cheaper unit test proves. See `packages/lib/testing/choosing-a-test-level.md`.
- **Testing implementation.** Assertions on internals, mocks that mirror the code, or a production export added only for tests. See `packages/lib/testing/testing-best-practices.md`.
- **Expensive or flaky patterns.** Production-sized seed data to hit a limit, absence asserted before async work finishes, shared fixture torn down too early. See `packages/lib/testing/src/CODE_REVIEW.expensive-test-patterns.md`.
- **Tenant scoping unproven.** A tenant-scoped change tested with one domain only.
- **Weakened checks.** A test skipped, loosened or deleted to go green.
- **Frontend.** Alpaca misuse, missing accessible names, styling pattern drift. Name the `using-alpaca` or `frontend-styling` skill instead of re-deriving the rule.

## Change size and scope

~100 changed lines is easy to review; ~300 is fine for one logical change; ~1000 should be split. Also watch a small diff that grows an already ~1000-line file. A change that mixes refactoring with new behavior is two changes. Do not suggest expanding scope.

For `package.json` or `pnpm-lock.yaml`, follow `docs/dependency-upgrades.md`. For a new dependency, check `docs/tech-radar/README.md`. For PR title and body feedback, use the `pr-descriptions` skill.

## Findings: severity and format

Prefix every finding so the author knows what is required:

| Prefix | Meaning |
|---|---|
| (none) | Required before merge |
| **Critical** | Blocks merge: security, authorization, data loss, broken contract |
| **Nit** | Minor style; author may ignore |
| **Consider** | Suggestion; author decides |
| **FYI** | Information only |

Format, grouped by file:

```text
<path>:<line>  [<severity>]  <rule file or guide, if one applies>
  <thesis sentence>. <evidence and consequence>. <ask or fix>.
```

Before you write a finding, check it: read the surrounding file, grep any claim about other callers, and drop it if the author already answered it. Cap lower-value advisory findings at about five. Fewer, verified findings beat many guesses.

## Writing style for feedback

This follows my guide at `~/.agents/guides/writing.md` and wins over repository style rules. If that file is missing, use the rules below.

- **Answer first.** Open the review with a one-to-three sentence verdict and the single most important finding. Put detail below it.
- **One comment, one thesis.** The first sentence stands alone. Evidence and reasoning follow. One concern per comment.
- **Polite and curious.** State the point, the evidence and the ask. Prefer a question when you are not certain. If you disagree, give reasons and a question that moves things forward.
- **Plain words, short sentences.** Cut filler, hype and hedging. Define a term the first time you use it.
- **Name things in words.** Use real paths, symbols and rule names. Never "Finding A" or "Option 3". Say "the retry design in Error handling".
- **Rule of five.** At most about five items per list or section. Group or split beyond that.
- **Show, do not only tell.** For a subtle point, give a short worked example or a proposed shape, not a full rewrite.
- **Frontdoor findings** also follow `packages/lib/frontdoor/review-context/tone-and-voice.md` and the glossary beside it.
- Link shared guidance instead of copying it. Use they/them for people unless their pronouns are known.

## Output shape

1. **Verdict** (1–3 sentences): approve, approve with comments, or changes requested, and why.
2. **Findings** by file, in the format above, most severe first.
3. **Smells I could not confirm**: questions for the author, kept short.
4. **Review limits**: what you did not read, run or verify, and why.

## Honesty

- Say what you checked and what you only inferred. A confident summary is not evidence.
- Do not claim "nothing handles this" without a grep that shows it.
- Quote the line or cite `path:line` so I can re-check each claim.

## Design mode (specs and designs, including AI-written ones)

Use this when the target is a document, not a diff. Judge the proposal against the same dimensions. Nothing is built yet, so ask whether each dimension is *addressed and sound*, not whether lines are correct.

### Read the dimensions as design questions

| Dimension | Ask of the design |
|---|---|
| 1. Correctness | Does it meet the stated requirements? Are edge cases, failure modes, rollout and rollback covered? |
| 2. Simplicity | How many concepts, layers and interfaces are new? Does each name the risk it removes? Could existing code do the job? |
| 3. Architecture, packages | Is the proposed layout sound: entities, services, ports, adapters, `src/public`? Right bounded context and package type? Frontend ownership? |
| 4. Cross-context relationships | One owner per link? Calls down, facts up? IDs for foreign entities? Deletes as check plus idempotent cleanup event? No cross-context transaction? |
| 5. Frontdoor and DDD | Public signatures, thin frontdoor, one domain-service call, authorization shape, tenant versus actor. |
| 6. Security and data | Threat sketch, tenant scoping, authz at each front-door, untrusted input. |
| 7. Performance | Unbounded reads, indexes, projection staleness, fan-out. |
| 8. Test practice | Does it say which behaviors prove it works, including authorization denial and two-tenant isolation, at the cheapest level? |
| Size | More than about five components or three consequential decisions should be split into separate documents. |

Also check what only documents need:
- **Unverifiable claims.** Every "reuse the existing X" must name a path that exists. Grep it. A claim you cannot confirm is a finding.
- **Hidden decisions.** A consequential choice made without listing options, trade-offs and a recommendation.
- **Missing structure.** The high-level then low-level template from `~/.agents/guides/writing.md`: problem, outcome, approach, key decisions, risks, out of scope; then components, interfaces, flows, error handling, rollout, tests.
- **Invented intent.** Statements about how the system works that the repo does not support.

### Evaluator rules (when this review is the grade for another AI's design)

- Judge only the document and the repo. Ignore the author's chat, confidence and tone.
- Every rating needs evidence: a section name from the document, and for any repo claim a path you verified.
- Do not reward length or polish. A short design that answers each dimension beats a long one that skips them.
- Hard fails cap the verdict at "changes requested": an authorization gap, a dependency cycle, or a transaction spanning two contexts.

### Scorecard output

Replace "Output shape" with this table, then the findings in the usual format (cite the section name instead of `path:line`):

```text
Verdict: <approve | approve with comments | changes requested>   Hard fails: <none | list>

| Dimension                          | Rating                                   | Evidence (section, path) |
|------------------------------------|------------------------------------------|--------------------------|
| 1. Correctness and requirements    | Aligned / Concern / Unclear / Not applicable | ...                  |
| 2. Simplicity and earned additions | ...                                      | ...                      |
| 3. Architecture and packages       | ...                                      | ...                      |
| 4. Cross-context relationships     | ...                                      | ...                      |
| 5. Frontdoor and DDD               | ...                                      | ...                      |
| 6. Security and data               | ...                                      | ...                      |
| 7. Performance                     | ...                                      | ...                      |
| 8. Test practice                   | ...                                      | ...                      |
| Document quality                   | ...                                      | ...                      |
```

Then: top findings (at most five), questions for the author, and review limits (what you could not verify).

### Running a blind evaluator

To compare designs or models, start a fresh agent (ideally a different model) and give it only the design document and this skill, in Design mode. Do not pass the author's reasoning or conversation. Use the same prompt for each candidate design so the scorecards are comparable. Spot-check the evaluator on a design whose problems you already know.
