---
name: loop-investigate
description: Investigate a bug, alert, incident, product question or technical option without changing anything, and return a cited answer with a recommendation. Use for "why is X happening", "investigate Y", "root cause Z", "research how we could do W", "what are the options for V".
---

# Investigate before acting

This skill is read-only. Don't edit code, push, or change tickets. A fix needs a separate go-ahead from me. Read `~/.agents/guides/writing.md` for the output format.

## 1. Frame the question

- State the question, the decision it will inform, and who acts on the answer.
- Set a timebox and a done check, for example: "a root cause backed by a reproduction" or "three options ranked against these constraints".

## 2. Gather evidence

- Start with the cheapest sources that can settle it: code, tests, logs and metrics (through approved connectors only), tickets, PRs, the KB and `epd-skills` docs.
- Split independent threads across parallel agents. Give each one a narrow question and a shared report format.
- Keep facts apart from hypotheses. Save excerpts, queries and links as you go.

## 3. Test the leading hypothesis

- Look for evidence that would disprove it, not just support it.
- Reproduce it when you can, and mark each claim: confirmed, likely, or unverified.

## 4. Report

Use the writing guide's research shape: the answer, then quoted and linked evidence, then what contradicts it, what you couldn't inspect, and the next step.

- **For options:** give the three best, with trade-offs and one recommendation.
- **For opportunities:** give the customer friction (with file:line), the impact, and a near-term and a long-term path.

Offer to publish the report as a shareable artifact.

## Stop and report when

- The timebox ends.
- Access is blocked after you've tried each way in from the autonomy guide.
- Answering would require changing something.
