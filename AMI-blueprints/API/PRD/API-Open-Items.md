# API Open Items, Deferred Scope and Consolidation Gaps

**Version:** 0.1.0  
**Status:** Active register  
**Rule:** This file separates genuinely unresolved details from confirmed requirements and explicit deferrals. Do not ask questions already answered in the decision log.

## 1. Implementation-blocking contract details

| ID | Topic | What remains to specify | Why it matters |
|---|---|---|---|
| O-01 | DB table ownership matrix | For each raw, canonical, aggregate, indicator, detection, run, event, audit and file table: owner, writer, readers, migration authority and DB role | Prevents privilege and service-boundary ambiguity |
| O-02 | Provider-operation contract | Create/status/cancel resources; operation/batch IDs; batch states; raw reference metadata; partial completion; retries; idempotency keys; progress and error categories | Needed for API/Jobs interoperability |
| O-03 | Provider operation auth | Jobs service identity, scopes, credential storage/rotation, local network exposure, audit | Secures internal provider gateway |
| O-04 | Processing lifecycle contract | Exact status enums/transitions; resume/discard/cancel semantics; recovery state; lock/lease/fencing behavior | Required for safe restart and single-run guarantee |
| O-05 | Retry selection | Stage/instrument/date-range combinations and dependency expansion behavior | Prevents unsafe partial retries |
| O-06 | Durable publication | Outbox/inbox schema, task envelopes, deduplication key, late-ack behavior, dead-letter/replay controls | Makes task publication and recovery reliable |
| O-07 | Progress event contract | Event names, sequence/version, timestamps, reconnect/replay, heartbeat and REST reconciliation | Prevents progress gaps |
| O-08 | API route/OpenAPI detail | Exact routes, methods, request/response schemas, pagination, status codes, idempotency and versioning | This PRD lists resource families, not frozen endpoints |
| O-09 | Candle correction policy | Accepted correction rules, provider/source priority, conflict resolution, correction retention and downstream recalculation propagation | Preserves canonical data correctness |
| O-10 | Scanner query semantics | Structured scan schema, sync-query limits, async scan lifecycle, natural-language validation/error contract | Prevents unbounded synchronous work |
| O-11 | Backtesting contract details | Define exact pattern/outcome metrics, entry and exit condition schema, stop-loss/target evaluation rules, timeframe handling, data gaps/corporate-action treatment, stock-selection request schema (direct individual/group selection and scan-result handoff), inherited-setting prepopulation and user-editability rules, explicit rescan/stock-list refresh behavior after criteria changes, multi-pattern run/result representation, overall summary metrics (including success rate, total occurrences and outcome statistics), stock-wise result fields for each selected stock and pattern, visual-analysis chart data/overlays marking historical pattern occurrences and hypothetical entry, stop-loss, target and exit points, and reproducibility fields. Combined pattern/indicator AND/OR strategy composition requires separate advanced-scope requirements. Portfolio simulation, capital allocation/position sizing and detailed brokerage/tax/slippage modelling remain outside first-release scope. | Basic hypothetical entry/stop-loss/target testing and both stock-selection paths are confirmed; exact calculation and API contract details remain open |
| O-12 | Capability registry shape | Capability IDs, maturity/lifecycle values, enabled/disabled semantics, permissions | Avoids implying planned functions are callable |
| O-13 | Task/event naming scheme | Review all legacy event names against first-release commands, domain events and workflow transitions; define naming conventions and payload ownership | User confirmed full redesign during API–Jobs contract consolidation; legacy names are reference only until approved |
| O-14 | Workflow control/execution contract | Define API-owned workflow control-plane fields and Jobs-owned stage orchestration fields, transitions, checkpoints and reporting contract | Hybrid ownership is confirmed; detailed state and message contracts remain to be specified |
| O-15 | Scanner execution contract | Define validated scan-definition payload, Jobs execution request/result contract, run status/progress and bounded API read behavior | Jobs computational execution and API control/interpretation boundary are confirmed; payload details remain open |
| O-16 | LLM interpretation contract | Define API LLM adapter/configuration, structured scan schema, validation failures and model/provider observability | API ownership of interpretation is confirmed; implementation and schema details remain open |
| O-23 | Database migration deployment contract | Specify the selected migration framework/tooling, dedicated one-off deployment step/container integration, migration locking/serialization, tested API/Jobs/database-schema compatibility matrix, staged expand-and-contract release sequencing, data-migration or dual-read/write strategy where needed, pre-deployment validation, durable migration execution status and per-step checkpoints, resumability/idempotency and pre/postcondition rules, actual-schema inspection before retry, migration outcome/logging, explicit designated-owner approval workflow for destructive/data-loss-risk migrations, impact-assessment and validated backup/recovery evidence, approval audit record tied to the exact migration version/checksum, and safe rollback versus forward-fix procedure. Define recovery handling for transactional and non-transactional operations, including lock retention/reconciliation and post-recovery schema validation. Define when a coordinated deployment/maintenance window is required because a safe mixed-version combination is unavailable. Define configurable expected-duration thresholds/time limits by migration type, progress visibility and safe checkpointing for long-running operations, alerting when expected duration is exceeded, and safe interruption/recovery behavior (never blindly terminate on timeout). Define authorized manual cancellation requests and cooperative safe-stop semantics, including transactional rollback where supported, checkpoint-boundary stopping for non-transactional work, durable cancellation outcome/diagnostics, lock retention and reconciliation before dependent deployment or retry. Define authorized migration-initiation and cancellation roles, deployment/DB credential enforcement preventing regular users and API/Jobs runtime processes from executing migrations, and audit fields for actor, timestamp, migration version/checksum, action and outcome. Define dry-run/preflight capability by migration operation type, non-mutating guarantees, affected-object/prerequisite/compatibility/data-loss/operational-impact reporting, limitations where meaningful dry runs are unsupported, and the additional evidence required for destructive/high-risk migrations. Define complete immutable-per-attempt migration history for successful, failed and cancelled attempts, including links between retries, initiator/approver, timestamps/duration, dry-run result, status, checkpoints, diagnostics, cancellation/recovery actions and final validation; specify audit access controls, retention and archival, and enforce immutable historical migration records (including against super-admin edits/deletes through normal interfaces), with corrections appended as linked audit entries and any exceptional infrastructure-level archival/retention operations themselves controlled and auditable. Define role-based migration-history access for technical owners, authorized deployment operators, developers and regular users, including read-only developer scope and audit logging for access to sensitive diagnostics. Define authorized CSV/JSON migration-history exports for technical owners and deployment operators, export fields and schema, exclusion of secrets/credentials/sensitive connection details, exporter identity/timestamp audit, and export access enforcement. Define authorized search/filter query contracts for migration identifier/version, status, date/time range, initiating operator, checksum and recovery/retry status; indexing and pagination; and consistent permissions for UI queries and filtered exports. Define the chronological migration-attempt timeline event schema, timestamp/order guarantees, lifecycle event coverage, links to immutable attempt/recovery records, and UI presentation. Define detailed migration notification recipient/routing rules for authorized technical owners and deployment operators; channel-specific formatting; delivery retries, deduplication and escalation; audit records; and safe message content for start, approval-required, failure, duration-threshold, cancellation, recovery-required and success events. Specify email delivery expectations and the extension contract for future integrations such as Slack or Microsoft Teams. In-app and email channels and the three severity levels are confirmed. Define the acknowledgement API/UI workflow, authorized acknowledgement roles, repeated acknowledgement behavior, notification state model, and audit/event retention. Critical acknowledgement is required; Warning acknowledgement is optional; Information acknowledgement is not required. Acknowledgement records identity and timestamp and does not resolve the underlying migration issue. Define configurable acknowledgement intervals, reminder frequency/limits, escalation stages and recipient groups, handling of unavailable/failed delivery channels, stopping/superseding conditions, and audit fields for reminder/escalation attempts and delivery outcomes. Define role mapping and authorization checks for acknowledgement by any designated technical owner or authorized deployment operator, notification visibility across the operator group, concurrency/idempotency for simultaneous acknowledgements, and the audit representation of the actual acknowledging actor. Define atomic first-success-wins behavior: the first successful acknowledgement is the primary state transition; concurrent later attempts return the already-acknowledged state with the primary actor and timestamp, cannot create duplicate/conflicting transitions, and may be retained as audit attempts. Acknowledgement stops reminders/escalation but does not confer migration-operation permissions or resolve the migration issue. Critical notifications remain subject to reminder/escalation until acknowledged or superseded by an explicitly recorded lifecycle outcome; acknowledgement/escalation does not resolve the migration issue. Define explicit authorized resolution/closure by a designated AMI technical owner or deployment operator, separate from acknowledgement; require a reason and/or recovery-action reference, and where applicable successful migration recovery/retry plus post-recovery validation before closure. Preserve append-only notification, acknowledgement and resolution history with actor, timestamps and evidence; define resolution states, evidence requirements by failure type, authorization mapping and API/UI contract. Define recurrence handling after notification closure: a distinct new failure occurrence creates a new Critical notification linked to the prior related notification(s), without reopening or mutating closed history; the new notification starts an independent acknowledgement/reminder/escalation lifecycle. Specify occurrence identity and deduplication boundaries, notification lineage/link semantics, recurrence grouping and audit representation. | API-owned migrations and the dedicated deployment-step approach are confirmed; operational details remain to be specified |
| O-22 | User-controlled chart backfill contract | Specify the explicit fetch-missing-data request, range validation and authorization, comparison against existing usable candles (only candles passing applicable quality checks count as present), missing-range calculation, handling of existing quality-failing records, overlap/concurrent-request coalescing (avoid duplicate provider work for shared missing ranges while retaining a separate durable operation identity and user-visible status/outcome for each request), no-work response when nothing is missing, provider-operation linkage/response, progress/status exposure and frontend refresh semantics. Shared batch completion/failure must be reflected consistently for dependent requests. Chart reads must never trigger backfill implicitly; an explicit gap backfill fetches only missing ranges and does not refresh existing candles. | User-controlled, missing-range-only backfill and coalescing of overlapping work with separate request identities/status are confirmed; exact request and lifecycle details remain open |
| O-21 | Market candle response contract | Define the candle response envelope and timeframe fields; source, ingestion timestamp, quality-status and freshness metadata; missing/unavailable range representation; `data_unavailable` and partial-data semantics; and frontend-compatible distinction between genuine candles and gaps. Fabricated or silently interpolated candles are prohibited. | Complete transparency and no-fabrication behavior are confirmed; exact schema and enums remain to be specified |
| O-20 | Alert-definition contract | Define alert-definition fields, supported condition schema, per-user ownership/permissions, validation, version/update behavior and CRUD API semantics; ensure definitions cannot be evaluated or presented as active until the deferred evaluation capability is implemented | User-managed definition CRUD is confirmed for first release; automatic evaluation and notification delivery are deferred |
| O-19 | Watchlist contract and sorting behavior | Define watchlist resource fields, per-user ownership/permissions, stock membership operations, custom-order persistence, supported sortable columns, sort direction/null handling and API pagination/order semantics | User-facing watchlist scope and default biggest-gainer-first behavior are confirmed; exact API and persistence contract remains open |
| O-18 | Saved-scanner lifecycle contract | Define saved-scanner resource fields, ownership/permissions, version/update behavior, manual execution linkage, recycle-bin states, restore/permanent-delete confirmation, audit records and the 45-day expiry job. Scheduled execution and automatic alerts remain deferred. | User-facing lifecycle and 45-day recovery policy are confirmed; exact API contract and expiry implementation remain to be specified |
| O-17 | AI capability contracts and release boundaries | Define the pattern-explanation input/evidence contract, output provenance labels, safety/validation rules and LLM observability; separately scope deferred research-report and screenshot-analysis workflows before activation | API AI orchestration ownership is confirmed; pattern explanations are eligible for first release while research reports and screenshot analysis are deferred |

## 2. Other details to settle during design

- Provider failover/source-priority policy for future multi-provider support.
- Exact telemetry stack, retention, sampling, log levels and trace propagation (OpenTelemetry-style direction is confirmed).
- Export formats, file validation, expiry and cleanup defaults.
- API performance targets and benchmarks; existing numbers must be validated, not treated as proven.
- Exact deletion approval thresholds and dependency-preview payload.
- Exact public/internal error taxonomy and correlation metadata.
- Whether and when to add streaming for provider batches (not required for first release).

## 3. Explicitly deferred / backlog

| Item | Status | Notes |
|---|---|---|
| Live tick ingestion, live candle construction and live distribution | Deferred (Q90) | Exclude from first-release acceptance criteria |
| Real-time alerts and notification delivery | Deferred (Q91) | Depends on future live capabilities |
| News aggregation and news-driven impact intelligence | Deferred from first technical-analysis-first release | Future platform roadmap |
| Analyst research/opinion aggregation | Deferred from first release | Future platform roadmap |
| Global-event intelligence | Deferred from first release | Future platform roadmap |
| Advanced backtesting, portfolio and execution simulation | Deferred pending requirements | Basic historical pattern analysis/backtesting is included |
| Detailed DB backup/DR technology and RPO/RTO | Backlog (Q40) | Basic safe backups remain a prerequisite before valuable data is at risk |
| Streaming provider-data delivery | Deferred | Current model is persisted batches + bounded retrieval |
| Automatic multi-provider failover | Later phase | Keep provider-neutral abstraction and provenance |
| Advanced visual custom-pattern editor | Later phase | Registry/governance foundation comes first |
| Multi-tenant SaaS, cloud scale-out and billing | Future phase | Local-first initial deployment |

## 4. Do not reopen without new evidence

These are already decided:
- API alone connects to providers; Jobs does not.
- API persists original raw provider responses.
- Jobs has restricted DB writes only to assigned processing tables and read-only raw-data access.
- API retains migration authority.
- Redis + Celery is the initial durable task transport within the hybrid command/event/workflow model.
- First release is technical-analysis-first.
- Large historical provider pulls use durable asynchronous operations with persisted raw batches and bounded Jobs retrieval.
- Live processing and real-time alerts are deferred.
- Q95 was skipped, not confirmed.

## 5. Cross-document alignment checklist

- [ ] API PRD agrees with provider ownership and raw persistence.
- [ ] Contracts removes Jobs-owned provider-adapter language and defines Jobs-to-API provider-data contract.
- [ ] Contracts distinguishes durable task commands from domain events; Redis Pub/Sub is not described as durable queue.
- [ ] Jobs PRD removes provider SDK/direct provider network access and reflects raw-data read-only + processing-table write permissions.
- [ ] Parent AMI PRD labels technical-analysis-first release and moves deferred modules to later roadmap.
- [ ] Table-level ownership/migration/access matrix is explicit.
- [ ] API resource and OpenAPI definitions align with shared schemas.
- [ ] Acceptance tests cover authorization, DB permissions, provider operation partial failures, queue recovery, idempotency and interrupted-run recovery.

## 6. Reconciliation decisions confirmed after Q105

- **Difference 4 — Queue/event naming:** User selected option C: redesign the complete task/event naming scheme as part of API–Jobs contract consolidation. Original names are historical references, not approved contracts.
- **Difference 5 — Workflow orchestration:** User selected option C. API owns workflow control-plane responsibilities and Jobs owns execution orchestration/stage progression within API-authorized policy.
- **Difference 6 — Scanner execution:** User selected option C. API validates and manages scan requests/status/results; Jobs performs computational scanning, indicator evaluation and pattern detection.
- **Difference 7 — Natural-language interpretation:** User selected option A. API invokes the configured LLM, creates and validates the structured scan definition; Jobs executes it.

## 7. Next consolidation sequence

1. Complete API PRD review against the source API PRD (not yet located in the available Library search results).
2. Inspect the Jobs PRD before finalizing the API/Jobs boundary.
3. Produce a concrete DB ownership matrix.
4. Define provider-operation and processing-run contracts.
5. Align shared Contracts README and schemas.
6. Amend parent AMI PRD scope and architecture references.
7. Review acceptance criteria and implementation readiness.
