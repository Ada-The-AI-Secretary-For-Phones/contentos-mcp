<img src="./icon.png" alt="ContentOS" width="72">

# ContentOS MCP for LinkedIn and X

See which posts worked, plan next week and save a draft from your AI assistant.

[Connect ContentOS](https://trycos.ai/docs/mcp?utm_source=github&utm_medium=referral&utm_campaign=mcp_launch) · [Tool reference](https://trycos.ai/docs/mcp/tools) · [Get help](https://trycos.ai/help)

## Try it in two minutes

1. Sign in to [ContentOS](https://trycos.ai/) and choose your workspace.
2. Open your assistant’s connector settings. Add a custom remote MCP server named **ContentOS** with this URL:

   `https://trycos.ai/api/mcp`

3. Choose OAuth and approve the permissions you want to grant. Follow the setup guide for [Claude](https://trycos.ai/docs/mcp/claude), [ChatGPT](https://trycos.ai/docs/mcp/chatgpt), [Codex](https://trycos.ai/docs/mcp/codex), [Claude Code](https://trycos.ai/docs/mcp/claude-code) or [Grok](https://trycos.ai/docs/mcp/grok).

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
