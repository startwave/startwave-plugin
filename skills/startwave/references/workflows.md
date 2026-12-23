# Startwave workflows

The flows behind the usual jobs. Each says what to show the person and where to stop for their yes. For the exact body
of a call, read its guide topic (`startwave_guide`) or the route itself (`startwave_read_api` with `route`).

## First campaign from nothing

1. `startwave_status`, then guide topic `start`.
2. Check the sender details: `GET /v1/compliance`. Every email carries the business name, and the postal address when
   there is one. If they are missing, ask the person for them.
3. Decide who to email (below), write the emails (topic `emails`), make the campaign (topic `campaign`).
4. Rehearse and launch (topic `launch`). Stop for the person's yes before the launch.

## Find people with Search

Search is Startwave's research agent. It takes the person's words and nothing else, drafts criteria, finds a sample,
then builds the whole audience. Every Search run is a List from its first message. Starting, sampling, answering and
building spend Compute, so ask first. Search needs the workspace owner's role.

1. Ask the person who they want, in their words: role, kind of company, market, size, and any signal. Send those words
   as they are: `POST /v1/search-agent/runs` with `{"prompt": "..."}`.
2. Poll `GET /v1/search-agent/runs/{id}` until the criteria are ready. They are in `review.criteria` on
   `GET /v1/search-agent/commands/{id}`, with the run's `latest_command.id`. Read every criterion back to the person in
   plain words, including what Search says it cannot check.
3. If Search asks a question, put it to the person and send their answer with
   `POST /v1/search-agent/runs/{id}/messages`. Change criteria the same way, in words.
4. With the person's yes, take the sample: `POST /v1/search-agent/runs/{id}/sample` (up to $25 of Compute). Show the
   sample people and why each fits.
5. Then either:
   - connect the List to a campaign and launch it: the campaign builds the List as it sends, within its daily
     limit, so no build call is needed (a build answers `search_run_managed_by_campaign`); or
   - build it now: `POST /v1/search-agent/runs/{id}/build` with `{"max_charge_micros": N}`, the most the person agreed
     to spend. The same call resumes a stopped build and raises its budget.
6. Stop a run that is going the wrong way: `POST /v1/search-agent/runs/{id}/stop`.

A campaign's Search finds only people with a business email.

## Find people yourself (free search, paid unlock)

1. `GET /v1/schema` names every filter and its values. `POST /v1/search` with `filters` is free and shows people with
   their contact details hidden. `POST /v1/search/count` counts first.
2. Unlocking spends: `POST /v1/data-jobs` with `kind: unlock`, a scope, `max_records` and a `purchase` with
   `max_amount_micros`. Quote it and ask the person first. Contacts the workspace already owns are free.
3. Poll `GET /v1/data-jobs/{id}`, then read `GET /v1/data-jobs/{id}/results`.
Topic `people` has the exact bodies.

## Signals

A signal is a moment that makes an email worth sending: a new role, a new funding round, a post about the topic, or a
company's number of locations. Write it into the Search words with the role and the market, for example "VPs of Sales
at US software companies who started their role in the last 90 days". Search checks each person from the evidence and
records it. Take the sample and show the person the evidence before building. Do not promise that Search can check a
signal until its criteria say it can. Topic `signals` has the exact calls, including picking signals in the review.

## Lookalikes

1. Put the best customers, or the companies that replied, in a table with a header row (CSV text).
2. Upload it: `POST /v1/search-agent/attachments` with `{"name": "customers.csv", "kind": "table", "content": "..."}`.
   Wait until it is ready.
3. Start a run whose words ask for companies like those in the file, with `"attachments": ["<attachment id>"]` on
   `POST /v1/search-agent/runs`. Then follow Search as above.

## Lists and exports

- Lists: `GET /v1/lists`, one List `GET /v1/lists/{id}`, its people `GET /v1/lists/{id}/members`.
- Make one or change who is in it: `POST /v1/lists`, `POST /v1/lists/{id}/membership-changes` (operator role).
- Export a file (topic `export`): people you unlocked go by their record ids, `resource` `contacts`, not by search ids.
- Export a List as a file: `POST /v1/data-jobs` with `kind: export` and a `list` scope. An export can buy contacts the
  workspace does not own yet: send `"prepare": true` first, read the quote on `GET /v1/data-jobs/{id}`, ask the
  person, then `POST /v1/data-jobs/{id}/confirm`. Download with `GET /v1/data-jobs/{id}/download`.
- Deleting a List is permanent and refused while a running campaign uses it. Ask first.

## Campaigns

1. Write the emails to the rules in topic `emails`: plain text, varied wording in `[[a|b]]`, variables with
   fallbacks, the signature variables at the end, no links. Ask for a reply, not a click.
2. `POST /v1/campaigns/check` with the full body lists every problem at once. Fix them all, then
   `POST /v1/campaigns` creates the draft. It sends nothing.
3. `POST /v1/campaign-launches/rehearse` sends and charges nothing: show the person `ready`, the problems, when the
   first email could go, the cost (`total_cost_micros`), what Search spends beside it (`search_note`) and the first
   people's emails as they would read. A campaign fed by a List may have no emails to show yet: show its wording.
4. On their yes: `POST /v1/campaign-launches`. `first_send_at` can be the next business day; the launch still worked.
5. Add people later with `POST /v1/campaigns/{id}/recipients`: each new person gets the first email in the next
   sending window, and nobody is emailed twice.
6. Pause: `POST /v1/campaigns/{id}/pause`. Resume by launching it again (ask first).

Emails a day is one number for the whole workspace (topic `sending`): read `GET /v1/sending/target`, change it with
`PUT /v1/sending/target` and its revision. It is never a purchase, but raising it spends faster, so ask first. The
answer has two numbers, `daily` (saved) and `daily_sends` (what goes now): when they differ, tell the person both, and
why, from `notice`.

## Replies and results

- Conversations: `GET /v1/conversations`, one with `GET /v1/conversations/{id}`. Summarize who replied and what they
  want; draft an answer for the person to read.
- Sending a reply is `POST /v1/replies`: show the person the exact text and send only on their yes.
- Someone asks not to be contacted: `POST /v1/conversations/{id}/do-not-contact`. Never undo one.
- Results: `GET /v1/campaigns/{id}/summary` per campaign, `GET /v1/analytics/delivery-days` by day.
- To be told as it happens: `POST /v1/webhook-endpoints` (owner role).
