# PRD — market-intel-api

**Repo purpose:** The single HTTP + WebSocket surface the frontend talks to.
Owns user-facing reads, user-initiated writes, and the canonical DB schema + migrations.

**Document version:** 1.0
**Parent document:** AMIPlatform-PRD.md v1.0 (master specification)
**Depends on:** market-intel-contracts (types, enums, Redis event names, interfaces)
**Consumed by:** market-intel-frontend (via published OpenAPI schema)
**Shares DB with:** market-intel-jobs (this repo owns migrations; Jobs applies them)

---

## 1. Vision

Expose a stable, versioned REST + WebSocket API that lets the frontend:

- Authenticate users and manage broker connections.
- Query instruments, candles, patterns, indicators, news, analyst research, and global events from the shared DB.
- Run and save scanners (natural-language and traditional).
- Trigger AI queries, pattern explanations, research reports, and chart screenshot analysis.
- Manage watchlists, alerts, and backtest requests.
- Receive live candle and alert updates over WebSocket.

**Non-goal:** No ingestion, no pattern computation, no news fetching, no scheduled work.
If data is stale or missing, the API reports it via a freshness field — it does not fix it.

---

## 2. Scope boundaries

| Owns | Does not own |
|---|---|
| HTTP/WS endpoints (master §7) | Broker data fetching |
| Auth, session, RBAC | Candle ingestion / backfill |
| Scanner execution against stored patterns/indicators | Pattern detection computation |
| AI query parsing → structured scan definition → call scanner | AI training, embedding jobs |
| Reads from `technical_patterns`, `technical_indicators`, `news_*`, `analyst_research`, `market_events`, `stock_event_impacts`, `market_candles`, `pattern_detections_latest` | Writes to those tables |
| Writes to `saved_scanners`, `alerts`, `watchlists`, `backtest_runs` (request row only), `broker_connections`, `users`, `audit_logs` | Running the backtest itself |
| DB schema migrations (alembic) | Applying ingestion/backfill logic |
| OpenAPI schema publication | — |

---

## 3. Key requirements

### 3.1 Auth & broker connections

- `POST /api/v1/auth/login`, `POST /api/v1/auth/logout`, `GET /api/v1/auth/me`.
- `POST /api/v1/brokers/zerodha/connect`, `POST /api/v1/brokers/upstox/connect` — initiate OAuth, store encrypted tokens in `broker_connections`.
- `GET /api/v1/brokers/status`, `DELETE /api/v1/brokers/{provider}/disconnect`.
- Never store plaintext tokens; encryption at rest mandatory (master §12).
- On connect success, enqueue `broker.backfill.requested` to Redis for Jobs.

### 3.2 Market data reads

- `GET /api/v1/instruments` — paginated, filterable by exchange/sector/active.
- `GET /api/v1/market/candles` — range + timeframe + instrument; every response includes `source`, `ingestion_timestamp`, `quality_status`, `freshness`.
- `GET /api/v1/market/quote`, `GET /api/v1/market/status`.
- No fabrication: if no candle exists for a requested range, return an explicit `data_unavailable` state — never synthesize a candle.

### 3.3 Pattern & scanner endpoints

- `POST /api/v1/scanner/validate` — validate a structured scan definition without running it.
- `POST /api/v1/scanner/run` — execute against `technical_patterns` / `technical_indicators` / `market_candles`; returns `scan_id` + result rows matching master §4.3 columns.
- `GET /api/v1/scanner/results/{scan_id}`.
- **Direct reverse-lookup endpoint:**
  - `GET /api/v1/patterns/{pattern_type}/instruments?timeframe=1D&status=CONFIRMED&exchange=NSE`
  - Backed by `pattern_detections_latest` view (Jobs maintains; API queries).
- Saved scanners: `POST/GET/DELETE /api/v1/scanner/saved`.

### 3.4 AI endpoints

- `POST /api/v1/ai/query` — user text → LLM → validated structured scan definition → scanner execution → explanation. LLM never touches DB directly (master §8.2); calls whitelisted tool functions.
- `POST /api/v1/ai/explain-pattern` — given `technical_patterns.id`, returns explanation referencing `evidence_json`.
- `POST /api/v1/ai/research-report` — synthesizes across patterns + news + analyst + events for one instrument.
- `POST /api/v1/ai/analyze-chart` — screenshot upload → analysis; clearly labelled as screenshot-only conclusions (master §8.4).
- Every AI response returns `source_refs[]` distinguishing verified data / published opinion / statistical observation / AI interpretation (master §8.3).

### 3.5 News, analyst, events (read endpoints)

- `GET /api/v1/news`, `GET /api/v1/news/{id}`, `GET /api/v1/news/company/{instrument_id}`, `GET /api/v1/news/sector/{sector}`.
- `GET /api/v1/analysts/company/{instrument_id}`, `GET /api/v1/analysts/ratings`.
- `GET /api/v1/events`, `GET /api/v1/events/impact/{instrument_id}`, `GET /api/v1/events/history`.

### 3.6 Alerts, watchlists, backtests

- Full CRUD for `alerts` (master §7). Alert evaluation is a Jobs responsibility; API stores config and reads triggered alerts.
- Watchlist CRUD.
- `POST /api/v1/backtest/run` — validate params, insert `backtest_runs` row, enqueue `backtest.requested` to Redis.
- `GET /api/v1/backtest/{id}`, `GET /api/v1/backtest/{id}/results` — read Jobs output.

### 3.7 Live updates

- WebSocket `/ws/v1/market/{instrument}` — proxies ticks from Redis pub/sub (Jobs publishes them). API does not connect to broker websockets.
- WebSocket `/ws/v1/alerts` — pushes triggered alerts.

### 3.8 Cross-cutting

- Versioned under `/api/v1`; breaking changes → `/api/v2`.
- Rate limiting per user (master §12). Structured error envelope (`code`, `message`, `details`, `request_id`).
- Audit log on all mutations.
- Publish `openapi.json` to shared location the frontend consumes.

---

## 4. Data ownership

**Reads:** `instruments`, `market_candles`, `technical_patterns`, `technical_indicators`, `pattern_detections_latest` (view), `news_articles`, `news_entities`, `analyst_research`, `market_events`, `stock_event_impacts`, `backtest_runs`.

**Writes:** `users`, `broker_connections`, `saved_scanners`, `alerts`, `watchlists`, `audit_logs`, `backtest_runs` (request row only).

**Migrations:** this repo owns `alembic/` — single source of schema truth. Jobs repo applies the same migrations on deploy.

---

## 5. Out of scope (v1)

- Ingestion, backfill, live broker websockets.
- Pattern detection, indicator computation.
- News fetching / sentiment / entity extraction.
- Alert evaluation.
- Backtest computation.
- Serving the frontend.

---

## 6. Acceptance criteria

- [ ] OpenAPI schema published and versioned.
- [ ] All master §7 endpoints present, with pagination + validation + structured errors.
- [ ] `GET /api/v1/patterns/{pattern_type}/instruments` returns rows within 300ms on a 5000-instrument universe (indexed).
- [ ] AI query pipeline returns a validated structured scan definition; invalid LLM output rejected, not passed to scanner.
- [ ] Every market-data response includes `source`, `ingestion_timestamp`, `quality_status`.
- [ ] Broker tokens never appear in logs or responses.
- [ ] WebSocket reconnect + backpressure tested.
- [ ] Migrations run cleanly against empty DB.
- [ ] API has no code importing or connecting to Zerodha/Upstox/news feeds directly (verifiable by import scan).

---

## 7. Tickets seed

1. Bootstrap FastAPI + OpenAPI + CI.
2. Schema migrations from master §6.1 (all core tables).
3. Auth module + session.
4. Broker connection OAuth flow (contract-level; calls Jobs via Redis).
5. Instruments + candles read endpoints.
6. Scanner validate/run + saved scanners.
7. **Pattern reverse-lookup endpoint + materialized view contract with Jobs repo.**
8. AI tool-call framework + the 4 AI endpoints.
9. News / analyst / event read endpoints.
10. Alerts / watchlists / backtest request endpoints.
11. WebSocket endpoints.
12. Rate limiting, audit logging, error envelope.
13. Contract tests: emit + validate against shared `contracts/` package.

---

## 8. Dependencies on other repos

| Dependency | Type | Where |
|---|---|---|
| `pattern_type` enum, `scan_definition` JSON schema, API request/response types | Package import | `market-intel-contracts` |
| Redis event names (`broker.backfill.requested`, `backtest.requested`, `live.tick.*`, `alert.triggered`) | Package import | `market-intel-contracts` |
| OpenAPI consumer | Downstream | `market-intel-frontend` |
| `pattern_detections_latest` view freshness | Runtime assumption | `market-intel-jobs` maintains |