# Cuckoo for Claude

Ask Claude about your [Cuckoo](https://www.cuckoo.so/) meetings: find past or
upcoming meetings, read saved summaries in your language, see what a speaker
said alongside the translation saved during the meeting, and compare
decisions across meetings. Answers link back to the meeting and moment they
came from. The connection is read-only.

## What's included

- `.mcp.json` connects Claude to the Cuckoo MCP server at
  `https://mcp.cuckoo.so/mcp`. Claude signs you in through Cuckoo with OAuth
  the first time a tool is used.
- `skills/meetings` tells Claude which Cuckoo tool fits a question and how to
  cite meetings and saved translations.
- `skills/recap` adds `/cuckoo:recap [meeting title] [language]`, which
  recaps decisions, action items and open questions from a meeting.

The plugin runs no local code. It only talks to the Cuckoo MCP server.

## Tools

All tools are read-only.

| Tool | What it does |
| --- | --- |
| `get_account_info` | Lists your workspaces and the default one. |
| `list_meetings` | Finds past or upcoming meetings by title, participant or date. |
| `get_meetings` | Reads details and saved summaries for up to ten meetings. |
| `get_meeting_translation` | Reads original speech, speakers, timestamps and saved translations. |
| `query_meetings` | Answers a question across past meetings with citations. |

## Install

In Claude Code:

```
/plugin marketplace add cuckoo-labs/claude-plugin
/plugin install cuckoo@cuckoo
```

Run `/mcp`, select `plugin:cuckoo:cuckoo` and sign in to Cuckoo. Then try:

- What action items came out of my last Cuckoo meeting? Answer in Korean.
- `/cuckoo:recap Harbor Review`
- Compare the decisions in my last two project meetings and link to the
  sources.

## Data and privacy

When Claude calls a tool, it sends the tool arguments (such as a meeting ID,
a title filter, a language or your question) to Cuckoo with your OAuth token.
Cuckoo returns only meetings the signed-in account can access. To answer
`query_meetings`, Cuckoo processes the selected meeting records with a
language model. Clerk, Cuckoo's sign-in provider, receives tool names,
timing and outcomes for activity reporting, but not tool arguments or
results. See the [privacy policy](https://www.cuckoo.so/privacy).

## Requirements

A Cuckoo account with a paid plan.

## Support

[www.cuckoo.so/contact](https://www.cuckoo.so/contact)
