# BOP Simpro Agent (standalone)

Same pattern as wellington-ops-agent and auckland-simpro-agent: a Claude API
service, no Retool AI credits. Covers Simpro Bay of Plenty job status only
for now.

## Honest limitations vs. Wellington

- **Job status works generically** (`getJobStatus`) using the same
  `companies/{ID}/jobs/` endpoint pattern confirmed for Wellington and
  Auckland — standard Simpro REST structure, so it should carry over, but
  has not actually been tested against BOP's real instance yet. Treat the
  first real call as the real test.
- **Scheduling gaps is stubbed on purpose** — Wellington's version depends on
  knowing which status codes mean "needs organizing" vs "active" etc. BOP's
  equivalent mapping isn't confirmed, so rather than guess (and risk
  silently wrong answers), this tool just explains that plainly.
- **Invoices, job P&L, purchase orders** — not implemented, same as
  Wellington/Auckland were before those endpoints got confirmed. Same
  process applies: find BOP's equivalent Retool queries (if any exist) or
  check Simpro's docs for this instance directly.

## Company ID — not yet confirmed

All three franchises share one Simpro account
(`kiwisealroofing.simprosuite.com`), distinguished only by
`SIMPRO_COMPANY_ID` (Wellington = 5, Auckland = 3). BOP's Company ID has
not been confirmed yet — find it under Setup > Company > check the `cID=`
value in the URL, then fill it into the env vars before deploying.

## Setup

```bash
cp env-vars.txt .env
# fill in ANTHROPIC_API_KEY, a NEW random API_KEY (don't reuse Wellington's
# or Auckland's), and the real SIMPRO_BEARER_TOKEN + SIMPRO_COMPANY_ID from
# BOP's own Simpro instance (Setup > API)
npm install
npm start
```

## Deployment

Same as Wellington and Auckland — new GitHub repo, new Railway service
(within the "surprising-upliftment" project), generate a domain, add
environment variables directly in Railway's Variables tab. Keep this as a
genuinely separate deployment, not merged into another service — that's
what keeps the "one agent per data source" architecture real.

## Once real data comes through

Once `getJobStatus` returns real BOP jobs, look at the actual status names
Simpro returns. If BOP has an equivalent organizing/scheduling workflow to
Wellington's numbered statuses, we can build a proper `STATUS_STAGE_MAP`
for BOP the same way, and un-stub `getSchedulingGaps` with real logic
instead of the placeholder message.
