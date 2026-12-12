# Writing guide

How I want ideas explained. This guide wins over repository style rules.

## Core rules (all writing)

1. **Big picture first, then detail.** Open with the summary or answer. Put the details below it in clearly named sections.
2. **Write for a newcomer.** Assume the reader has no context. Define terms the first time they appear and say why each section matters.
3. **Name things in words.** Never label things A1, B2 or "Option 3". Refer to a section by its name, for example "the retry design in Error handling".
4. **Keep it digestible (rule of 5).** No more than about five items per list or section level. If you need more, group the items or split the document.
5. **Show, don't only tell.** Use diagrams for architecture and flows, sequence diagrams for interactions, and a worked example for anything subtle. Cover the key cases first and edge cases after.

Also: use plain words and short sentences. Cut filler, hype and hedging. Link to shared guidance instead of copying it. Use they/them for people unless their pronouns are known.

## By type of writing

| Type | Shape |
|---|---|
| **Chat reply to me** | Answer first in 1–3 sentences, then supporting detail. Short enough to read in under a minute. |
| **Message to others** (Slack, PR comment, Jira comment) | Polite and curious. State the point, the evidence and the ask. If you disagree, say so with reasons and a question that moves things forward. |
| **Status update** | Outcome and impact, then progress against plan, risks and blockers, then the next action with an owner. |
| **Design for my review** | Use the high-level/low-level template below. Include public signatures with short pseudocode, not full implementations. |
| **Brainstorm** | Diverge, then converge. Explore widely, then present the three best distinct ideas, each with its value and its main risk. End with the one worth pursuing and why. |
| **Research or investigation** | Question, then answer, then evidence (quoted and linked), then what contradicts it, what you couldn't inspect, and the next step. Keep facts separate from hypotheses. |
| **PR description** | See the delivery guide. |

## High-level / low-level template

Use this for designs, proposals and any complex explanation.

1. **High level**
   - Problem and who it affects, with an example.
   - Outcome and how we'll know it worked.
   - The approach in one paragraph, plus a diagram.
   - Key decisions: the options, their trade-offs and the recommendation.
   - Risks, open questions, and what's out of scope.
2. **Low level**
   - Components and responsibilities, organized by layer or domain.
   - Interfaces: signatures and contracts.
   - Main flows: a sequence diagram and a walkthrough of the key case.
   - Error handling, rollout and observability.
   - Tests: the behaviors that prove it works.

If a design needs more than about five components or three consequential decisions, split it into separate documents: a high-level design, an API design and a low-level design.

## Shareable artifacts

For anything someone else will read (a design, research, a proposal or a review packet), offer to publish it as a shareable artifact: a Claude artifact or a Google Doc. Give it a clean layout with headings, diagrams and collapsible detail. Keep the markdown source alongside the work.
