<img src="./icon.png" alt="ContentOS" width="72">

# ContentOS MCP for LinkedIn and X
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-ada-the-ai-secretary-for-phones-contentos-mcp-a8d740a7/badge.svg)](https://www.tensorblock.co/mcp/servers/github-ada-the-ai-secretary-for-phones-contentos-mcp-a8d740a7)


See which posts worked, plan next week and save a draft from your AI assistant.

[Connect ContentOS](https://trycos.ai/docs/mcp?utm_source=github&utm_medium=referral&utm_campaign=mcp_launch) · [Tool reference](https://trycos.ai/docs/mcp/tools) · [Get help](https://trycos.ai/help)

## Help test the connector

Pick your assistant, connect a workspace, then try the read-only prompt below. [Tell us how it went](https://github.com/Ada-The-AI-Secretary-For-Phones/contentos-mcp/issues/new?template=tester-feedback.md).

| Assistant | Setup guide |
| --- | --- |
| Claude | [Connect Claude](https://trycos.ai/docs/mcp/claude?utm_source=github&utm_medium=referral&utm_campaign=mcp_launch&utm_content=claude) |
| ChatGPT | [Connect ChatGPT](https://trycos.ai/docs/mcp/chatgpt?utm_source=github&utm_medium=referral&utm_campaign=mcp_launch&utm_content=chatgpt) |
| Codex | [Connect Codex](https://trycos.ai/docs/mcp/codex?utm_source=github&utm_medium=referral&utm_campaign=mcp_launch&utm_content=codex) |
| Grok | [Connect Grok](https://trycos.ai/docs/mcp/grok?utm_source=github&utm_medium=referral&utm_campaign=mcp_launch&utm_content=grok) |
| Claude Code | [Connect Claude Code](https://trycos.ai/docs/mcp/claude-code?utm_source=github&utm_medium=referral&utm_campaign=mcp_launch&utm_content=claude-code) |
| Cursor | [Connect Cursor](https://trycos.ai/docs/mcp/cursor?utm_source=github&utm_medium=referral&utm_campaign=mcp_launch&utm_content=cursor) |
| VS Code | [Connect VS Code](https://trycos.ai/docs/mcp/vscode?utm_source=github&utm_medium=referral&utm_campaign=mcp_launch&utm_content=vscode) |

## Try it in two minutes

1. Sign in to [ContentOS](https://trycos.ai/) and choose your workspace.
2. Open your assistant’s connector settings. Add a custom remote MCP server named **ContentOS** with this URL:

   `https://trycos.ai/api/mcp`

3. Use OAuth if supported. Follow your assistant’s guide above for the correct sign-in method.

Start with a read-only question:

> Which channels are connected to my workspace? Show me what’s scheduled for the next seven days. Don’t change anything.

If you have historical data, try:

> Compare my last five LinkedIn posts by engagement. Suggest a follow-up based on the best one and explain why.

To test a write without publishing:

> Save a draft in ContentOS that says “What surprised you most about your first customer?” Leave it unscheduled.

## Weekly review

This repository includes a Claude Code plugin with a weekly content review skill. The skill combines recent results and upcoming posts to suggest open slots. The hosted server uses Streamable HTTP. There is no backend to run locally.

## Permissions and feedback

Tools depend on your plan, workspace role and enabled features. Publishing requires a connected social account. Some tools spend credits or reach real people. Review the requested permissions, account, text and timing before approving actions. Never paste an access token into a chat or a public issue.

[Report an installation issue](https://github.com/Ada-The-AI-Secretary-For-Phones/contentos-mcp/issues/new) with your client and the step that failed. Remove credentials, private posts and personal details. For account-specific questions, use [private support](https://trycos.ai/help).

[Privacy](https://trycos.ai/privacy) · [Terms](https://trycos.ai/terms)

© 2026 Chrysa, Inc. All rights reserved. The ContentOS application and hosted server source are private.
