# Skryvo for AI agents
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-skryvo-agent-7e353977/badge.svg)](https://www.tensorblock.co/mcp/servers/github-skryvo-agent-7e353977)


[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/skryvo/agent)
[![Skryvo MCP connector](https://glama.ai/mcp/connectors/ai.skryvo/mcp/badges/score.svg)](https://glama.ai/mcp/connectors/ai.skryvo/mcp)
[![Skryvo on ClaudePluginHub](https://www.claudepluginhub.com/badge/skryvo-skryvo)](https://www.claudepluginhub.com/plugins/skryvo-skryvo)
[![Skryvo for AI agents on AI Agents Listing](https://aiagentslisting.com/skryvo-for-ai-agents/badge.svg?claim=7c86e9e8afe44b63f79e89bd835a07c6)](https://aiagentslisting.com/mcp/skryvo-for-ai-agents)

[Skryvo](https://skryvo.ai) writes social posts and blog articles in your brand's voice, plans
them on one calendar and publishes them to your channels and your blog, or leaves an article there as a draft. This repo connects it to the AI tool you already use: ask Claude, ChatGPT,
Cursor or another agent to write a week of posts, check each one, and schedule it. Skryvo shows every post and
waits for your go-ahead before anything is published.

You need a Skryvo account (7-day free trial, no card needed: https://app.skryvo.ai) and, to publish, accounts connected under
Settings › Connected Accounts. Step-by-step setup for each agent: https://skryvo.ai/agents/

**MCP server:** `https://api.skryvo.ai/mcp` — one link for every user and client, not a secret. Clients
that support OAuth open Skryvo's sign-in and consent page; no key needed.
**API key:** for agents without OAuth, create one at https://app.skryvo.ai/settings/agents and keep it as
the secret `SKRYVO_API_KEY` (or send it as `Authorization: Bearer <key>`).

## Sign in with OAuth (paste the link)

| Agent | Setup |
|---|---|
| [Claude](https://skryvo.ai/agents/claude/) (web, desktop, mobile) | Directory: search **Skryvo** in Connectors, or Settings › Connectors › Add custom connector › paste the link |
| [Claude Cowork](https://skryvo.ai/agents/claude-cowork/) | Cowork › Customize › Connectors › + Add custom connector › paste the link |
| [Claude Code](https://skryvo.ai/agents/claude-code/) | `/plugin marketplace add Skryvo/agent` then `/plugin install skryvo@skryvo` (adds the skill), or `claude mcp add --transport http skryvo https://api.skryvo.ai/mcp` |
| [ChatGPT](https://skryvo.ai/agents/chatgpt/) (and OpenAI dots, which share ChatGPT's plugins) | Plugins › search for **Skryvo** and add it (or Add › **Add custom MCP server** › paste the link) |
| [Codex](https://skryvo.ai/agents/codex/) | `codex mcp add skryvo --url https://api.skryvo.ai/mcp`, then `codex mcp login skryvo`. [Guide](https://skryvo.ai/blog/codex-mcp/) |
| [Cursor](https://skryvo.ai/agents/cursor/) (desktop app) | Add `mcp.json` from this repo to `~/.cursor/mcp.json` (or a project's `.cursor/mcp.json`), then switch Skryvo on under Customize. [Guide](https://skryvo.ai/blog/cursor-mcp/) |
| [VS Code](https://skryvo.ai/agents/vscode/) (Copilot) | Command Palette › **MCP: Add Server** › HTTP › paste the link, save to the global config (`~/.copilot/mcp-config.json`); or `code --add-mcp '{"name":"skryvo","type":"http","url":"https://api.skryvo.ai/mcp"}'`. [Guide](https://skryvo.ai/blog/vscode-mcp/) |
| [Antigravity CLI](https://skryvo.ai/agents/gemini/) (`agy`, replaced Gemini CLI for individual plans on 2026-06-18) | Add `"skryvo": { "serverUrl": "https://api.skryvo.ai/mcp" }` under `mcpServers` in `~/.gemini/config/mcp_config.json`, then `/mcp` to sign in. [Guide](https://skryvo.ai/blog/gemini-cli-mcp/) |
| [Gemini CLI](https://skryvo.ai/agents/gemini/) (Code Assist Standard/Enterprise, paid API keys) | `gemini extensions install https://github.com/Skryvo/agent` (or `gemini mcp add --transport http skryvo https://api.skryvo.ai/mcp`) |
| Gemini web app | Settings › Connected apps › add a custom app with the link |
| Grok Build | `grok plugin marketplace add Skryvo/agent` then `grok plugin install skryvo --trust` |
| [Perplexity Computer](https://skryvo.ai/agents/perplexity/) | Plugins › Add custom › Connector › Add MCP connector › Remote › paste the link, OAuth. [Guide](https://skryvo.ai/blog/perplexity-mcp/) |
| Kimi Code | Run `/mcp-config` and add the link as an HTTP server named `skryvo` (or put `{"mcpServers":{"skryvo":{"url":"https://api.skryvo.ai/mcp"}}}` in `~/.kimi-code/mcp.json`), then `/mcp-config login skryvo` |
| Muse | Message Muse: "Add my Skryvo connector: https://api.skryvo.ai/mcp — MCP over HTTP with OAuth, send me the sign-in link." |
| [Windsurf](https://skryvo.ai/agents/windsurf/), Zed, any MCP client | Add the link as a remote (Streamable HTTP) MCP server |

## Connect with an API key

| Agent | Setup |
|---|---|
| Manus, Cue | Add a custom MCP connector: server `https://api.skryvo.ai/mcp`, API key field `Bearer <your key>` |
| OpenClaw, Hermes Agent, NanoClaw, Paperclip, Grok Bot | `npx skills add Skryvo/agent`, then save `SKRYVO_API_KEY` as the agent's secret |
| [DeepSeek Harness](https://skryvo.ai/agents/deepseek/) | Copy `skills/skryvo-api` to `~/.agents/skills/` and follow the setup on that page |
| [Scripts, n8n, Make](https://skryvo.ai/agents/api/) | REST at `https://api.skryvo.ai/api/v1/agent` with `Authorization: Bearer <key>` — see `skills/skryvo-api/SKILL.md` |

## What it can do

List brands and channels, plan a calendar, write posts and articles, bring in the
person's own article, design a post's picture in the brand's look, schedule with each channel's own words, thread, poll, comments or the person's own
video, move, change or cancel a post, approve team posts, and read results. Details: https://skryvo.ai/agents/

Every channel says what it takes through the server (`channels` or `GET /channels`), so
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
