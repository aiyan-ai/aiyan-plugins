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

## Install

### Claude, ChatGPT or Gemini on the web

In your app's connector settings, add Aiyan as a custom connector with this address, then sign in with your Aiyan account:

```text
https://mcp.aiyan.co/mcp
```

[Aiyan's support page](https://aiyan.co/support) has the steps for each app.

### Claude Code

```shell
claude plugin install aiyan --marketplace aiyan-ai/aiyan-plugins
```

Then run `/mcp`, choose aiyan and sign in. This needs Claude Code 2.1.275 or later.

### Antigravity

```shell
gemini extensions install https://github.com/aiyan-ai/aiyan-plugins
```

Then sign in to aiyan when Antigravity asks. In the Antigravity command line (`agy`), you can instead clone this repository and run `agy plugin install <folder>/aiyan`, then open `/plugin`, expand aiyan under Installed and choose Sign in.

### Let your AI tool install it

Paste this into Claude Code or Antigravity, and it installs Aiyan for you:

```text
Install the Aiyan plugin for me, then tell me how to sign in.
- Claude Code: run `claude plugin install aiyan --marketplace aiyan-ai/aiyan-plugins` (Claude Code 2.1.275 or later). Then tell me to run /mcp, choose aiyan and sign in.
- Antigravity: run `gemini extensions install https://github.com/aiyan-ai/aiyan-plugins`, then tell me to sign in to aiyan when Antigravity asks. If that command isn't available, clone https://github.com/aiyan-ai/aiyan-plugins into a temporary folder and run `agy plugin install <that folder>/aiyan`, then tell me to open /plugin, expand aiyan under Installed and choose Sign in.
Signing in opens Aiyan's sign-in page in my browser, and I sign in there myself. Never type a password for me.
```

## Your account and your questions

You sign in to Aiyan in your own browser, so your AI tool never sees your password. The tool can see what you can see in Aiyan, for your organization. Each answer counts as one of your organization's Aiyan questions. To see every AI tool you've connected, or to disconnect one, open Settings in Aiyan and go to Connections.

## What's in this repository

| Folder or file                                                                | What it is                                                                                                        |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| [`aiyan/`](aiyan)                                                             | The plugin for Claude Code, ChatGPT and Antigravity: the connection to Aiyan and the `aiyan-grant-research` skill |
| [`gemini-extension.json`](gemini-extension.json) and [`GEMINI.md`](GEMINI.md) | The extension Antigravity installs with `gemini extensions install`                                               |
| [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json)          | The listing Claude Code reads to install the plugin                                                               |

Aiyan publishes this repository from its own source, so changes made here are replaced at the next release. To report a problem or suggest a change, write to [support@aiyan.co](mailto:support@aiyan.co).

## Help

Learn more at [aiyan.co](https://aiyan.co). For help, see [aiyan.co/support](https://aiyan.co/support) or write to [support@aiyan.co](mailto:support@aiyan.co). Read the [privacy policy](https://aiyan.co/privacy) and the [terms of service](https://aiyan.co/terms).

Copyright 2026 Aiyan AI INC. All rights reserved. See [LICENSE](LICENSE).
