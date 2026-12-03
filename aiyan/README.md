<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/logo-dark.svg">
    <img src="./assets/logo.svg" alt="" width="40" height="40" align="absmiddle">
  </picture>
  Aiyan
</h1>

Aiyan ([aiyan.co](https://aiyan.co)) helps US nonprofits find the funders and grants worth their time, without trawling the open web. It answers from its own records of foundation filings, open grant notices and nonprofit finances, and tells you plainly when it has no record.

This plugin connects your AI tool to Aiyan and adds one skill, `aiyan-grant-research`, which tells the tool which Aiyan tool answers which question. You sign in with your Aiyan account when you first connect, and each answer counts as one of your organization's Aiyan questions.

## Questions to try

- Which foundations might fund our after-school reading program in Ohio?
- How well do the Kresge, Joyce and Knight foundations fit us?
- What open grants close in the next 60 days for food banks in Texas?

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

## Help

Learn more at [aiyan.co](https://aiyan.co). For help, see [aiyan.co/support](https://aiyan.co/support) or write to [support@aiyan.co](mailto:support@aiyan.co). Read the [privacy policy](https://aiyan.co/privacy) and the [terms of service](https://aiyan.co/terms).

The skill file is generated from Aiyan's research guidance, so don't edit it by hand.

Copyright 2026 Aiyan AI INC. All rights reserved. See [LICENSE](LICENSE).
