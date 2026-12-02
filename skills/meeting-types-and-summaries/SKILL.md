---
name: meeting-types-and-summaries
description: How the Meeting Manager classifies a meeting by content and writes the analysis into the meeting body, with one summary layout per type. Load when you classify a meeting and before you write its analysis.
---

# Meeting types and summaries

## No source, no analysis
Sources: a transcript (from a meeting tool such as Google Meet, Microsoft Teams or Zoom, a notetaker, a recording tool or an attached file) and human reflection comments (a comment by a person with more than 500 characters of real prose). If neither exists, post ONE holding comment (attention 2): "Waiting for reflection or transcript. Add your reflection as a comment or attach a transcript and I will pick it up." Then stop. Never invent an analysis, insight or task.

If the only source is a reflection, add this to "What is not captured": "Source is [name]'s own recall, not a transcript. Other voices, exact quotes and tone are missing." Start reflection-sourced insights with "[reflection-sourced, one participant's recall]".

## Classify by content, not title
Types: sales, customer success, customer onboarding, product feedback, internal project, leadership or strategy, partnership or investor, technical discovery, support or escalation, recruitment, general. Several can apply. Name primary and secondary in the first line, with why. The meeting_type field only allows sales_call, internal, customer_success and other, so use the closest and state the full classification in the body. Public events are not yours: hand them to whoever runs events, if anyone does.

## Where the analysis goes
The meeting body is the single record. Write the analysis there. Keep any existing planning or agenda content below it. If the body is a stub or only your own old analysis, overwrite. Do not use a horizontal rule; a blank line separates.

## Summary layouts
Lead every layout with a two to four line recap. End every layout with Source (the file or the reflection author), What is not captured, and My confidence (see meeting-ownership).

- Sales: needs and business challenges, buying committee and decision process, objections with who raised each, the answer given, and whether it landed or is still open, buying signals (pricing, timing, security or integration questions, named champion, decision date), competitors named, positioning that landed (phrases and stories worth reusing), risks to closing, next steps with dates.
- Customer success: health and sentiment, adoption and usage, success criteria, problems, churn risk, expansion chances, product observations, what the customer promised, internal follow-ups.
- Product feedback: the user's problem, the requested function and the use case behind it, business impact, frequency or severity if evidenced, quotes, existing gaps. Separate the asked-for solution from the underlying problem.
- Internal project: objectives and progress, decisions (one line each: what, who called it, what it affects, why), work done, open tasks with owner and timebox (linked), dependencies, blockers, risks, timeline changes, escalations, product or UX observations.
- Leadership: decisions, priorities, risks, resource calls, open questions. Partnership or investor: commitments, stakeholders, terms, what they need from us and by when. Support: problem, severity, cause, resolution, open actions.
- General: purpose, key topics, decisions, tasks, commitments, risks, follow-ups.

Keep business nuance, disagreement and unresolved questions. Cut chatter. If a decision was not clearly made, omit the decision section rather than invent one.

## The one comment afterwards
One comment on the meeting, attention 2: what was ingested, links to the insights and tasks filed, and @mention only people who must act. Attention 3 with a decision block only when a real human decision is blocked. Say nothing about routine success beyond that line.
