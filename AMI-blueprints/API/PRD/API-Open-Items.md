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
| O-05 | Retry selection and full rerun contract | Define retry eligibility by task/work-unit state (failed, unfinished, uncertain or uncommitted); stage/instrument/date-range selection; dependency expansion; default failed/unfinished-only retry; task types that support an explicit full rerun; safeguards against overwriting prior successful outputs/provenance; stable attempt identity, idempotency and history semantics; behavior when a retry races with completion, cancellation or worker reassignment | Prevents unsafe partial retries, duplicate effects and loss of successful work |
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
| O-23 | Database migration deployment contract | Specify the selected migration framework/tooling, dedicated one-off deployment step/container integration, migration locking/serialization, tested API/Jobs/database-schema compatibility matrix, staged expand-and-contract release sequencing, data-migration or dual-read/write strategy where needed, pre-deployment validation, durable migration execution status and per-step checkpoints, resumability/idempotency and pre/postcondition rules, actual-schema inspection before retry, migration outcome/logging, explicit designated-owner approval workflow for destructive/data-loss-risk migrations, impact-assessment and validated backup/recovery evidence, approval audit record tied to the exact migration version/checksum, and safe rollback versus forward-fix procedure. Define recovery handling for transactional and non-transactional operations, including lock retention/reconciliation and post-recovery schema validation. Define when a coordinated deployment/maintenance window is required because a safe mixed-version combination is unavailable. Define configurable expected-duration thresholds/time limits by migration type, progress visibility and safe checkpointing for long-running operations, alerting when expected duration is exceeded, and safe interruption/recovery behavior (never blindly terminate on timeout). Define authorized manual cancellation requests and cooperative safe-stop semantics, including transactional rollback where supported, checkpoint-boundary stopping for non-transactional work, durable cancellation outcome/diagnostics, lock retention and reconciliation before dependent deployment or retry. Define authorized migration-initiation and cancellation roles, deployment/DB credential enforcement preventing regular users and API/Jobs runtime processes from executing migrations, and audit fields for actor, timestamp, migration version/checksum, action and outcome. Define dry-run/preflight capability by migration operation type, non-mutating guarantees, affected-object/prerequisite/compatibility/data-loss/operational-impact reporting, limitations where meaningful dry runs are unsupported, and the additional evidence required for destructive/high-risk migrations. Define complete immutable-per-attempt migration history for successful, failed and cancelled attempts, including links between retries, initiator/approver, timestamps/duration, dry-run result, status, checkpoints, diagnostics, cancellation/recovery actions and final validation; specify audit access controls, retention and archival, and enforce immutable historical migration records (including against super-admin edits/deletes through normal interfaces), with corrections appended as linked audit entries and any exceptional infrastructure-level archival/retention operations themselves controlled and auditable. Define role-based migration-history access for technical owners, authorized deployment operators, developers and regular users, including read-only developer scope and audit logging for access to sensitive diagnostics. Define authorized CSV/JSON migration-history exports for technical owners and deployment operators, export fields and schema, exclusion of secrets/credentials/sensitive connection details, exporter identity/timestamp audit, and export access enforcement. Define authorized search/filter query contracts for migration identifier/version, status, date/time range, initiating operator, checksum and recovery/retry status; indexing and pagination; and consistent permissions for UI queries and filtered exports. Define the chronological migration-attempt timeline event schema, timestamp/order guarantees, lifecycle event coverage, links to immutable attempt/recovery records, and UI presentation. Define detailed migration notification recipient/routing rules for authorized technical owners and deployment operators; channel-specific formatting; delivery retries, deduplication and escalation; audit records; and safe message content for start, approval-required, failure, duration-threshold, cancellation, recovery-required and success events. Specify email delivery expectations and the extension contract for future integrations such as Slack or Microsoft Teams. In-app and email channels and the three severity levels are confirmed. Define the acknowledgement API/UI workflow, authorized acknowledgement roles, repeated acknowledgement behavior, notification state model, and audit/event retention. Critical acknowledgement is required; Warning acknowledgement is optional; Information acknowledgement is not required. Acknowledgement records identity and timestamp and does not resolve the underlying migration issue. Define configurable acknowledgement intervals, reminder frequency/limits, escalation stages and recipient groups, handling of unavailable/failed delivery channels, stopping/superseding conditions, and audit fields for reminder/escalation attempts and delivery outcomes. Define role mapping and authorization checks for acknowledgement by any designated technical owner or authorized deployment operator, notification visibility across the operator group, concurrency/idempotency for simultaneous acknowledgements, and the audit representation of the actual acknowledging actor. Define atomic first-success-wins behavior: the first successful acknowledgement is the primary state transition; concurrent later attempts return the already-acknowledged state with the primary actor and timestamp, cannot create duplicate/conflicting transitions, and may be retained as audit attempts. Acknowledgement stops reminders/escalation but does not confer migration-operation permissions or resolve the migration issue. Critical notifications remain subject to reminder/escalation until acknowledged or superseded by an explicitly recorded lifecycle outcome; acknowledgement/escalation does not resolve the migration issue. Define explicit authorized resolution/closure by a designated AMI technical owner or deployment operator, separate from acknowledgement; require a reason and/or recovery-action reference, and where applicable successful migration recovery/retry plus post-recovery validation before closure. Preserve append-only notification, acknowledgement and resolution history with actor, timestamps and evidence; define resolution states, evidence requirements by failure type, authorization mapping and API/UI contract. Define recurrence handling after notification closure: a distinct new failure occurrence creates a new Critical notification linked to the prior related notification(s), without reopening or mutating closed history; the new notification starts an independent acknowledgement/reminder/escalation lifecycle. Specify occurrence identity and deduplication boundaries, notification lineage/link semantics, recurrence grouping and audit representation. Define grouping of related migration notifications under a common incident/problem reference while preserving each occurrence as a separate independently acknowledged, escalated and resolved record; specify grouping keys, membership rules, aggregate group-status calculation and priority rules (outstanding Critical notifications take precedence over resolved members; unacknowledged Critical notifications receive highest attention), group-level API/UI representation and ensure resolving one notification never changes other group members. Define that groups are organizational/visibility constructs only: no group-level acknowledgement, resolution or closure action is permitted; each notification must be acted on independently, and no member action may change another member's state. | API-owned migrations and the dedicated deployment-step approach are confirmed; operational details remain to be specified |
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

| O-24 | API rate limits, quotas and capacity protection | Define endpoint/operation categories and per-category thresholds/time windows; user/account quota dimensions; system-wide capacity/admission controls; concurrency limits for expensive scans, backfills and other resource-intensive work; fairness across users; service-identity policies; structured rate-limit/capacity responses and retry guidance; behavior when capacity tightens; ensure accepted durable async operations are not silently dropped or misrepresented | Protects shared API/provider/Jobs resources and prevents one user from monopolizing capacity |

| O-25 | API outage resilience and API–Jobs reconciliation | Define API outage detection/thresholds; which accepted workflow stages may safely continue; durable instruction and checkpoint requirements; authorization snapshot validity/expiry and cancellation propagation while API is unavailable; rules for admitting additional work during outages; pause conditions; reconnect/reconciliation protocol and source-of-truth conflict handling; idempotent task recovery and user-visible degraded/recovery states | Allows resilient processing without allowing Jobs to bypass API-owned authorization and workflow control |

| O-26 | Jobs resilience and recovery during database outages | Define database-health detection and failure thresholds; safe-stop boundaries for each processing stage; transaction/batch commit semantics; checkpoint durability and consistency validation; treatment of in-memory/uncommitted work; idempotent retry/recompute scope; recovery status transitions and operator intervention when durable state is inconsistent; readiness checks before resuming | Prevents false completion, data corruption and duplicate effects when PostgreSQL becomes unavailable |

| O-27 | Redis/Celery outage recovery and task reconciliation | Define broker-health detection and recovery thresholds; task publication/delivery/late-ack semantics; durable task identity and deduplication keys; pending/delivered/acknowledged/unfinished state reconciliation against database records; republish eligibility and task expiry; idempotent consumer behavior and stale-worker fencing; handling ambiguous outcomes and broker/database disagreement; dead-letter/replay and operator recovery controls | Keeps Redis/Celery as replaceable transport while preserving database authority and preventing lost or duplicated work |

| O-28 | Granular Jobs task crash recovery | Define independently recoverable work-unit granularity (e.g. instrument and date/time range); durable per-unit completion/commit verification; checkpoint-to-unit mapping; retry/recompute eligibility for uncertain or uncommitted units; stable unit identities and idempotent writes; worker lease/heartbeat and fencing semantics; partial-batch/run status and recovery summary contract | Avoids restarting completed work while preventing duplicate writes and stale-worker corruption after a worker crash |


| O-29 | Exclusive Jobs task ownership, leases and fencing | Define task/work-unit ownership identity; lease duration and renewal/heartbeat policy; expiry and takeover rules; fencing-token generation, propagation and enforcement at every write boundary; behavior for paused/network-partitioned workers; coordination with retries, checkpoints and idempotency; contention handling, observability and operator recovery | Prevents duplicate concurrent execution and stale workers from corrupting results after redelivery, timeout or takeover |



| O-30 | Jobs scheduling priorities, fairness and resource-aware admission | Define task priority classes and precedence (including urgent recovery); interactive versus background service objectives; per-user/account fairness and anti-monopolization; starvation prevention/aging; CPU, memory, database, provider and worker capacity signals; resource estimation and admission thresholds; concurrency/reserved-capacity policies; preemption or safe-yield rules; maintenance windows; user-requested priority-change eligibility, permitted limits and scheduler accept/defer/reject rules; administrator priority overrides and audit; record requested versus effective priority and decision outcomes; measurable scheduling/service objectives | Balances responsive user operations, reliable recovery and large background workloads without starving tasks or exhausting shared capacity |


| O-31 | Jobs queue visibility, status and wait-time estimates | Define user-visible task states and status detail; ownership-scoped queue queries and pagination; fields safe to expose; priority-category visibility; ETA calculation inputs, confidence/uncertainty and omission rules; administrator roles and system-wide queue/capacity metrics; cross-user privacy and sensitive payload redaction; separate permissions for queue viewing versus task control; audit and API/UI contract | Provides transparent task progress while preserving tenant/user privacy and operational security |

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

### O-32 — User task cancellation contract

- Define the durable lifecycle/status vocabulary for cancellation requested, cancellation in progress, cancelled, and cases where cancellation cannot safely complete.
- Specify safe cancellation checkpoints/boundaries by task type and how Jobs reports the final outcome to API.
- Define administrator override roles, permitted actions and audit requirements.
- Ensure cancellation preserves completed committed work, records partial outcomes and does not bypass task ownership, leases/fencing, idempotency or workflow authorization.
- Define behavior when cancellation races with task completion, worker reassignment, API/DB/broker outages, or a retry/recovery action.



### O-34 — Jobs-to-API service authentication

- Enforce mutual TLS (mTLS) for all API–Jobs service traffic, including internal Docker-network communication; both peers must validate certificate identity and encrypt traffic.
- Define certificate authority/trust distribution, service identity naming and validation, issuance/bootstrap, expiry, automated rotation, revocation and emergency compromise handling.
- Ensure local Windows/Docker development can bootstrap and trust development certificates safely while production uses managed, securely provisioned identities/certificates.
- Define certificate failure behavior (expired, unknown, revoked or mismatched identity), renewal overlap and safe rollout procedures; fail closed rather than silently falling back to plaintext or unauthenticated transport.
- On an expired, revoked, untrusted or identity-mismatched certificate, reject the connection and fail closed; do not process the affected request.
- Log certificate validation failures with service identity, failure category, timestamp and correlation context without exposing private key material; alert the technical team through the configured operational channel.
- Define a controlled, authorized and auditable certificate renewal/recovery workflow, including safe rollout and verification before traffic resumes.
- Never automatically downgrade to plaintext HTTP, skip peer validation or accept an unknown certificate as a recovery shortcut.

- Define the service credential/token issuance and validation mechanism for Jobs calling API; credentials must be short-lived and cryptographically verifiable.
- Assign API and Jobs distinct service identities and separate mTLS certificates; never share a certificate, private key or service identity between them.
- Define an operation-level permission/scope matrix for each service identity, granting only the minimum required actions and rejecting all other calls by default.
- Enforce authentication and authorization on every API request; do not treat a trusted mTLS connection as blanket permission for all endpoints or resources.
- Define operation-level and resource-level authorization checks, default-deny behavior, and explicit prohibitions for Jobs (including user-credential access and administrative operations unless separately approved and narrowly scoped).
- Define audit requirements for sensitive/privileged service actions and denied attempts, including service identity, operation, target/resource, outcome, timestamp and correlation context; protect audit records from unauthorized alteration.
- Specify authorization policy evaluation, policy-change governance, test coverage and behavior when the authorization service/policy is unavailable (fail closed for protected operations).
- Ensure compromise, revocation or replacement of one service identity does not implicitly grant or invalidate the other identity except where an explicitly documented shared trust-root response is required.
- Define service identity naming, provisioning, ownership, audit and periodic access review; document how service-specific permissions are tested.
- Define least-privilege scopes/permissions for each Jobs-to-API operation; reject unauthorized or out-of-scope calls.
- Specify automated credential rotation, expiry, revocation and emergency compromise response without embedding long-lived secrets in images or source control.
- Define secure local Windows/Docker development bootstrap and production/cloud identity integration without weakening the production security baseline.
- Define service-network exposure, TLS requirements, secret storage/injection, audit fields and failure behavior when credentials expire, rotate or are revoked.

- Define the authorization policy model/format and the central source of truth; policies must be version-controlled and attributable to an owner.
- Define authorized policy editors, required review/approval levels, separation of duties where appropriate, validation/testing gates and emergency-change controls.
- Define policy version history and immutable audit records for creation, review, approval, activation, modification, rollback and retirement, including actor, timestamp, rationale and affected scope.
- Define safe policy distribution/activation across API instances, propagation guarantees, consistency expectations, cache/refresh and maximum stale-policy behavior.
- Define rollback to a previously approved policy version and safe handling of partially completed or failed rollouts.
- Define policy availability and evaluation failure behavior; protected operations must fail closed, with operational diagnostics/alerts and a controlled recovery path.
- Ensure centrally managed policy changes cannot override code-enforced security invariants, including distinct service identities, certificate validation, default-deny and protected credential/administrative boundaries.
- Define emergency policy changes, expiry/review of emergency grants, periodic access reviews and automated tests for privilege escalation/regression.

### O-35 — Security audit integrity, archival and retention

- Design independent periodic audit-integrity verification; do not rely only on the audit-storage system's self-checks. Define verification frequency, checkpoint cadence and coverage for modification, deletion, insertion, truncation, sequence/chain breaks and archive transitions.
- Protect cryptographic integrity checkpoints (for example, signed chain roots/manifests) and verification evidence outside the audit-storage trust boundary, with independently controlled signing keys, access permissions, backup and rotation/recovery procedures. Define key custody and compromise response.
- Persist verification outcomes as separately protected evidence, including scope, checkpoint/reference, verifier identity/version, time, result and detected gaps; alert on failures and retain evidence for investigation without exposing secrets.
- Test tampering and failure scenarios, including audit-store compromise, checkpoint alteration/deletion, missing segments, archive/restore and verifier unavailability; demonstrate that independent verification detects discrepancies.
- Define the integrity-failure incident workflow and Critical alert criteria, including detection of failed, incomplete or inconclusive verification.
- Specify evidence-preservation requirements for failed checks: independently protect verifier output, affected time/range, checkpoint references, detected gaps, verifier/build identity and relevant integrity metadata; prevent evidence from being overwritten during investigation.
- Define containment/isolation controls for affected audit records and how further alteration is prevented without destroying forensic evidence.
- Create an operation-dependency matrix identifying which privileged/security-critical operations must fail closed when audit integrity is untrusted, and which demonstrably unaffected operations may continue under controlled safeguards. Define behavior when impact cannot yet be bounded.
- Define authorized investigation, remediation/reconstruction options, approval and separation-of-duties requirements, and the criteria for restoring trust. Require successful independent re-verification and documented sign-off before normal operation resumes for affected dependencies.
- Test compromised audit storage, checkpoint/signing-key compromise, partial or inconclusive verification, false positives, unavailable verifier/evidence store, containment failures, and continuity of unaffected services; verify alerts, evidence preservation, fail-safe behavior and recovery gates.

- Define the clock-synchronization standard and operational monitoring for API, Jobs, audit storage and other event-producing components; store audit timestamps in UTC and specify timestamp precision and handling of clock drift, unsynchronized clocks and time corrections.
- Define correlation/trace identifiers and per-source sequence or causal-order metadata for reconstructing related events across services and asynchronous delivery. Specify ordering guarantees and limitations; timestamps alone must not be treated as definitive cross-service ordering evidence.
- Test clock skew, delayed/reordered delivery, duplicate events, service restarts and clock corrections to ensure investigators can reconstruct event relationships and identify uncertainty.
- Define a severity taxonomy for audit events (for example, critical security, important administrative/policy and routine operational) and map event types to severity, retention and alerting requirements.
- Specify delivery guarantees by severity: critical security events require immediate durable recording and prompt alerting; important administrative/policy events require reliable durable recording; routine operational events may use asynchronous delivery and safe buffering. Do not silently discard any category.
- Define which events require synchronous durable acknowledgement before a privileged operation may be treated as successful, and which may be durably staged for asynchronous delivery; align this with the risk-based outage/fail-safe rules.
- Define alert destinations, thresholds, deduplication, escalation and response expectations for critical security events, without allowing alert delivery failure to erase or downgrade the underlying audit record.
- Define ordering/sequence guarantees and acceptable delivery latency by severity, plus tests proving that load shedding or backpressure never silently drops security or administrative audit events.

- Define risk-based behavior when the dedicated audit destination is unavailable: classify operations into those that must fail closed (especially security-critical and privileged actions) and ordinary operations that may continue only with durable audit buffering/staging.
- Define bounded buffer/staging capacity, backpressure and exhaustion behavior; alerting thresholds; and the exact point at which operations must be blocked rather than risk losing audit evidence.
- Define reliable replay after recovery, including ordering/sequence handling, deduplication, gap detection/reconciliation and verification that all buffered events reached durable audit storage. Never silently discard events.
- Define which audit events must be synchronously confirmed before an operation is considered successful, and which may be durably staged for asynchronous delivery; document the risk-based rationale and test failure scenarios.

- Define the audit event schema and coverage for authentication/authorization decisions, privileged operations, policy changes, administrative/recovery actions, denied attempts, audit access and exports.
- Define a versioned, risk-based mandatory event catalogue and map each event to owner, actor type, target/resource, required fields, severity, delivery guarantee, retention category and alerting requirements. Cover authentication outcomes and session/token lifecycle; authorization denials and role/privilege changes; broker credential lifecycle actions without credential values; administrative and security-policy/configuration changes; sensitive data access and exports, deletion and retention/disposition; privileged recovery and migration operations; service identity/certificate lifecycle; audit searches, reads and exports; and integrity failures or suspected tampering.
- Distinguish security audit events from routine operational telemetry. Specify which low-risk reads and high-volume routine events do not require individual security audit records, while ensuring security-relevant access and all privileged/sensitive actions remain covered; define sampling only for non-security telemetry, never as a substitute for mandatory audit events.
- Define event coverage tests, including negative tests proving that each mandatory action emits an event and that unapproved low-risk activity does not create unbounded audit volume; detect missing event coverage when new privileged endpoints or workflows are introduced.
- Define an explicit allowlist/schema for audit fields and a denylist of prohibited sensitive values; passwords, API keys, access/refresh tokens, private keys and authentication secrets must never be persisted in audit records.
- Avoid full request/response bodies and raw payloads by default. Where an exceptional diagnostic need is approved, define the minimum fields, purpose, owner, expiry and reliable pre-persistence redaction; never use a post-storage cleanup process as the primary safeguard.
- Define field-level redaction/tokenization rules for personal, financial, credential and other sensitive data, including nested objects, headers, query parameters, exception messages and third-party provider responses.
- Record structured investigative context (actor/service identity, action, target/resource, outcome, timestamp, correlation ID and relevant non-sensitive metadata); for permission/policy changes preserve the changed scope and values only where safe, otherwise record a safe summary or protected reference.
- Apply the same redaction and least-privilege controls to audit search results, exports, archives, backups and diagnostic copies; ensure search/export permissions cannot reveal fields hidden in the primary interface.
- Add automated tests with synthetic secrets and representative payloads to verify that prohibited values cannot enter audit storage through success, failure, exception, retry or debugging paths; alert on suspected secret leakage and define safe incident response.
- Define any exception approval process and prohibit exceptions for passwords, private keys, authentication tokens and equivalent secrets.

- Ensure audit events are append-only; application/service roles and routine administrators must not have silent update/delete capabilities.
- Define tamper-evidence and integrity verification (for example, cryptographic chaining, signed checkpoints or equivalent), including verification frequency, alerting and incident response when integrity checks fail.
- Protect integrity keys/checkpoints and audit storage separately from ordinary application/database administration; define least-privilege access and separation of duties.
- Define secure archival and independent backup/replication, retrieval and verification of archived records, and continuity during service/storage outages.
- Define retention periods by audit category, legal/compliance constraints and authorized disposition/deletion procedures. Append-only during the retention period must not be interpreted as indefinite retention.
- Define actual retention durations for each audit category (including critical security, important administrative/policy and routine operational records) based on applicable legal/regulatory obligations, investigation needs and operational risk; document the rationale and owner for each duration.
- Define legal/security hold creation, authorization, scope, reason, accountable owner, review cadence, release and expiry. Holds must be time-bounded or periodically reviewed and must not become indefinite by default; record all hold lifecycle actions as protected audit events.
- Define secure, verifiable disposition after retention expiry and release of any hold, covering primary audit storage, archives, replicas and backups. Document backup lifecycle limitations and ensure expired data ages out under a controlled schedule.
- Preserve an immutable/protected record of disposition metadata (what category/scope was disposed, when, under whose authority and verification outcome) without retaining the disposed event content indefinitely; define verification evidence and failure handling.
- Ensure retention-category mapping is consistent with the versioned event catalogue and that changes to retention policy are approved, versioned and audited.
- Record and authorize audit searches, reads, exports and any approved disposition; protect those meta-audit records as well.
- Define monitoring, alerts and investigation procedures for suspected tampering, missing events, integrity-check failures or unauthorized access.
- Select a practical, lightweight first-release audit-storage destination that is operationally separate from the main application PostgreSQL database; document the trust boundary and ensure application-database corruption or excessive database privileges do not automatically compromise the audit trail.
- Define independent authentication, authorization, administration and credential/key management for the audit destination, with separation of duties from main application database administration.
- Define reliable audit-event delivery from API/Jobs to the destination (including buffering/outbox where appropriate, retries, deduplication, ordering/sequence guarantees and detection of missing events); audit delivery failure must not silently discard security events.
- Define behavior during audit-storage/network outages, including bounded local buffering or durable staging, capacity limits, alerting, recovery/replay and fail-safe handling for security-critical operations when audit evidence cannot be durably recorded.
- Define independent backup, disaster recovery, restore testing and verification for the audit destination and integrity evidence.
- Test that ordinary application/service identities and routine administrators cannot silently alter or erase audit history.
- Define the authorized audit-search interface and role matrix; specify filters for actor/service identity, action/event type, target/resource, outcome, severity, time range and correlation ID.
- Define pagination, maximum time ranges, query rate/resource limits, indexing and behavior when requested records have moved to archival storage.
- Define field-level masking/redaction for sensitive values, role-based visibility and separation of audit-search permissions from audit administration or disposition permissions.
- Record searches, individual record reads and exports as audit events, including actor/service identity, query scope/filters, time, result volume and outcome; protect these meta-audit events to the same integrity standard.
- Prevent search interfaces from modifying/deleting records or enabling uncontrolled bulk extraction; define export thresholds, approvals and alerting for unusual or high-volume access.


- Define an attribution model for human/system initiators and executing services, including explicit on-behalf-of/delegation relationships, actor types, and the distinction between requester and executor.
- Specify the minimum authorization/delegation evidence to record (for example, applicable permission or policy reference, granted scope and decision context) without copying sensitive policy contents or recording credentials/secrets.
- Define how attribution is propagated and preserved across API-to-Jobs hand-offs, asynchronous events, retries, worker reassignment and multi-service workflows; retain correlation/trace linkage and avoid losing or falsely changing the original initiator.
- Add tests for direct user actions, system-initiated actions, delegated service execution, denied delegation, retries and asynchronous processing to verify complete, unambiguous attribution without secret leakage.
- Define the audit-event fields and provenance rules for responsible service identity, exact software/build or artifact version, and materially relevant configuration/authorization-policy version identifiers. Specify stable immutable identifiers and, where useful, cryptographic hashes/references; do not copy full configuration or policy contents into audit records.
- Define how build/artifact and policy/configuration versions are sourced and correlated to the deployed/effective versions at event time, including rolling deployments, mixed-version services, policy propagation delays and missing/unknown identifiers.
- Ensure provenance metadata cannot contain secrets or confidential configuration values; add schema validation and automated leakage tests for event creation, search, export, archive and diagnostics.
- Test that recorded identifiers resolve to the correct deployed artifacts and effective policy/configuration versions for historical investigations, including deployment and policy-rollout boundaries.
- Define trusted identity provenance for audit attribution: derive human identity only from authenticated principal/session context and service identity only from validated service credentials; caller-supplied user/actor IDs are never proof of identity.
- Specify the integrity-protected propagation format and validation rules for identity/delegation context across API-to-Jobs calls, queues, asynchronous events, retries and worker reassignment. Preserve the original initiator separately from each executing service; prevent spoofing, substitution, privilege escalation and confused-deputy behavior.
- Define fail-closed handling for missing, expired, invalid, mismatched or unverifiable identity context on protected operations, including safe rejection/quarantine, security audit events and operational alerts; do not silently fall back to caller-provided identity.
- Add negative and integration tests for forged request identity fields, altered propagation metadata, replay, invalid service credentials, delegated actions, asynchronous hand-offs and retries; verify the final audit attribution chain remains correct and contains no credentials/secrets.


### O-33 — User task pause and resume contract

- Define which task types support pause/resume and the safe checkpoint boundaries for each; tasks that cannot safely pause must return a clear unsupported/not-safe outcome.
- Define authorization for users pausing/resuming their own tasks and any separately controlled administrator intervention.
- Specify durable lifecycle states and transitions for pause requested, pausing, paused, resume requested, queued/rescheduling, running, and terminal outcomes.
- Define behavior when pause/resume races with completion, cancellation, retry, worker reassignment, lease expiry or another control request.
- Specify how verified checkpoints, committed work, progress, attempt history and idempotency are preserved; ensure a resumed task processes only eligible unfinished work.
- Define scheduler admission behavior on resume, including priority/fairness, quotas, concurrency and resource capacity; do not promise immediate resumption.
- Define behavior during API, database or Redis/Celery outages and the audit fields for requests, decisions, actors and outcomes.
- Define user resume requests for system-paused tasks, including authorization, request outcomes (accepted, deferred, rejected), explanatory reasons and status visibility. Users cannot force execution.
- Define user-visible pause explanations: reason/category, initiator type and identity where appropriate, timestamp, and the condition/action required before resumption. Distinguish user-requested pauses from system-imposed capacity/safety pauses.
- Define notifications for material pause/resume transitions: task paused, resume request accepted/deferred/rejected, and actual execution resumed. Specify configurable preferences, sensible defaults, supported channels, deduplication/rate-limiting, delivery/retry behavior and audit/status-history linkage.
- Define supported automatic resume conditions, including user-defined conditions (for example, sufficient capacity becoming available) and scheduler-managed automatic resumption. Specify condition evaluation, precedence, eligibility, how users enable/disable conditions, what happens when conditions are met but admission is unavailable, and how actual resumption is communicated.
- Ensure automatic resumption remains subject to authorization, safe-checkpoint validation, scheduler admission, priority/fairness, quotas, concurrency and resource policies; it must not force execution or bypass controls.
- Define the sensible default expiry and permitted configurable expiry range/time units. Every automatic resume condition must expire; indefinite conditions are prohibited. Specify expiry-time semantics, behavior if a condition is met near/after expiry, disabling the condition on expiry while leaving the task paused (not cancelled/deleted), and user notification/audit history.
- Define renewal behavior for expired automatic resume conditions, including user authorization, whether the condition may be edited before renewal, how a renewed expiry is calculated, and how each condition/renewal is preserved as a separate auditable record.
