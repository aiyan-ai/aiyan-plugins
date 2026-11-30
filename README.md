# Aiyan plugins

The Aiyan plugin for Claude, ChatGPT and Antigravity, and the Aiyan extension for Gemini CLI. They are copied from Aiyan's private source, where every change is made, so a change made here is overwritten. For help, see https://aiyan.co/support.

## Install

Paste this into Claude Code, Antigravity or Gemini CLI:

```text
Install the Aiyan plugin for me, then tell me how to sign in.
- Claude Code: run `claude plugin install aiyan --marketplace aiyan-ai/aiyan-plugins` (Claude Code 2.1.275 or later). Then tell me to run /mcp, choose aiyan and sign in.
- Antigravity command line (agy): agy can't install this plugin from GitHub in one step. Clone https://github.com/aiyan-ai/aiyan-plugins into a temporary folder, then run `agy plugin install <that folder>/aiyan`. Then tell me to open /plugin, expand aiyan under Installed and choose Sign in.
- Gemini CLI or the Antigravity app: run `gemini extensions install https://github.com/aiyan-ai/aiyan-plugins`. In Gemini CLI, tell me to run /mcp auth aiyan; in the Antigravity app, tell me to sign in to aiyan when the app asks.
Signing in opens Aiyan's sign-in page in my browser, and I sign in there myself. Never type a password for me.
```

