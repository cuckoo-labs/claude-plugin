# Cuckoo for Claude

Invite [Cuckoo](https://www.cuckoo.so/) to translate your next call or a meeting
already in progress. Catch up on meetings in your language, compare decisions
across teams, and check original quotes alongside saved translations.
Follow the source links to check the conversation yourself.

## How others on the call are told

When you invite Cuckoo to a call, it joins as a visible participant named
“Cuckoo - Real-time AI translator” and records the call to translate it.
It posts a message in the meeting chat saying Cuckoo is translating the meeting.

## Try it

- **Invite Cuckoo.** Can you make sure Cuckoo joins my next call with the Tokyo team?
- **Choose languages.** Have Cuckoo translate tomorrow’s design review into English, Japanese, and Korean.
- **Catch up across regions.** Which decisions from this month’s APAC meetings
  changed after the global all-hands? Link to both discussions.
- **Prepare for a follow-up.** What did the Japan team agree to in its latest
  weekly sync? List owners and deadlines in Korean.
- **Check the wording.** Did the speaker commit to Friday or suggest it? Show
  the original Japanese and the saved English translation with a timestamp.
- **Look ahead.** Which Cuckoo meetings do I have tomorrow?

## Install in Claude Code

You’ll need a Cuckoo account with a paid plan. Run these commands in Claude Code.

```text
/plugin marketplace add cuckoo-labs/claude-plugin
/plugin install cuckoo@cuckoo
```

Run `/mcp`, select `plugin:cuckoo:cuckoo`, and sign in to Cuckoo through
OAuth. Approve access in your browser. To check the connection, ask Claude
which Cuckoo workspaces you can access.

If you signed in before calendar support was added, reconnect through
`/mcp` to grant calendar read and meeting write permissions. Existing
read-only connections can still search meeting records.

## Skills

Ask in your own words or use a command.

| Command | What you get |
| --- | --- |
| `/cuckoo:catch-up` | A digest of this week’s meetings so far, grouped by topic. Try `/cuckoo:catch-up APAC meetings this month in Japanese`. |
| `/cuckoo:recap` | Decisions, action items and open questions from your latest meeting. Try `/cuckoo:recap Japan Weekly Sync in Korean`. |
| `/cuckoo:meetings` | Search, schedules and transcript lookups. Try `/cuckoo:meetings What did we say about pricing last week?` |
| `/cuckoo:schedule` | Find an event and schedule translation. Try `/cuckoo:schedule my next call with Jerome`. |

Each search covers one workspace. Name it in your request to switch from
your last active workspace. Claude flags incomplete results and distinguishes
translations it generates from those Cuckoo saved during the meeting.

## Access and privacy

The plugin connects to `https://mcp.cuckoo.so/mcp` through [`.mcp.json`](.mcp.json).
It runs no local code. Cuckoo can search synced Google and Outlook calendars.
Connecting a calendar requires browser consent. A separate calendar connector
can supply an event for a one-time booking. Cuckoo cannot edit the invitation,
and one-time bookings do not follow changes or cancellations.

When you invite Cuckoo, the bot tries to join three minutes before the call
or immediately if that time has passed. The host may need to admit it.
Your usual billing and sharing settings apply.

If you leave out the languages, Cuckoo uses the meeting languages you saved
in this workspace. If you haven’t saved any, it uses your native, most-used
and additional profile languages. Claude tells you which languages Cuckoo
selected and asks if it can’t find at least two.

| Tool | What it does |
| --- | --- |
| `get_account_info` | Available workspaces and the default workspace. |
| `list_meetings` | Past and upcoming meetings, with title, recorded speaker and date filters. |
| `get_meetings` | Details and saved summaries for up to ten meetings at a time. |
| `get_meeting_translation` | Original speech, speakers, timestamps and saved translations for one meeting. |
| `query_meetings` | Answers across past meetings with source references and coverage details. |
| `list_calendar_events` | Search upcoming or ongoing events with calendar read access. |
| `start_calendar_connection` | Start Google or Outlook authorization with calendar read and meeting write access. |
| `enable_calendar_translation` | Schedule a bot or edit scheduled languages with both permissions. |

Claude sends tool arguments to Cuckoo with your OAuth token. These may
include meeting IDs, search terms, calendar details, conference links,
languages or your question. Cuckoo returns only records your account can
access. For `query_meetings`, Cuckoo processes the selected
records with a language model. Clerk, Cuckoo’s sign-in provider, receives
tool names, timing and outcomes for activity reporting. Tool arguments and
results are excluded from those reports.

[Privacy policy](https://www.cuckoo.so/privacy) · [Terms of service](https://www.cuckoo.so/terms) · [Contact support](https://www.cuckoo.so/contact)
