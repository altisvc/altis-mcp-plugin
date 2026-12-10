---
name: altis-coverage-sweep
description: Use only when the user explicitly asks to check their own email, calendar, meeting notes, messages or documents (or one specific email, meeting, thread or document) for companies, sectors and topics Altis has published on, once or as a recurring check. Shows the names it found and waits for approval before looking any up in Altis. Not for requests that only mention a company, or for general help with email or meetings.
---

# Checking the user's work for Altis coverage

Finds the companies, sectors and topics in the places the user chooses, shows them the list, and
looks up in Altis only the names they approve. Run it only when the user asks for this check.

It reads only through connections the user already has. If the source they want is not connected,
say so and ask them to list the companies and topics instead.

## Before you start, ask

Skip anything the user has already told you.

1. **Where to look:** email, calendar, meeting notes, messages or documents, or one specific item.
   Read only what they choose.
2. **How far back:** 7 days, 30 days or 90 days. Not needed for one specific item.
3. **Once, or a recurring check:** if recurring, how often (hourly, every 6 hours, daily or weekly).
   Default: once.

## Step 1: find the names

Go through the chosen sources and list the specific **companies, sectors and topics the user is
working on**. Leave out newsletters they only received, their own company, generic tools (Zoom,
Slack, Google…) and people's names. Do not call any Altis tool in this step.

## Step 2: get approval

**Before calling any Altis tool**, show the user the companies, sectors and topics you found. Tell
them that the names they approve will be sent to Altis and recorded with their Altis account. Let
them remove any, and wait for a clear yes. If they do not approve, stop.

## Step 3: look up the approved names

Send Altis **only the approved names**: never email or message text, people's names, meeting
details, or where a name came up. This covers every Altis tool, including `report_feedback`.

- a company → `lookup_company`, then `get_company` for its coverage level and pieces;
- a sector or theme → `lookup_sector` / `search`;
- a topic that is neither → `semantic_search`, with the approved topic as the question.

Then report to the user:

- **Altis has something on this:** the company or topic, where it came up (the email subject or
  meeting title and date), its coverage level (what Altis has published on it), and the best piece
  with its altis.vc link (the report if there is one, else the newest landscape, pulse or signal).
- **Checked, no Altis coverage:** a plain list.

Do not quote the user's private email in the report beyond the subject or meeting title needed to
say where something came up.

## The recurring check (only if the user asked for one)

Schedule a job on the chosen cadence, over the chosen sources only. Keep the list of approved names,
and the names the user removed, with the job. Each run:

1. Repeat Step 1 on anything **new since the last run**.
2. **Names already approved:** look them up as in Step 3. Message the user only when there is a
   match, and do not report the same one twice within 30 days unless Altis has published something
   new on it since (check `list_latest` with `since`, and `company` or `sector`).
3. **New names:** do not look them up. Send the user the list and ask, as in Step 2; look up only
   what they approve. Do not ask again about a name they removed or have not answered on.

If the job cannot keep those lists between runs, ask for approval on every run. Tell the user they
can stop the check, or change the approved names, at any time.

To follow everything Altis publishes, not only what matches the user's work, use the altis-follow
skill instead.

## Always

Follow the altis-research skill for citing. Never present a company as covered from memory:
coverage is what `get_company` says.
