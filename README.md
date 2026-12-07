# Surfia MCP

[Surfia](https://surfia.ai) is a customer-service and sales assistant for small
businesses (WhatsApp, Instagram and more). This repository holds the public
registry metadata for Surfia's hosted MCP endpoint, listed in the official MCP
Registry as `ai.surfia/surfia`. The Surfia platform itself is maintained
separately.

- **Endpoint:** `https://app.surfia.ai/api/agent/mcp` (Streamable HTTP, JSON-RPC 2.0)
- **Registry name:** `ai.surfia/surfia`
- **Description:** Connect an AI agent to a Surfia business. It reads and proposes; the owner confirms every write.

## Access: the business owner signs in

There is no anonymous tier and no API key. The endpoint answers `401` until the
owner of a Surfia business connects the agent with OAuth 2.1 (authorization code
with PKCE, resource-bound tokens):

1. Add `https://app.surfia.ai/api/agent/mcp` as a remote MCP server in your agent app.
2. Your client discovers the authorization server from
   `https://app.surfia.ai/.well-known/oauth-protected-resource/api/agent/mcp`.
3. The owner signs in at `app.surfia.ai` and approves exactly the permissions
   the agent asks for. Each connection is tied to one business.
4. The owner can review and revoke connections in Surfia at any time.

Some web agent platforms are enabled per business while the rollout is in
progress, so a connection may be refused until the owner's business is enabled.

Agents installing this server should follow [llms-install.md](llms-install.md):
do not clone this repo or start a local process.

### Cursor

This repo is a Cursor / Agent plugin (`plugin.json`, `.cursor-plugin/plugin.json`,
and `mcp.json`). After it is listed, install it from the Cursor Marketplace or
from [cursor.directory](https://cursor.directory). To connect by hand, add the
remote server in Cursor's MCP settings:

```json
{
  "mcpServers": {
    "surfia": {
      "type": "streamable-http",
      "url": "https://app.surfia.ai/api/agent/mcp"
    }
  }
}
```

Then complete the owner sign-in at `app.surfia.ai`. Do not set an Authorization
header.

### Cline

Add the same remote URL as a Streamable HTTP MCP server, then complete OAuth in
the browser. There is nothing to `npm install`.

## What an agent can do

The agent **reads** the business (catalog, customers, conversations, orders and
alerts, according to the permissions granted) and **proposes** actions (a message
to a customer, an order). It never marks a payment as verified. Proposals are
reviewed and confirmed by the owner in Surfia; customer-written content is
treated as untrusted data.

## Security

See [SECURITY.md](SECURITY.md).

## License

Examples, metadata and docs in this repository: [MIT](LICENSE).
The Surfia platform itself is a hosted service — [surfia.ai](https://surfia.ai).
