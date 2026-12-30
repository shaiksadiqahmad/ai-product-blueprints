# AMI Shared Contracts — Decision and Question Register

**Version:** 0.1.0  
**Status:** Active working register  
**Updated:** 2026-12-30  
**Branch:** `docs/ami-api-prd-consolidation`

## 1. Purpose and operating rules

This is the single working queue for owner decisions required to complete the AMI Shared Contracts workstream. Questions are raised here one at a time in chat, in the sequence below. The full queue is recorded here so it survives chat/session changes.

For each question:
1. Retrieve the question and its source context from this register and the referenced PRD/provider document.
2. Explain the contract problem, implications and viable options.
3. Obtain the owner's decision; do not treat a recommendation or silence as approval.
4. Update this register with the confirmed answer, rationale, date and affected artefacts.
5. Update the relevant canonical contract/PRD/reference document(s).
6. Fetch the changed files again and verify the saved content before moving to the next question.

**Authority:** Confirmed owner decisions and later confirmed architecture decisions take precedence over proposals and older examples. API/Jobs/platform PRDs remain authoritative for their respective ownership and product boundaries. This register tracks questions; it does not itself replace canonical contract definitions.

**Statuses:** `PENDING`, `PARTIALLY SETTLED`, `SETTLED`, `DEFERRED`, `IMPLEMENTATION VALIDATION`. A question is not settled until the owner confirms it and the relevant documents are updated and verified.

## 2. Current queue

| Queue | Source | Topic / owner question | Status | Notes |
|---|---|---|---|---|
| C-001 | Upstox Reference §19.5, §19.9; Contracts PRD §7.2 | **Timestamp normalization:** Preserve original provider timestamp/response; parse offset-aware; store canonical timestamp in UTC; retain original representation/offset as provenance where needed; reject/quarantine unparseable or ambiguous timestamps without guessing a timezone. | SETTLED | Owner approved 2026-12-30. Canonical policy recorded in Contracts PRD §7.2 and Upstox Provider Reference §19.9. |
| C-002 | API O-02; Upstox Reference §19.8 | **Partial provider success:** How should provider batch partial results, valid/rejected candles, retry/reconciliation and overall operation completion be represented? | PARTIALLY SETTLED | Owner approved separate operation- and batch-level state sets, core completion/partial/failure/recovery rules, and safe cancellation behaviour and cancellation-versus-success race precedence on 2026-12-30. Owner also approved recovery of a `PARTIAL_SUCCESS` operation using the same operation ID: retain successful batches, retry only incomplete/failed batches with separately traceable new attempts, and revalidate overall completeness before allowing `SUCCESS`. Owner also approved bounded automatic recovery retries within the configured retry policy, followed by explicit user-initiated recovery after automatic retries are exhausted; no unlimited background retries. Owner confirmed that multiple user-initiated recovery cycles are permitted on the same operation ID: each cycle preserves all successful batches, retries only still-incomplete/failed required batches, records each new attempt, and leaves the operation `PARTIAL_SUCCESS` while required work remains incomplete; the user may initiate another recovery after a cycle exhausts its bounded retries. Recovery remains subject to provider rate limits. Owner also approved the recovery transition sequence: when recovery actually starts, `PARTIAL_SUCCESS` moves to `RETRYING`; after the recovery cycle, it moves to `SUCCESS` only if all required batches pass validation/completeness checks, otherwise it returns to `PARTIAL_SUCCESS` if usable data remains but required work is incomplete; it becomes `FAILED` only if no usable result remains and completion is no longer possible. Owner also approved API-restart recovery: operation and batch progress must be recovered from durable database records; preserve all confirmed successful batches, reconcile any in-flight/uncertain batch outcome against persisted records before deciding whether to retry it, and never assume an interrupted provider request succeeded or failed without checking its recorded outcome. The full lifecycle transition graph and detailed retry/attempt semantics remain open; see Contracts PRD §7.3 and C-008. |
| C-003 | API O-21; Contracts PRD §7.2 | **Canonical candle model:** What exact fields, types, precision, units, nullability, source/provenance and quality fields must a canonical candle contain? |
| C-004 | API O-09; Contracts PRD §7.2 | **Candle corrections and versions:** What qualifies as a correction, how are competing provider observations resolved, how are prior versions retained, and how is downstream recalculation/lineage represented? |
| C-005 | Contracts PRD §6.2; API O-21 | **Timeframe semantics:** Which timeframe identifiers are canonical, which are provider-supported versus internally aggregated, and what are the candle boundary, exchange-session, holiday and timezone rules? |
| C-006 | API O-02; Contracts PRD §7.3 | **Provider-operation resource contract:** What create/status/cancel request and response resources, operation identifiers, batch identifiers, raw-data references and progress fields are required? |
| C-007 | API O-02; Upstox Reference §19.8 | **Provider-operation lifecycle:** What exact operation and batch states/transitions represent queued, running, partial, retrying, successful, failed, cancelled and recoverable work? |
| C-008 | API O-02, O-05, O-22 | **Retry and idempotency semantics:** What are retry eligibility, retry scope, attempt identity, backoff/exhaustion, idempotency keys, duplicate handling and recovery rules? |
| C-009 | API O-01, O-02; Contracts PRD §7.3 | **Raw-data reference:** What immutable metadata and access constraints must the API-to-Jobs raw payload reference carry, including hashes, provenance, bounded reads and parent/child identities? |
| C-010 | API O-01, O-23 | **Database ownership contract:** What is the table-by-table owner/writer/reader matrix, including service roles, raw/canonical/derived data and migration authority? |
| C-011 | API O-03, O-34; Contracts PRD §12 | **Service identity and authorization:** What authenticated service identity, scopes, credential/certificate lifecycle, delegation and authorization evidence are required for Jobs-to-API and API-to-Jobs calls? |
| C-012 | API O-04, O-14 | **Workflow and processing lifecycle:** What are the API-owned operation states versus Jobs-owned stage/work-unit states, transitions, checkpoints, terminal outcomes and recovery semantics? |
| C-013 | API O-32 | **Task cancellation:** What cancellation request/accepted/in-progress/terminal states, race handling, safe-stop boundaries, authorization and durable audit details are required? |
| C-014 | API O-33 | **Task pause and resume:** Which tasks can pause, safe checkpoints, state transitions, authorization, race handling, automatic resume conditions and user-visible outcomes are required? |
| C-015 | API O-05, O-28, O-29 | **Work-unit retry and crash recovery:** What is the independently recoverable unit, how are commits/checkpoints verified, and how do leases, fencing, retries and uncertain outcomes interact? |
| C-016 | API O-06, O-27; Contracts PRD §8 | **Reliable task publication and delivery:** What outbox/inbox, message identity, acknowledgement, late-ack, deduplication, dead-letter, replay and broker/database reconciliation semantics are required? |
| C-017 | API O-07, O-31; Contracts PRD §8 | **Progress and queue events:** What event catalogue, sequence/version, heartbeat, reconnect/replay, REST reconciliation, queue visibility and ETA/uncertainty fields are required? |
| C-018 | API O-13; Contracts PRD §8 | **Command/task/event taxonomy:** What naming convention, message types, producer/consumer directions, payload ownership and event catalogue replace legacy examples? |
| C-019 | API O-25, O-26, O-27 | **Outage and recovery contracts:** How should API, Jobs, database and Redis/Celery outages affect accepted work, checkpoints, safe stops, reconciliation and user-visible degraded states? |
| C-020 | API O-30 | **Scheduling and admission:** What priority classes, fairness, resource signals, capacity limits, preemption/yield rules and priority-change permissions are represented in shared requests/statuses? |
| C-021 | API O-10, O-15; Contracts PRD §7.4 | **Scan definition and execution:** What validated scan-definition fields, stock-universe selection, pattern/timeframe/lookback/filter semantics and API-to-Jobs execution/result contracts are required? |
| C-022 | API O-12; Contracts PRD §6.1 | **Capability registry:** What capability identifiers and maturity/enabled/disabled/reserved/deferred/retired states govern whether patterns and features can be selected or executed? |
| C-023 | Contracts PRD §6.1; README §3 | **Canonical enum reconciliation:** Which existing enum values are authoritative, which are reserved or deferred, and how will legacy README examples be reconciled with the approved catalogues? |
| C-024 | API O-16, O-17; Contracts PRD §7.4 | **LLM interpretation and explanation contracts:** What validated structured output, evidence/provenance, error, safety and model/provider observability fields cross service boundaries? |
| C-025 | API O-11 | **Backtest contracts:** What request, entry/exit/stop/target rules, metrics, gap/corporate-action treatment, result granularity, chart overlays and reproducibility fields are required for first release? |
| C-026 | API O-18 | **Saved-scanner lifecycle:** What resource fields, ownership, versioning, manual-run linkage, recycle-bin, restore, permanent deletion and expiry semantics are exposed? |
| C-027 | API O-19 | **Watchlist contract:** What resource and membership operations, custom-order persistence, sortable fields, null/direction semantics and pagination/order behavior are required? |
| C-028 | API O-20 | **Alert-definition contract:** What definition fields, condition schema, ownership, validation, versioning and CRUD lifecycle apply while automatic evaluation remains deferred? |
| C-029 | API O-22 | **Explicit chart backfill:** What request/range validation, missing-range calculation, coalescing, no-work response, operation linkage and refresh/status contract apply to user-triggered backfill? |
| C-030 | API O-08; Contracts PRD §7.5 | **Common error and correlation envelope:** What stable error codes/categories, retryability, field errors, correlation/causation references and safe public/internal message distinctions are required? |
| C-031 | API O-08; Contracts PRD §9 | **API DTO and compatibility contract:** What exact first-release public DTO inventory, pagination conventions, unknown-field/enum handling, compatibility guarantees and deprecation rules apply? |
| C-032 | Contracts PRD §10, §11 | **Canonical schema source and code generation:** Should JSON Schema be the canonical source, and what deterministic Python/TypeScript generation, validation and drift checks are required? |
| C-033 | Contracts PRD §9; README §7–8 | **Contract packaging and version pinning:** How will API, Jobs and Frontend consume the shared contracts (submodule/path/package), pin versions and coordinate upgrades? |
| C-034 | API O-23; Contracts PRD §13 | **Migration/deployment contract boundary:** Which migration metadata, compatibility evidence and ownership references belong in shared contracts versus API deployment documentation? |
| C-035 | API O-24, O-30 | **Capacity and rate-limit response contract:** What quota dimensions, admission outcomes, retry guidance and accepted-operation behavior must be represented consistently? |
| C-036 | API O-35; Contracts PRD §12 | **Security audit event contract:** What event fields, trusted attribution, provenance, redaction, integrity references, delivery/coverage outcomes and access classifications are required? |
| C-037 | API O-35 | **Audit retention, search and disposition:** What metadata/API contracts support protected search, export, archival, legal hold, retention expiry and verifiable disposition without exposing audit payloads? |
| C-038 | API O-36; Upstox Reference §18 | **Commercialisation gate:** What provider licensing, storage/display/redistribution rights and additional agreements must be revalidated before external multi-user or commercial distribution? | DEFERRED | Personal-use first release remains the current scope; review before commercialisation/external multi-user use. |
| C-039 | Contracts PRD §5, §7; README §6 | **First-release DTO and schema inventory:** Which exact contract artefacts are active for first release, and which future/news/analyst/live/alert schemas must remain reserved or deferred? |
| C-040 | Contracts PRD §11; README §10 | **Contract conformance and release gates:** What schema, fixture, generated-type, consumer compatibility, security and release checks must pass before a contract version is approved? |

## 3. Settlements already recorded elsewhere

| Decision | Current record | Register treatment |
|---|---|---|
| Upstox provider partial-success handling | `Upstox-Provider-Reference.md` §19.8 | C-002 is partially settled. The provider-specific handling is approved; shared operation lifecycle/schema details remain pending. |
| API is the sole provider connection boundary; Jobs does not connect to Upstox | API PRD and Upstox Provider Reference | Treat as an established architecture constraint; do not reopen absent new evidence. |
| API persists original raw provider response before Jobs processing; Jobs reads bounded raw references read-only | API PRD and Contracts PRD §7.3 | Treat as an established architecture constraint; C-009 concerns exact reference fields only. |
| API owns workflow control; Jobs owns execution/stage processing | API PRD and Contracts PRD §4, §8 | Treat as an established architecture constraint; C-012 concerns exact message/state fields only. |

## 4. Questions not to reopen

- Do not ask whether Jobs may call Upstox directly; it may not.
- Do not move provider SDK types, credentials or provider-specific DTOs into Shared Contracts.
- Do not treat Redis/Celery as the authoritative workflow database.
- Do not treat provider partial success as successful completion of the overall requested historical-data operation.
- Do not let chart reads trigger backfill implicitly.
- Do not present deferred capabilities as first-release active features.
- Do not treat a proposed schema/example as approved until owner confirmation and document verification.

## 5. Progress log

| Date | Queue item | Outcome | Documents updated and verified |
|---|---|---|---|
| 2026-12-30 | C-001 | **SETTLED:** Owner approved offset-aware parsing, canonical UTC storage, preservation of original representation/offset as provenance, and rejection/quarantine of missing, malformed or ambiguous timestamps without timezone guessing. | `Contracts-PRD.md` §7.2 and `Upstox-Provider-Reference.md` §19.9 updated and re-fetched for verification. |
| 2026-12-30 | C-002 | **PARTIALLY SETTLED:** Owner confirmed that large historical requests may be split into multiple provider batches; calls must be queued and coordinated by a central rate limiter across AMI operations sharing the Upstox account, with bounded backoff retries and protection against duplicate ingestion. The limiter must follow current provider quotas; large backfills must not monopolise capacity. Owner also approved separate operation- and batch-level lifecycle state sets: operation states `QUEUED`, `RUNNING`, `RETRYING`, `PARTIAL_SUCCESS`, `SUCCESS`, `FAILED`, `CANCEL_REQUESTED`, `CANCELLED`; batch states `QUEUED`, `RUNNING`, `RETRYING`, `PARTIAL_SUCCESS`, `SUCCESS`, `FAILED`, `CANCELLED`. Operation success requires all required batches to succeed and pass applicable validation/completeness checks. Failed batches may be retried; exhausted retries with usable but incomplete data produce operation `PARTIAL_SUCCESS`; no usable result and no path to completion produces `FAILED`. Cancellation preserves already committed data/completed batches. When cancellation is requested, the operation enters `CANCEL_REQUESTED`, no further batches are started, and an in-flight provider request is allowed to finish if it cannot be safely interrupted; any usable returned data is validated and preserved. The operation becomes `CANCELLED` after active work has safely stopped. If `SUCCESS` is committed before a cancellation request is accepted, the operation remains `SUCCESS` and cancellation is rejected. If `CANCEL_REQUESTED` is committed first, cancellation takes precedence and the operation eventually becomes `CANCELLED`, even if the in-flight work results in all required data being retrieved; valid committed data is retained. The first successfully committed transition is authoritative. A `PARTIAL_SUCCESS` operation can be recovered using the same operation ID; successful batches are retained and not needlessly rerun, only incomplete/failed batches are retried, each new attempt remains traceable, and the overall operation is revalidated before it can become `SUCCESS`. Owner approved automatic retries only within the configured bounded retry policy; after automatic retries are exhausted, further recovery requires an explicit user action. No unlimited background retries are permitted, and all recovery attempts remain subject to Upstox rate limits and central scheduling. Owner further confirmed that a partial operation may go through multiple user-initiated recovery cycles under the same operation ID. Successful batches remain preserved across cycles; each cycle retries only required work that is still incomplete or failed, with every new attempt traceable. If a batch fails again after its permitted retries, the operation remains `PARTIAL_SUCCESS` while required data is incomplete, and the user may initiate another recovery cycle later. Owner approved the recovery transition sequence: `PARTIAL_SUCCESS` → `RETRYING` when recovery actually starts; after the recovery cycle, `RETRYING` → `SUCCESS` only when all required batches pass validation/completeness checks; otherwise `RETRYING` → `PARTIAL_SUCCESS` when usable data remains but required work is incomplete; `RETRYING` → `FAILED` only when no usable result remains and completion is no longer possible. Owner approved API-restart recovery: operation and batch progress must be recovered from durable database records; all confirmed successful batches are preserved; any in-flight or uncertain batch outcome is reconciled against persisted records before deciding whether to retry; an interrupted provider request must not be assumed successful or failed without checking its recorded outcome. The full lifecycle transition graph and detailed retry/attempt semantics remain open. | `Contracts-PRD.md` §7.3 and this register updated and re-fetched for verification. Upstox-specific partial-response and batching policy remains in `Upstox-Provider-Reference.md` §19.8. |

## 6. Related documents

- `Contracts-PRD.md` — Shared Contracts requirements and governance.
- `README.md` — Shared Contracts repository guide.
- `Upstox-Provider-Reference.md` — Provider-specific Upstox evidence and integration decisions.
- `../API/PRD/API-PRD.md` — API ownership, workflows, provider operations and public API requirements.
- `../API/PRD/API-Decision-Traceability.md` — Confirmed API decisions.
- `../API/PRD/API-Open-Items.md` — Source register for API implementation/design open items.
