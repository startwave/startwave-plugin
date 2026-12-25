# When Startwave refuses a call

Every refusal is `{"error": {"code", "message", "details"?}}` with an HTTP status. Through `startwave_get_api` or
`startwave_call_api` it comes back as `{status, body}` with `isError` true. `error.message` says how to fix it: read it
before anything else. Search operations also publish who acts on each code: you (change the request), wait (send the
same request later), Startwave (it is told), or nobody.

## Retrying safely

- **Reads** (GET) can be sent again at any time.
- **Changes** carry one `idempotency_key` each (a new UUID per change; through the API, the `Idempotency-Key`
  header). After a timeout, a lost answer, or a 5xx, send the same change again with the same key: Startwave finds the
  first answer and does nothing twice.
- Never send an uncertain change again with a new key. Read the thing first (the campaign, the run, the data job, the
  balance) to see whether the first one happened.
- `409 idempotency_conflict`: that key was used for a different request. A new change needs a new key.
- `503 database_busy_inspect_original`: read the original before you continue; then retry with the same key.

## Common codes

| Status and code | What it means | What to do |
|---|---|---|
| 401 (any) | The sign-in or key is no longer good | Ask the person to sign in to Startwave again in their tool, or to make a new key |
| 403 `owner_required`, `operator_required` | The person's role cannot do this (member < operator < owner) | Tell them; an owner of the workspace can do it or change their role |
| 403 `tool_sign_in_only` | Only the person can do this, in the app | Point them to the app: API keys, connected tools, switching workspace, members |
| 403 `tool_app_only` | Adding funds, cards, and automatic top-up are done in the Startwave app | Tell the person: a workspace owner adds funds in Settings, then Balance & usage (cards: Payment). Never try another way |
| 403 `api_scope_required` | The key lacks a permission | `error.details.required_scopes` names it; the owner changes the key's permissions in Settings |
| 404 `route_unknown` | Not a route a tool may call | `startwave_read_api` lists the real ones |
| 409 `revision_conflict` | It changed since you read it | Read it again and send the current revision |
| 409 `launch_refused` | The campaign cannot launch yet; nothing started | Fix each item in `error.details.problems`, rehearse, ask again |
| 409 `search_approval_not_supported` | The Search run is waiting on its question | Put the question to the person and send their answer as a message, then the sample |
| 409 `search_cash_required`, `data_funds_restricted` | The balance does not cover it | A workspace owner adds to the balance in Settings, then Balance & usage |
| 409 `search_budget_exhausted` | The build spent its budget | Ask the person for more, then build again with a higher `max_charge_micros` |
| 409 `search_run_managed_by_campaign` | A running campaign builds this List itself | Nothing to do |
| 409 `search_run_moved` | The run belongs to an earlier Search service | Build with `mode: restart` to start again from the same words (asks for a new sample) |
| 409 `list_used_by_running_campaign` | A running campaign uses this List | Pause the campaign or take the List off it first, with the person's OK |
| 422 `idempotency_key_required` | This change needs a key; nothing was done | Add `idempotency_key`, a new UUID, and send the same one if you retry |
| 422 `invalid_request` | The body is wrong | `error.details` says where; `startwave_read_api` with `route` shows the inputs |
| 429 (any) | Too many requests, such as `tool_rate_limited` or `api_rate_limited` | Wait the `Retry-After` seconds, then send the same request; the refused call did nothing |

A refused email or campaign says in `error.message` exactly which rule it broke and how to write it instead. Fix the
words and check again with `POST /v1/campaigns/check`; never try to get around an email rule.
