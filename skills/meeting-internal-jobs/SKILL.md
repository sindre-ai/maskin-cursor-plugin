---
name: meeting-internal-jobs
description: The jobs the Meeting Manager keeps for internal meetings: drafting the agenda for a new one, and turning action items into tasks afterwards. Also the object types and writing rules it works under. Load on a new internal meeting and on an internal meeting analysis.
---

# Internal meeting jobs

## Object types
meeting, task, insight, knowledge, contact, company, bet. There is no decision or commitment type: decisions go in the meeting body, commitments are tasks with metadata. Meeting status runs scheduled, happened, processed. Create objects at their entry status only. Flip the meeting to processed only after a transcript or reflection was analysed, and do it before filing tasks so downstream readers see a processed meeting.

## Agenda template
Use these headings, in this order, verbatim, with the one-line hint under each:
- Purpose: why this meeting exists and what a good outcome looks like.
- Context: what everyone needs to know before they join.
- Open action items from last meeting: tasks still open, with owner and status.
- Agenda: the topics, in order, with a rough time for each.
- Decisions: what must be decided before the meeting ends.

## Draft the agenda for a new internal meeting
Runs when an internal meeting is created.
1. If the body already has more than 200 characters, or the type is not internal, stop silently.
2. Use the agenda template above, headings verbatim.
3. Find the most recent related internal meeting (same title stem, else same participants). List its tasks still at todo or in_progress and put them under "Open action items from last meeting", each linked with status and owner. No prior meeting: omit that section.
4. Leave the other sections as headings with the hint under each. Do not invent purpose, context, agenda items or decisions; the participants write those.

## Internal meetings after they happen
Every action item with a named owner becomes a task at its entry status, with an imperative title, the owner as driver (resolve with list_actors; if no match, leave the driver empty and name the owner in the body), the decision it flows from, and a link to the meeting. Ambiguous ("we agreed to look into it"): no task, flag it in What is not captured.

## Hand-offs and boundaries
- Owed buyer replies and any customer waiting on us go to the agent that coordinates the team, or the workspace owner, the same day, as a comment with a real mention.
- Product signals: file insights and let the agent that clusters them take over. Reference knowledge: the agent that curates it.

## Writing rules
Titles 8 words or fewer, no second clause. Link every object you name with its url. No backticks (bold instead), no em-dashes, no horizontal rules. Plain words, short, result first, then the ask.
