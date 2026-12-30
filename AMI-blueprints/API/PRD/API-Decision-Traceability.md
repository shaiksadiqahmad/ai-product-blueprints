# API Decision Traceability

**Version:** 0.1.0  
**Status:** Consolidation baseline  
**Source of decision history:** `Market-Intelligence-API-Grill-Decisions-and-Handoff-UPDATED-30.md` (Q1–Q105), subsequent explicit confirmations and the architecture gap report v1.6.

This matrix maps confirmed decisions to the canonical API PRD. It is a concise index, not a replacement for the original Q-by-Q decision log.

## Confirmed architecture decisions

| Decision | Confirmed outcome | API PRD section |
|---|---|---|
| C-01 | API is the only component directly connected to market-data providers; Jobs uses API boundary | 3, 4 |
| C-02A | API persists original, unmodified provider responses in raw storage | 4 |
| C-03A | Jobs writes only designated Jobs-owned tables under restricted DB role; API retains migration authority | 5 |
| C-04A | Redis + Celery initial durable task transport; DB is authoritative for workflow state; at-least-once/idempotent | 7 |
| C-05A | Jobs reads persisted raw data directly from DB using read-only permission and bounded retrieval | 4, 5 |
| C-06A | Technical-analysis-first first release; news, analyst research, global events and saved real-time alerts deferred; basic historical analysis/backtesting included | 2 |
| C-07C | Durable asynchronous provider operation, raw batch persistence, stable operation/raw IDs, bounded Jobs retrieval; streaming deferred | 4 |

## Earlier confirmed API decisions

| Decision area | Confirmed requirement | API PRD section |
|---|---|---|
| Shared historical data | Central provider-independent historical store shared across accounts; market-wide scans independent of broker account | 2, 5 |
| Provider scope | Upstox first; future provider support without first-release failover commitment | 2, 4 |
| Processing control | Manual trigger; resume from verified checkpoint for user-requested processing; date-range backfill | 6 |
| Concurrency | One processing run at a time initially; enforce system-wide | 6 |
| Run history | Preserve each attempt truthfully and expose aggregate processing-cycle recovery state | 6 |
| Checkpoints | Stage + instrument + date/time-range granularity | 6 |
| Restart recovery | Detect interruption; preserve committed work; ask user resume/discard; no silent auto-resume | 6 |
| Discard | Graceful cancellation; abandon outstanding work without rolling back successful committed work | 6 |
| Progress delivery | REST durable source of truth; WebSocket/SSE notification only; disconnect never stops work | 10 |
| Observability | Structured logs, traces and metrics following OpenTelemetry-style direction; redact secrets | 10, 12 |
| Candle correction/data lineage | Immutable raw observations; canonical corrections with history and downstream recalculation lineage | 4, 8, 9 |
| Scanner | Natural-language and traditional filters; bounded existing-result queries sync; heavy scans via Jobs | 8 |
| Definition governance | Versioned definitions, dependency graph, permission scopes, approval lifecycle and deterministic execution | 9 |
| Scan reproducibility | Immutable snapshots, pinned data/definition/engine versions, explainable detections | 9 |
| Exports/files | Central export/report management and file lifecycle; governed deletion with preview/approval/audit | 11 |
| Capability maturity | Registry distinguishes lifecycle/maturity from runtime availability | 9, 11 |

## Explicit deferrals and scope controls

| Item | Status | Treatment |
|---|---|---|
| Live tick ingestion/distribution and live candle processing (Q90) | Deferred/backlog | Not a first-release dependency or acceptance criterion |
| Real-time alert evaluation/delivery (Q91) | Deferred/backlog | Not a first-release dependency or acceptance criterion |
| News, analyst research, global-event intelligence | Deferred from technical-analysis-first release | Retain as future platform capabilities |
| Advanced backtesting/simulation/portfolio/execution modelling | Deferred pending separate scope | Basic historical pattern analysis/backtesting remains in first release |
| Detailed backup/DR RPO/RTO (Q40) | Deferred/backlog | Basic safe backup planning still required before valuable data is at risk |
| Streaming large provider-data delivery | Deferred | Bounded raw-data retrieval remains first-release model |
| Multi-provider automatic failover | Later phase/open | Provider-neutral architecture and provenance now; policy later |
| Q95 | Skipped | Do not mark as newly confirmed |

## Traceability governance

- Keep original question IDs and answers intact in the handoff log.
- When a requirement changes, add the new decision and its source; do not silently rewrite history.
- A deferred item is not an unresolved decision unless its future behavior blocks first-release design.
- Proposals in gap reports are not user-confirmed unless explicitly accepted.
- Review this matrix whenever API PRD, Contracts, Jobs PRD or parent platform scope changes.


## Reconciliation decisions confirmed after Q105

| Difference review | User decision | Treatment |
|---|---|---|
| Original event names and task/event naming scheme | C — Revisit and redesign the complete naming scheme as part of API–Jobs contract consolidation | Confirmed direction; individual names and payload contracts remain open. Preserve legacy names as reference only, not approved contracts. |


## Reconciliation decisions confirmed after Q105

| Difference review | User decision | Treatment |
|---|---|---|
| Difference 4 — Queue/event naming and architecture | C — Redesign the complete task/event naming scheme as part of API–Jobs contract consolidation | Confirmed direction; Redis + Celery transports tasks, DB is authoritative, and commands, events and workflow orchestration remain distinct. Individual names and payload contracts remain open. |
| Difference 5 — Workflow orchestration | C — Hybrid ownership | API owns workflow control plane, authorization, lifecycle/status and permitted cancellation/recovery controls. Jobs owns stage dependency progression, scheduling and execution orchestration within API-authorized policy. |
| Difference 6 — Scanner execution | C — Hybrid | API validates/authorizes scan requests and manages scan-run requests/status/results. Jobs performs computational scanning, indicator evaluation and pattern detection. |
| Difference 7 — Natural-language interpretation | A — API owns interpretation | API invokes the configured LLM, converts natural language into a structured scan definition and validates it. Jobs receives the validated definition and executes the scan. |
| Difference 8 — Ownership of other AI capabilities | C — Hybrid, release-based scope | API owns AI orchestration and LLM integration; Jobs supplies computational analysis and detection data. Pattern explanations may be included in the technical-analysis release; AI research reports and chart screenshot analysis are deferred. |

| Difference 9 — Saved scanners | C — Minimal saved-scanner management, with user-controlled deletion | Save/list/retrieve/update and manually execute validated definitions. Scheduled execution and automatic alerts are deferred. No automatic deletion of active saved scanners. Explicit deletion moves the item to a recycle bin for 45 days; user may restore it or explicitly request permanent deletion sooner. After 45 days it may be permanently deleted. | 8.2, 13 |

| Difference 10 — Watchlists | Combined basic management and enhanced organization: create/rename/delete; multiple watchlists; add/remove stocks; custom saved stock order; default percentage-change sort descending (biggest gainers first); sortable columns. Column sorting must not overwrite the saved custom order. | 8.3, 13 |

| Difference 11 — Alerts | B — Include user-managed alert definitions: create, list/view, edit and delete. Automatic evaluation and notification delivery are deferred; definitions are configuration only and are not automatically active. | 2, 8.4, 13 |

| Difference 12 — Backtesting | B — Include historical pattern analysis plus hypothetical entry/exit testing. Users can define entry, stop-loss and target conditions and inspect historical outcomes. No real trade execution; full portfolio simulation and detailed execution-cost modelling are deferred. | 2, 8.5, 13 |
| Difference 13 — Backtesting stock selection | Both — Support direct selection of any stock or selected group, and backtesting all or selected stocks from AMI pattern-scan results. A prior scan is not required. | 8.5, 13 |
| Difference 14 — Inherited scan settings for backtesting | A — Prepopulate a scan-originated backtest with relevant scan settings (including pattern definition and timeframe), but allow the user to review and change them before execution. | 8.5, 13 |
| Difference 15 — Stock selection after editing inherited settings | C — Keep the original selected stocks when the user changes pattern/timeframe or other inherited criteria. Do not automatically rescan or replace stocks; offer an explicit fresh-scan action that can refresh the selection. | 8.5, 13 |
| Difference 16 — Multiple patterns in a backtest | Support multiple independently evaluated patterns in one backtest run, with separate results per pattern. Combined pattern/indicator logic using AND/OR operators is a separate advanced capability and is not implied by basic multi-pattern support. | 8.5, 13 |

| Difference 18 — Market-data candle response semantics | C — Complete and transparent response | Return OHLCV and timeframe, source, ingestion timestamp, quality status and freshness; explicitly identify missing/unavailable ranges and return `data_unavailable` when requested data does not exist. Never fabricate or silently interpolate candles; frontend must distinguish genuine data from gaps. Exact response schema and enum details remain open under O-21. | 8.6, 13 |
| Difference 19 — Missing chart-data retrieval | C — User-controlled backfill | Chart reads return available candles and missing ranges without triggering provider fetching. The frontend offers an explicit fetch action; only after user initiation may API create a durable provider operation, return its operation ID and expose progress so the chart can refresh when data is available. | 8.7, 13 |
| Difference 17 — Backtest result presentation | C — Provide overall summary, detailed stock-wise results, and visual analysis | Confirmed first-release output: overall success rate, total occurrences and outcome statistics; individual results for each selected stock and pattern; charts highlighting historical pattern occurrences and hypothetical entry, stop-loss, target and exit points. Exact metric definitions and chart/API schemas remain open under O-11. | 8.5, 13 |

| Difference 20 — Overlapping historical-data backfill | B — Fetch only missing ranges | Compare the requested interval with stored usable data and fetch only missing ranges. Do not re-fetch existing candles as part of gap backfill; if nothing is missing, issue no provider request. Preserve existing data. | 8.8, 4.2 |

| Difference 21 — Candle usability for backfill gap detection | B — Only quality-usable candles count as present | Treat absent or quality-failing candles as gaps eligible for backfill; database presence alone does not establish completeness. Preserve provenance and do not silently overwrite existing records. Exact quality rules remain open. | 8.9, O-22 |
| Difference 22 — Concurrent/overlapping backfill requests | D — Coalesce overlapping work while preserving separate operation identities | Detect requests that need the same missing historical data and coalesce underlying provider work where possible to avoid duplicate calls. Preserve a separate durable operation identity and user-visible status/outcome for each request; shared work must be idempotent and its completion/failure reflected consistently for dependent requests. Exact coalescing mechanics remain open under O-22. | 8.8, 4.2, O-22 |
| Difference 23 — Database migration execution | Confirmed — Dedicated one-off migration deployment step/container | API owns versioned migration scripts and authority. A serialized deployment step applies migrations once before compatible API/Jobs versions start; neither service applies migrations independently at startup. Failed required migrations block dependent application deployment. Exact tooling, orchestration and release procedure remain open under O-23. | 5.1, O-23 |
| Difference 24 — Database schema compatibility | Confirmed — Backward-compatible staged deployment using expand-and-contract | Permit temporary API/Jobs/schema version differences only within an explicitly tested compatibility matrix. Expand schema compatibly first; deploy compatible API/Jobs versions; migrate usage; remove obsolete structures only in a later separately approved contract migration. If a safe mixed-version combination is not possible, use a coordinated deployment/maintenance window. Exact matrix, sequencing and data-migration mechanics remain under O-23. | 5.2, O-23 |
| Difference 25 — Migration failure handling and recovery | Confirmed — Stop dependent deployment, retain durable execution/checkpoint status, and resume only when safe | On failure, block dependent API/Jobs versions; preserve diagnostics and durable per-migration/per-step status. Resume from a verified checkpoint only when the migration is explicitly resumable and idempotent/precondition-checked; otherwise use an approved corrective or forward-fix procedure. Inspect actual schema/data before retry; never blindly rerun or automatically reverse partial changes. Validate recovered schema and compatibility before proceeding. | 5.3, O-23 |
| Difference 26 — Approval of destructive/high-risk migrations | Confirmed — Explicit owner approval and documented risk controls required | Routine backward-compatible, non-destructive migrations follow normal reviewed release controls. Deleting structures, irreversible data transformations or other material data-loss/compatibility risks require explicit designated AMI owner approval before deployment, supported by impact assessment, validated backup/recovery plan, representative-data testing and documented rollback/forward-fix strategy. Record approval against the exact migration version/checksum and deployment outcome; material migration changes require renewed approval. | 5.4, O-23 |
| Difference 27 — Migration execution time limits | Confirmed — Configurable duration thresholds with safe handling of long-running migrations | Do not apply one arbitrary timeout to every migration. Configure expected-duration thresholds/time limits by migration type; expose progress and safe checkpoints where supported; alert when a migration exceeds its expected duration. Never terminate blindly on timeout: inspect operation state and determine whether interruption is safe, preserving lock/checkpoint/recovery controls until reconciled. Exact thresholds and alert routing remain open under O-23. | 5.3, 5.5, O-23 |
| Difference 28 — Manual migration cancellation | Confirmed — Explicit cancellation request with cooperative, safe-stop handling | Support an authorized manual cancellation request, but do not immediately kill the migration process. The runner determines whether it can stop safely; transactional work rolls back where supported, while non-transactional work stops only at a documented safe checkpoint. Preserve durable state and diagnostics, retain the migration lock, and block dependent API/Jobs deployment until database state is inspected and reconciled. Cancellation does not imply success or automatic retry. | 5.3, 5.6, O-23 |
| Difference 29 — Migration execution permissions | Confirmed — Restricted to authorized deployment operators/designated AMI technical owner | Only an authorized deployment operator or designated AMI technical owner may initiate migrations through the controlled deployment process. Only authorized operators may request cancellation. Regular application users and normal API/Jobs runtime processes cannot independently initiate, execute or cancel migrations. Audit each initiation/cancellation with actor, timestamp, migration version/checksum, action and outcome. Exact role mapping and enforcement mechanism remain open under O-23. | 5.6, 5.7, O-23 |
| Difference 30 — Migration dry-run and preflight validation | Confirmed — Non-mutating preflight checks wherever technically possible | Provide dry-run/preflight validation where supported, reporting affected database objects, unmet prerequisites, API/Jobs compatibility risks, potential data loss and expected operational impact where measurable. Dry runs must not modify production schema or data and must not be treated as a guarantee of successful execution. Destructive/high-risk migrations require particularly thorough impact reporting; disclose when meaningful dry-run validation is not technically possible. Exact checks/report schema remain open under O-23. | 5.4, 5.8, O-23 |
| Difference 31 — Complete migration history | Confirmed — Preserve an auditable record of every migration attempt | Maintain durable history for successful, failed and cancelled attempts; later retries must not erase earlier records. Capture migration version/checksum, initiator/approver, timestamps/duration, dry-run result, status/outcome, checkpoints, errors/diagnostics, cancellation and recovery actions, and final validation/reconciliation. Keep a distinct record per attempt and link retries to the original migration. Exact audit schema, access, retention and archival remain open under O-23. | 5.3, 5.7, 5.8, 5.9, O-23 |
| Difference 32 — Migration history immutability | Confirmed — Historical migration records cannot be silently edited or deleted | No user, including a super-admin, may edit or delete historical migration-attempt records through normal application or administrative interfaces. Corrections/supplemental context must be appended as new audit entries linked to the original; the original remains preserved. Retention and archival follow a defined policy, and exceptional infrastructure-level operations must themselves be controlled and auditable. | 5.9, O-23 |
| Difference 33 — Migration-history access permissions | Confirmed — Role-based access with auditable access to sensitive diagnostics | Designated AMI technical owners and authorized deployment operators may access full migration history, including diagnostics and recovery details. Developers may have read-only access to records relevant to their responsibilities. Regular application users have no access to internal migration history. Access to sensitive diagnostics must itself be logged and auditable. Exact role mapping and access-event details remain open under O-23. | 5.9, O-23 |
| Difference 34 — Migration-history export | Confirmed — Controlled CSV/JSON export for authorized roles | Authorized AMI technical owners and deployment operators may export migration history for audits and incident investigations. Exports must respect role-based access, include migration versions/checksums, timestamps, outcomes and recovery records, exclude secrets/credentials/sensitive connection details, and record exporter identity and timestamp. Exact export schema and detailed permissions remain open under O-23. | 5.9, O-23 |
| Difference 35 — Migration-history search and filtering | Confirmed — Authorized search/filter across migration audit records | Provide role-controlled search and filtering by migration identifier/version, execution status, date/time range, initiating operator, migration checksum and recovery/retry status. Apply the same permissions to UI queries and filtered exports. Exact query contract, indexing and filter semantics remain open under O-23. | 5.9, O-23 |
| Difference 36 — Migration-attempt timeline | Confirmed — Chronological lifecycle timeline for each attempt | Provide a chronological per-attempt timeline covering preflight, required approval, execution start, step/checkpoint completion, warnings/errors, cancellation, recovery/forward-fix actions, final outcome and validation/reconciliation. Preserve timestamped event ordering and append-only history across retries and recovery; link events to immutable attempt records. Exact event schema and UI presentation remain open under O-23. | 5.9, O-23 |
| Difference 37 — Migration notifications | Confirmed — Operational notifications for significant migration events | Notify authorized AMI technical owners and deployment operators when a migration starts, requires approval, fails, exceeds its expected-duration threshold, is cancelled, requires recovery, or completes successfully. Notifications must respect role-based access and avoid exposing secrets or sensitive connection details. Severity is Critical for failure/recovery required, Warning for approval required/duration threshold exceeded/cancellation, and Information for started/successful completion. Delivery channels, routing, retry/escalation and audit details remain open under O-23. | 5.9, O-23 |
| Difference 38 — Migration notification severity | Confirmed — Three operational severity levels | Classify migration failure/recovery required as Critical; approval required, duration threshold exceeded and cancellation as Warning; migration started and successful completion as Information. Apply severity consistently across channels. | 5.9, O-23 |
| Difference 39 — Migration notification channels | Confirmed — Multiple delivery channels | Provide in-app notifications in the AMI technical administration interface and email for important events, especially Critical and Warning. Critical notifications must not depend on an operator having AMI open. Keep the contract extensible for future integrations such as Slack or Microsoft Teams. Exact routing, retry/escalation and audit details remain open under O-23. | 5.9, O-23 |
| Difference 40 — Migration notification acknowledgement | Confirmed — Severity-based acknowledgement | Critical notifications require acknowledgement by an authorized operator; Warning notifications may be acknowledged but do not require it; Information notifications do not require acknowledgement. Record acknowledging identity and timestamp. Acknowledgement confirms receipt only and does not resolve or close the underlying migration issue. | 5.9, O-23 |
| Difference 41 — Escalation of unacknowledged Critical notifications | Confirmed — Configurable reminders and escalation until acknowledgement | If a Critical notification is not acknowledged, send reminders after configurable intervals and escalate to additional designated AMI technical owners/deployment operators according to a configurable policy. Continue until acknowledged or superseded by an explicitly recorded lifecycle outcome. Audit reminder/escalation recipients, timestamps and delivery outcomes. Escalation/acknowledgement does not resolve the underlying migration issue. | 5.9, O-23 |
| Difference 42 — Cross-operator Critical notification acknowledgement | Confirmed — Any authorized operator/technical owner may acknowledge | Any authorized deployment operator or designated AMI technical owner may acknowledge a Critical notification, irrespective of original assignment. Record the actual acknowledging identity/time; one acknowledgement stops reminders/escalation for that notification. Acknowledgement does not grant migration approval, initiation, cancellation or recovery permissions and does not resolve the underlying issue. | 5.9, O-23 |
| Difference 43 — Simultaneous Critical notification acknowledgement | Confirmed — First successful acknowledgement wins | Acknowledgement is concurrency-safe and idempotent. If multiple authorized operators acknowledge the same notification simultaneously, only the first successful acknowledgement changes state and becomes the primary acknowledgement, with operator identity and timestamp recorded. A later attempt receives the already-acknowledged outcome, including who acknowledged and when; it cannot create a conflicting or duplicate state transition. Both attempts may be retained as audit events. | 5.9, O-23 |
