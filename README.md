# nodejs-ticket-api

A Node.js + Express REST API for triaging customer support tickets, built over
synthetic SLA support-ticket data (the same ticket shape as my
customer-support SLA analytics project: ticket id, customer, channel,
category, priority, status, first-response time, SLA hours, SLA breach flag).

Built as a hands-on Node.js project to evidence backend development with
Node.js and Express.

## Stack

- Node.js 20+ (developed on Node v24.22.1), ES modules
- Express 4
- No database — tickets are persisted to `data/tickets.json`
- Tests: Node's built-in test runner (`node:test`) + `fetch`, no extra test deps

## Run

```bash
npm install
npm start          # http://localhost:3000 (override with PORT=4000 npm start)
npm test           # 23 tests, all passing
```

## Endpoints

| Method | Route | Description |
| ------ | ----- | ----------- |
| GET | `/health` | Health check |
| GET | `/tickets` | List tickets; filter with `?status=`, `?priority=`, `?category=`, `?q=` (searches id, customer, subject) |
| GET | `/tickets/summary` | Counts by status / priority / category + SLA breach rate |
| GET | `/tickets/:id` | Get one ticket |
| POST | `/tickets` | Create a ticket (requires `customer`, `subject`; validates enums) |
| PATCH | `/tickets/:id` | Update a ticket (unknown fields and bad values rejected) |
| POST | `/tickets/:id/triage` | Score a ticket from `category` + `impact` (1–5) + `urgency` (1–5), set its priority and recommended SLA hours |

### Triage scoring

Score = category weight (bug/performance 3, billing/login 2, account 1,
feature request 0) + impact + urgency. Score ≥ 12 → `critical` (2h SLA),
≥ 9 → `high` (4h), ≥ 6 → `medium` (8h), otherwise `low` (24h).

### Examples

```bash
curl http://localhost:3000/health
# {"status":"ok","service":"nodejs-ticket-api","version":"1.0.0"}

curl "http://localhost:3000/tickets?status=open&priority=critical"
curl http://localhost:3000/tickets/summary
# {"total":12,"by_status":{"open":6,"in_progress":2,"resolved":2,"waiting_on_customer":1,"closed":1},"by_priority":{"high":4,"medium":4,"critical":2,"low":2},"by_category":{"billing":2,"login_access":2,"performance":2,"bug_report":2,"feature_request":2,"account":2},"sla_breached":2,"sla_breach_rate":0.167}

curl -X POST http://localhost:3000/tickets -H 'Content-Type: application/json' \
  -d '{"customer":"Acme Retail","subject":"SSO login loop","category":"login_access","priority":"high"}'
# 201 {"id":"TKT-1013","customer":"Acme Retail",...,"status":"open","sla_hours":8,"assignee":"unassigned"}

curl -X POST http://localhost:3000/tickets/TKT-1013/triage -H 'Content-Type: application/json' \
  -d '{"category":"login_access","impact":4,"urgency":5}'
# {"id":"TKT-1013",...,"priority":"high","sla_hours":4,"triage":{"score":11,"priority":"high","recommended_sla_hours":4}}
```

Errors are JSON: validation failures return `400` with an `errors` array,
unknown tickets return `404`, malformed JSON returns `400`, unknown routes
return `404`.

## Tests

`npm test` — 23 tests (17 HTTP integration tests against the real Express
app on an ephemeral port, 6 unit tests for the triage scorer). All pass.

## Honest limits

- **Local-only demo.** No authentication, no authorisation, no rate limiting.
- **JSON-file store, not a database.** `data/tickets.json` is read into memory
  and rewritten on every write; concurrent writes can lose data. Not suitable
  for production or multi-user use.
- **Synthetic seed data.** The 12 seed tickets are invented (deterministic
  seed-42-style data), not real customer tickets.
- **No deployment.** Runs on `localhost` only; no hosting, no CI, no
  monitoring.
