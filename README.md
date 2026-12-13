# Skryvo for AI agents

[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/skryvo/agent)
[![Skryvo MCP connector](https://glama.ai/mcp/connectors/ai.skryvo/mcp/badges/score.svg)](https://glama.ai/mcp/connectors/ai.skryvo/mcp)
[![Skryvo on ClaudePluginHub](https://www.claudepluginhub.com/badge/skryvo-skryvo)](https://www.claudepluginhub.com/plugins/skryvo-skryvo)
[![Skryvo for AI agents on AI Agents Listing](https://aiagentslisting.com/skryvo-for-ai-agents/badge.svg?claim=7c86e9e8afe44b63f79e89bd835a07c6)](https://aiagentslisting.com/mcp/skryvo-for-ai-agents)

[Skryvo](https://skryvo.ai) writes social posts, articles, emails, ad copy and listings in your brand's voice, plans
them on one calendar and publishes them to your channels. This repo connects it to the AI tool you already use: ask Claude, ChatGPT,
Cursor or another agent to write a week of posts, check each one, and schedule it. Skryvo shows every post and
waits for your go-ahead before anything is published.

You need a Skryvo account (7-day free trial, no card needed: https://app.skryvo.ai) and, to publish, accounts connected under
Settings › Connected Accounts. Step-by-step setup for each agent: https://skryvo.ai/agents/

**MCP server:** `https://api.skryvo.ai/mcp` — one link for every user and client, not a secret. Clients
that support OAuth open Skryvo's sign-in and consent page; no key needed.

## Sign in with OAuth (paste the link)

| Agent | Setup |
|---|---|
| [Claude](https://skryvo.ai/agents/claude/) (web, desktop, mobile) | Directory: search **Skryvo** in Connectors, or Settings › Connectors › Add custom connector › paste the link |
| [Claude Cowork](https://skryvo.ai/agents/claude-cowork/) | Cowork › Customize › Connectors › + Add custom connector › paste the link |
| [Claude Code](https://skryvo.ai/agents/claude-code/) | `/plugin marketplace add Skryvo/agent` then `/plugin install skryvo@skryvo` (adds the skill), or `claude mcp add --transport http skryvo https://api.skryvo.ai/mcp` |


## What it can do

List brands and channels, plan a calendar, write posts, articles, emails, ad copy and listings, bring in the
person's own article, design a post's picture in the brand's look, schedule with each channel's own words, thread, poll, comments or the person's own
video, move, change or cancel a post, approve team posts, and read results. Details: https://skryvo.ai/agents/

Every channel says what it takes through the server (`list_channels`, `list_platforms` or `GET /channels`), so
a new channel or option works here with no update to this repo.

## Where it publishes

What Skryvo can post to today, what each channel supports and its limits: https://skryvo.ai/channels/

Channel guides for agents: [LinkedIn MCP](https://skryvo.ai/mcp/linkedin/), [X MCP](https://skryvo.ai/mcp/x/),
[WordPress MCP](https://skryvo.ai/mcp/wordpress/), [Discord MCP](https://skryvo.ai/mcp/discord/),
[Telegram MCP](https://skryvo.ai/mcp/telegram/).

## Plans

A 7-day free trial with no card, then Hobby, Pro, Team or Agency. Scheduled posts and connected accounts are unlimited on every plan. In a team you choose which brands each person can work on, and their agent has the same limits. Limits and prices: https://skryvo.ai/pricing/
Free AI tools with no account: https://skryvo.ai/tools/

## Privacy

Skryvo receives only the requests your agent makes, never the rest of your conversation. Full policy:
https://skryvo.ai/privacy/. Disconnect apps or revoke keys any time in Skryvo under Settings › API & agents.

Support: support@skryvo.ai
