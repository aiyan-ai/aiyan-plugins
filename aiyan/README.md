# Aiyan

Aiyan answers grant questions for US nonprofits from its own records: open federal and foundation grant notices, foundations and the grants they have paid, nonprofit filings and finances, potential funders for an organization, and how well up to three funders fit it. Every answer names its sources and dates, and says plainly when Aiyan holds no record.

This plugin connects Claude or ChatGPT to Aiyan and adds one skill, `aiyan-grant-research`, that tells the app which Aiyan tool answers which question. You sign in with your Aiyan account when you first connect, and each answer counts against your organization's Aiyan questions.

## Install

Paste this into Claude Code, Antigravity or Gemini CLI:

```text
Install the Aiyan plugin for me, then tell me how to sign in.
- Claude Code: run `claude plugin install aiyan --marketplace aiyan-ai/aiyan-plugins` (Claude Code 2.1.275 or later). Then tell me to run /mcp, choose aiyan and sign in.
- Antigravity command line (agy): agy can't install this plugin from GitHub in one step. Clone https://github.com/aiyan-ai/aiyan-plugins into a temporary folder, then run `agy plugin install <that folder>/aiyan`. Then tell me to open /plugin, expand aiyan under Installed and choose Sign in.
- Gemini CLI or the Antigravity app: run `gemini extensions install https://github.com/aiyan-ai/aiyan-plugins`. In Gemini CLI, tell me to run /mcp auth aiyan; in the Antigravity app, tell me to sign in to aiyan when the app asks.
Signing in opens Aiyan's sign-in page in my browser, and I sign in there myself. Never type a password for me.
```

## Help

Learn more at [aiyan.co](https://aiyan.co). For help, see [aiyan.co/support](https://aiyan.co/support) or write to support@aiyan.co. Privacy: [aiyan.co/privacy](https://aiyan.co/privacy). Terms: [aiyan.co/terms](https://aiyan.co/terms).

The skill file is generated from Aiyan's research guidance, so don't edit it by hand.
