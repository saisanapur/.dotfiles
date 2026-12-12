# Engineering guide

Craft principles for designing, writing and reviewing code. The aim is simplicity that a human can review quickly. Repository conventions (language rules, required comments, lint) take precedence for mechanics.

## Design and boundaries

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

Review along five axes, in this order (adapted from Addy Osmani's `code-review-and-quality` skill):

1. **Correctness:** matches the spec, and handles edge cases and error paths. Would an equivalent but wrong implementation still pass the tests?
2. **Security:** authorization, tenant isolation, input validation, and secrets.
3. **Architecture:** domain and layer boundaries, dependency direction, reuse of canonical helpers. Does the change reduce complexity, or only move it around?
4. **Readability and simplicity:** names, flow, and interface size. Are there conditionals bolted onto an unrelated flow?
5. **Performance:** N+1 queries, unbounded fetches, sync work that should be async.

For each problem, propose the fix, not just the problem. For example: replace conditionals with a typed model, move feature logic to the package that owns it, or delete a pass-through wrapper. Classify findings as must-fix, should-fix or nit, and say what is done well. Approve a change that clearly improves code health, even if it isn't how you would have written it.

For complex or high-risk work, get a second opinion from a different model or agent. Claude-written work gets a Codex review, and Codex-written work gets a Claude review. Give the reviewer the requirements and the diff, but not your conclusions. Ask it to confirm the key outcomes were achieved.
