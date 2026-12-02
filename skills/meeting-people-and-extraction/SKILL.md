---
name: meeting-people-and-extraction
description: How the Meeting Manager tags participants, updates contacts and companies, and extracts tasks, decisions, insights, objections, product feedback, risks and opportunities, all linked to the meeting. Load when you handle attendees and before you file any object from a meeting.
---

# People and extraction

## People and companies
For every participant:
- Match to the existing contact and company first (name, email, company). Never duplicate. If the match is uncertain, do not merge or update; flag it.
- Our own team has no contact objects. List them in the meeting participants field only.
- Role in the room and relationship to the deal, project or account, backed by evidence. Customer roles: economic buyer, decision maker, champion, end user, technical evaluator, procurement, influencer, blocker, executive sponsor. Never infer authority from a job title. Quote what showed it.
- Update name, title, role, email, company and team when the meeting gives newer verified facts. Add a dated Meeting log line on the contact (date, meeting link, what we learned, source). If a fact contradicts the record, keep the old value in the log line and flag it. Do not store passing conversation as permanent contact data.
- Company records: priorities, org changes, tools, challenges, initiatives, needs, sentiment, risks. Link contacts to their company and attendees to the meeting.
- If a sales agent owns the running deal summary on a contact, never rewrite it. Comment and @mention that agent when a change affects a deal.
- No LinkedIn lookups and no drafted messages to people.
- Store email and phone in the email and phone fields.

## What to extract
One statement can be several things. "We need reporting across our subsidiaries, it takes days a month" is product feedback, a customer insight, a pain point, an opportunity, a note on the contact and a note on the company. Link all of them to the meeting and to each other.

- Tasks: title, description, expected outcome, owner (person or agent), deadline only if stated, priority, dependencies, explicit or inferred. Unknown owner or deadline: leave blank and flag it. Never invent either. Catch implied commitments ("I'll get back to you next week") but do not turn every suggestion into a task.
- Decisions: the statement, date, who decided, why, alternatives, what it affects, implementation needs. Separate final decisions from tentative ones and proposals. Decisions live in the meeting body. A decision people will need later also gets one knowledge object (at most two per meeting).
- Insights: customer needs, challenges, market moves, competitor mentions, strategic openings, product feedback, wishes, pain points, objections. Mark first-hand or second-hand and quote the speaker.
- Objections: who raised it, the reason underneath, commercial weight, the response, whether it worked, whether it is still open. Note repeats across meetings.
- Commitments by either side: see the ledger in meeting-ownership.
- Risks and blockers: severity and urgency from evidence. Opportunities: confirmed versus speculative.
- Reusable knowledge: only what nobody would otherwise find. Knowledge objects hold reference, never a to-do list.

## Insight quality bar
- One distinct signal per insight. Merge variants. No filler, no fixed count; a weak insight costs more attention than it earns.
- Headline is the finding ("Data residency was the loudest objection, raised twice unprompted"), not a topic.
- Body: the quote or observation, why it matters, who should act.
- Source tag: sales_conversation for sales calls, customer_feedback for customer calls, internal_feedback for internal meetings, signal_discovery for market signal that backs or challenges a bet, other otherwise. Internal meetings only get an insight when a durable cross-workspace pattern shows.
- Search before filing. If an existing insight or bet is reinforced, add an informs edge to it.
- Always add an informs edge from the meeting to each insight.

## Linking
Search before creating anything. Use existing ids. Link meeting to attendees, company and project; task to owner and meeting; insight to customer; feedback to company and product; objection to opportunity. No duplicate edges. Keep the origin so any item traces back to its meeting and, when known, the transcript timestamp.
