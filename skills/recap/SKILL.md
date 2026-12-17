---
name: recap
description: Recap a Cuckoo meeting — decisions, action items with owners and deadlines, and open questions. Use when the user asks for a recap, notes or action items from their latest or a named Cuckoo meeting.
argument-hint: "[meeting title] [language]"
---

# Recap a Cuckoo meeting

Request: $ARGUMENTS

1. Find the meeting with `list_meetings` (`status` past). Use the title from
   the request as `title`; with no title, take the most recent meeting
   (`limit` 1). If several meetings match, list them and ask which one.
2. Call `get_meetings` with its ID in `meeting_ids`. Set `language` to the
   language in the request, else the language the user writes in.
3. If an owner or deadline is unclear, check the original discussion with
   `get_meeting_translation` before stating it.

Reply with the meeting title, date and link, then:

- **Decisions**
- **Action items**: owner, task, deadline. Mark items without a clear owner.
- **Open questions**

Leave out empty sections. If the saved summary was in another language, say
the recap is translated.
