# Installing Skryvo's MCP server

Skryvo is a hosted MCP server. There is nothing to clone, build or run locally.

1. The person needs a Skryvo account (7-day free trial, no card needed, at https://app.skryvo.ai). Ask them to open
   https://app.skryvo.ai/settings/agents, create an API key and paste it to you. It starts with `sk_skryvo_`.
2. Add this server to the client's MCP settings, with the key in place of `<key>`:

```json
{
  "mcpServers": {
    "skryvo": {
      "type": "streamableHttp",
      "url": "https://api.skryvo.ai/mcp",
      "headers": { "Authorization": "Bearer <key>" }
    }
  }
}
```

   A client that supports OAuth can leave out `headers`; it opens Skryvo's sign-in and consent page instead.
3. Check the connection by calling `briefing`. Its answer opens with `say`, a sentence to read to the person.

To publish, the person connects their social accounts once in Skryvo under Settings › Connected Accounts;
`channels` shows which ones are ready. `create_post` writes in the brand's voice; posts placed on the
calendar wait for the person's yes, which Skryvo holds: it emails them a one-tap link, or they approve in
Skryvo. Show them exactly what will go out before you call `approve`, which counts only where they turned
on "my assistant may publish without asking" for the brand.
