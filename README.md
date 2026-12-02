# Maskin for Cursor

Run the Meeting Flow from Cursor. Every meeting becomes one record with its analysis, and every promise made in it becomes a task with an owner and a date, followed until it is done.

This plugin connects Cursor to your [Maskin](https://maskin.io/?utm_source=cursor) workspace and carries the four skills of the Meeting Flow, so Cursor's agent works with the same rules as the Meeting Manager, the digital employee that runs the Flow in Maskin.

## The Meeting Flow

Read the full [Meeting Flow page](https://maskin.io/marketplace/meeting-loop/?utm_source=cursor) or [install the Flow in your workspace](https://maskin.io/install/meeting-loop?utm_source=cursor).

What the Flow does for a meeting:

- Reads the transcript from the meeting tool you have connected, or a written reflection, and files one meeting record. No duplicates, even with several transcript sources.
- Writes an analysis shaped by the kind of meeting: sales, customer success, product feedback, internal project, and more.
- Links attendees to existing contacts and companies. It creates contacts only for outside attendees and never invents names.
- Files a task for every promise with a suggested owner, and records decisions, objections and findings with a speaker quote.
- Follows up on promises from the last 14 days and posts open commitments before the next meeting with the same people.
- Drafts internal meeting agendas and carries over open actions without overwriting an agenda written by hand.

Replies to people outside your company stay with your team.

## Skills in this plugin

- **meeting-ownership**: ingest from any source without duplicates, read in three passes, delegate, keep the commitments ledger, run follow-ups.
- **meeting-types-and-summaries**: classify a meeting by content and write the analysis in the layout for its type.
- **meeting-people-and-extraction**: handle attendees, contacts and companies, and file tasks, decisions, insights and objections.
- **meeting-internal-jobs**: draft agendas for internal meetings and turn action items into tasks.

## Set up

You need a Maskin account and a workspace. [Sign up](https://maskin.io/signup?utm_source=cursor) if you do not have one, then [install the Meeting Flow](https://maskin.io/install/meeting-loop?utm_source=cursor) so the workspace has the digital employee, its triggers and its skills.

1. In Maskin, open **Settings**, then **MCP**, then the **Other** tab. Copy your API key (it starts with ank_) and your workspace ID.
2. Set two environment variables before you start Cursor, so the key never sits in a file:

        export MASKIN_API_KEY="ank_your_key_here"
        export MASKIN_WORKSPACE_ID="your-workspace-id"

3. Install the plugin (below) and restart Cursor.
4. Ask Cursor: "List the objects in my Maskin workspace." Then try: "Show me the open commitments from my last meeting."

Never commit your key. The plugin reads it from the environment only.

## Install

From the Cursor Marketplace: search for **Maskin**. The listing is not live yet.

From source: clone this repository into your local plugins folder, then restart Cursor.

        git clone https://github.com/sindre-ai/maskin-cursor-plugin ~/.cursor/plugins/local/maskin

## What you connect yourself

Nothing ships connected. In Maskin, connect the meeting tool you use (Google Meet or Microsoft Teams give a transcript directly; Zoom needs a notetaker tool). Google Calendar is optional and enables agenda drafts. If you connect none, add a written reflection to a meeting and Maskin works from that.

## More

- [Maskin docs](https://maskin.io/docs/?utm_source=cursor)
- [Maskin source code](https://github.com/sindre-ai/maskin)

## License

Apache 2.0. See [LICENSE](LICENSE).
