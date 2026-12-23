# Startwave without the MCP tools: an API key

Use this when your tool cannot connect to the MCP server but can make HTTPS requests from a server or a terminal. The
MCP server is better when it is available: the person signs in in their browser and there is no secret to keep.

- **Base URL:** `https://api.startwave.io`. The customer API is under `/v1`.
- **Key:** a workspace owner makes one in the app, under Settings, then API keys, and chooses its permissions. Never
  ask the person to paste a key into a chat, never read one from their machine, and never put one in a web page's
  script: the person's own program supplies it from its own settings. In examples, write `YOUR_API_KEY`.
- **Headers:** `Authorization: Bearer <key>` on every request; `Content-Type: application/json` with a body; and on
  every POST, PUT, PATCH and DELETE an `Idempotency-Key` (a new UUID per change, the same one only to retry that
  change).
- **Which key am I?** `GET /v1/api-keys/self` answers the key, its permissions and the workspace.
- **How-to:** `GET /v1/guide?topic=start` (and the other topics) is the same guide the MCP tool serves.
- **Reference:** the OpenAPI document at https://startwave.io/docs/customer-api.openapi.json lists every route,
  its permissions (`x-required-scopes`) and its error codes. The readable reference is https://startwave.io/docs/api/.
- **Rate limits:** 120 units a minute per key and 600 per workspace; a read (a GET, a search or a count) costs 1, any other call 4. Every answer carries
  `X-RateLimit-Limit`, `X-RateLimit-Remaining` and `X-RateLimit-Reset`; a 429 carries `Retry-After`.
- **Spending with a key:** a key spends only with the `data:purchase` permission (contacts) or `spending:write`
  (everything else that costs money). The same rule applies: ask the person before any call that spends or sends.
- **Webhooks:** `POST /v1/webhook-endpoints` registers a URL; `POST /v1/webhook-endpoints/{id}/test` sends a test
  event, and `GET /v1/webhook-endpoints/{id}/deliveries` shows what was delivered.

A first request:

```sh
curl -s https://api.startwave.io/v1/guide?topic=start -H "Authorization: Bearer YOUR_API_KEY"
```
