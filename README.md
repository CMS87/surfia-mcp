# Surfia MCP

[Surfia](https://surfia.ai) is a customer-service and sales assistant for small
businesses (WhatsApp, Instagram and more). This repository holds the public
registry metadata for Surfia's hosted MCP endpoint, listed in the official MCP
Registry as `ai.surfia/surfia`. The Surfia platform itself is maintained
separately.

- **Endpoint:** `https://app.surfia.ai/api/agent/mcp` (Streamable HTTP, JSON-RPC 2.0)
- **Registry name:** `ai.surfia/surfia`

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

## What an agent can do

The agent **reads** the business (catalog, customers, conversations, orders and
alerts, according to the permissions granted) and **proposes** actions (a message
to a customer, an order). It never marks a payment as verified. Proposals are
reviewed and confirmed by the owner in Surfia; customer-written content is
treated as untrusted data.

## Security

See [SECURITY.md](SECURITY.md).
