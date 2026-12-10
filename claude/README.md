# Altis plugin for Claude

Altis research inside Claude: company reports, market landscapes, scans, pulses, signals
and expert-call transcripts, exactly as published on [altis.vc](https://www.altis.vc). Answers cite the
Altis pieces they draw on, with links.

You sign in with your Altis account the first time you use it; there is no key to copy. Any Altis account
can search what Altis covers and has published. Reading the research itself takes an all-access account:
see [altis.vc/access](https://www.altis.vc/access).

## What you get

- **The Altis connector** (`https://mcp.altis.vc/mcp`): search and read Altis research. One tool writes:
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

The plugin connects to one server, `https://mcp.altis.vc/mcp`, run by Altis. Altis records each request Claude
makes to its tools with your account: the tool, what was sent to it (such as a company name or a question) and
the result. Altis doesn't receive your conversation, only what Claude sends to the tools. Claude can also use
`report_feedback` to send Altis a note about a tool or the research. It is optional; ask Claude not to use it if
you'd rather it didn't. See the [privacy policy](https://www.altis.vc/privacy).

## Install

Download the newest package, `altis-claude-<version>.zip`, from
[Releases](https://github.com/altisvc/altis-mcp-plugin/releases).

- **Claude Code:** `/plugin install altis --marketplace altisvc/altis-mcp-plugin`
  (older versions: `/plugin marketplace add altisvc/altis-mcp-plugin`, then `/plugin install altis`).
- **Claude.ai, desktop and Cowork:** Customize › Plugins › Add › **Upload plugin**, with the Claude zip.
  For a whole organization, an Owner uses Organization settings › Plugins & skills › Add › **Upload a plugin**.
- **Connector only:** Settings › Connectors › Add custom connector, name **Altis**, URL `https://mcp.altis.vc/mcp`.

Ask an Altis question. The first call opens altis.vc: sign in with your Altis account and click **Allow**.

## Example questions

- Brief me on Mercor in 300 words using Altis research.
- What has Altis published on nuclear fission since September?
- Prepare me for a meeting with Aaru: thesis, key debates and five questions to ask.
- Every morning, send me anything new Altis has published on AI infrastructure.

## Troubleshooting

- **Sign-in doesn't finish, or Claude says Altis isn't connected:** disconnect Altis in your connector settings
  (in Claude Code, `/mcp`), connect it again and click **Allow**.
- **Claude finds research but can't read it:** reading takes an all-access account. Check that you signed in with
  the right Altis login, or see [altis.vc/access](https://www.altis.vc/access).
- **The coverage sweep can't see your email or calendar:** connect that service to Claude first, or list the
  companies yourself.
- **Anything else:** email [support@altis.vc](mailto:support@altis.vc).

## Support

[support@altis.vc](mailto:support@altis.vc) · [Privacy policy](https://www.altis.vc/privacy)
