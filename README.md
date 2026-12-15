<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/wordmark-dark.svg">
    <img src="./assets/wordmark.svg" alt="Aiyan" width="210" height="56">
  </picture>
</h1>

<p align="center">Grant research for US nonprofits, in the AI tool you already use.</p>

Aiyan connects Claude, ChatGPT, Gemini and Antigravity to its own grant records, so their answers come from those records and not the open web. Those records cover open federal and foundation grant notices, foundations and the grants they have paid, and nonprofit filings and finances. Every answer names its sources and dates, and says plainly when Aiyan has no record.

## What you can ask

Start a question with "Using Aiyan", so your tool knows to ask Aiyan.

| You ask                                                      | Aiyan answers from                                                                                |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------- |
| Using Aiyan, how well do three funders fit our organization? | Each funder's past grants, compared with your organization's work and place                       |
| Using Aiyan, find funders for our program.                   | Potential funders for your organization, local and national, and open grants that fit the program |
| Using Aiyan, check if we're eligible for a grant.            | The grant notice's own eligibility rules, deadline and award amounts                              |

## Setup

### Claude, ChatGPT or Gemini on the web

In your app's connector settings, add Aiyan as a custom connector with this address, then sign in with your Aiyan account:

```text
https://mcp.aiyan.co/mcp
```

### Claude Code and Antigravity

[Aiyan's support page](https://aiyan.co/support) has the setup steps for each app, including Claude Code and Antigravity. You sign in with your Aiyan account the first time you use it.

## Your account and your questions

You sign in to Aiyan in your own browser, so your AI tool never sees your password. The tool can see what you can see in Aiyan, for your organization. Each answer counts as one of your organization's Aiyan questions. To see every AI tool you've connected, or to disconnect one, open Settings in Aiyan and go to Connections.

## What's in this repository

| Folder or file                                                                | What it is                                                                                                        |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| [`aiyan/`](aiyan)                                                             | The plugin for Claude Code, ChatGPT and Antigravity: the connection to Aiyan and the `aiyan-grant-research` skill |
| [`gemini-extension.json`](gemini-extension.json) and [`GEMINI.md`](GEMINI.md) | The extension Antigravity reads from this repository's root                                                       |
| [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json)          | The listing Claude Code reads to find the plugin                                                                  |

Aiyan publishes this repository from its own source, so changes made here are replaced at the next release. To report a problem or suggest a change, write to [support@aiyan.co](mailto:support@aiyan.co).

## Help

Learn more at [aiyan.co](https://aiyan.co). For help, see [aiyan.co/support](https://aiyan.co/support) or write to [support@aiyan.co](mailto:support@aiyan.co). Read the [privacy policy](https://aiyan.co/privacy) and the [terms of service](https://aiyan.co/terms).

Copyright 2026 Aiyan AI INC. All rights reserved. See [LICENSE](LICENSE).
