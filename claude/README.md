# Altis plugin for Claude

Altis research inside Claude: company reports, market landscapes, scans, pulses, signals
and expert-call transcripts, exactly as published on the Altis website. Answers cite the
Altis pieces they draw on, with links.

You sign in with your Altis account the first time you use it; there is no key to copy. The connector is
in early access, for Altis customers whose account has been enabled for it. Reading the research itself takes an
all-access account.

## What you get

- **The Altis connector** (run by Altis): search and read Altis research. One tool writes:
  `report_feedback`, which sends Altis a note.
- **Skills:**
  - **altis-research**: how to find and read Altis research, and cite it.
  - **altis-meeting-prep**: a meeting brief on a company from Altis research.
  - **altis-follow**: new Altis research delivered on a schedule you choose.
  - **altis-coverage-sweep**: when you ask, what Altis has on the companies and topics in your email, calendar,
    meeting notes, messages or documents. You approve the names before any are looked up.
  - **altis-brief**: a 300-word brief on one company, with sources.
- **/altis:brief &lt;company&gt;**: the same brief as a command.

## Other services

`altis-follow` can deliver updates through email or messaging apps you've already connected to Claude.
`altis-coverage-sweep` runs only when you ask. It reads the sources you choose from those you've connected,
shows you the company, sector and topic names it found, and looks up only the ones you approve. A recurring
check asks again before looking up a new name. The plugin doesn't add those connections.

## What Altis receives

The plugin connects to one server, run by Altis. Altis records each request Claude
makes to its tools with your account: the tool, what was sent to it (such as a company name or a question) and
the result. Altis doesn't receive your conversation, only what Claude sends to the tools. Claude can also use
`report_feedback` to send Altis a note about a tool or the research. It is optional; ask Claude not to use it if
you'd rather it didn't. The Altis privacy policy is linked from the plugin's listing.

## Getting started

Ask an Altis question. The first one opens the Altis sign-in page: sign in with your Altis account and click
**Allow**.

## Example questions

- Brief me on Mercor in 300 words using Altis research.
- What has Altis published on nuclear fission since September?
- Prepare me for a meeting with Aaru: thesis, key debates and five questions to ask.
- Every morning, send me anything new Altis has published on AI infrastructure.

## Troubleshooting

- **Sign-in doesn't finish, or Claude says Altis isn't connected:** disconnect the Altis connector
  in Claude, connect it again and click **Allow**.
- **Claude finds research but can't read it:** reading takes an all-access account. Check that you signed in with
  the right Altis login, or ask Altis about access.
- **The coverage sweep can't see your email or calendar:** connect that service to Claude first, or list the
  companies yourself.
- **Sign-in says "coming soon":** your account hasn't been enabled for the connector yet. Ask Altis support.
- **Anything else:** contact Altis support through the Altis website.
