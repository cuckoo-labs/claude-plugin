# Cuckoo for Claude

[Cuckoo](https://www.cuckoo.so/) translates meetings in real time. Use Claude
to catch up in your language, compare decisions across teams, or read a
speaker’s original words alongside the translation saved during the call.
Follow the source links to check the conversation yourself.

## Try it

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

## Skills

Ask in your own words or use a command.

| Command | What you get |
| --- | --- |
| `/cuckoo:catch-up` | A digest of this week’s meetings so far, grouped by topic. Try `/cuckoo:catch-up APAC meetings this month in Japanese`. |
| `/cuckoo:recap` | Decisions, action items and open questions from your latest meeting. Try `/cuckoo:recap Japan Weekly Sync in Korean`. |
| `/cuckoo:meetings` | Search, schedules and transcript lookups. Try `/cuckoo:meetings What did we say about pricing last week?` |

Each search covers one workspace. Name it in your request to switch from
your last active workspace. Claude flags incomplete results and distinguishes
translations it generates from those Cuckoo saved during the meeting.

## Access and privacy

The plugin connects to `https://mcp.cuckoo.so/mcp` through [`.mcp.json`](.mcp.json).
It runs no local code. All five tools are read-only. The plugin cannot join
calls, change sharing settings or edit meetings.

| Tool | What it reads |
| --- | --- |
| `get_account_info` | Available workspaces and the default workspace. |
| `list_meetings` | Past and upcoming meetings, with title, recorded speaker and date filters. |
| `get_meetings` | Details and saved summaries for up to ten meetings at a time. |
| `get_meeting_translation` | Original speech, speakers, timestamps and saved translations for one meeting. |
| `query_meetings` | Answers across past meetings with source references and coverage details. |

Claude sends tool arguments such as meeting IDs, search terms, language or
your question to Cuckoo with your OAuth token. Cuckoo returns only records
your account can access. For `query_meetings`, Cuckoo processes the selected
records with a language model. Clerk, Cuckoo’s sign-in provider, receives
tool names, timing and outcomes for activity reporting. Tool arguments and
results are excluded from those reports.

[Privacy policy](https://www.cuckoo.so/privacy) · [Terms of service](https://www.cuckoo.so/terms) · [Contact support](https://www.cuckoo.so/contact)
