# Agentic Market Intelligence — API Product Requirements Document

**Document:** API PRD  
**Version:** 0.1.0 — consolidation baseline  
**Status:** Draft for owner review; not implementation sign-off  
**Updated:** 2026-12-29  
**Scope:** API service only. Jobs internals remain in the separate Jobs PRD.

## 1. Purpose and authority

This document defines the user-facing and internal API responsibilities, service boundaries, requirements, and acceptance criteria for AMI.

Decision authority:
1. Explicitly confirmed user decisions in the API grilling handoff through Q105, including later confirmed architecture decisions and explicit deferrals.
2. Parent AMI PRD for platform-wide intent where it does not conflict with later confirmed decisions.
3. Existing API PRD for detail where compatible.
4. Shared Contracts documentation for cross-repository payloads and interfaces, subject to the above.

The handoff is preserved as decision history; it is not itself the API specification. Proposals and unresolved items must not be represented as confirmed.

## 2. Product context and first-release scope

AMI initially serves NSE and BSE active ordinary equities, including SME equities. The first provider integration is Upstox. The platform is designed to permit future provider integrations without requiring multi-provider failover in the first release.

The first usable release is **technical-analysis-first**.

Included:
- Historical market-data ingestion and processing through API-owned provider connectivity.
- Separate immutable raw provider observations and normalized/canonical market data.
- Technical indicators and governed, versioned pattern definitions.
- Market-wide scans and traditional filters.
- Historical charts and technical overlays.
- Historical pattern analysis and basic hypothetical strategy backtesting, including user-defined entry, stop-loss and target conditions with historical outcome analysis; no real trade execution. Advanced portfolio/capital-allocation modelling and detailed execution-cost simulation require separate requirements.
- Scan history, explainability and exports.
- User-managed alert definitions (create, view/list, edit and delete); automatic evaluation and notification delivery are deferred.
- Processing control, durable run history, recovery and diagnostics.

Deferred from the first release:
- Live tick processing/distribution and live candle construction.
- Automatic alert evaluation and notification delivery.
- News aggregation/news-driven impact intelligence.
- Analyst research/opinion aggregation.
- Global-event intelligence.
- Advanced portfolio-level backtesting, capital-allocation/position-sizing simulation and detailed execution-cost modelling.

These are deferred capabilities, not cancelled product ambitions. See API-Open-Items.md for boundaries and dependencies.

## 3. API responsibility and service boundaries

### 3.1 Frontend
- Communicates with the platform through the API only.
- Does not connect directly to providers, database, or task broker.
- Uses REST for commands, queries, durable status and history.
- May use WebSocket/SSE for enabled progress notifications; stream disconnects never stop work.

### 3.2 API
The API owns:
- Public HTTP API and authorized progress-notification surface.
- Authentication, authorization, resource permissions and audit boundaries.
- Broker/provider credentials, connection lifecycle and provider-specific adapters.
- The only direct network/SDK integration with Upstox or any future market-data provider.
- Controlled provider-operation requests, quotas, rate limits, validation, correlation and provider error mapping.
- Persistence of original, unmodified provider responses in raw-provider storage.
- Stable provider-operation and raw-data references exposed to Jobs.
- API control-plane operations: processing triggers, run status/history, recovery/retry/cancel controls, bounded scanner queries, exports and capability metadata.
- Reads of existing prepared timeframe datasets and persisted analytical results.
- Database schema/migration authority.

The API must not perform expensive historical calculations inline in ordinary request handlers.

### 3.3 Jobs
Jobs owns processing execution and algorithms, including normalization, candle aggregation, indicators, pattern detection, historical scans/backtests and other compute-heavy workflows.

Jobs:
- Does not include provider SDKs or connect directly to providers.
- Retrieves API-persisted raw provider payloads directly from the shared database using a dedicated read-only role and bounded reads.
- Writes only explicitly assigned Jobs-owned processing tables using a restricted DB role.
- Cannot modify API-owned tables or raw provider records, run migrations, or alter schema.
- Records checkpoints, processing outcomes, lineage and diagnostics in its owned tables and agreed run/workflow records.

Jobs also owns execution orchestration: it resolves stage dependencies, advances processing stages, schedules and executes work, and records stage-level checkpoints and outcomes in Jobs-owned tables. The API owns the workflow control plane: request validation/authorization, durable workflow identity and lifecycle, user-visible status, and permitted cancellation/recovery controls. Jobs may progress execution only within API-authorized workflow policy; it cannot override API authorization or cancellation decisions. Detailed stage algorithms, worker internals and transformation mechanics belong in the Jobs PRD.

### 3.4 Shared Contracts
Shared Contracts owns provider-neutral schemas, enums, request/response DTOs, task payloads, event envelopes and stable cross-repository interfaces. It contains no runtime business logic, credentials or DB access.

Provider-specific adapter implementation is internal to API. Jobs consumes an API-facing provider-data contract; it does not implement the provider adapter protocol.

## 4. Market-data provider operations

### 4.1 Provider connectivity
- Upstox is the first provider.
- API alone authenticates to and communicates with providers.
- The design must be provider-neutral at the API-to-Jobs boundary.
- Future providers may be added behind API-owned adapters.

### 4.1.1 API technology and Upstox SDK

- **Confirmed technology choice:** the AMI API will be implemented in .NET.
- The API will use the official Upstox .NET SDK directly for supported Upstox operations, rather than introducing a separate .NET adapter service alongside a different main API technology.
- SDK/provider-specific models, authentication details, exceptions and transport concerns remain internal to the API provider-integration boundary. They must not leak into Shared Contracts, Jobs or Frontend.
- The API maps provider/SDK models to and from AMI-owned, provider-neutral contracts at the service boundary. The SDK does not replace AMI's shared contracts.
- Confirm the exact SDK package version and supported operations against the official package/release and API documentation when establishing the implementation baseline; do not pin a version solely from an older integration guide.
- Initial Upstox use is for the owner's personal AMI deployment. Commercial or multi-user redistribution/licensing requirements are not first-release blockers. Before any commercialisation or external multi-user distribution, review the then-current Upstox API usage policy, data licensing and redistribution permissions and update the architecture/product scope as needed.
- Advanced source-priority and automatic failover policy remains later-phase/open.

### 4.2 Durable asynchronous operation model
Large historical pulls use the confirmed hybrid asynchronous model:
1. API accepts a provider-operation request and creates a durable operation record.
2. API returns a stable provider-operation ID.
3. API fetches provider data in manageable batches, respecting provider quotas, rate limits and retry rules.
4. API persists each original, unmodified response before exposing it downstream.
5. Each raw batch has a stable raw_data_id linked to its parent operation.
6. Jobs discovers or receives raw-data references and reads payloads from the DB in bounded chunks using read-only permission.
7. Jobs processes batches idempotently and records batch/operation progress, checkpoints, outcomes and failures in Jobs-owned processing tables.
8. API exposes durable operation status, progress, partial completion, failure and permitted recovery controls.



**Create-operation acceptance response (owner-approved 2027-01-01):** After accepting a historical retrieval create request, the API returns a compact response containing `operation_id` (stable opaque string), `status` (initial lifecycle state, normally `QUEUED`) and `created_at` (RFC 3339/ISO 8601 UTC date-time string). It does not embed the full operation-status resource, aggregate progress or batch details. The client uses `operation_id` to retrieve the separately defined status resource. Example:

```json
{
  "operation_id": "<opaque-operation-id>",
  "status": "QUEUED",
  "created_at": "2027-01-01T09:15:00Z"
}
```

**Historical retrieval initiation policy (owner-approved 2027-01-01; initial-release scope):** Initial history collection is explicitly initiated by the user during setup. Subsequent historical retrieval/backfill operations are also explicitly user-initiated. Do not create a separate automatic trigger for newly listed/supported instruments or instruments newly added to a watchlist/collection; editing a watchlist must not call Upstox or create a retrieval operation. Those instruments are included when the user explicitly initiates a retrieval operation whose selected universe/collection contains them. This policy applies to the initial release only. Future releases may introduce scheduled historical retrieval jobs as a separately designed and approved capability, with explicit schedule, scope, eligibility and operational controls. Scheduled retrieval must remain distinct from technical scanning: scans always use the central local database and never initiate provider calls to fill missing data.

**Raw-data reference schema (owner-approved 2027-01-01):** Each API-to-Jobs raw-data reference exposes the following immutable metadata: `raw_data_id` (stable payload identifier), `operation_id` (parent provider-operation ID), `batch_id` (logical provider-batch ID), `attempt_id` (specific provider-request attempt ID), `provider` (provider identity, such as `UPSTOX`), `retrieved_at` (RFC 3339/ISO 8601 UTC timestamp), `content_type` (payload media type), `payload_size_bytes` (non-negative integer byte length of the original payload), and `payload_hash` (SHA-256 digest of the original payload bytes). These fields provide stable provenance, traceability and payload-integrity verification. The reference contains no credentials or access tokens and does not expose an unrestricted storage path. Jobs locates the payload by `raw_data_id` through its dedicated read-only database role and bounded-read mechanism; the API remains the owner/writer of raw-provider records.


Provider-operation status visibility (owner-approved 2027-01-01):
- The status resource returns both an operation-level aggregate summary and batch-level detail.
- The aggregate summary includes overall operation state/progress and counts of required batches by current status, including successful, pending/queued, running/retrying, partially successful and failed work where applicable. A logical batch is counted once regardless of its attempt history.
- Each batch detail includes its stable batch ID, current state, requested data/date range, attempt count and relevant safe failure diagnostics when applicable. Its traceable attempts remain associated with that batch.
- Diagnostics exposed through the API must be provider-neutral and safe for clients; do not expose credentials, secrets, raw provider exception details or stack traces. Provider-specific codes and mappings remain internal to the API provider integration.
- The UI may show the aggregate summary first and reveal batch detail on demand, but the API status contract must make both levels available.
- **Processing progress calculation (owner-approved 2027-01-01):** Calculate overall progress as the percentage of required logical batches that have reached a resolved outcome (`SUCCESS`, `PARTIAL_SUCCESS` or `FAILED`) divided by the total required logical batch count. `QUEUED`, `RUNNING` and `RETRYING` batches do not count as resolved. Count each batch once regardless of its attempt history; retries do not increase the denominator or numerator. This percentage measures processing completion, not successful-data completeness. Keep successful, partially successful and failed batch counts distinct in the aggregate so 100% processing progress is never presented as 100% successful data. **Zero-batch handling (owner-approved 2027-01-01):** When `total_batches` is zero, report `progress.percentage` as `0`; do not attempt division by zero. The operation lifecycle status remains the authoritative indication of the operation's outcome.
- **Batch-detail pagination (owner-approved 2027-01-01):** Always return the operation-level aggregate summary, even when batch details are paginated. Retrieve batch details using opaque cursor-based pagination, with a default page size of 50 and a maximum of 200. Return a next-page cursor when more details remain; clients continue until no next-page cursor is returned. Use deterministic ordering based on stable batch ordering/identity, not mutable status values. Clients treat cursors as opaque.
- The nested status-response envelope, aggregate field names/types and batch-item schema are specified below. Create-request instrument-selection modes are approved as described above; exact create-request field names and remaining fields and raw-data-reference fields remain open. The cancel-operation request schema is owner-approved: the operation ID is supplied in the endpoint path and the request has no JSON body; the API derives and records the authenticated actor, request time and cancellation outcome from authenticated request/server-side context. This does not change the approved cancellation lifecycle or race rules.

**Nested status-response envelope and aggregate field names/types (owner-approved 2027-01-01):** Use the nested structure below for the operation status response. This approval settles the names, nesting and types of the operation envelope, aggregate progress fields and batch-pagination envelope; it does not yet freeze the internal schema of each object in `batches.items`.

| JSON path | Type | Meaning / constraints |
|---|---|---|
| `operation` | object | Operation identity and lifecycle metadata. |
| `operation.operation_id` | string | Stable opaque operation identifier. |
| `operation.status` | string enum | Current operation state, using the approved provider-operation state vocabulary. |
| `operation.created_at` | string (date-time) | Creation timestamp serialized as an RFC 3339/ISO 8601 UTC timestamp. |
| `operation.updated_at` | string (date-time) | Most recent persisted operation-update timestamp, serialized as an RFC 3339/ISO 8601 UTC timestamp. |
| `progress` | object | Aggregate processing progress and required-batch counts. |
| `progress.percentage` | integer | Processing percentage from 0 through 100, calculated using the approved resolved-batch formula. |
| `progress.total_batches` | integer | Total required logical batches; non-negative. |
| `progress.resolved_batches` | integer | Required batches in `SUCCESS`, `PARTIAL_SUCCESS` or `FAILED`; non-negative. |
| `progress.successful_batches` | integer | Required batches currently in `SUCCESS`; non-negative. |
| `progress.partial_success_batches` | integer | Required batches currently in `PARTIAL_SUCCESS`; non-negative. |
| `progress.failed_batches` | integer | Required batches currently in `FAILED`; non-negative. |
| `progress.queued_batches` | integer | Required batches currently in `QUEUED`; non-negative. |
| `progress.running_batches` | integer | Required batches currently in `RUNNING`; non-negative. |
| `progress.retrying_batches` | integer | Required batches currently in `RETRYING`; non-negative. |
| `batches` | object | Paginated batch-detail collection; aggregate progress is independent of this page. |
| `batches.items` | array of objects | Current page of logical batch details, each following the approved batch-item schema below. |
| `batches.next_cursor` | string or null | Opaque next-page cursor; null when no further page exists. |
| `batches.page_size` | integer | Page-size value, bounded by default 50 and maximum 200. |

The response has exactly three top-level members in this approved envelope: `operation`, `progress` and `batches`. `batches.page_size` reports the effective page-size limit applied to the request (the requested limit after applying the default and maximum), not the number of items returned on the current page. Therefore it remains consistent across pages; clients determine the actual returned count from `batches.items.length`. For example, with an effective page size of 50, a final page containing 12 batches still reports `page_size: 50` and contains 12 entries in `items`. Zero-batch percentage behavior and additional timestamps/metadata remain open. The following illustrates the approved envelope, not a finalized batch-item schema:

```json
{
  "operation": { "operation_id": "op_123", "status": "RUNNING", "created_at": "2027-01-01T09:15:00Z", "updated_at": "2027-01-01T09:20:00Z" },
  "progress": { "percentage": 70, "total_batches": 10, "resolved_batches": 7, "successful_batches": 6, "partial_success_batches": 1, "failed_batches": 0, "queued_batches": 1, "running_batches": 2, "retrying_batches": 0 },
  "batches": { "items": [], "next_cursor": null, "page_size": 50 }
}
```





**Batch-item schema (owner-approved 2027-01-01):** Each object in `batches.items` uses the following approved fields and types:

| JSON path | Type | Meaning / constraints |
|---|---|---|
| `batches.items[].batch_id` | string | Stable opaque logical batch identifier; retries retain this ID. |
| `batches.items[].status` | string enum | Current batch state, using the approved batch-state vocabulary. |
| `batches.items[].requested_range` | object | Requested data interval for this batch. |
| `batches.items[].requested_range.from` | string (date-time) | Inclusive range start, serialized as an RFC 3339/ISO 8601 UTC timestamp. |
| `batches.items[].requested_range.to` | string (date-time) | Inclusive range end, serialized as an RFC 3339/ISO 8601 UTC timestamp. |
| `batches.items[].attempt_count` | integer | Number of attempts associated with the logical batch; non-negative. |
| `batches.items[].diagnostics` | array of objects | Safe, provider-neutral diagnostic entries using the diagnostic-entry schema below; empty array when no diagnostics apply. |

**Diagnostic-entry schema (owner-approved 2027-01-01):** Each object in `batches.items[].diagnostics` contains the following fields:

| JSON path | Type | Meaning / constraints |
|---|---|---|
| `batches.items[].diagnostics[].code` | string | Stable machine-readable diagnostic code. |
| `batches.items[].diagnostics[].message` | string | Safe, human-readable explanation; must remain provider-neutral and must not expose secrets, credentials, raw provider exception details or internal stack traces. |
| `batches.items[].diagnostics[].severity` | string enum | Diagnostic severity; allowed values are `INFO`, `WARNING` and `ERROR`. |

The diagnostic code is intended for client-side classification and handling; the message is intended for display/troubleshooting. Provider-specific codes and mappings remain internal to the API integration. The approved severity values are `INFO` (informational; no action normally required), `WARNING` (requires attention but usable data may remain) and `ERROR` (a problem prevented the batch from completing correctly). These values are diagnostic severity labels, not replacements for the operation or batch lifecycle states. Any optional diagnostic metadata remains open.

Example diagnostic entry:

```json
{
  "code": "DATA_INCOMPLETE",
  "message": "Some expected candles are missing.",
  "severity": "WARNING"
}
```

The `requested_range` is the data/date interval requested for the logical batch, not an individual attempt's execution time. The batch remains the stable identity across retries; attempt history remains associated with it under the previously approved lifecycle rules.

**Create-operation instrument selection (owner-approved 2027-01-01; extended 2027-01-01):** The create request must support (a) explicit instrument identifiers for targeted retrieval, (b) predefined instrument universes for broad retrieval, including separate active NSE ordinary-equity and active BSE ordinary-equity universes, plus supported index universes such as Nifty 50 and Nifty 500, and (c) a user-managed custom collection selected through the existing watchlist feature. Watchlists are reusable instrument collections that users may create, rename, delete, add instruments to, remove instruments from and order; they may be selected for both historical-data retrieval and market scans. When creating a collection/watchlist, the user supplies its display name. AMI generates a unique, opaque, immutable `collection_id` distinct from that name; requests reference the ID, never the name. Renaming the collection changes only its display name. Each predefined universe (including the separate NSE-only, BSE-only and combined NSE+BSE choices) likewise has a system-managed, unique, opaque, immutable `universe_id` distinct from its user-facing display name; requests reference the ID, never the name. For a selected predefined universe or custom collection, the API resolves and records the concrete instrument membership at operation acceptance so the accepted operation scope remains reproducible if the universe/collection membership later changes. Changes to a collection affect future operations only and do not mutate accepted operation membership or prior scan snapshots. Explicit instrument selection remains available for one-off requests. Exact JSON field names and remaining create-request validation rules remain open.

**Create-operation instrument-selection request shape (owner-approved 2027-01-01; clarified 2027-01-01):** Each historical retrieval create request selects exactly one scope using one `instrument_selection` object. The `mode` is one of `EXPLICIT`, `UNIVERSE` or `COLLECTION`, and only the identifier field appropriate to that mode is supplied:
```json
{
  "instrument_selection": {
    "mode": "EXPLICIT",
    "instrument_ids": ["NSE_EQ|INE002A01018", "NSE_EQ|INE009A01021"]
  }
}
```
```json
{
  "instrument_selection": {
    "mode": "UNIVERSE",
    "universe_id": "7f3a9c21-6b84-4d2e-9a15-2c8e6b410a73"
  }
}
```
```json
{
  "instrument_selection": {
    "mode": "UNIVERSE",
    "universe_id": "a2d84e67-1c93-4f50-b7a2-8d61e3095c42"
  }
}
```

Combined NSE+BSE selection (one retrieval request):
```json
{
  "instrument_selection": {
    "mode": "UNIVERSE",
    "universe_id": "d4b76a10-8e35-4c92-a1f7-5b03e9c62841"
  }
}
```
```json
{
  "instrument_selection": {
    "mode": "COLLECTION",
    "collection_id": "c91e5b74-3a62-4d08-9f21-6b7a4e35d802"
  }
}
```
For `EXPLICIT`, `instrument_ids` is required; for `UNIVERSE`, `universe_id` is required; for `COLLECTION`, `collection_id` is required. Fields belonging to other modes must not be supplied. The predefined exchange-wide equity catalogue must include three selectable scopes: active NSE ordinary equities, active BSE ordinary equities, and a combined active NSE+BSE ordinary-equities universe. Users may select either exchange individually or both together through the combined predefined universe in a single retrieval request; selecting both does not require two separate operations. Each predefined universe, including the combined universe, has its own unique, opaque, immutable `universe_id`. Supported index universes (for example Nifty 50 and Nifty 500) may also be separate predefined entries where supported. Each predefined universe (NSE-only, BSE-only, combined NSE+BSE, and supported index universes) has a system-managed, unique, opaque, immutable `universe_id`, separate from its user-facing display name; requests reference `universe_id`, never the display name. User-managed collections/watchlists remain a separate, extensible facility: each collection has a user-supplied, editable display name and its own system-generated, unique, opaque, immutable `collection_id`, and users may create additional collections over time. Do not create user-defined universes as a second custom-list feature; user-defined instrument groupings use collections. The API rejects missing, conflicting or mode-inappropriate selection fields and resolves/snapshots the concrete membership of a selected universe or collection when an operation is accepted. Identifiers are opaque, server-generated and non-semantic (for example, UUID-style values); they must not encode exchange, universe type, collection name or other business meaning. The examples are illustrative only and do not mandate a particular identifier format. For user-created collections/watchlists, the user supplies the collection's display name when creating it and may later rename it; AMI generates the unique immutable `collection_id`. A rename changes only the display name, never the ID. Predefined universe names/labels are catalogue-managed by AMI, while their IDs are independently generated opaque identifiers. IDs remain stable and non-reusable; clients must not construct them.

**Explicit instrument validation (owner-approved 2027-01-01):** For an `EXPLICIT` historical-retrieval selection, validate every supplied instrument ID before creating the durable operation or making any provider request. The request is all-or-nothing: if any selected ID is invalid, inactive or unsupported for historical retrieval, reject the entire request; do not silently skip the instrument or create a partially scoped operation. The validation response must identify the problematic instrument ID(s) so the user can correct the selection and resubmit. No operation is created and no Upstox/provider call is made for a rejected request.


**Problem type URI identifiers (owner-approved 2027-01-01):** For each distinct AMI problem type, the RFC 9457 `type` member uses a stable, documented URI that identifies the problem category independently of changing titles, details or human-readable wording. Use `about:blank` only for genuinely generic errors that do not have a specific AMI problem type. Example URI hosts used in documentation are illustrative placeholders; the production host/domain and complete problem-type URI catalogue are implementation/release details and are not fixed by this decision.

**Unknown request fields (owner-approved 2027-01-01):** AMI rejects request payloads containing fields/properties that are not defined by the applicable request contract. Return `400 Bad Request` using the approved RFC 9457 Problem Details format and identify each detected unknown field in the itemized `errors` array, following the approved aggregation and deterministic-ordering rules. AMI must not silently ignore an unknown request field or imply that an unsupported option was applied. This decision governs request payloads; response-side handling of unknown fields and enum values remains subject to the separate DTO/compatibility contract.

**Unsupported request enum values (owner-approved 2027-01-01):** When a request supplies a value that is not one of the canonical allowed values for a recognised enum field, AMI rejects the request with `422 Unprocessable Content`. Identify the field and unsupported value in the RFC 9457 `errors[]` array using the approved safe field/code/message structure. Do not silently substitute a default or another value, and do not execute the request or create a partial operation. Supported enum values are defined by the canonical shared contract; validation follows the approved aggregation, deterministic-ordering and all-or-nothing rules. This applies to recognised enum fields and is distinct from an unknown request field, which returns `400 Bad Request`.

**Unknown enum values in API responses (owner-approved 2027-01-01):** Clients consuming AMI API responses must tolerate enum values they do not recognise. Preserve the original unknown value and present a safe fallback (for example, “Unrecognised status”); do not crash, reject the whole response or silently map the value to a known enum. Do not infer success, failure, permission or other semantics from an unknown value. For lifecycle or control-related enums, disable actions whose safety depends on understanding the state. This rule governs response consumption and is distinct from request validation: unsupported request enum values remain rejected with `422 Unprocessable Content`.

**Unknown fields in API responses (owner-approved 2027-01-01):** Clients consuming AMI API responses must tolerate fields they do not recognise. Do not reject or crash on an otherwise usable response merely because it contains additional fields. Ignore unknown fields for application logic and do not infer behaviour, permissions or other semantics from fields the client does not understand. When transparently forwarding or round-tripping a payload, preserve unknown fields where practical to avoid unintentionally discarding data. Continue validating and using recognised fields normally. This rule applies to response consumption only; unknown request fields remain rejected with `400 Bad Request` under the request-validation contract.

**API error-response format (owner-approved 2027-01-01):** AMI uses RFC 9457 Problem Details for HTTP APIs as the common error-response foundation, serialized with the `application/problem+json` media type. Responses use the standard members `type`, `title`, `status`, `detail` and `instance`, plus the AMI extension member `code` (stable machine-readable overall error code). An optional `errors` array carries individual field/resource validation issues; each entry contains `field` (request field/path), `code` (stable machine-readable issue code) and `message` (safe human-readable explanation), with `instrument_id` included when an issue identifies a particular selected instrument. The structure is common across API error categories; `errors` is included when itemized issues apply. The HTTP status mapping, complete error-code catalogue and endpoint-specific validation rules remain to be defined separately.

**Correlation ID in API error responses (owner-approved 2027-01-01):** Every RFC 9457 Problem Details error response includes the AMI extension member `correlation_id`. AMI uses an existing correlation ID only when it is available from trusted, validated request/service context; otherwise AMI generates a new opaque correlation ID. Propagate the same correlation ID across related internal processing, including API-to-Jobs hand-offs and asynchronous work, so the failure can be traced through logs and telemetry. Never treat an arbitrary client-supplied identifier as trusted provenance, and do not expose secrets or sensitive internal details through the identifier. The correlation ID supports diagnosis and traceability; it is not an authorization credential, resource identifier or substitute for distributed trace context.

**Safe public errors and protected internal diagnostics (owner-approved 2027-01-01):** Public API error responses provide safe, user-facing explanations that help users understand the failure or correct their request. They must not disclose stack traces, raw provider errors, implementation details, secrets, credentials, sensitive payloads or other internal-only context. Detailed diagnostics needed by engineering/support—including raw provider exception details and stack traces—remain in appropriately access-controlled internal logs/telemetry, with sensitive values redacted. Authorized support/technical staff use the response `correlation_id` to locate the corresponding internal diagnostics. Apply this separation consistently to overall error details and itemized validation errors; public messages must remain safe and useful without revealing internal implementation or security-sensitive information.

**Stable API error-code naming convention (owner-approved 2027-01-01):** AMI public API error codes use uppercase, namespaced `SCREAMING_SNAKE_CASE` identifiers. Codes describe the error condition rather than encode the HTTP status, so they remain stable if HTTP status mappings or human-readable messages change. Examples include `VALIDATION_REQUIRED_FIELD`, `INSTRUMENT_NOT_FOUND`, `INSTRUMENT_NOT_SUPPORTED`, `RATE_LIMIT_EXCEEDED`, `PROVIDER_UNAVAILABLE` and `OPERATION_NOT_CANCELLABLE`. The complete code catalogue and endpoint-specific assignments remain to be defined; codes must be unique and must not be repurposed for a different meaning.

**Validation error aggregation (owner-approved 2027-01-01):** When a request contains multiple independently detectable validation issues, AMI returns all detected issues together in one error response rather than stopping at the first issue. Each issue is represented as an entry in the RFC 9457 `errors` array using the approved field, code and message structure (and `instrument_id` where applicable). Validation may stop where an earlier failure makes later checks impossible or unsafe; AMI must not invent or report speculative issues. The request remains all-or-nothing: if validation fails, no partial operation is created and no provider call is made. This reduces correction cycles while preserving deterministic, safe validation.

**Validation error ordering (owner-approved 2027-01-01):** AMI returns aggregated validation issues in a deterministic order: errors are ordered by the corresponding request-field order, and repeated item-level errors (such as errors for multiple `instrument_ids`) preserve the items' original order in the request. This ordering is applied consistently across equivalent validation responses and does not change which issues are detected or the all-or-nothing rejection behaviour.

**Retryability indicator in API errors (owner-approved 2027-01-01):** Include an optional `retryable` boolean in the RFC 9457 Problem Details response when retryability is meaningful and can be determined. `true` means retrying the same request may succeed after the transient condition clears without changing the request; `false` means repeating the same request is not expected to succeed and the request or relevant state/credentials must first change. Omit the member when retryability cannot be meaningfully determined. Its absence must not be interpreted as `true`. This is client guidance, not a guarantee of success or an instruction to retry immediately; clients must continue to respect applicable rate limits and retry guidance. The indicator does not replace HTTP status, stable error codes, operation lifecycle/recovery rules or provider-specific retry policy.

**Retry-After response header (owner-approved 2027-01-01):** When AMI can determine a meaningful waiting period before a retry, it may return the standard HTTP `Retry-After` response header. Use delay-seconds for a calculated relative wait, or an HTTP-date when a concrete absolute retry time is appropriate. Do not invent a waiting period or send the header when no meaningful period is known. The header is independent of the optional Problem Details `retryable` member: `retryable: true` does not require `Retry-After` to be present. Clients must respect a supplied wait period and applicable rate limits; the header is guidance, not a guarantee that a subsequent retry will succeed.

**Independent validation of request fields (owner-approved 2027-01-01):** AMI validates all request fields independently wherever each check is safe and meaningful, even when another field has already failed validation. A validation failure in one field must not prematurely suppress checks on unrelated fields. AMI may skip a check when it depends on an invalid or unavailable prerequisite, or when performing it would be unsafe or meaningless; it must not invent or report speculative issues. Any detected issues are returned together under the approved RFC 9457 aggregation and deterministic-ordering rules. The request remains all-or-nothing: if any validation issue is found, reject the request, create no partial operation and make no provider call.



**HTTP status-code semantics for API errors (owner-approved 2027-01-01):** AMI follows standard HTTP semantics for error responses; it does not define proprietary HTTP status codes. The approved mappings are:
- `400 Bad Request`: malformed or syntactically invalid request.
- `401 Unauthorized`: authentication is missing or invalid.
- `403 Forbidden`: the caller is authenticated but is not authorized to perform the action.
- `404 Not Found`: the requested resource does not exist or is not available to the caller under the API's resource-disclosure policy.
- `409 Conflict`: the request conflicts with the current state of a resource.
- `422 Unprocessable Content`: the request is syntactically valid but fails semantic or business validation, including invalid, inactive or unsupported explicitly selected instrument IDs.
- `429 Too Many Requests`: the caller has exceeded an applicable rate limit.
- `500 Internal Server Error`: an unexpected internal error occurred.
- `503 Service Unavailable`: the API is temporarily unable to handle the request.

The response body continues to use the approved RFC 9457 Problem Details format. Endpoint-specific mappings and any additional status codes may be specified where a distinct HTTP semantic is required, without changing this baseline. Error details must not expose credentials, secrets, raw provider exception details or internal stack traces.

**Optional batch-item timestamps (owner-approved 2027-01-01):** Batch details may include:
- `started_at`: the timestamp when the logical batch first began execution.
- `completed_at`: the timestamp when the batch most recently reached its current resolved state (`SUCCESS`, `PARTIAL_SUCCESS` or `FAILED`).

Both fields are nullable RFC 3339/ISO 8601 UTC date-time values. They are `null` when not applicable (including before execution starts, or while no resolved outcome exists). Across retries, `started_at` retains the first execution-start timestamp; `completed_at` reflects the latest resolved outcome and is updated if a later retry reaches another resolved outcome. These timestamps describe the logical batch lifecycle, not individual attempt timing.

Example:

```json
{
  "batch_id": "batch_001",
  "status": "SUCCESS",
  "requested_range": { "from": "2026-01-01T00:00:00Z", "to": "2026-01-31T23:59:59Z" },
  "attempt_count": 1,
  "diagnostics": [],
  "started_at": "2026-01-01T09:15:00Z",
  "completed_at": "2026-01-01T09:16:12Z"
}
```

Streaming is not a first-release requirement. A large synchronous API response or unbounded in-memory payload is not an acceptable substitute for bounded retrieval.

### 4.3 Raw data and provenance
- API is the sole writer to raw provider-response storage.
- Raw payloads remain unmodified and distinct from normalized/canonical/derived data.
- Preserve payload hash, provider identity, retrieval timestamp, request/response metadata, operation/batch IDs and correlation/run metadata.
- Jobs cannot update, delete, overwrite or clean up raw records.
- Retention, archive and deletion follow explicit API/data-governance policy and audit controls.
- Canonical corrections and derived outputs must retain source lineage and version references.

## 5. Database access and ownership

One centralized, provider-independent historical market-data store is shared across broker accounts. Market-wide scans operate on this shared dataset and are not partitioned or duplicated by broker account.

Confirmed access rules:
- API retains schema and migration authority.
- Jobs has a restricted DB role.
- Jobs may write only explicitly assigned Jobs-owned processing tables.
- Jobs may read raw provider data through a dedicated read-only permission.
- Jobs cannot write API-owned tables or raw provider-response storage.
- Jobs cannot execute schema migrations or alter database structures.
- Enforce permissions through database roles/grants, not only application conventions.

A complete table-by-table matrix (owner, writer, readers, migration authority and DB role) is an implementation-blocking documentation item and is tracked in API-Open-Items.md. Do not infer table ownership from service-level labels.

### 5.1 Database migration execution

- API owns and maintains the version-controlled database migration scripts and the migration framework.
- Migrations run as a dedicated, one-off deployment step/container, separate from normal API and Jobs application startup.
- The deployment step applies the required migrations once, before the compatible API and Jobs application versions are started or promoted.
- API and Jobs instances must not independently apply migrations during startup. Jobs must never execute migrations or alter schema.
- Deployment must stop if a required migration fails; application versions that depend on the unapplied schema must not be started.
- Migration execution must be serialized/locked so concurrent deployment instances cannot apply the same migration simultaneously.
- Applied migration versions and outcomes must be recorded durably. Validate migrations before deployment and retain execution logs, duration, failures and diagnostics.
- Use expand-and-contract changes where API/Jobs version compatibility requires staged schema evolution. Destructive or data-loss-risk migrations require explicit approval.
- Roll back only where technically safe; otherwise use a tested forward-fix. Migration and application-version compatibility must be checked as part of release planning.

The exact migration framework/tooling, deployment orchestration, compatibility matrix and approval/rollback procedure remain implementation details to specify. See O-23.

### 5.2 API/Jobs schema-version compatibility

- API, Jobs and the database schema may temporarily be on different release versions only when the combination is explicitly declared compatible in the release plan.
- Use backward-compatible expand-and-contract migrations for changes that span independently deployed API and Jobs versions.
- **Expand:** add new tables, columns or indexes in a way that remains compatible with the currently deployed application versions; avoid removing or repurposing structures still in use.
- Deploy API and Jobs versions that can operate safely against the expanded schema, using a documented deployment order and compatibility matrix.
- **Migrate usage:** move application reads/writes to the new structures, with any required data migration or dual-read/write period explicitly designed, observable and tested.
- **Contract:** remove obsolete structures only in a later migration after all deployed API/Jobs versions no longer depend on them. Destructive cleanup is a separate, explicitly approved deployment step.
- Do not deploy an API or Jobs version against a schema version outside its declared compatibility range. If compatibility cannot be maintained during a rolling or staged deployment, use a coordinated deployment/maintenance window rather than exposing an unsupported version combination.
- Test supported old/new API, Jobs and schema combinations before release; monitor migration and application behavior through each stage.

The precise compatibility matrix, deployment order, data-migration strategy and rollback/forward-fix procedure remain part of O-23.

### 5.3 Migration failure detection and recovery

- A failed migration blocks promotion/startup of application versions that require its incomplete schema changes.
- Maintain a durable migration execution record with migration ID/version, checksum, start/end timestamps, current status, last completed step/checkpoint, and failure diagnostics. Distinguish pending, running, succeeded and failed/needs-recovery states; do not mark a migration applied until its required work and validation have completed.
- Where a migration contains multiple operations, record progress at safe, explicitly defined checkpoints so recovery can determine what completed and what remains. Resume from a checkpoint only when the migration was deliberately designed for safe resumability and the recorded state is verified against the actual database schema/data. Otherwise stop for an approved corrective or forward-fix procedure.
- Design migration steps to be idempotent where practical, with preconditions and postconditions. Before retrying a failed step, inspect actual database state; do not assume that a failed migration made no changes.
- Prefer transactional migrations where the database supports the required operations. For operations that cannot be rolled back transactionally (for example, some index-building or large data changes), use explicit checkpoints, bounded batches, validation and documented recovery steps.
- Preserve logs and diagnostics, including the failed operation and database error. Keep the migration lock until the execution has safely stopped or been reconciled, preventing another deployment from racing with recovery.
- Never automatically reverse partially applied changes unless rollback is proven safe. Prefer a tested corrective/forward-fix when reversal could cause data loss or inconsistency.
- After recovery, verify schema state and application compatibility before allowing deployment to proceed.

### 5.4 Migration approval and risk governance

- Routine, backward-compatible, non-destructive migrations may follow the normal reviewed release and deployment process.
- Migrations that delete or irreversibly transform data, drop tables/columns, narrow or reinterpret stored values, or otherwise create material data-loss or compatibility risk require explicit approval from the designated AMI product/technical owner before deployment.
- The approval request must include an impact assessment identifying affected tables/columns, dependent API/Jobs versions and consumers, expected data changes, compatibility implications, and the reason the change is necessary.
- Before an approved destructive or high-risk migration, define and verify a suitable backup/recovery plan, including how data can be restored or reconstructed and what limitations apply. A backup must not be assumed usable without validation.
- Require evidence of migration testing against representative data, preconditions and postconditions, expected duration/operational impact, and a tested rollback or forward-fix/recovery plan.
- Record the approver, approval time, migration version/checksum, deployment identity and outcome in an auditable record. Approval applies to the reviewed migration content; material changes to that content require renewed review and approval.
- Do not treat a successful automated test or deployment pipeline status as a substitute for the required explicit approval.






### 5.5 Migration duration, time limits and long-running execution

- Do not impose one arbitrary execution timeout on every migration. Define configurable time limits/expected-duration thresholds appropriate to the migration type and operation (for example, schema changes, index operations or large data transformations).
- Long-running migrations should expose observable progress and use safe, durable checkpoints where the operation supports checkpointing or resumability.
- If a migration exceeds its expected duration or configured threshold, raise an operational alert and investigate its execution state, database impact and progress.
- A timeout or exceeded duration must not trigger blind termination. Before interruption, determine whether the operation can be safely stopped, whether it is transactional or non-transactional, and what recovery/checkpoint procedure applies.
- Preserve the migration lock and durable execution state until the operation is confirmed safely stopped or reconciled. Resume only under the safe-recovery rules in Section 5.3.
- Exact thresholds, alert routing and per-operation configuration remain implementation details under O-23.


### 5.6 Manual migration cancellation

- Provide an explicit, authorized operator action to request cancellation of a running migration.
- Cancellation is cooperative: it is a request to the migration runner, not an immediate process kill. The runner must determine whether the current operation can be stopped safely.
- Transactional work should roll back where the database and operation support safe rollback. Non-transactional work must stop only at a documented safe boundary/checkpoint; do not interrupt an operation in a way that leaves untracked partial changes.
- Preserve durable migration status, completed checkpoints, logs and diagnostics, and record the cancellation request and its final outcome.
- Keep the migration lock and block dependent API/Jobs deployment until the runner has safely stopped and the resulting database state has been inspected and reconciled.
- A cancelled migration is not automatically considered successful or safe to retry. Apply the recovery and validation rules in Section 5.3 before resuming or deploying dependent versions.
- Exact operator authorization, cancellation states and API/operational interface remain implementation details under O-23.


### 5.7 Migration execution authorization and audit

- Restrict migration initiation to an authorized deployment operator or the designated AMI technical owner through the controlled deployment process.
- Restrict manual migration-cancellation requests to authorized operators. Apply the cooperative safe-stop rules in Section 5.6.
- Regular application users and normal API/Jobs runtime processes must not independently initiate, execute or cancel schema migrations.
- Enforce these boundaries through deployment permissions and infrastructure/DB credentials, not merely application-level conventions.
- Maintain an auditable record for each initiation and cancellation action, including the actor/identity, timestamp, migration version and checksum, action, authorization context and final execution/cancellation outcome.
- Exact role mapping, credential mechanism and audit schema remain implementation details under O-23.


### 5.8 Migration dry-run and preflight validation

- Provide a dry-run/preflight capability for migrations wherever the migration framework and database operation support meaningful non-mutating validation.
- Before execution, report affected database objects (including tables and columns where applicable), unmet prerequisites, relevant API/Jobs/schema compatibility risks, potential data-loss or irreversible-change risks, and expected operational impact/duration where these can be reasonably estimated.
- Destructive or otherwise high-risk migrations require particularly thorough impact reporting as an input to the explicit approval process in Section 5.4.
- A dry run must not modify production schema or data. It must not be represented as proof that execution is guaranteed to succeed; runtime conditions, locks, data changes and environmental differences may still affect the actual migration.
- Where a meaningful dry run is not technically possible, report that limitation and require the applicable pre-deployment checks and approvals rather than silently treating the migration as validated.
- Exact report schema, checks and framework-specific capabilities remain implementation details under O-23.


### 5.9 Complete migration history and audit retention

- Maintain a durable, auditable history of every migration attempt, including successful, failed and cancelled attempts. A later successful retry must not erase or overwrite the records of earlier attempts.
- Record the migration identifier/version and checksum; initiator and any required approver; start/end timestamps and duration; dry-run/preflight result or reference; execution status and outcome; progress/checkpoints; errors and diagnostics; cancellation requests; recovery or forward-fix actions; and final reconciliation/validation outcome.
- Preserve the relationship between retries and the original migration while retaining a distinct record for each attempt.
- Migration history must be protected from ordinary application-user modification and remain available for operational investigation and audit.
- Define retention, access and archival rules for migration history without weakening the requirement to preserve failed and cancelled attempt records.
- Historical migration-attempt records are immutable through normal application and administrative interfaces, including interfaces available to super-admins. Corrections or supplemental context must be appended as new audit entries linked to the original; the original record remains unchanged. Any exceptional infrastructure-level retention or archival operation must itself be controlled and auditable.
- Apply role-based access: designated AMI technical owners and authorized deployment operators may view full history and diagnostics; developers receive read-only access to records relevant to their responsibilities; regular application users have no access to internal migration history. Access to sensitive diagnostics must be logged.
- Authorized technical owners and deployment operators may export migration history for audit and incident investigation in CSV or JSON. Exports must respect the same role-based permissions and include relevant migration versions/checksums, timestamps, outcomes and recovery records without exposing secrets, credentials or sensitive connection details. Record the exporting identity and timestamp.
- Provide searchable and filterable migration history for authorized users. Supported filters include migration identifier/version, execution status (including successful, failed, cancelled and running), date/time range, initiating operator, migration checksum, and recovery/retry status. Apply role-based permissions consistently to UI search, filtering and export; exports may be scoped to the authorized filtered result set.
- Provide a chronological, per-attempt migration timeline showing relevant lifecycle milestones and audit events, including preflight start/completion, required approval, execution start, step/checkpoint completion, warnings/errors, cancellation requests and handling, recovery/forward-fix actions, final outcome, and post-execution validation/reconciliation.
- Timeline entries must be traceable to the immutable migration-attempt record and preserve event timestamps and ordering. Do not rewrite earlier events when an attempt is retried or recovered; append subsequent events to the appropriate attempt or linked recovery record.
- Provide operational notifications to authorized AMI technical owners and deployment operators for significant migration events: migration started; approval required; failure; execution exceeding its configured expected-duration threshold; cancellation; recovery required; and successful completion.
- Migration notifications must respect role-based access and avoid exposing secrets, credentials or sensitive connection details. They should identify the migration/attempt and direct recipients to the authorized status, timeline or diagnostics view rather than embedding sensitive diagnostic payloads.
- Assign notification severity by operational significance: Critical for migration failure or recovery required; Warning for approval required, execution exceeding its expected-duration threshold, or cancellation requested/handled; Information for migration started and successful completion.
- Severity must be consistent across notification channels and must not replace the underlying durable migration status, timeline or audit record.
- Deliver migration notifications through multiple channels: in-app notifications in the AMI technical administration interface and email for important events, particularly Critical and Warning events. Design the notification contract so additional integrations (for example, Slack or Microsoft Teams) can be added later without changing migration lifecycle semantics.
- Critical notifications must be sent through an out-of-band channel such as email and must not depend on an operator having AMI open. In-app notifications remain available for authorized users.
- Critical migration notifications require acknowledgement by an authorized operator. Warning notifications support acknowledgement but do not require it; Information notifications do not require acknowledgement.
- Record the acknowledging operator identity and acknowledgement timestamp as an auditable notification event. Acknowledgement confirms receipt only; it does not resolve, close or change the underlying migration failure, recovery requirement or migration status.
- If a Critical notification remains unacknowledged, issue reminders after configurable acknowledgement intervals and escalate to additional designated AMI technical owners/deployment operators according to a configurable escalation policy. Continue the configured reminder/escalation process until an authorized operator acknowledges the notification or the notification is superseded by an explicitly recorded lifecycle outcome.
- Record reminder and escalation attempts, recipients, timestamps and delivery outcomes for audit. Do not interpret escalation or acknowledgement as resolution; the underlying migration issue remains open until separately resolved and validated.
- Any authorized deployment operator or designated AMI technical owner may acknowledge a Critical notification, regardless of its originally assigned recipient. Record the actual acknowledging identity and timestamp; acknowledgement by one authorized operator stops reminders and escalation for that notification. Other authorized operators can view its acknowledgement status.
- Acknowledgement must be concurrency-safe and idempotent: when multiple authorized operators acknowledge the same notification simultaneously, only the first successful acknowledgement changes its state and is recorded as the primary acknowledgement. A later concurrent attempt must receive the already-acknowledged outcome, including the primary acknowledging operator and timestamp; it must not create a conflicting or duplicate state transition. Both attempts may be retained as auditable attempt events.
- Acknowledgement permission is separate from migration-operation permissions. Acknowledging a notification does not grant permission to initiate, cancel, approve or recover a migration, nor does it resolve the underlying issue.
- Notification delivery channels, recipient routing, retry/escalation behavior and delivery audit details remain to be defined under O-23.
- Exact audit schema, retention period, archival mechanism, export schema and detailed role mapping remain implementation details under O-23.



#### Critical migration notification resolution and closure

- Acknowledgement and resolution are separate actions. Acknowledgement confirms receipt only and must not close the notification or imply that the migration issue is fixed.
- Only an authorized designated AMI technical owner or deployment operator may explicitly resolve/close a Critical migration notification.
- The resolution action must record a meaningful reason and/or reference the recovery action, incident, or corrective change that addressed the issue.
- Where applicable, closure requires confirmation that migration recovery/retry succeeded and the required post-recovery schema and compatibility validation completed successfully. A successful retry alone must not silently close the notification.
- Preserve the original notification and append-only acknowledgement, resolution, evidence/reference, actor and timestamp history for audit. Closure does not erase prior failure or recovery events.
- Exact resolution states, required evidence by failure type, role mapping and API/UI contract remain under O-23.



#### Recurring migration failures and notification lineage

- Each distinct new occurrence of a migration failure after an earlier Critical notification has been resolved/closed must create a new Critical notification; do not reopen or mutate the previously closed notification.
- Link the new notification to the related prior notification(s) so authorized operators can inspect the incident history and identify recurring failures.
- The earlier notification remains closed with its original acknowledgement, resolution, evidence and audit history unchanged.
- The new notification starts its own acknowledgement, reminder and escalation lifecycle, with its own identity, timestamps, status and audit events.
- Define occurrence identity/deduplication boundaries, notification-link semantics and recurrence grouping in O-23.



#### Grouping related migration notifications

- Group related migration notifications under a common incident or migration-problem reference so operators can understand the broader issue and its recurrence history.
- Preserve every notification occurrence as a separate record with its own identity, severity, status, acknowledgement, reminder/escalation lifecycle, resolution and immutable audit history.
- Show an aggregate group status derived from its member notifications, while retaining each notification's individual status and history. Use clear priority rules: outstanding Critical notifications take precedence over resolved members, with unacknowledged Critical notifications receiving the highest attention; the group summary must not hide individual statuses.
- Resolving or closing one notification must not automatically acknowledge, resolve, close or otherwise change any other notification in the group.
- Define grouping keys, group lifecycle/status calculation, membership changes and group-level UI/API representation under O-23.
- Group-level actions are not supported: acknowledgement, resolution and closure must be performed on each notification independently. The group is for visibility and organization only; no action on one member may change another member's state.

## 6. Processing control and run lifecycle

The API provides control-plane contracts for:
- Manual processing trigger.
- Resume of outstanding work from verified successful checkpoints by default for a user-requested processing action.
- Targeted historical date-range/backfill requests.
- Durable processing-run and aggregate processing-cycle history.
- Run status, progress, stage/instrument/date-range diagnostics and last verified checkpoint.
- Retry controls for eligible failed work, subject to dependencies and idempotency.
- Cancellation/discard controls with safe termination semantics.
- Recovery summary after unexpected interruption.

Concurrency:
- Only one processing run may execute at a time initially.
- Enforce this as a system-level invariant, not merely a UI restriction.
- A second start request while work is active must return a clear conflict/already-running response.

Run history:
- Preserve each run's actual outcome, including failed/partial runs.
- Each retry is a separate traceable execution identity linked to the original run/cycle.
- Also expose an aggregate processing-cycle view that can show eventual recovery/completion.
- Do not rewrite historical failures as successes.

Checkpoint and retry expectations:
- Checkpoints identify stage + instrument + date/time range.
- A worker crash must not require restarting an entire multi-instrument task when completed units can be independently verified. Recovery must inspect the durable commit/result state for each instrument and date/time-range unit covered by the task.
- Resume from the last verified checkpoint and retry only units that are unfinished or whose required outputs were not durably committed. A checkpoint alone must not be assumed to prove every unit in a partially completed batch succeeded.
- Each independently committed unit must have a stable identity and idempotent write/retry behavior so uncertain or repeated execution cannot create duplicate or conflicting outputs.
- Use worker ownership leases/heartbeats and fencing or an equivalent mechanism so a recovered/reassigned task cannot be written to by a stale worker.
- Preserve successful committed units, record interrupted/failed units and their recovery attempts, and expose the resulting partial/recovery state in run history.
- Exact unit granularity, commit verification queries, lease/fencing semantics, partial-batch status model and recovery summary contract remain open under O-28.

- Preserve successful committed work and checkpoints.
- Retries are idempotent and dependency-aware.
- Users can inspect failed work and retry eligible subsets (e.g. failed stage, instrument or range), with dependency expansion semantics made explicit in the contract.
- For a partially failed task, the default retry action retries only eligible failed or unfinished work units, preserving successfully completed and durably committed units. Users may explicitly choose a full rerun when the task type supports it; the UI/API must clearly distinguish this from the default failed-work retry.
- A full rerun must use stable task/run identities and idempotent processing safeguards, retain the original attempt and its results in history, and must not silently overwrite or erase prior successful outputs or provenance. Define dependency expansion and eligibility before retrying selected work.

Unexpected restart:
- Detect stale RUNNING records using worker heartbeat/lease or equivalent liveness evidence.
- Reconcile task ownership, locks and DB transaction state.
- Mark abandoned execution as interrupted, preserve committed work and show a recovery summary.
- Ask the user whether to resume or discard; do not silently auto-resume after restart.
- Resume only from verified checkpoints.
- Discard means abandon remaining work, not roll back successful committed work or erase audit history.
- Cancellation must prevent stale workers from writing after ownership changes; use fencing/epoch tokens or an equivalent safeguard.

Exact enums, transition graph, lease durations and error payloads remain contract-level open items.

## 7. Durable task and event architecture

The confirmed initial task transport/execution choice is Redis + Celery with durability configured for local Docker deployment.

Requirements:
- Redis transports executable background tasks; Celery workers execute Jobs.
- Database is authoritative for workflow/run state, checkpoints, task identity and recovery history. Redis is not the sole source of truth.
- Assume at-least-once delivery; do not claim exactly-once execution.
- Consumers must be idempotent.
- Use late acknowledgement/duplicate-safe handling where appropriate.
- Use transactional outbox or equivalent reliable publication so committed state changes do not lose corresponding task/event publication.
- Define inbox/deduplication where needed.
- Provide bounded retries/backoff, dead-letter handling and controlled replay.
- Carry correlation IDs and expose queue depth/age and failure metrics.
- Keep broker implementation behind an abstraction for future replacement.

Keep these concepts distinct:
- **Command/task:** instruction to execute work.
- **Event:** fact that has occurred.
- **Workflow orchestration:** dependency and stage progression.
- **Durable workflow state:** authoritative DB record.

Redis Pub/Sub alone must not be described as durable task delivery.

If Redis/Celery is unavailable, durable database-backed task and workflow records remain the recovery authority. Redis is a transport mechanism, not the authoritative task ledger.

- Do not treat a task as safely completed merely because it was published to Redis or acknowledged by a worker. Durable execution outcomes and checkpoints must be committed to the database.
- After broker recovery, reconcile pending, published, delivered, acknowledged and unfinished task states against durable database records. Republish eligible work where necessary using stable task identities and deduplication/idempotency safeguards.
- Assume tasks may be delivered more than once, delivered late or redelivered after worker/broker failure. Consumers must prevent duplicate side effects and stale workers must not overwrite newer ownership or results.
- If broker state and durable workflow records disagree, database-backed workflow/task state governs recovery. Ambiguous work must be reconciled or paused safely, not blindly marked complete.
- Exact broker health detection, delivery/acknowledgement semantics, republish eligibility, reconciliation algorithm, task expiry and operational recovery controls remain open under O-27.

The complete task/event naming scheme is to be redesigned as part of API–Jobs contract consolidation. Existing names are historical references only and are not approved contracts; each must be retained, replaced or deferred against the agreed first-release workflows. The task/event distinction and ownership model are confirmed, while individual names, envelopes and payload schemas remain open.

The original PRD's event names are not approved contracts. The user confirmed that the complete task/event naming scheme must be reviewed and redesigned as part of API–Jobs contract consolidation. Preserve original names as historical reference only; retain, replace or defer each name after reviewing first-release workflows and deferred capabilities.

## 8. Scanner and analytical read APIs

The API supports both natural-language scan requests and traditional structured filters.

Natural-language flow:
1. API receives the user's request and invokes the configured LLM for interpretation.
2. API converts the request into a structured scan definition.
3. API validates every field against governed schemas/enums, capabilities and user permissions; invalid or unsupported criteria are rejected.
4. API passes the validated definition to Jobs for computational scan execution.
5. Jobs performs scanner computation, indicator evaluation and pattern detection, and persists processing outputs in its assigned tables.
6. API exposes durable scan status and results with provenance, definition versions and explainability.

Traditional structured-filter requests follow the same validation and execution boundary. API may perform bounded read/query operations over already persisted detections or indicators, but it does not perform computational scanning or pattern detection.

The LLM must not generate arbitrary SQL or access database credentials.

- Migration history is immutable through normal application and administrative interfaces: no user, including a super-admin, may edit or delete historical migration-attempt records.
- Corrections or supplemental context must be appended as new audit entries linked to the original record; the original record and its recorded outcome remain preserved.
- Retention and archival must follow an explicitly defined policy. Any exceptional infrastructure-level retention or archival operation must itself be controlled and auditable, and must not permit silent alteration of historical records.

- Restrict migration-history access by role. Designated AMI technical owners and authorized deployment operators may access the complete history, including sensitive diagnostics and recovery details.
- Developers may have read-only access to migration records relevant to their responsibilities; they cannot modify records or perform migration operations through this access.
- Regular application users have no access to internal migration history.
- Access to sensitive migration diagnostics and other restricted migration-history information must itself be logged and auditable.
- Exact role mapping, scope of developer access and audit-event details remain implementation details under O-23.

### 8.1 Other AI capabilities and ownership

- API owns AI orchestration across AMI: configured LLM integration, prompt and tool-call coordination, response validation, authorization and user-facing AI workflow contracts.
- Jobs supplies computational analysis, detected patterns, indicator outputs and other verified analytical data. Jobs does not become the owner of LLM orchestration.
- AI-assisted explanations of already-detected technical patterns may be included in the technical-analysis-first release, using detection evidence and computational outputs supplied by Jobs. The explanation must distinguish verified source data and deterministic findings from AI-generated interpretation.
- AI-assisted research reports and analysis of uploaded chart screenshots are deferred until their respective capabilities are separately scoped and approved.
- This release-based deferral does not cancel those capabilities from the broader AMI roadmap.

Execution boundary:
- Bounded queries over existing prepared data/detections may be synchronous.
- Computational scans, including market-wide pattern evaluation and historical/recomputation scans, execute through Jobs and return a durable run ID/status resource. API owns request interpretation/validation, authorization, run request management and result retrieval.
- API read requests must not implicitly start ingestion, aggregation, indicator calculation or pattern scans.
- Heavy scan results must be reproducible and linked to immutable run snapshots.

API reads prepared timeframe data; Jobs prepares it. A chart or scanner read must not trigger data preparation.

### 8.2 Saved scanners

The first release supports user-managed saved scanner definitions:
- Save validated scanner definitions.
- List and retrieve saved definitions.
- Update saved definitions.
- Manually execute a saved definition through the normal scan validation and Jobs execution boundary.
- Delete a saved definition only through an explicit user-initiated action.

Scheduled execution and automatic alerts for saved scanners are deferred.

Deletion and recovery policy:
- AMI must not automatically delete active saved scanners through retention jobs, cleanup, storage optimisation or other background policies.
- An explicitly deleted scanner is moved to a recycle bin and remains restorable for 45 days.
- After the 45-day recovery period, the item may be permanently deleted.
- The user may explicitly request permanent deletion before the 45-day period ends, subject to clear confirmation.
- Restore, delete and permanent-delete actions must be authorized, attributable to the user and auditable.
- The 45-day expiry applies only after the user has explicitly moved the scanner to the recycle bin; it is not permission to delete active saved scanners.




**Historical retrieval date-range request (owner-approved 2027-01-01):** Historical-data retrieval requests accept `date_range.from` and `date_range.to` as inclusive calendar dates in `YYYY-MM-DD` format. The frontend may provide presets (3 months, 6 months, 1 year and 2 years) or custom dates; it submits the resolved concrete dates. The API validates the range and partitions provider requests into provider-compatible batches. This request field is for historical retrieval, not technical scanning. Technical scans operate exclusively on the central local market-data database; a scan must never initiate an Upstox/provider call to fill missing data. Scan lookback/range is evaluated against locally available data, with missing or insufficient coverage reported explicitly. Backfill requires a separate explicit historical-data retrieval operation.

### 8.3 Watchlists

The first release supports user-managed watchlists as reusable custom instrument collections:
- Users can create, rename and delete watchlists.
- A user may maintain multiple watchlists.
- Users can add and remove stocks in each watchlist.
- Users can arrange stocks in a custom order and retain that order as a saved preference.
- Each watchlist has a system-generated, unique, immutable `collection_id` separate from its user-editable `name`. The ID is the stable reference used by API requests and remains unchanged when the watchlist is renamed.
- Users can select a watchlist by `collection_id` for both historical-data retrieval and market scans.
- When a watchlist is selected for an accepted operation, AMI records a snapshot of its concrete instrument membership. Subsequent watchlist edits affect future operations only and do not alter accepted operation scope or prior scan snapshots.
- The default displayed sort is percentage change, descending, with the biggest gainers at the top.
- Users can sort by clicking any displayed column heading, using standard table-sorting behavior.
- Applying a column sort is a view-level sorting operation and must not overwrite the saved custom order. The user can return to the custom order.

Watchlist deletion is user-initiated; automatic deletion/retention behavior and detailed lifecycle rules remain subject to the applicable user-data governance policy. The retention and reference behavior for deleting a watchlist that is already referenced by historical operations or scans must preserve those historical snapshots and remains subject to user-data governance.


### 8.4 Alert definitions

The first release supports management of user-defined alert definitions:
- Users can create alert definitions.
- Users can list and view their definitions.
- Users can edit and delete their definitions.
- Alert definitions are configuration records only in the first release; saving one does not activate automatic monitoring or evaluation.
- Automatic alert evaluation and notification delivery are deferred and must not be implied as available by the API or UI.


### 8.5 Basic historical backtesting

The first release includes historical pattern analysis and basic hypothetical backtesting:
- Users can evaluate historical pattern occurrences and define hypothetical entry, stop-loss and target conditions.
- Users can select any individual stock or a user-selected group of stocks for backtesting; a prior AMI pattern scan is not required.
- Users can also start a backtest from AMI pattern-scan results, selecting all or a subset of the returned stocks.
- When launched from scan results, the backtest is prepopulated with relevant scan settings, including the pattern definition and timeframe.
- Users can review and change inherited settings before starting the backtest; scan settings are not locked.
- If the user changes inherited criteria such as pattern or timeframe, AMI retains the original selected stock list and does not automatically rerun the scan or replace that list.
- The user may explicitly request a fresh scan using the changed criteria. Only that explicit action may refresh the stock selection from the new scan results.
- The backtesting workflow must therefore support both direct stock selection and scan-result handoff; it must not be architecturally dependent on the scanner.
- A single backtest run may include multiple independently evaluated patterns; results must remain separately identifiable for each pattern.
- A completed backtest must provide an overall summary (including success rate, total occurrences and outcome statistics), detailed stock-wise results for every selected stock and pattern, and visual analysis charts.
- Visual analysis must show historical pattern occurrences and clearly mark the hypothetical entry, stop-loss, target and exit points on the relevant historical chart. The visual evidence must correspond to the reported backtest result and selected pattern.
- Combining multiple patterns and indicators through logical operators (for example, AND/OR strategy composition) is not included in this basic multi-pattern capability. Treat it as a separate advanced capability requiring its own requirements and validation rules.
- The system evaluates the selected stocks and conditions against historical market data and reports the resulting historical outcomes.
- Backtesting is analytical/simulated only; it must not place, route or execute real trades.
- Portfolio-level strategy simulation, capital allocation/position-sizing models and detailed brokerage, tax and slippage modelling are outside this confirmed first-release scope and require separate requirements.


### 8.6 Market candle response transparency

Chart candle responses must provide complete provenance and explicitly represent missing data:
- Return OHLCV values and the requested/resolved timeframe information for each genuine candle.
- Include the required boolean `is_partial` field on every canonical candle: `false` for a candle covering its normal timeframe duration and `true` for a shortened final candle caused by the relevant exchange session ending before the normal interval duration is complete.
- Include the required, non-null `quality_status` field on every canonical candle, using the provider-neutral enum `VALID` or `VALID_WITH_WARNINGS`. `VALID` means all applicable mandatory quality validations passed with no outstanding quality warnings; `VALID_WITH_WARNINGS` means mandatory validations passed and the candle is accepted despite one or more non-fatal quality concerns. Candles that fail mandatory validation are rejected or quarantined, not stored as canonical candles. This field describes the individual candle only and is independent of operation-level states such as `PARTIAL_SUCCESS`, which describe collection-operation completion. Missing intervals and overall dataset completeness remain separate quality/completeness records. Detailed assignment rules remain open under O-21/C-003.
- Clarify that `is_partial` describes candle duration and does not automatically imply `quality_status=VALID_WITH_WARNINGS`: a shortened final candle may be `VALID` when all applicable mandatory validations pass and no quality warnings remain; use `VALID_WITH_WARNINGS` only for an independent non-fatal quality concern.
- AMI controls canonical candle `quality_status`; provider-reported quality flags are not copied directly into it. Map recognised flags to explicit AMI quality rules: a mapped non-fatal concern results in `VALID_WITH_WARNINGS`, while a mapped mandatory-validation failure results in rejection/quarantine. Preserve unknown provider flags in provenance/diagnostics without automatically changing `quality_status` or causing rejection.
- Every canonical candle with `quality_status=VALID_WITH_WARNINGS` must have at least one associated AMI diagnostic explaining the non-fatal concern. Diagnostics use stable, provider-neutral machine-readable codes and safe, understandable messages; record multiple independent concerns separately. `VALID` candles do not require warning diagnostics. Keep provider-specific raw details in protected provenance/diagnostic storage rather than public messages.
- Include AMI's stable internal `instrument_id` on every canonical candle as its instrument reference. The trading symbol remains descriptive instrument-master metadata, not the candle identity. Retain the exact provider-supplied instrument identifier as `provider_instrument_id` in the provider-scoped source/provenance mapping, together with the provider name and exchange/segment context. Multiple providers may map to the same AMI instrument. The provider identifier supports retrieval and reconciliation but does not replace `instrument_id` in canonical candle identity.
- Include the data source, ingestion timestamp, quality status and freshness metadata.
- Include a response-level `freshness` object with `latest_candle_at` (UTC timestamp of the latest genuine candle included in the response) and `latest_ingested_at` (UTC timestamp when that candle was most recently ingested into AMI). Both values are nullable when no genuine candles are returned. Do not treat recent ingestion as proof that the underlying market data itself is current.
- Explicitly identify missing or unavailable candle ranges in the requested interval; do not make gaps indistinguishable from a continuous series.
- Return unavailable expected candle intervals in a separate `missing_ranges` array alongside genuine candle data. Each entry contains `from` and `to` UTC timestamps identifying the first and last missing expected candle intervals in the range, `reason_code` as a stable AMI-defined machine-readable code, and `message` as a safe human-readable explanation. Missing ranges are not candle records and must not be represented as synthetic candles.
- Return a clear `data_unavailable` state when requested candle data does not exist (including when no usable candles are available for the requested range).
- Never fabricate, synthesize or silently interpolate candles to fill missing ranges.
- Preserve the distinction between genuine market observations and unavailable/missing data so the frontend can render and explain gaps accurately.
- Any future explicitly calculated or derived candle series must be identified as derived and must not be represented as original provider observations.

The exact response envelope, gap representation, quality/freshness enums and partial-data status semantics remain to be specified under O-21.


### 8.7 User-controlled retrieval of missing chart data

When a chart request identifies missing or unavailable candle ranges:
- API returns the available genuine candles and the missing-range information using the transparent response contract in Section 8.6.
- A chart read must not automatically initiate provider fetching, ingestion or backfill.
- The frontend may present an explicit user action to fetch the identified missing historical data.
- Only after the user explicitly requests that action may API create a durable provider operation for the requested missing range, subject to authorization, provider limits and the established provider-operation lifecycle.
- API returns a stable operation ID and exposes operation status/progress through the normal durable operation resource.
- The frontend may track the operation and refresh/re-query the chart when the operation reports that data is available.
- If the user does not request backfill, the chart remains clearly marked as incomplete; missing data must not be concealed or fabricated.

This is user-controlled backfill, not automatic repair on chart reads. Exact request parameters, authorization rules, duplicate/coalescing behavior and UI refresh semantics remain to be specified under O-22.

### 8.8 Overlapping historical-data backfill requests

When a user explicitly requests historical data for an interval that overlaps candles already stored:
- API/provider-operation planning must compare the requested interval with the existing usable dataset and identify only the missing ranges.
- Fetch only those missing ranges; do not re-fetch already-present candles merely because they fall inside the requested interval.
- Preserve existing stored candles and their provenance. Any correction or refresh of existing data must be a separate, explicitly defined operation rather than an implicit side effect of gap backfill.
- If no missing range exists, do not issue an unnecessary provider request; return a clear no-work/already-available outcome.
- The resulting fetch remains a durable provider operation, subject to authorization, provider limits, batching, retry and idempotency rules.
- When separate backfill requests overlap or require the same missing data, AMI must detect the overlap and coalesce the underlying provider work where possible, avoiding duplicate provider calls for the same data.
- Coalescing must not erase the identity of the individual user requests: each request retains its own durable operation identity and user-visible status/outcome, even when some or all provider work is shared.
- Shared work must remain idempotent, and completion or failure of shared batches must be reflected consistently in every dependent request.

The confirmed policy is missing-range-only retrieval with duplicate-work avoidance through coalescing, while preserving separate request identities and status. Exact overlap detection, usable-data criteria, coalescing implementation and no-work response semantics remain contract details under O-22.

### 8.9 Candle usability for backfill gap detection

For explicit missing-range backfill, a stored candle counts as present only when it passes the applicable data-quality checks:
- Candles that are absent or fail the applicable usability/quality criteria are treated as gaps eligible for backfill.
- Mere database presence must not cause an incomplete or invalid candle to be treated as complete usable market data.
- Preserve the original record and its quality/provenance history; backfill must not silently overwrite it. Any replacement/correction behavior must follow a separately defined correction policy.
- The exact quality rules and handling when a provider returns another unusable candle remain contract details.

## 9. Technical definition governance and reproducibility

API contracts must support:
- Versioned indicator and pattern definitions.
- Governed lifecycle and approval states for custom definitions.
- Dependency graph and version-pinned dependencies.
- Permission scopes for definition creation, modification, approval and execution.
- Capability registry with lifecycle/maturity status; planned capabilities must not appear callable merely because they are documented.
- Deterministic calculation-engine identity/version.
- Immutable scan-run snapshots that record exact input data, definition versions and engine versions.
- Explainable detections: supporting criteria, failed criteria, geometry/evidence and invalidation conditions.
- Pattern overlap/relationship metadata where applicable.

Arbitrary user code execution does not belong in API request handling. Isolated execution/resource governance belongs to Jobs/runtime; API defines access and control contracts.

## 10. Progress and observability

- REST is the durable source of truth for run status, history and progress snapshots.
- WebSocket/SSE may notify clients of progress while connected.
- Disconnecting a client must not stop work.
- Database availability is a prerequisite for processing steps that must persist or read authoritative state. If the database becomes unavailable, Jobs must stop affected database-dependent work at a safe boundary and preserve the last successfully committed checkpoint.
- Jobs must not report a stage, batch or run as completed until its required outputs and corresponding state/checkpoint have been durably committed.
- After database recovery, validate connectivity and the consistency of relevant durable state before resuming. Retry work that was not durably committed using idempotent processing so retries do not create duplicate or conflicting results.
- Any work performed after the last durable checkpoint must be treated as uncommitted and safely repeated or recomputed; in-memory progress alone is not evidence of completion.
- If durable state is inconsistent or safe retry cannot be established, pause the affected work for explicit recovery rather than guessing or advancing checkpoints.
- Exact database-health detection, safe-stop boundaries, transaction/batch commit semantics, checkpoint consistency checks, retry scope and recovery status transitions remain open under O-26.

- Temporary API unavailability must not automatically terminate already accepted Jobs work. Jobs may continue authorized in-flight work using durable instructions, persisted state and safe checkpoints.
- Jobs must not invent new user intent or bypass API authorization while the API is unavailable. Starting additional work during an outage is limited to explicitly pre-authorized, durable workflow instructions and predefined admission rules; otherwise new work waits for API recovery.
- Jobs must persist progress, stage outcomes and checkpoints in its assigned durable records, and safely retry/reconcile task delivery without duplicating effects.
- When API connectivity returns, Jobs and API reconcile workflow/run state from durable records. API remains authoritative for user-facing workflow control, authorization, cancellation and lifecycle policy; reconciliation must not silently overwrite conflicting state.
- If a safe continuation or reconciliation cannot be established, Jobs must pause the affected work and expose a recoverable failure/reconciliation state rather than proceed on assumptions.
- Exact outage-detection thresholds, permitted continuation boundaries, authorization snapshot/expiry rules, reconciliation protocol and conflict handling remain open under O-25.

- On reconnect, clients reconcile with REST before resuming notifications.
- Progress records need stable run/cycle/task identifiers, sequence/version, timestamps and correlation IDs.
- Structured logs, traces and metrics follow the confirmed OpenTelemetry-style direction.
- Never expose provider tokens, secrets or credentials in logs, traces, errors or API responses.

## 11. Exports, files and capabilities

The API provides central report/export management and a central file registry/lifecycle contract:
- Track export/report identity, owner/scope, status, format, creation, expiry and lifecycle.
- Validate files and apply explicit cleanup/retention policies.
- Large exports are asynchronous Jobs work.
- Destructive deletion requires configurable explicit approval, impact preview, dependency checks and audit; no silent destructive cleanup.
- Capability metadata exposes maturity/lifecycle separately from authorization and availability.

## 12. Security and error handling

The API is the trust boundary for frontend and provider operations. Requirements include:
- Authentication and authorization on all public and internal operations.
- Least-privilege service identities and DB roles.
- Jobs-to-API authentication with scoped permissions.
- Secure provider credential/token storage and rotation.
- Secret redaction in logs and telemetry.
- Rate limits, quotas, bounded payloads and request validation.
- Correlation IDs and auditable administrative/recovery actions.
- Consistent structured errors for validation, authorization, conflicts, provider limits, unavailable dependencies and partial operations.

Jobs-to-API communication must use strong service authentication: short-lived service credentials/tokens, narrowly scoped permissions, automated rotation and revocation, and auditable issuance/use. Do not rely on a permanent shared API key as the production security model. API and Jobs must have distinct service identities and separate certificates; certificates and identities must never be shared between the services. Each identity receives only the permissions required for its own responsibilities, with API authorization enforcing operation-level scopes. Compromise of one service identity must not automatically grant the other service's identity or permissions. Internal API–Jobs traffic must use mutual TLS (mTLS): both services validate the peer's certificate identity and encrypt traffic, including within private Docker networks. Certificate issuance, trust configuration, rotation and revocation must be managed; local development must provide a practical automated certificate bootstrap without weakening the production baseline. If a certificate is expired, revoked, untrusted or identity-mismatched, reject the connection and fail closed; log and alert the technical team, and block affected operations. Provide a controlled certificate renewal/recovery process with appropriate authorization and audit. Never fall back automatically to plaintext HTTP or unauthenticated communication. Detailed credential lifecycle and certificate operations remain under O-34.



Authorization policies must be centrally managed and version-controlled. Routine permission changes must be possible without redeploying API or Jobs, but only through an authorized, controlled change process with appropriate review/approval, validation, version history and an auditable record of who changed what and when. Policy rollout must be controlled across service instances, with defined consistency, caching/refresh, rollback and emergency-change behavior. Core security invariants—including distinct service identities, certificate validation, default-deny behavior and protected credential/administrative boundaries—must remain enforced in code and must not be weakened by routine policy configuration. Policy evaluation or distribution failures must fail closed for protected operations. Detailed policy format, governance and runtime behavior remain under O-34.

Every API request from a service must have its service identity and authorization validated; a successful connection or TLS handshake does not grant blanket access. Enforce operation-level and resource-level authorization on every request, deny access by default, and explicitly prevent Jobs from accessing user credentials or administrative operations unless a separately approved, narrowly scoped permission is required. Audit sensitive and privileged service actions, including denied attempts, with service identity, action, target/resource, outcome and correlation context.

Audit attribution must preserve the complete initiating-to-executing chain. Record the original authenticated human user or trusted initiating system, each responsible executing service, whether a service acted on behalf of another identity, and the relevant authorization/delegation context and correlation identifiers. Distinguish the requester from the executor across API-to-Jobs hand-offs, asynchronous events, retries and worker reassignment. Establish human identity only from trusted authentication and system/service identity only from validated service credentials; never treat a user ID, actor field or other identity claim supplied in a request as proof of identity. Propagate identity context across services through a trusted, integrity-protected mechanism and validate its provenance at each receiving service. Reject or safely quarantine invalid, missing, mismatched or unverifiable identity context for protected operations, and record the security-relevant failure without accepting a forged attribution. Never propagate credentials or secrets as identity context.

Security audit records must be append-only and tamper-evident, and must be stored in a dedicated audit-storage destination separate from the main application PostgreSQL database. The audit destination must have independent access controls and integrity verification so corruption or excessive privileges in the application database do not automatically expose or permit alteration of the audit trail. Application roles and routine administrators must not be able to silently modify or delete recorded audit events. Use an independent verification process to periodically validate audit-record integrity and continuity; do not rely solely on the audit-storage system to verify itself. Protect cryptographic integrity checkpoints (for example, signed chain roots or equivalent manifests) in a separate trust boundary with independently controlled keys/access. Verification must detect unauthorized modification, deletion, insertion, truncation or broken ordering/continuity, and preserve verification results as separately protected evidence. If verification detects an integrity failure or cannot establish trustworthy continuity, treat it as a security incident: raise a Critical alert, preserve the independently protected verification evidence and relevant checkpoints, restrict or quarantine affected records and prevent further alteration, and block privileged or security-critical operations that depend on trustworthy audit evidence. Operations demonstrably unaffected may continue only under controlled safeguards and an explicit dependency assessment. Require authorized investigation, documented recovery/remediation and successful independent re-verification before restoring normal trust in the affected audit trail. Do not silently accept, overwrite or discard the discrepancy. Define verification frequency, checkpoint cadence, key custody/rotation and recovery procedures under O-35. Apply tightly restricted access, integrity verification (for example, cryptographic chaining or signed checkpoints), and independent protection/retention of integrity evidence. Define secure archival, independent backup and recovery, retention periods and authorized disposition separately; append-only operation does not mean indefinite retention. Audit access, exports and any authorized disposition must themselves be recorded. The first release may use a lightweight practical audit-storage technology, but it must preserve separation of storage, access controls and integrity safeguards. Detailed storage, delivery/retry, outage continuity, verification, archival and retention design remains under O-35.

If the dedicated audit-storage destination is unavailable, apply risk-based fail-safe behavior. Block security-critical and privileged operations when their required audit evidence cannot be durably preserved. Suitable ordinary operations may continue only when audit events are safely captured in bounded, durable temporary buffering/staging; alert the technical team and replay events after recovery. Detect and reconcile missing, duplicate or out-of-order events, and never silently discard audit records. Define operation classifications, buffer capacity/exhaustion behavior, recovery/replay guarantees and fail-safe rules under O-35. Apply the same risk-based restrictions when the independent integrity-verification or audit-coverage monitoring capability is unavailable or cannot establish trustworthy health. Block privileged/security-critical operations whose required audit recording, verification or monitoring assurance is unavailable; demonstrably unaffected operations may continue only under controlled safeguards and explicit dependency assessment. Preserve evidence and events through bounded durable staging where possible, raise alerts through an independent channel, and do not treat a failed or unavailable verifier/monitor as a healthy result. After recovery, replay and reconcile staged events, investigate any coverage or integrity uncertainty, and validate audit-storage, verification and monitoring health before lifting restrictions and restoring normal operation.

Classify audit events by severity and required delivery guarantee. Critical security events (such as authentication/authorization failures, suspected compromise and high-risk privileged actions) require immediate durable recording and prompt alerting. Important administrative and policy-change events require reliable durable recording. Routine operational events may use asynchronous delivery and buffering where safe. No event category may be silently discarded; severity must not weaken append-only, integrity, access-control, retention or outage safeguards. Define event taxonomy, synchronous-versus-asynchronous acknowledgement, alert thresholds and ordering requirements under O-35.

Provide a controlled audit-search interface for authorized users so investigations do not require broad direct access to the audit-storage system. Support filtering by actor or service identity, action/event type, target/resource, outcome, severity, time range and correlation ID, with appropriate pagination and bounded queries. Enforce role-based access and field-level masking where needed. Searches, record reads and exports must themselves create protected audit events; search capability must not permit alteration or deletion of audit records or uncontrolled bulk extraction. Detailed roles, query limits, indexing and archived-record behavior remain under O-35.

Audit records must contain sufficient structured evidence for investigation while minimizing sensitive-data exposure. Never record passwords, API keys, access or refresh tokens, private keys, authentication secrets or equivalent credential material. Avoid recording full request/response bodies or raw payloads unless a documented need is approved and sensitive fields are reliably redacted before persistence. Prefer structured metadata such as actor/service identity, action, target/resource, outcome, timestamp, correlation ID, software/build version and relevant non-sensitive context. For service-generated events, capture the responsible service identity and exact software/build or artifact version where available. Where an event is materially governed by a configuration or authorization policy, capture its immutable version identifier and, where appropriate, a cryptographic content hash or equivalent stable reference. Record references and version identifiers rather than copying complete configuration or policy contents into the audit event; never expose secrets or confidential configuration values. Preserve enough provenance to map an event to the deployed artifact and effective policy/configuration version during an investigation. Use synchronized system clocks and record event timestamps in UTC. Include correlation/trace identifiers and suitable per-source sequence or causal-order metadata so investigators can reconstruct event relationships across API, Jobs and other components even when clock skew or asynchronous delivery makes timestamp order ambiguous. Do not treat timestamps alone as definitive proof of cross-service event order. Preserve clock-sync health/offset diagnostics where useful, without exposing secrets. For permission and policy changes, record the change and affected scope without exposing confidential values. Apply equivalent redaction and access safeguards to search results, exports, archives and diagnostic copies. Define the event-by-event allowlist, redaction rules, exception approval and automated leakage tests under O-35.

For actions initiated by a human or another system and executed across services, preserve the attribution chain: the original initiating user/system identity, the service identity that performed each material action, and an explicit indication when a service acted on behalf of another identity. Include the relevant authorization/delegation context (such as the applicable permission or policy reference and scope) and correlation/trace identifiers needed to connect the request, service hand-offs and execution. Distinguish the initiator from the executing actor; do not attribute a service's execution solely to the human requester or vice versa. Record only the minimum non-sensitive identity and authorization evidence needed for accountability, never credentials, tokens or secrets. Define actor types, delegation semantics, required fields and tests for asynchronous hand-offs, retries and service-to-service execution under O-35.

Maintain a risk-based mandatory audit-event catalogue. At minimum, capture authentication outcomes and session/token lifecycle events; authorization denials and privilege/role changes; broker credential lifecycle actions (never credential values); administrative and security-policy/configuration changes; sensitive-data access and exports, deletion and retention/disposition actions; privileged recovery and migration operations; service-identity/certificate lifecycle and security-relevant changes; audit searches, reads and exports; and audit-integrity failures or suspected tampering. Routine low-risk reads need not each produce a security audit event; use operational telemetry where appropriate rather than generating unbounded audit volume. Define event coverage, required fields, severity and tests under O-35. Automated coverage controls must verify that every mandatory audit action actually emits its required event and that the event is durably delivered or safely staged under the applicable delivery guarantee. Monitor event-production and delivery health, detect missing expected events or unexplained sequence/coverage gaps, and alert on loss of coverage. Include positive and negative coverage tests in release validation, including new or changed privileged endpoints and workflows; do not treat code intent or the integrity of already-stored records as proof that all required events were generated.

Audit retention must be risk-based and category-specific rather than one fixed period for every event or indefinite retention for all records. Retain critical security events longer than important administrative/policy records, and retain routine operational audit records for a shorter period, with the actual durations defined against applicable legal, regulatory and operational requirements. Authorized legal or security holds may suspend scheduled disposition only for a documented scope, reason, accountable owner, review cadence and expiry/review point; holds must not become indefinite by default. After the applicable retention period and any valid hold have ended, dispose of records through an authorized, auditable process. Apply retention and disposition controls across primary audit storage, archives, replicas and backups, accounting for documented backup lifecycle limitations. Preserve protected evidence that disposition occurred without retaining the disposed sensitive event content indefinitely. Detailed durations, hold governance, backup expiry and verifiable disposition remain under O-35.

### API rate limits, quotas and resource protection

- Apply rate limits by API operation/endpoint category and authenticated user or account, with system-wide capacity controls as an additional safeguard.
- Set workload-specific limits: ordinary reads, resource-intensive scans/analysis, historical-data backfills/provider operations, and privileged administrative operations must not all share one undifferentiated limit.
- Apply concurrency limits to expensive operations so one user/account cannot monopolize shared API, provider or Jobs capacity.
- Enforce limits at the API boundary for frontend-facing and authorized internal requests, with explicit scoped policies for service identities.
- Return clear structured rate-limit or capacity responses, with retry guidance where meaningful; do not silently drop or misrepresent accepted durable asynchronous operations.
- Capacity-aware admission may temporarily tighten when shared resources are under pressure.
- Exact thresholds, time windows, quota dimensions, endpoint classification, concurrency scopes, fairness rules, service-account policies and response/retry contract remain open under O-24.


### Jobs resilience, task recovery and worker ownership

- **API outage:** Jobs may continue already accepted work only from durable instructions and checkpoints, within previously authorized scope and predefined admission rules. It must not invent user intent or bypass API-owned authorization. On API recovery, API and Jobs reconcile workflow state from durable records; unsafe continuation or unresolved conflicts pause for recovery.
- **Database outage:** Database-dependent work stops at a safe boundary when PostgreSQL is unavailable. The last successfully committed checkpoint is the recovery point. Work is not complete until required outputs and state are durably committed. After recovery, validate consistency and safely retry or recompute uncommitted work idempotently; pause if safe recovery cannot be established.
- **Redis/Celery outage:** Durable database-backed task/workflow records remain authoritative. After broker recovery, reconcile pending, delivered, acknowledged and unfinished work against database state, then republish eligible work using stable task identities and deduplication. Delivery or acknowledgement alone does not prove completion.
- **Worker crash:** Resume from the last verified checkpoint and reconcile commit/result state at independently recoverable work-unit granularity (for example, instrument and date/time range). Preserve committed units and retry only unfinished or uncommitted units.
- **Duplicate task delivery / concurrent workers:** Enforce exclusive task ownership using time-limited leases, heartbeat renewal and fencing tokens. A replacement worker may take over after lease expiry, but a worker that has lost ownership must be prevented from committing writes. All work-unit writes must remain idempotent.
- Exact outage thresholds, stop boundaries, task acknowledgement/publication semantics, work-unit granularity, lease/fencing implementation, reconciliation transitions and operator recovery controls remain open under O-25 through O-29.


### Jobs scheduling, priority and fairness

- Schedule competing Jobs tasks using priority classes together with fair, resource-aware admission and execution; simple first-come-first-served ordering is insufficient.
- Urgent recovery and integrity-preserving work receives precedence according to explicit policy.
- Interactive user-requested work, including bounded scans, should receive responsive service without allowing one user/account to monopolize workers or shared resources.
- Large historical backfills and background processing must receive a fair share of capacity and must not starve indefinitely behind interactive work.
- Maintenance work runs within defined operational windows or resource budgets unless explicitly elevated for safety/recovery.
- Scheduling decisions must consider task cost, available worker/CPU/memory/database/provider capacity, per-user/account quotas and concurrency limits.
- Priorities must not bypass authorization, resource ceilings, task ownership/leases, or durable workflow state. Priority changes and overrides must be auditable.
- Exact priority classes, aging/starvation prevention, fairness algorithm, resource estimates, preemption rules, reserved capacity and maintenance windows remain open under O-30.


### Jobs queue visibility and operational transparency

- Users may view their own queued and active Jobs tasks, including current state and meaningful status details, without access to other users' task identities, requests or results.
- User-facing queue information should include task type/category, lifecycle status, submission time and priority category where appropriate.
- Provide estimated waiting time only when a defensible estimate is available; label it clearly as an estimate, expose uncertainty where useful and never present it as a guarantee. Omit the estimate when the system cannot calculate it reliably.
- Authorized administrators may access a broader system-level queue and capacity view to diagnose backlog, worker availability, resource pressure, failures and scheduling bottlenecks, subject to role-based access and audit.
- Queue visibility is informational and does not itself grant task-control permissions. Users may separately request priority changes only for their own tasks, subject to AMI policy and authorization; a request is not a guaranteed priority change.
- The scheduler retains final authority to accept, limit, defer or reject a requested priority change based on task importance, urgent recovery/integrity work, fairness, quotas, concurrency and current resource capacity. User requests must not bypass scheduler policy or system resource ceilings.
- Apply a priority change only where the task remains eligible for rescheduling. It must not force unsafe interruption/preemption of already executing work.
- Record requested and effective priority, requester, decision/outcome and timestamps in durable task history; authorized administrators may apply operational overrides under audited policy.
- Exact user-visible status vocabulary, ETA method/confidence, administrator roles, sensitive-field redaction, filtering/pagination and priority-change request/decision contract remain open under O-31 and O-30.


### User task cancellation

- Users may immediately cancel their own tasks while those tasks are still queued and have not begun execution.
- For a task that is already running, the user may request cancellation. API validates ownership/authorization, records the durable cancellation request and communicates it to Jobs through the established workflow/task contract.
- Running-task cancellation is cooperative, not an immediate worker/process kill. Jobs stops at the next appropriate safe checkpoint or other explicitly defined safe boundary.
- Preserve all successfully completed and durably committed work. Do not roll back completed work merely because the remaining task was cancelled.
- Record the cancellation request, actor, timestamps, final outcome and any remaining/recoverable work in durable task/workflow history. The final status must distinguish cancellation requested from cancellation completed.
- Authorized administrators retain an override for operational intervention, subject to audit and the same data-integrity safeguards.
- Cancellation permissions are separate from queue visibility; users may cancel only their own tasks. Exact status transitions, safe checkpoint boundaries, administrator role mapping and override behavior remain open under O-32.


### User-requested task pause and resume

- Users may request pause and resume for their own eligible tasks.
- Pause and resume are cooperative requests handled by Jobs at task-type-specific safe checkpoints; they are not immediate process termination or forced interruption.
- A pause must preserve completed, durably committed work and record a verified checkpoint before the task enters a paused state. If a task cannot safely pause, report that outcome clearly rather than claiming it is paused.
- Resumption is subject to scheduler admission, priority/fairness policy, quotas, concurrency limits and current resource capacity. A resume request is not a guarantee of immediate execution.
- Expose an informative pause state: the reason, whether the pause was user-requested or system-initiated, who or what initiated it, when it occurred, and the condition or action required before resumption. Distinguish a user-requested pause from capacity-related, safety-related or other system-imposed pauses; do not imply that a task will resume until it is eligible and admitted.
- Users may request resumption of their own system-paused tasks, but cannot force execution. The scheduler decides whether and when to admit the task based on current capacity, safety, priority, fairness, quotas and concurrency limits; a request may be accepted, deferred or rejected with an explanatory status. Any resumption must satisfy the task's safe-checkpoint and recovery requirements.
- Provide user notifications for material pause/resume lifecycle changes: when a task becomes paused, when a user-requested resumption is accepted, deferred or rejected, and when execution actually resumes. Notification preferences must be configurable, with sensible defaults and controls to avoid excessive/repetitive notifications. Notifications supplement, and do not replace, the durable task status and history.
- Support optional automatic resume conditions for eligible paused tasks, including user-defined conditions (for example, resume when sufficient capacity becomes available) and scheduler-managed resumption. All automatic resumption remains subject to safe-checkpoint validation, authorization, scheduler admission, priority/fairness, quotas, concurrency and resource policies; expose the configured condition and actual admission outcome to the user.
- Every automatic resume condition must have an expiry; indefinite conditions are not permitted. Users can configure the expiry, with a sensible default. If the condition is not satisfied and admitted before expiry, disable the automatic resume condition, leave the task paused (do not cancel or delete it), and notify the user.
- Users may renew an expired automatic resume condition and may modify its condition before renewal. Renewal creates a new expiry period and must not rewrite the expired condition or its audit history.
- Preserve task identity, attempt history, progress and checkpoint state across pause/resume. Resume only unfinished eligible work and retain existing idempotency, lease/fencing and workflow-authorization safeguards.
- Define permissions, lifecycle transitions, safe checkpoints by task type, races with completion/cancellation/retry, outage behavior and audit fields under O-33.


## 13. API surface — resource families to specify

This consolidation baseline identifies resource families, not a finalized OpenAPI document or frozen route naming.

| Resource family | Responsibility |
|---|---|
| Provider connections/status | Manage API-owned provider connection lifecycle and authorization |
| Provider operations | Create, inspect, cancel/recover permitted asynchronous provider operations |
| Raw-data references | Expose stable metadata/reference, not unbounded raw payload responses |
| Instruments/universe | Query supported exchanges, active equity universe and instrument metadata |
| Market data | Bounded reads of prepared canonical candles/timeframes and freshness/provenance |
| Processing runs/cycles | Trigger, inspect, resume, retry, cancel/discard and recover processing |
| Scanner definitions | Validate natural-language interpretation and traditional filter definitions; manage saved scanner definitions and recycle-bin lifecycle |
| Scan runs/results | Query existing detections synchronously when bounded; create async heavy/historical scan runs |
| Patterns/indicators | Read governed definitions, versions, states and capabilities |
| Detection history | Retrieve immutable detection/run snapshots and explanation metadata |
| Exports/files | Create and inspect export jobs, file registry and lifecycle |
| Capabilities | Report availability, maturity and lifecycle metadata |
| Health/diagnostics | Read service health and operational diagnostics with appropriate authorization |

### 13.1 API versioning and compatibility

- Establish explicit public API versioning from the first release, using a versioned route namespace (for example, `/api/v1/`).
- Preserve backward compatibility within a published major API version. Additive, non-breaking changes may be introduced within that version when existing clients continue to work.
- Introduce a new API version for breaking changes to routes, request/response semantics, required fields, or other externally observable contracts.
- Maintain supported older versions during a controlled deprecation period. Before retiring a supported public API major version, provide users with at least 90 days' notice. The notice must identify the affected version, its replacement, migration guidance and planned retirement date. Ninety days is a minimum notice period, not an automatic retirement deadline; AMI may support the older version longer. A security emergency may justify a shorter period or exceptional retirement, but communicate the issue and required action clearly as soon as practicable.
- Do not silently change the meaning or shape of an existing version's contract. Document supported versions and lifecycle status in the API contract/OpenAPI documentation.
- Other version-support windows and retirement criteria remain release-governance details to define under O-08.

Route names, methods, schemas, pagination, status codes and versioning must be defined in the API OpenAPI/Contracts work; do not infer them from this table.

## 14. Non-functional requirements

- Bounded request/response sizes and pagination for collections.
- Predictable timeouts and explicit asynchronous operation IDs for long work.
- Idempotency keys for repeatable commands where required.
- Reproducible analytical results through immutable snapshots/version references.
- Observability across API, provider operations, queue and Jobs.
- Least privilege and auditable state changes.
- Local-first Windows/Docker deployment is the initial operating context; future cloud scale-out must not alter ownership boundaries.
- Performance targets must be benchmarked and treated as targets until validated.

## 15. Acceptance criteria

The API architecture/PRD is ready for implementation planning when:
- API alone connects directly to providers; Jobs contains no provider SDK or direct provider network path.
- API persists original raw provider responses and supplies stable raw-data references.
- Jobs reads raw data with read-only access and writes only designated Jobs-owned tables.
- Schema/migration authority and table-level ownership are documented and DB-enforced.
- Provider operations have durable IDs, batch lifecycle, partial completion and bounded retrieval.
- Redis + Celery transports durable tasks; DB state remains authoritative; at-least-once/idempotent behavior is tested.
- Commands, events and workflow orchestration are distinct.
- API reads do not start ingestion/preparation/scans implicitly.
- API owns natural-language interpretation and scan validation; Jobs owns computational scanner execution and pattern detection. API may serve bounded reads of already persisted results.
- Processing run/cycle history, single-run concurrency, checkpoint, retry, interruption and recovery contracts are documented.
- Live processing, automatic alert evaluation and notification delivery are excluded from first-release acceptance criteria. User-managed alert-definition CRUD is included.
- Technical definition versioning, dependency governance, reproducibility and explainability are represented in contracts.
- Exports/files and destructive deletion safeguards are defined.
- OpenAPI and shared schemas have contract tests; integration tests cover provider gateway, queue failure, retries, restart recovery and permission boundaries.

## 16. Source documents and related artifacts

- API decision log: `Market-Intelligence-API-Grill-Decisions-and-Handoff-UPDATED-30.md` (Q1–Q105; preserve as history).
- Architecture reconciliation baseline: `AMI-API-Architecture-Consolidation-Gap-Report-v1.6.md`.
- Parent platform PRD: `AMIPlatform-PRD.md`.
- Shared contracts baseline: `market-intel-contracts/README.md`.
- Separate Jobs PRD: to be inspected and aligned before implementation sign-off.

This PRD is a consolidation draft. Any uncertainty is explicitly tracked in `API-Open-Items.md`; it must not be silently converted into a requirement.
