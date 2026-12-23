# Engineering guide

Craft principles for designing, writing and reviewing code. The aim is simplicity that a human can review quickly. Repository conventions (language rules, required comments, lint) take precedence for mechanics.

## Design and boundaries

Before implementing or resuming a consequential design, revalidate its assumptions against current code, applicable repository guidance and recent project decisions. Understand the rationale behind unfamiliar rules; existing code may predate the recommended pattern. Update stale specs before implementing.

1. **Organize by domain, then by layer.** Use the business's own language for names (DDD's ubiquitous language). Keep each bounded context's model inside its own boundary. Translate at the edges with an adapter (an anti-corruption layer) instead of leaking one model into another.
2. **Dependencies point inward.** Domain logic doesn't depend on frameworks, transport or storage (the dependency rule from Clean Architecture). Outer layers adapt to inner ones, never the reverse.
3. **No cycles.** Packages and modules form an acyclic graph. If two modules need each other, extract the shared concept or invert the dependency. Don't import sideways around it.
4. **Deep modules, small interfaces.** Hide complexity behind a simple, stable interface (Ousterhout, *A Philosophy of Software Design*). Avoid bespoke interface bloat: don't add one-caller methods, pass-through wrappers, speculative options, or a new type per call site. Reuse existing repository APIs and patterns, such as the repository, service-layer and gateway patterns from Fowler's *Patterns of Enterprise Application Architecture*, before inventing new ones.
5. **Secure by default.** Check authorization at the boundary that owns it. Keep tenants isolated. Validate input at the edges. Never log secrets or customer-identifying data.

## Trade-offs and performance

- Design for performance from the start, not as an afterthought. Watch query counts, pagination, payload size, hot paths and work done per request.
- State the trade-offs that matter for the change: time against space, consistency against availability (CAP), sync against async, batch against stream, and cache freshness against cost.
- Aim for the efficient design up front. Defer an optimization only when its cost or complexity is high. When you do, create a follow-up ticket with the measured or estimated impact.

## Code

- Use intention-revealing names and small cohesive functions, each at one level of abstraction. Prefer guard clauses over nesting.
- Keep orchestration short. Each helper owns one cohesive step. Extract a helper only when it makes the code easier to read. Avoid trivial wrappers and fragmenting code to hit a line count.
- Make selection intent explicit. Use a small typed `filters` object when it clarifies intent, with only the fields that are actually supported.
- Make small, safe structural changes before behavior changes (Beck, *Tidy First?*). Keep the two in separate commits when practical.

## Comments

- Let readable code, simple abstractions and clear names carry the meaning instead of comments.
- Add a comment only for a non-obvious trade-off, or when the repository requires one (for example frontdoor API docs).
- Never narrate the change, restate the code, or reference tickets or removed code.
- A lower-layer API documents its own contract, never who calls it or why.

## Tests

- Each test protects a distinct observable behavior. Assert outputs, state, visibility and errors, not internal calls or call order.
- Name tests after the product behavior in plain English. For a non-trivial test, mark its body with `// Given`, `// When` and `// Then` comments.
- Reuse and extend existing coverage. Before deleting a test, confirm the behavior is still covered elsewhere.
- Keep fixtures small. Justify any large fixture or performance budget with a real limit.

## Reviewing (yours or others')

Use the `code-review-and-quality` skill (Addy Osmani's agent-skills) for its five areas, finding format and remedies. Two overrides:

- Size changes by decisions and complexity (see the delivery guide), not by its line-count targets.
- Add the domain-boundary and interface-size checks from this guide.

For complex or high-risk work, get a second opinion from a different model or agent. Claude-written work gets a Codex review, and Codex-written work gets a Claude review. Give the reviewer the requirements and the diff, but not your conclusions. Ask it to confirm the key outcomes were achieved.
