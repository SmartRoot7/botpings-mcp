# BotPings MCP

Send a phone alert when a build fails, check who took responsibility or watch a long task for missed updates. This repository contains the portable plugin and public registry entry for the hosted BotPings service from CLIDECK LLC.

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=botpings&config=%7B%22url%22%3A%22https%3A%2F%2Fbotpings.com%2Fmcp%22%7D)

## Connect your agent

1. Sign in to BotPings on your iPhone or Android phone. Check who receives alerts in the Me channel.
2. Add `https://botpings.com/mcp` as a remote Streamable HTTP server in an MCP client that supports OAuth.
3. Start the connection in your client. In BotPings, open **Channels** and choose **Connect an agent** under **Sources**. Scan the QR code or enter the code in the app.
4. Check the client, destination and permissions before approving access. Return to your client. Keep codes, tokens and pairing links out of chat.

## Try a read-only check

> List my available BotPings channels. Can you see Me? Do not send alerts or change anything.

If Me reaches only you, you can ask for one Normal test alert. Keep the returned alert ID. Check device receipt, acknowledgment and resolution separately. A task watch can report a missed deadline even after your agent stops working. It cannot keep the agent running.

## Guides and support

- [Connect an AI agent](https://botpings.com/guides/connect-an-ai-agent)
- [MCP tools and permissions](https://botpings.com/docs/mcp)
- [Watch a long task](https://botpings.com/guides/watch-a-long-task)
- [Revoke access](https://botpings.com/guides/revoke-agent-access)
- [Privacy](https://botpings.com/privacy), [terms](https://botpings.com/terms) and [support](https://botpings.com/support)

## Plugin skills

Install the plugin from this repository in a client that supports Agent Plugins. It includes the same MCP connection and three skills. If you already have a working connection, avoid adding a second one.

- **send-alert** sends one notification to the channel you specify. A shared channel can reach other people.
- **check-alert** looks up delivery, acknowledgment and resolution without changing the alert.
- **watch-task** sets a deadline for the next progress report. A missed report can alert the channel even if the agent has stopped.

The MIT license covers the plugin files. The hosted service has its own [terms](https://botpings.com/terms).
