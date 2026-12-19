# Esek for Claude

Your AI assistant runs your day. Esek runs your front desk.

Esek is your AI business manager. It answers customer messages and, where available, phone calls, books appointments, sends payment links and keeps track of every customer and open topic. This plugin lets Claude run your business through Esek.

## Install in Claude Code

Run this command in Claude Code 2.1.275 or later.

```text
/plugin install esek --marketplace zaksie/esek-claude-plugin
```

## What you can ask Claude

- "What needs me today?" Claude can check in on a schedule, for example every morning, and tell you only what changed.
- "Move Dana's 3pm to tomorrow." Claude prepares the change, shows it to you and waits for your yes before anything moves or a customer hears about it.
- Recurring instructions you give Claude are saved in Esek, where you can read or change them.
- By default, Esek identifies itself as an AI assistant calling on the business’s behalf at the start of calls to US numbers. It identifies itself as AI whenever asked in any market.

## What the plugin connects to

- One connection, to Esek at https://esek.io/api/mcp. The first time, you sign in on Esek's own page and approve the connection. Claude never sees your Esek password.
- Changes such as moving a booking, and messages to customers, are prepared first and wait for your explicit yes in the chat.
- The plugin runs nothing on your computer and sends data only to Esek.

You need an Esek account: https://esek.io

Help: https://esek.io/claude-support.html · Privacy: https://esek.io/privacy-policy.html · Terms: https://esek.io/terms.html
