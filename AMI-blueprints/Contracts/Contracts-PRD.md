# Agentic Market Intelligence — Shared Contracts PRD

**Document:** Shared Contracts PRD  
**Version:** 0.1.0 — initial consolidation baseline  
**Status:** Draft for owner review; not implementation sign-off  
**Updated:** 2026-12-30  
**Scope:** Cross-repository contracts consumed by AMI API, AMI Jobs and AMI Frontend.

---

## 1. Purpose

This document defines the requirements, ownership rules and governance for AMI's shared contracts.

AMI is developed across independently maintained components. Those components must agree on identifiers, data shapes, operation semantics, event/task payloads, status meanings and compatibility rules. Shared Contracts provides the canonical, versioned definitions for those cross-component agreements.

This document is the product/requirements authority for the Shared Contracts workstream. It does not replace the API PRD, Jobs PRD or platform PRD, and it does not define runtime business logic.

### 1.1 Authority and conflict resolution

Apply the following order when interpreting requirements:

1. Explicitly confirmed AMI owner decisions and later confirmed architecture decisions.
2. The current API PRD for API responsibilities, provider operations, database ownership, workflow control and first-release scope.
3. The current Jobs PRD for Jobs execution and processing responsibilities.
4. The parent AMI platform PRD where it does not conflict with later confirmed decisions.
5. This Shared Contracts PRD for cross-repository contract requirements and governance.
6. The Contracts README and individual contract artefacts, which must conform to the higher-level documents above.

A contract must not turn a proposal, example, reserved identifier or unresolved item into an approved requirement. Where sources conflict or an essential detail is unresolved, record the conflict/open item and resolve it before marking the affected contract stable.

---

## 2. Goals

Shared Contracts must:

- Establish one canonical vocabulary for values exchanged across AMI components.
- Define stable, provider-neutral request, response, data, task and event payloads.
- Make ownership, producer, consumer, lifecycle and compatibility explicit.
- Prevent silent differences between Python API/Jobs code and TypeScript Frontend code.
- Support schema validation and generated language types.
- Support independently deployed components through explicit compatibility and versioning.
- Distinguish first-release supported capabilities from future or reserved capabilities.
- Preserve data provenance, lineage, quality and operation identity where those affect interpretation.
- Make contract changes reviewable, testable and traceable.

## 3. Non-goals

The Contracts repository/package must not contain:

- Runtime business logic or algorithm implementations.
- HTTP endpoint implementations or UI components.
- Database connections, database access code, migrations or deployment runners.
- Provider SDKs, provider-specific adapters, broker credentials or secrets.
- Jobs worker implementation or scheduling internals.
- AI prompts, model credentials or unrestricted AI execution logic.
- A second source of truth for product decisions already governed by the PRDs.

A shared interface may describe a boundary; it must not move implementation ownership across that boundary.

---

## 4. Consumers and ownership

The initial consumers are:

| Consumer | Contract responsibilities |
|---|---|
| AMI API | Validates public/API-facing DTOs; owns provider-operation requests and provider-data handoff; publishes authorised Jobs commands; exposes public responses. |
| AMI Jobs | Consumes approved task and raw-data-reference contracts; emits processing outcomes and agreed events; implements the shared pattern-detector interface where applicable. |
| AMI Frontend | Uses shared enums and API DTOs to build requests and render responses; does not connect to the database, Redis/Celery or providers. |

### 4.1 Contract ownership

Every contract must declare:

- Contract identifier and version.
- Business/technical owner.
- Producer and consumer(s).
- Direction of exchange.
- First-release status: active, deferred, reserved or retired.
- Compatibility expectations.
- Source PRD section or decision/open-item reference.
- Validation and test coverage.

The API owns provider connectivity, provider credentials, provider-specific adapter implementations and raw provider-response persistence. Shared Contracts defines only the provider-neutral API-to-Jobs handoff.

The API owns workflow control, authorisation, durable operation identity and user-visible lifecycle. Jobs owns execution orchestration, stage progression, checkpoints and compute. Shared Contracts defines the messages and data exchanged at this boundary; it does not change those ownership rules.

---

## 5. First-release contract scope

### 5.1 Required first-release contract families

The first-release contract work should cover:

1. Canonical exchange, instrument and timeframe identifiers.
2. Candle and market-data quality representations.
3. Provider-operation request/status/result DTOs and raw-data references.
4. Scan-definition request and validation structures.
5. Pattern type, pattern state and pattern-detection result structures for enabled patterns.
6. Indicator identifiers and typed indicator values where shared across components.
7. Durable operation/task identifiers, lifecycle status and progress representations.
8. API-to-Jobs command/task envelopes and Jobs-to-API processing outcome/event envelopes.
9. Common error, validation and correlation metadata used across service boundaries.
10. API-facing response DTOs needed by the Frontend for first-release screens.

The exact field-level definitions are to be designed and reviewed in the individual schemas. This list does not approve any existing example payload as final.

### 5.2 Deferred and future contract families

The repository may reserve space for future capabilities, but their presence must not imply first-release availability.

The following are deferred from first release under the API PRD:

- Live tick distribution and live candle construction.
- Automatic alert evaluation and notification delivery.
- News aggregation and news-driven impact intelligence.
- Analyst research/opinion aggregation.
- Global-event intelligence.
- Advanced portfolio-level modelling and detailed execution-cost simulation.

Schemas or enum values for deferred features must be clearly marked as deferred/reserved and must not be exposed as active GUI choices or accepted as executable first-release requests unless a capability registry explicitly marks the capability implemented and enabled.

---

## 6. Canonical identifiers and enums

Shared enums are the canonical vocabulary wherever the same concept crosses repository boundaries. Consumers must not independently invent alternative spellings or meanings.

Initial enum families proposed for reconciliation include:

- Exchange and instrument classification.
- Timeframes.
- Pattern types and pattern states.
- Operation/task states and stage states.
- Data quality states.
- Provider-operation states and error categories.
- Indicator identifiers.
- Alert-definition types and statuses.
- Event types and severity where required by an active contract.
- Sentiment and impact categories only when their corresponding future capability is approved.

### 6.1 Pattern maturity and capability gating

A declared pattern identifier does not automatically mean that the detector is implemented or enabled.

- Preserve the canonical pattern vocabulary required by the platform roadmap.
- The first 12 v1 patterns are the initial implemented set identified by the parent PRD.
- Other pattern identifiers may be reserved for future compatibility.
- API, Jobs and Frontend must consult an explicit capability/maturity representation before exposing a pattern as selectable, executable or supported.
- A request for a reserved or disabled pattern must be rejected with a clear, machine-readable unsupported/disabled-capability response.
- Pattern state meanings must remain consistent across detection, filtering, API responses and UI rendering. In particular, DEVELOPING must not be represented as CONFIRMED.

The exact capability-registry schema and first-release pattern list must be reconciled against the authoritative pattern catalogue before implementation.

### 6.2 Timeframe semantics

Timeframe identifiers must be canonical and unambiguous. Contracts must distinguish provider-supported intervals from intervals aggregated internally. Timestamp units, timezone conventions, candle-boundary semantics and calendar/session assumptions must be documented rather than inferred from labels.

**Canonical timeframe and source-resolution policy (owner-approved 2026-12-31):** AMI's initial market-data collection baseline is one-minute candles. The canonical timeframe catalogue for the initial design is `1m`, `2m`, `3m`, `5m`, `10m`, `15m`, `30m`, `1h`, `2h`, `3h`, `4h`, `1D`, `1W` and `1M`. AMI should collect the one-minute source series and derive supported larger intervals internally, rather than making separate provider requests for every timeframe. Aggregation must use valid source candles and the applicable exchange-session/calendar boundaries; it must preserve explicit gaps and must never fabricate missing source candles. AMI must not derive a finer interval from a coarser source interval (for example, one-minute candles cannot be reconstructed from five-minute candles). Provider-supported versus internally derived timeframe status must be explicit in metadata/contracts. **One-minute source-history target (owner-approved 2027-01-01):** The initial release must fetch and retain two years of one-minute source candles, rather than one year. The retention design must be configurable and permit AMI to fetch and retain more than two years in a future release without changing the canonical candle model. Historical retrieval must be divided into provider-compliant date windows and scheduled under the shared Upstox rate limiter. This is an AMI target, not a guarantee that every instrument has a complete two-year history from Upstox; actual availability, instrument listing age, missing records, entitlements and current provider limits must be validated and reported.

**Daily, weekly and monthly aggregation periods (owner-approved 2026-12-31):** Daily candles represent one actual exchange trading session. Weekly candles represent the calendar week from Monday through Friday, and monthly candles represent the calendar month. Aggregate only valid one-minute source candles from actual trading sessions within the applicable period. Exchange holidays and non-trading days contribute no candles and no synthetic data; for example, a holiday Wednesday produces no daily candle, while that week's weekly candle aggregates the available sessions on Monday, Tuesday, Thursday and Friday. A monthly candle similarly aggregates only the sessions that actually traded during that calendar month. Weekly candle timestamps identify the start of the calendar week: Monday at 00:00 India Standard Time. Monthly candle timestamps identify the start of the calendar month: the first calendar day at 00:00 India Standard Time. Use these calendar-period start timestamps even when that date is an exchange holiday or non-trading day; the timestamp identifies the period, not the first actual trade. Exchange-specific trading calendars and exceptional sessions follow the official calendar and notices published by the relevant exchange (NSE or BSE). The calendar authority must cover regular sessions, holidays, special sessions (including Muhurat trading where applicable), shortened or extended sessions, exceptional closures and schedule changes. AMI must retain the calendar version or effective-dated calendar data used for each session so historical candle construction can be reproduced against the calendar that applied at the time.

**Final partial intraday interval (owner-approved 2026-12-31):** When the exchange session closes before a derived intraday interval reaches its normal duration, AMI must retain and construct the final shorter candle using the available one-minute source candles up to session close. For example, with a 10-minute NSE series anchored at 09:15 IST, the final interval is 15:25–15:30 and is constructed from the five one-minute candles starting 15:25 through 15:29. Mark this candle explicitly as partial/short-duration; do not extend it beyond market close, discard it, or fabricate missing minutes. Its OHLCV is calculated using the same aggregation rules as a full interval, over the available valid source candles.

**Intraday aggregation alignment (owner-approved 2026-12-31):** All internally derived intraday timeframes must be anchored to the relevant exchange trading-session opening time, not arbitrary wall-clock boundaries. For NSE, the regular session anchor is 09:15 India Standard Time; for example, a derived 5-minute series begins 09:15–09:20 and a 10-minute series begins 09:15–09:25. Apply the relevant exchange session calendar and timezone when constructing interval boundaries. This rule governs aggregation from the one-minute source candles in the end-of-session first-release workflow; it does not enable live candle construction. Final partial intervals are constructed according to the applicable official exchange calendar and actual session close.

**Initial processing mode, collection trigger and one-minute transformation (owner-confirmed 2026-12-31; trigger mode confirmed 2027-01-01):** First release is not a live-trading/live-streaming workflow. Market-data collection and timeframe construction run as an end-of-session process after the trading session has ended for the day. AMI uses collected one-minute candles as the source dataset and constructs supported larger timeframes internally; it must not depend on separately fetching each larger timeframe. Live tick distribution, live candle construction and live-trading workflows remain deferred/backlog items. Collection is exchange-specific and must use the relevant official exchange calendar and the actual close time for that session, including special, shortened or extended sessions. The initial operational mode must support manual user-initiated execution; automatic scheduling is not required for the initial days of operation. The trigger must be designed so that scheduled execution can be enabled later without redesign, with the scheduling mode and post-close delay configurable. The agreed default post-close delay is 15 minutes (for example, a normal NSE session closing at 15:30 IST makes collection eligible to start at 15:45 IST), but the user may run collection manually rather than wait for that time. Before an operation is marked successful, AMI must validate required data completeness and applicable candle quality. **Late-arriving-data reconciliation (owner-approved 2027-01-01):** After the initial end-of-session collection attempt, AMI must check for expected but missing or incomplete one-minute candles and retry/reconcile identifiable missing or uncertain ranges, or the affected request range where exact missing records cannot be isolated reliably. The reconciliation window is configurable and defaults to 30 minutes after the initial collection attempt begins. Retries must remain bounded, rate-limit-aware and idempotent, preserving already accepted data and avoiding duplicate candles. Mark the operation `SUCCESS` only when all required data passes completeness and quality validation within the applicable collection/reconciliation workflow. If the window expires with usable data but unresolved required gaps or invalid records, report `PARTIAL_SUCCESS` with the outstanding ranges and diagnostics; if no usable result exists and completion is impossible, use the applicable failure state. Further recovery may be explicitly initiated later under the existing operation-recovery rules.

**Local indicator calculation (owner-approved 2026-12-31):** AMI may calculate technical indicators locally from its persisted canonical/derived market data; indicator calculation does not require separate provider candle requests. EMA must be a generic configurable indicator, not hard-coded only to periods 20 and 50. Indicator contracts and execution must support a configurable period and explicitly identify the input price/series and timeframe. RSI must likewise be calculated locally from available price history. Indicator-specific calculation details must conform to the TradingView compatibility standard below.


### 6.3 TradingView compatibility standard

**Project-wide reference standard (owner-approved 2026-12-31):** TradingView is AMI's reference standard wherever its behavior can be reproduced. This applies across indicator formulas and initialization (including EMA, RSI and other technical indicators), candle and timeframe interpretation, chart calculations and displayed values, indicator settings, numeric precision and warm-up behavior. Implementations must establish the relevant TradingView behavior for the corresponding indicator, chart type, timeframe and settings rather than substituting a merely similar or generic convention.

AMI must not silently use a different formula, initialization method, candle convention, precision rule or other calculation/display behavior. If TradingView behavior cannot be reproduced exactly because of a technical, data-availability, licensing or other limitation, document the specific incompatibility and its user-visible effect, and obtain the owner's explicit approval before adopting an alternative. The compatibility target and any approved exception must be traceable in the relevant indicator/chart contract and tests.

**EMA initialization (owner-approved 2026-12-31):** EMA must follow TradingView-compatible initialization, not an SMA-of-period initialization. For the TradingView Pine Script ta.ema() behavior, seed the recursive calculation with the first available source value; subsequent values use the EMA recurrence with the configured period. Do not delay the first EMA value until a full period of source candles has accumulated. Any handling of unavailable source values and gaps must be validated against the corresponding TradingView behavior and documented rather than inferred.

**RSI calculation (owner-approved 2027-01-01):** AMI's RSI must reproduce TradingView Pine Script `ta.rsi(source, length)` behavior for the corresponding source and configured length. This uses upward and downward source changes, Wilder's moving average (RMA) for average gains and losses, with RMA initialization from the simple average of the first `length` valid changes and subsequent recursive smoothing using alpha `1 / length`. The RSI result is calculated from the relative strength of those smoothed averages, following TradingView's built-in behavior, including its edge-case handling. Do not substitute a generic RSI variant. Exact behavior for `na` source values, gaps and edge cases must be validated against TradingView and covered by conformance tests.

**Missing intraday intervals and TradingView-compatible gaps (owner-approved 2027-01-01):** When an expected intraday interval has no valid source candle, AMI must not manufacture an OHLCV candle. The chart must leave a visible gap, consistent with TradingView's charting behavior for a datafeed that supplies no bar. The absent interval must not be counted as an observed candle or indicator observation. Preserve a separate data-quality/completeness record so consumers can distinguish a genuine no-trade interval from a provider-data failure. Exchange holidays and scheduled market closures are not missing intraday bars and must not be represented as data gaps. A valid provider-supplied zero-volume candle remains a real candle and must be retained when it passes applicable quality validation. Indicator handling of missing/`na` source values must follow the corresponding TradingView built-in indicator behavior and be covered by conformance tests.

**Indicator handling of unavailable source values (owner-approved 2027-01-01):** Each indicator must reproduce the corresponding TradingView built-in's own handling of `na` source values; AMI must not impose a universal missing-value rule across all indicators. EMA must match Pine Script `ta.ema()` behavior, ignoring `na` source values rather than converting them to zero or resetting the calculation. RSI must match Pine Script `ta.rsi()` behavior, including the handling of `na` values in source changes and its internal RMA calculations; AMI must not bridge missing source values with a custom calculation. Other indicators must follow their corresponding TradingView built-in behavior. Conformance tests must include consecutive `na` values and valid values immediately before and after them.

---

## 7. Data contracts

### 7.1 General schema requirements

Every shared data schema must define:

- Stable field names and types.
- Required versus optional fields.
- Nullability and default semantics.
- Identifier format and uniqueness scope.
- Timestamp format and timezone.
- Numeric precision and units.
- Enum constraints.
- Validation constraints and cross-field invariants.
- Version and compatibility policy.
- Examples that are explicitly labelled as examples.

Do not use ambiguous fields such as generic `status`, `timestamp`, `value` or `type` without documenting their precise meaning and scope.

### 7.2 Market data and candles

Candle contracts must distinguish original provider observations from normalized/canonical candles and derived/aggregated candles.

**Corporate-action-adjusted price series (owner-approved 2026-12-31):** Preserve provider-reported original OHLCV observations and canonical candles without rewriting them for corporate actions. Represent corporate-action events separately from the original candle records. Support adjusted historical candles as a distinct derived dataset, with traceable lineage to the original candles and the applicable corporate-action events. The product must support separate chart data choices for **Original**, **Split-adjusted** and **Dividend-adjusted** history. A technical scan or other analytical operation must explicitly identify which price series it consumes; it must not silently mix original and adjusted values. Split adjustments and dividend adjustments are distinct treatments and must not be conflated. The detailed adjustment formulas, event-source authority, handling of missing/late corporate-action events, recalculation/versioning and availability by instrument/timeframe remain open for later contract decisions; this approval does not prescribe a specific provider or calculation methodology.

**Canonical candle timestamp semantics (owner-approved 2026-12-31):** The canonical candle timestamp identifies the start of the candle interval. For example, a five-minute candle covering 09:15–09:20 is identified by 09:15. Normalize this interval-start timestamp to UTC under the timestamp-normalization policy below; do not switch canonical identity to the interval end.

**Canonical instrument identity and provider mapping (owner-approved 2027-01-01):** Every canonical candle must identify its instrument with AMI's stable internal `instrument_id`. This AMI identifier is the canonical instrument reference used in candle identity; the trading symbol remains descriptive metadata in the instrument master and is not used as the candle identity. AMI must also retain each market-data provider's instrument identifier in a provider-scoped mapping associated with the AMI instrument. Each mapping records the provider name, the exact `provider_instrument_id` supplied by that provider, and its exchange/segment context. A single AMI instrument may have mappings for multiple providers. Provider instrument identifiers support provider integration, data retrieval and reconciliation, but must not replace or become part of the canonical instrument identity. Canonical candle identity remains AMI instrument + timeframe + interval-start timestamp; exchange and timeframe remain explicit candle fields.

**Canonical candle partial-status field (owner-approved 2027-01-01):** Every canonical candle must include the required boolean field `is_partial`. Set `is_partial` to `false` when the candle covers its normal timeframe duration. Set it to `true` when the candle is a shortened final candle because the relevant exchange session ended before the normal interval duration was complete. This explicitly represents the shortened final intraday interval already approved under C-005; it does not change the approved rule to retain that interval or the existing exchange-session anchoring and candle-construction rules.

**Canonical candle quality status (owner-approved 2027-01-01):** Every canonical candle must carry a required, non-null `quality_status` field using a provider-neutral enum with two values. `VALID` means the candle passed all applicable mandatory quality validations and has no outstanding quality warnings. `VALID_WITH_WARNINGS` means the candle passed mandatory validations and is accepted, but one or more non-fatal quality concerns were identified. A candle that fails mandatory validation must not be stored as a canonical candle; it must be rejected or quarantined with an appropriate diagnostic. This field describes the quality of that individual candle only and is independent of operation-level completion states such as `PARTIAL_SUCCESS`, which describe whether a collection operation completed all required work. Missing intervals and overall dataset completeness remain separate quality/completeness records and must not be converted into candle-level status. Detailed status-assignment rules remain open under C-003/O-21.

**Provider-reported candle quality flags (owner-approved 2027-01-01):** AMI controls the final canonical `quality_status`; provider-reported flags must not be copied directly into that status. Recognised provider flags are mapped to explicit AMI quality rules. A recognised flag that identifies a non-fatal concern results in `VALID_WITH_WARNINGS`; a flag mapped to a mandatory validation failure means the candle must be rejected or quarantined, not stored as canonical. Unknown provider flags are preserved in provenance/diagnostics but do not automatically change `quality_status` or cause rejection. This keeps quality classification provider-neutral and consistent across provider integrations.



**Missing candle-range representation (owner-approved 2027-01-02):** Market-data responses must represent unavailable expected candle intervals separately from genuine candle records in a `missing_ranges` array returned alongside the candle data. Each entry contains `from` and `to` UTC timestamps identifying the first and last missing expected candle intervals in that range, `reason_code` as a stable AMI-defined machine-readable code explaining why the range is unavailable, and `message` as a safe, human-readable explanation. Missing ranges are completeness/availability information, not candles; they must not be inserted into or represented as synthetic candle records. AMI must never fabricate, synthesize or silently interpolate candles to fill them. This representation supports accurate chart-gap rendering and explanation without conflating observed market data with unavailable intervals.

**Market-data freshness metadata (owner-approved 2027-01-02):** Market-data responses must include a response-level `freshness` object with `latest_candle_at` and `latest_ingested_at`. `latest_candle_at` is the UTC timestamp of the latest genuine candle included in the response. `latest_ingested_at` is the UTC timestamp when that candle was most recently ingested into AMI. Both values are nullable when no genuine candles are returned. Keep observation recency distinct from ingestion recency; a recent ingestion timestamp must not be represented as proof that the underlying market data itself is current.

**Diagnostics for accepted candles with warnings (owner-approved 2027-01-01): Every canonical candle with `quality_status=VALID_WITH_WARNINGS` must have at least one associated AMI diagnostic explaining the non-fatal concern or concerns. Each diagnostic must use a stable, provider-neutral machine-readable code and a safe, understandable message. Record multiple independent concerns as separate diagnostics. A candle with `quality_status=VALID` does not require a warning diagnostic. Provider-specific raw details remain in protected provenance/diagnostic storage and must not be exposed in public messages.

**Partial-candle and quality-status independence (owner-approved 2027-01-01):** `is_partial` describes the duration of a candle; it does not, by itself, determine `quality_status`. A shortened final candle with `is_partial=true` may have `quality_status=VALID` when it passes all applicable mandatory quality validations and has no outstanding quality warnings. Use `VALID_WITH_WARNINGS` only when an independent non-fatal quality concern exists. For example, a shortened final intraday candle ending at the exchange session close can be `{ "is_partial": true, "quality_status": "VALID" }` when it otherwise passes quality checks. This preserves the separate meanings of duration and data quality and does not change the shortened-final-interval rules under C-005/C-047.

**Confirmed timestamp-normalization policy:** Preserve the original provider response unchanged in raw storage. Parse each provider candle timestamp as an offset-aware timestamp; never infer or guess a timezone for an offset-less or otherwise ambiguous value. Store the canonical AMI candle timestamp in UTC. Retain the original timestamp representation and supplied offset as provenance where needed to support auditability and provider reconciliation. If a timestamp is missing, malformed or cannot be parsed unambiguously with its offset, reject or quarantine that candle and record a data-quality diagnostic; do not silently coerce it or substitute a timezone. This policy applies to provider ingestion and canonical candle mapping.

They must support the required instrument, exchange, timeframe, OHLCV, timestamp, source/provenance and quality information. Open interest (OI) is optional where available and applicable. OI may be absent or null, including for instruments where it is not applicable; its absence or null value must not by itself invalidate or cause rejection/quarantine of an otherwise valid OHLCV candle. Populate OI when the instrument/provider observation supports it, but do not make OI a universal required field.

**Canonical numeric representation (owner-approved 2026-12-30):** Canonical OHLC price fields (`open`, `high`, `low`, `close`) use decimal numeric types, not binary floating-point types such as `float` or `double`. This avoids binary floating-point representation artefacts in exact price values and comparisons. Canonical volume uses a signed 64-bit integer type (`BIGINT` in SQL databases and `long`/`Int64` in application type systems). This provides a consistent wide integer representation across storage and consumers; volume validation for the initial NSE/BSE ordinary-equity scope still requires a non-negative value. The original provider response remains preserved unchanged in raw storage. Preserve the original provider response unchanged in raw storage. The canonical OHLC decimal representation is `DECIMAL(20,8)`: 20 total decimal digits with a maximum of 8 fractional digits and 12 integer digits. This provides a representable range from `-999999999999.99999999` through `999999999999.99999999`; instrument- and exchange-specific validation still determines whether a value is valid. The scale is a maximum, not a requirement to pad values with trailing zeros: a value such as `1025.56` remains numerically `1025.56`. Values with more than 8 fractional digits are acceptable only when the excess digits are zeros and the value is exactly representable; values requiring rounding or truncation must be rejected or quarantined with a data-quality diagnostic. Ingestion must never silently round or truncate values to fit the canonical representation. **Negative-price validation (owner-approved 2026-12-31):** Do not impose a universal positive-only constraint on the provider-neutral canonical OHLC schema. AMI's initial NSE/BSE ordinary-equity scope treats negative OHLC prices as invalid and they must be rejected/quarantined by the applicable instrument/exchange validation rules. The canonical model must nevertheless remain capable of representing zero or negative prices for future instrument classes or markets where those values are legitimate. Instrument- and exchange-specific validation, rather than a global schema prohibition, determines validity. **Canonical volume semantics (owner-approved 2026-12-31):** For AMI's initial NSE/BSE ordinary-equity scope, canonical `volume` represents the number of shares traded during the candle interval. It is a non-negative integer count of shares, not monetary turnover. Store the actual count without scaling it into display units such as thousands, lakhs or millions. If monetary turnover is required, it must be represented as a separate measure rather than overloaded into `volume`. Provider mappings must respect the provider's documented volume semantics, while the original provider response remains preserved unchanged in raw storage. **Canonical OHLC consistency validation (owner-approved 2026-12-31):** A candle is valid only when `high` is greater than or equal to both `open` and `close`, `low` is less than or equal to both `open` and `close`, and `high` is greater than or equal to `low`. A candle that violates any of these cross-field invariants must be rejected or quarantined from the quality-approved canonical dataset and recorded with an appropriate data-quality diagnostic. Preserve the original provider response unchanged in raw storage for traceability and diagnosis. **Zero-volume candle semantics (owner-approved 2026-12-31):** A candle with `volume` equal to zero is permitted when its OHLC values and all other applicable candle validations are valid. Zero volume alone is not a data-quality failure and must not cause the candle to be rejected or quarantined. Negative volume is invalid and must be rejected or quarantined with an appropriate data-quality diagnostic. **Required OHLC values (owner-approved 2026-12-31):** All four canonical OHLC fields (`open`, `high`, `low`, `close`) are required and must be present, non-null and successfully parsed. If any OHLC value is missing, null, malformed or cannot be parsed, the candle must be rejected or quarantined from the quality-approved canonical dataset with an appropriate data-quality diagnostic. AMI must not infer, copy or synthesize a missing OHLC value from another field or otherwise fabricate a complete candle.

**Required volume value (owner-approved 2026-12-31):** Canonical `volume` is required and must be present, non-null and successfully parsed as a valid integer value within the signed 64-bit range. If volume is missing, null, malformed, unparseable or outside the supported range, reject or quarantine the candle from the quality-approved canonical dataset and record an appropriate data-quality diagnostic. AMI must not infer missing volume, substitute zero or otherwise synthesize a volume value. A parsed volume of zero remains valid under the separately approved zero-volume rule; negative volume remains invalid for the initial NSE/BSE ordinary-equity scope.

**Canonical candle provenance (owner-approved 2026-12-31):** Every canonical candle must retain a reference to the exact provider observation from which it was created. The reference must allow AMI to trace the canonical candle back to its source observation for audit, investigation of provider discrepancies and future correction handling. The referenced provider observation remains preserved in API-owned raw storage; this requirement does not permit Jobs to modify or overwrite raw provider records.

**Multiple provider observations for one candle (owner-approved 2026-12-31):** Where multiple provider observations exist for the same canonical candle identity, the canonical dataset must expose one currently selected observation as the source of the canonical candle. References to the other observations must also be retained for traceability; observations must not be discarded merely because they were not selected. The selection and correction/versioning rules for competing or changed observations are defined separately under C-004 and are not settled by this decision.

Data contracts must preserve lineage/version references so derived or corrected data can be traced to source observations and processing versions. They must not imply that Jobs can update or overwrite API-owned raw provider records.

Missing, invalid, incomplete and quality-rejected data must be represented explicitly. Consumers must not fabricate candles or silently treat a missing interval as a valid candle.

**Candle correction versioning (owner-approved 2026-12-31):** When a later provider observation supplies corrected values for an existing candle identity, AMI must create a new canonical candle version rather than overwrite the previously accepted version. Preserve prior accepted versions for audit and historical investigation. Exactly one version is designated as the currently active canonical version for ordinary current-data reads. Each version must retain its exact source provider-observation reference so the correction history remains traceable. This decision establishes immutable version history and a single active version; the criteria for accepting/selecting a competing observation, version identifiers and timestamps, activation/rollback rules, and downstream recalculation/invalidation remain open for subsequent C-004 decisions. **Correction activation policy (owner-approved 2026-12-31):** When a later observation for the same candle identity differs from the currently active version, and the observation comes from the provider currently authoritative for that data and passes all applicable AMI candle-quality validations, AMI must automatically accept it as a new immutable version and make that version active for subsequent ordinary current-data reads and new scans. The previously active version remains retained and becomes historical/inactive; it is never overwritten or deleted. This automatic activation does not apply merely because an observation differs: the authoritative-provider and validation conditions must both be satisfied. Competing observations from non-authoritative providers, provider-authority changes, rollback criteria and downstream recalculation/invalidation remain separate unresolved C-004 topics.


**Scan data-version selection and reproducibility (owner-approved 2026-12-31):** The normal AMI workflow remains sequential: ingestion jobs fetch, validate and persist market data; only after the required data is prepared does a scan job execute against the saved data. Every new scan uses the latest accepted active canonical candle versions by default. Each scan run must also retain an immutable snapshot/reference identifying the exact candle versions it consumed, alongside its definition and engine versions, so the run can be reproduced later. Reproduction of a prior scan must use those original candle-version references even if later provider corrections create newer active versions. This supports both current-data analysis and faithful historical reproduction without changing the ingestion-before-scan workflow.

### 7.3 Provider operation and raw-data handoff

The provider-operation contract is provider-neutral and API-owned at the operational boundary.

It must define, as applicable:

- Durable provider-operation ID and operation type.
- Request scope and bounded date/time or instrument range.
- Provider identity without exposing credentials.
- Operation lifecycle and progress representation.
- Stable batch identity and raw-data ID.
- Retrieval timestamps and non-secret request/response metadata.
- Payload hash/integrity metadata.
- Correlation and parent/child operation references.
- Retryable versus non-retryable failure information.

The raw-data reference must give Jobs enough information to locate and read the API-persisted payload from the shared database using its dedicated read-only role and bounded reads. It must not contain provider credentials or require Jobs to call a provider.

**Raw-data reference schema (owner-approved 2027-01-01):** Each API-to-Jobs raw-data reference exposes the following immutable metadata: `raw_data_id` (stable payload identifier), `operation_id` (parent provider-operation ID), `batch_id` (logical provider-batch ID), `attempt_id` (specific provider-request attempt ID), `provider` (provider identity, such as `UPSTOX`), `retrieved_at` (RFC 3339/ISO 8601 UTC timestamp), `content_type` (payload media type), `payload_size_bytes` (non-negative integer byte length of the original payload), and `payload_hash` (SHA-256 digest of the original payload bytes). These fields provide stable provenance, traceability and payload-integrity verification. The reference contains no credentials or access tokens and does not expose an unrestricted storage path. Jobs locates the payload by `raw_data_id` through its dedicated read-only database role and bounded-read mechanism; the API remains the owner/writer of raw-provider records.


**Confirmed provider-operation and batch lifecycle policy (2026-12-30):**

The provider-neutral provider-operation contract must distinguish the overall AMI operation from each provider request batch. One operation may contain multiple batches, and each batch may have multiple traceable attempts.

The approved operation-level states are:
- `QUEUED`: accepted and waiting to execute.
- `RUNNING`: work is being executed.
- `RETRYING`: incomplete or failed work is being retried.
- `PARTIAL_SUCCESS`: some usable data was obtained, but required data remains incomplete.
- `SUCCESS`: all required batches completed and passed applicable validation and completeness checks.
- `FAILED`: the operation cannot be completed and no usable result qualifies as partial success.
- `CANCEL_REQUESTED`: cancellation was requested and safe stopping is in progress.
- `CANCELLED`: the operation has stopped following cancellation.

The approved provider-batch states are:
- `QUEUED`: waiting for provider-call capacity.
- `RUNNING`: the provider request is executing.
- `RETRYING`: another attempt for this batch is being made.
- `PARTIAL_SUCCESS`: the provider returned incomplete data or data that is only partly valid.
- `SUCCESS`: the batch completed and passed applicable validation.
- `FAILED`: the batch could not be completed.
- `CANCELLED`: the batch was stopped before completion.

Provider-operation status resource detail (owner-approved 2027-01-01):
- The operation status resource exposes an aggregate summary for the overall operation, including its current operation state and overall progress.
- The aggregate progress summary includes counts of required batches by status, at minimum successful, pending/queued, running/retrying, partially successful and failed work where applicable. Counts must be consistent with the operation's required batch set and must not double-count a batch because it has multiple attempts.
- The same status resource also exposes batch-level detail. Each logical batch entry includes its stable batch ID, current batch state, requested data/date range, attempt count and relevant safe failure diagnostics when applicable.
- Attempt history remains associated with its logical batch; retries create new attempts under the existing stable batch ID, consistent with the approved C-002/C-008 rules.
- Batch-level diagnostics must be suitable for user troubleshooting without exposing secrets, credentials, raw provider exception details or internal stack traces. Provider-specific codes remain within the API integration boundary; public/shared diagnostics use provider-neutral categories and safe messages.
- The operation-level aggregate and batch-level detail are both available through the status resource. A client may present the aggregate summary by default and reveal batch details on demand; hiding details in the UI must not remove them from the contract.
- **Processing progress calculation (owner-approved 2027-01-01):** Overall progress is the percentage of required logical batches that have reached a resolved outcome (`SUCCESS`, `PARTIAL_SUCCESS` or `FAILED`) divided by the total number of required logical batches. `QUEUED`, `RUNNING` and `RETRYING` batches are not resolved and do not contribute to the numerator. Each logical batch is counted once; retries/attempts do not create additional batches and do not change the denominator. This is a processing-completion measure, not a successful-data-completeness measure. The aggregate status counts must continue to distinguish `SUCCESS`, `PARTIAL_SUCCESS` and `FAILED`, so 100% processing progress cannot be interpreted as 100% successful data. **Zero-batch handling (owner-approved 2027-01-01):** When `total_batches` is zero, report `progress.percentage` as `0`; do not attempt division by zero. The operation lifecycle status remains the authoritative indication of the operation's outcome.
- **Batch-detail pagination (owner-approved 2027-01-01):** The operation status resource always returns the operation-level aggregate summary, regardless of batch-detail pagination. Batch details use opaque cursor-based pagination. The default page size is 50 batches and the maximum permitted page size is 200. Responses provide a next-page cursor when more batch details are available; clients continue until no next-page cursor is returned. Batch ordering must be deterministic and based on stable batch ordering/identity so pagination does not rely on mutable status values. The cursor is opaque to clients.
- This approval settles the status resource's aggregate-plus-batch visibility, the listed minimum batch information and the processing-progress calculation. The nested response envelope and aggregate field names/types are specified below; batch-item field schema, create/cancel request schemas and raw-data-reference fields remain open.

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



**Historical retrieval date-range request (owner-approved 2027-01-01):** A historical-data retrieval operation accepts an explicit `date_range` with `from` and `to` calendar dates (`YYYY-MM-DD`), inclusive. The UI may offer convenient preset periods (for example, 3 months, 6 months, 1 year and 2 years) as well as arbitrary custom start/end dates; presets are resolved to concrete dates before submission. The API validates that `from` is not later than `to`, preserves the requested range as operation scope, and partitions provider requests into provider-compatible batches. This range belongs to the historical-data retrieval operation, not to a technical scan. Technical scans read only the central local market-data database and must not trigger Upstox/provider retrieval as an implicit side effect. A scan's requested lookback/range is evaluated against locally available data; missing or insufficient coverage is surfaced as a data-availability/quality outcome, and any required historical backfill is a separate, explicitly initiated retrieval operation.

**Historical retrieval initiation policy (owner-approved 2027-01-01; initial-release scope):** The initial historical retrieval triggers are (1) an explicitly initiated initial-setup history fetch and (2) a separately and explicitly user-initiated manual backfill or historical retrieval. There is no independent automatic retrieval trigger for newly listed/supported instruments or for instruments newly added to a watchlist/collection. Adding an instrument to a watchlist does not call Upstox or create a retrieval operation. A newly listed/supported instrument or an instrument added to a collection is included when the user explicitly initiates a retrieval operation whose selected universe/collection contains it. This is the current initial-release policy, not a permanent architectural prohibition: future releases may add scheduled historical retrieval jobs through an explicitly designed and approved scheduling capability. Such scheduling must be a distinct, configurable initiation mode with defined scope, cadence, eligibility and operational controls; it does not change the rule that technical scans read only the central local database and never trigger provider retrieval implicitly.

**Create-operation instrument selection (owner-approved 2027-01-01; extended 2027-01-01):** The create request must support (a) explicit instrument identifiers for targeted retrieval, (b) predefined instrument universes for broad retrieval, including separate active NSE ordinary-equity and active BSE ordinary-equity universes, plus supported index universes such as Nifty 50 and Nifty 500, and (c) a user-managed custom collection selected through the existing watchlist feature. Watchlists are reusable instrument collections that users may create, rename, delete, add instruments to, remove instruments from and order; they may be selected for both historical-data retrieval and market scans. Each collection has a system-generated, unique, immutable `collection_id` distinct from its user-editable display name; requests reference the ID, never the name. Each predefined universe (including the separate NSE-only, BSE-only and combined NSE+BSE choices) likewise has a system-managed, unique, opaque, immutable `universe_id` distinct from its user-facing display name; requests reference the ID, never the name. For a selected predefined universe or custom collection, the API resolves and records the concrete instrument membership at operation acceptance so the accepted operation scope remains reproducible if the universe/collection membership later changes. Changes to a collection affect future operations only and do not mutate accepted operation membership or prior scan snapshots. Explicit instrument selection remains available for one-off requests. Exact JSON field names and remaining create-request validation rules remain open.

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
For `EXPLICIT`, `instrument_ids` is required; for `UNIVERSE`, `universe_id` is required; for `COLLECTION`, `collection_id` is required. Fields belonging to other modes must not be supplied. The predefined exchange-wide equity catalogue must include three selectable scopes: active NSE ordinary equities, active BSE ordinary equities, and a combined active NSE+BSE ordinary-equities universe. Users may select either exchange individually or both together through the combined predefined universe in a single retrieval request; selecting both does not require two separate operations. Each predefined universe, including the combined universe, has its own unique, opaque, immutable `universe_id`. Supported index universes (for example Nifty 50 and Nifty 500) may also be separate predefined entries where supported. Each predefined universe (NSE-only, BSE-only, combined NSE+BSE, and supported index universes) has a system-managed, unique, opaque, immutable `universe_id`, separate from its user-facing display name; requests reference `universe_id`, never the display name. User-managed collections/watchlists remain a separate, extensible facility: each collection has its own system-generated, unique, immutable `collection_id`, separate from its editable display name, and users may create additional collections over time. Do not create user-defined universes as a second custom-list feature; user-defined instrument groupings use collections. The API rejects missing, conflicting or mode-inappropriate selection fields and resolves/snapshots the concrete membership of a selected universe or collection when an operation is accepted. Identifiers are opaque, server-generated and non-semantic (for example, UUID-style values); they must not encode exchange, universe type, collection name or other business meaning. The examples are illustrative only and do not mandate a particular identifier format. For user-created collections/watchlists, the user supplies the collection's display name when creating it and may later rename it; AMI generates the unique immutable `collection_id`. A rename changes only the display name, never the ID. Predefined universe names/labels are catalogue-managed by AMI, while their IDs are independently generated opaque identifiers. IDs remain stable and non-reusable; clients must not construct them.

**Explicit instrument validation (owner-approved 2027-01-01):** For an `EXPLICIT` historical-retrieval selection, validate every supplied instrument ID before creating the durable operation or making any provider request. The request is all-or-nothing: if any selected ID is invalid, inactive or unsupported for historical retrieval, reject the entire request; do not silently skip the instrument or create a partially scoped operation. The validation response must identify the problematic instrument ID(s) so the user can correct the selection and resubmit. No operation is created and no Upstox/provider call is made for a rejected request.


**Problem type URI identifiers (owner-approved 2027-01-01):** For each distinct AMI problem type, the RFC 9457 `type` member uses a stable, documented URI that identifies the problem category independently of changing titles, details or human-readable wording. Use `about:blank` only for genuinely generic errors that do not have a specific AMI problem type. Example URI hosts used in documentation are illustrative placeholders; the production host/domain and complete problem-type URI catalogue are implementation/release details and are not fixed by this decision.

**API error-response format (owner-approved 2027-01-01):** AMI uses RFC 9457 Problem Details for HTTP APIs as the common error-response foundation, serialized with the `application/problem+json` media type. Responses use the standard members `type`, `title`, `status`, `detail` and `instance`, plus the AMI extension member `code` (stable machine-readable overall error code). An optional `errors` array carries individual field/resource validation issues; each entry contains `field` (request field/path), `code` (stable machine-readable issue code) and `message` (safe human-readable explanation), with `instrument_id` included when an issue identifies a particular selected instrument. The structure is common across API error categories; `errors` is included when itemized issues apply. The HTTP status mapping, complete error-code catalogue and endpoint-specific validation rules remain to be defined separately.

**Correlation ID in API error responses (owner-approved 2027-01-01):** Every RFC 9457 Problem Details error response includes the AMI extension member `correlation_id`. AMI uses an existing correlation ID only when it is available from trusted, validated request/service context; otherwise AMI generates a new opaque correlation ID. Propagate the same correlation ID across related internal processing, including API-to-Jobs hand-offs and asynchronous work, so the failure can be traced through logs and telemetry. Never treat an arbitrary client-supplied identifier as trusted provenance, and do not expose secrets or sensitive internal details through the identifier. The correlation ID supports diagnosis and traceability; it is not an authorization credential, resource identifier or substitute for distributed trace context.

**Safe public errors and protected internal diagnostics (owner-approved 2027-01-01):** Public API error responses provide safe, user-facing explanations that help users understand the failure or correct their request. They must not disclose stack traces, raw provider errors, implementation details, secrets, credentials, sensitive payloads or other internal-only context. Detailed diagnostics needed by engineering/support—including raw provider exception details and stack traces—remain in appropriately access-controlled internal logs/telemetry, with sensitive values redacted. Authorized support/technical staff use the response `correlation_id` to locate the corresponding internal diagnostics. Apply this separation consistently to overall error details and itemized validation errors; public messages must remain safe and useful without revealing internal implementation or security-sensitive information.

**Stable API error-code naming convention (owner-approved 2027-01-01):** AMI public API error codes use uppercase, namespaced `SCREAMING_SNAKE_CASE` identifiers. Codes describe the error condition rather than encode the HTTP status, so they remain stable if HTTP status mappings or human-readable messages change. Examples include `VALIDATION_REQUIRED_FIELD`, `INSTRUMENT_NOT_FOUND`, `INSTRUMENT_NOT_SUPPORTED`, `RATE_LIMIT_EXCEEDED`, `PROVIDER_UNAVAILABLE` and `OPERATION_NOT_CANCELLABLE`. The complete code catalogue and endpoint-specific assignments remain to be defined; codes must be unique and must not be repurposed for a different meaning.

**Validation error aggregation (owner-approved 2027-01-01):** When a request contains multiple independently detectable validation issues, AMI returns all detected issues together in one error response rather than stopping at the first issue. Each issue is represented as an entry in the RFC 9457 `errors` array using the approved field, code and message structure (and `instrument_id` where applicable). Validation may stop where an earlier failure makes later checks impossible or unsafe; AMI must not invent or report speculative issues. The request remains all-or-nothing: if validation fails, no partial operation is created and no provider call is made. This reduces correction cycles while preserving deterministic, safe validation.

**Validation error ordering (owner-approved 2027-01-01):** AMI returns aggregated validation issues in a deterministic order: errors are ordered by the corresponding request-field order, and repeated item-level errors (such as errors for multiple `instrument_ids`) preserve the items' original order in the request. This ordering is applied consistently across equivalent validation responses and does not change which issues are detected or the all-or-nothing rejection behaviour.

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

**Create-operation acceptance response (owner-approved 2027-01-01):** After accepting a historical retrieval create request, the API returns a compact response containing `operation_id` (stable opaque string), `status` (initial lifecycle state, normally `QUEUED`) and `created_at` (RFC 3339/ISO 8601 UTC date-time string). It does not embed the full operation-status resource, aggregate progress or batch details. The client uses `operation_id` to retrieve the separately defined status resource. Example:

```json
{
  "operation_id": "<opaque-operation-id>",
  "status": "QUEUED",
  "created_at": "2027-01-01T09:15:00Z"
}
```

**Optional batch-item timestamps (owner-approved 2027-01-01):** Batch details may include:
- `started_at`: the timestamp when the logical batch first began execution.
- `completed_at`: the timestamp when the batch most recently reached its current resolved state (`SUCCESS`, `PARTIAL_SUCCESS` or `FAILED`).

Both fields are nullable RFC 3339/ISO 8601 UTC date-time values. They are `null` when not applicable (including before execution starts, or while no resolved outcome exists). Across retries, `started_at` retains the first execution-start timestamp; `completed_at` reflects the latest resolved outcome and is updated if a later retry reaches another resolved outcome. These timestamps describe the logical batch lifecycle, not individual attempt timing.

Example:

```json
{
  "batch_id": "batch_001",
  "status": "SUCCESS",
  "requested_range": {
    "from": "2026-01-01T00:00:00Z",
    "to": "2026-01-31T23:59:59Z"
  },
  "attempt_count": 1,
  "diagnostics": [],
  "started_at": "2026-01-01T09:15:00Z",
  "completed_at": "2026-01-01T09:16:12Z"
}
```

Lifecycle invariants:
- An operation is `SUCCESS` only when every required batch succeeds and passes applicable validation/completeness checks.
- A failed batch does not by itself make the overall operation `FAILED`; it may be retried.
- If retries are exhausted but usable data exists while required data remains incomplete, the operation is `PARTIAL_SUCCESS`.
- If no usable data exists and completion is no longer possible, the operation is `FAILED`.
- Cancellation preserves data already committed and batches already completed.
- When cancellation is requested, the operation enters `CANCEL_REQUESTED` and no additional provider batches are started.
- An in-flight provider request is allowed to finish when it cannot be safely interrupted. Any usable data it returns is validated and preserved; cancellation does not roll back valid data already committed.
- The operation enters `CANCELLED` only after active work has safely stopped.
- **Cancellation-versus-success race:** If `SUCCESS` has been committed before a cancellation request is accepted, the operation remains `SUCCESS` and the cancellation request is rejected; a completed operation is not reversed. If `CANCEL_REQUESTED` is committed first, cancellation takes precedence and the operation ultimately becomes `CANCELLED`, even if safe in-flight work subsequently results in all required data being retrieved. Valid data already committed is retained. The first successfully committed transition is authoritative, providing deterministic race handling.

**Cancel-operation request schema (owner-approved 2027-01-01):** Cancellation is requested for one operation using its operation identifier in the endpoint path. The cancel request has no JSON body; no client-supplied reason or additional cancellation metadata is required. The API derives and records the authenticated actor, request time and cancellation outcome from the authenticated request and server-side operation/audit context. The request remains subject to the previously approved cancellation lifecycle and cancellation-versus-success race rules; this schema decision does not change those behaviours.


- A partial operation that is subsequently recovered may ultimately transition to `SUCCESS`.
- **Recovery of `PARTIAL_SUCCESS`:** Recovery reuses the same durable operation ID; it does not create a replacement operation merely because recovery is requested. Previously successful batches are retained and are not needlessly rerun. Only incomplete or failed required batches are scheduled for recovery. Each retry is recorded as a new traceable attempt under its batch. After the outstanding work is recovered, the overall operation is re-evaluated against all required batches and applicable validation/completeness checks; it may transition to `SUCCESS` only when those checks pass.
- **Initiation and bounds for recovery:** The system may automatically retry eligible incomplete/failed batches only within the configured bounded retry policy. Once automatic retries are exhausted and the operation remains `PARTIAL_SUCCESS`, any further recovery requires an explicit user action. Unlimited background retries are not permitted. User-initiated recovery remains subject to the central provider rate limiter, current provider quotas and scheduling/fairness controls.
- **Operation-level `FAILED` recovery (owner-approved 2026-12-30):** An operation in `FAILED` state is eligible for explicit user-initiated recovery; `FAILED` is not terminal for the lifetime of the operation. Recovery reuses the same durable operation ID and existing logical batch IDs, creates new attempt IDs for new provider requests, and preserves any previously committed valid data and successful batch outcomes. Only required work that remains incomplete or failed is re-executed. Recovery remains subject to the existing retry bounds, central provider rate limiter, quotas and scheduling/fairness controls. The precise operation-state transition used to enter recovery remains part of the full transition-graph definition.
- **Operation status while recovery is waiting (owner-approved 2026-12-30):** When user-initiated recovery is accepted for an operation in `FAILED`, keep the operation status as `FAILED` while the recovery work is queued and waiting for execution/provider-call capacity. Transition the operation to `RETRYING` only when recovery execution actually begins. This avoids representing queued recovery as active execution; batch-level scheduling continues to use the separately approved `QUEUED` then `RETRYING` transitions.
- **Operation status while an automatic retry is waiting (owner-approved 2026-12-30):** If an operation is `RUNNING` and an automatic retry is scheduled but waiting for provider-call capacity, keep the operation status as `RUNNING`. Transition the operation to `RETRYING` only when the retry attempt actually begins. This applies the established distinction between queued work and active execution. It does not change the separately approved user-initiated recovery waiting rule: an operation remains `PARTIAL_SUCCESS` or `FAILED` while that recovery is waiting, and enters `RETRYING` when recovery execution begins.
- **Cancelling user-initiated recovery before execution begins (owner-approved 2026-12-30):** If an operation is in `PARTIAL_SUCCESS` or `FAILED` and a user-initiated recovery request is accepted but is still waiting for execution/provider-call capacity, the user may cancel that pending recovery. Because recovery execution has not begun, restore/retain the operation's pre-recovery status (`PARTIAL_SUCCESS` or `FAILED`, respectively); do not transition the underlying operation to `CANCEL_REQUESTED` or `CANCELLED`. Preserve all previously committed valid data and successful batches. This rule applies only to cancellation of a not-yet-started recovery request; cancellation after recovery execution begins follows the established operation cancellation lifecycle.
- **Recovery eligibility (owner-approved 2026-12-30):** User-initiated recovery may retry required batches in either `FAILED` or `PARTIAL_SUCCESS` state. Recovery retains the same operation ID and stable batch IDs, preserves successful batches, and creates a new attempt ID for each new provider request. Only required batches that remain incomplete or failed are eligible; successful batches must not be needlessly repeated.
- **Multiple recovery cycles:** A `PARTIAL_SUCCESS` operation may undergo multiple user-initiated recovery cycles while retaining the same durable operation ID. Each cycle preserves every previously successful batch and retries only required batches that remain incomplete or failed; successful batches must not be needlessly repeated. Each new attempt remains traceable under its batch. If a batch fails again after the permitted retries in a recovery cycle, the overall operation remains `PARTIAL_SUCCESS` while required data is still incomplete, and the user may initiate another recovery cycle later. Every cycle remains subject to the configured retry bounds, central provider rate limiter, current provider quotas and scheduling/fairness controls.
- **Batch and attempt identity (owner-approved 2026-12-30):** A logical provider batch retains one stable batch ID throughout its lifetime, including across retries and recovery cycles. Every individual provider request made for that batch receives a distinct, traceable attempt ID associated with that stable batch ID. A retry therefore creates a new attempt, not a new batch. The batch ID identifies the logical unit of requested data; the attempt ID identifies one execution of the provider request. Detailed attempt fields and idempotency semantics remain part of C-008.

**Retry eligibility and failure classification (owner-approved 2026-12-30):** Automatically retry transient failures for which another attempt may reasonably succeed, including rate limiting, timeouts and transient provider/server errors, subject to the configured bounded retry policy and backoff. Do not automatically retry permanent failures such as invalid requests, unsupported instruments or invalid parameters. The API's provider-integration layer classifies provider-specific error codes and conditions into provider-neutral failure categories for shared contracts; provider-specific codes and classification mappings remain inside the provider integration boundary. The exact canonical failure-category catalogue and detailed retry/exhaustion fields remain open under C-008. **Retry exhaustion (owner-approved 2026-12-30):** When a batch reaches its configured automatic retry limit, no further automatic attempts are made. The batch is marked `FAILED` if no usable data was obtained, or `PARTIAL_SUCCESS` if usable but incomplete data exists. The overall operation outcome is determined from the outcomes of all required batches and the established operation-completion rules. If the operation remains `PARTIAL_SUCCESS`, further recovery follows the approved user-initiated recovery process.

Individual batch attempts must be traceable. Detailed attempt identity, retry policy, idempotency and exhaustion semantics are specified under C-008 and are not expanded here.
- **Recovery after API process restart:** Durable database records are authoritative for operation and batch progress. After an API restart, recovery resumes from those records and preserves all batches whose success is confirmed. For any batch that was in flight or whose outcome is uncertain at the time of interruption, the system must reconcile the outcome against its persisted records before deciding whether to retry. It must not assume an interrupted provider request succeeded or failed without checking the recorded outcome.
- **Uncertain database-commit outcome:** If the provider request succeeded but the API process failed while persisting the response, the system must inspect durable records to determine whether the raw provider response and associated batch outcome were committed. If committed, reuse the stored response and do not issue another provider fetch. If not committed, retry the provider request under the existing batch identity, with each new attempt traceable under that batch. Persistence and ingestion must be idempotent so a repeated response or retry cannot create duplicate data.
- **Duplicate candles during retries and reconciliation:** A candle is identified for duplicate-prevention purposes by its canonical identity: instrument, timeframe and candle timestamp (with the canonical identity definition governed by C-003). If a retry or replay returns a candle whose identity is already stored, the system must not create a second stored candle. Preserve the existing valid candle; record duplicate observations in diagnostics or provenance where useful. A changed value for an existing candle is not an ordinary duplicate-ingestion update: it must be handled through the separately defined candle-correction and versioning workflow.

**Batch recovery scheduling transition (owner-approved 2026-12-30):** When a retry is scheduled for a batch in `PARTIAL_SUCCESS` or `FAILED`, the batch moves to `QUEUED` while waiting for provider-call capacity. It remains `QUEUED` during that wait and moves to `RETRYING` when the next attempt actually begins. This distinguishes scheduled retry work from an attempt in execution. The subsequent batch outcome determines its resulting state (`SUCCESS`, `PARTIAL_SUCCESS` or `FAILED`), subject to the applicable validation and retry rules.

The full allowed transition graph and detailed field-level representation remain open for further contract design; the state names and invariants above are confirmed owner decisions, not a complete transition specification. The cancellation-versus-success race precedence is already confirmed above. The following recovery transitions are also confirmed: when recovery actually starts, the operation moves from `PARTIAL_SUCCESS` to `RETRYING`. At the end of that recovery cycle, it moves from `RETRYING` to `SUCCESS` only if all required batches pass applicable validation and completeness checks. If usable data remains but required work is still incomplete, it returns to `PARTIAL_SUCCESS`, allowing a later user-initiated recovery cycle under the same operation ID. It moves from `RETRYING` to `FAILED` only if no usable result remains and completion is no longer possible.


API persists the original unmodified provider response before publishing a reference for downstream processing. Jobs reads raw payloads and writes only its assigned processing tables.

### 7.4 Scan and pattern contracts

Scan-definition contracts must be sufficiently explicit for API validation and deterministic Jobs execution. They must represent the requested universe, exchange, instruments or selection source, patterns, timeframe, lookback/range, pattern states, filters and relevant execution options as applicable.

Natural-language output is not trusted as an executable contract. API validates and normalizes the proposed definition, rejects unsupported values and obtains user clarification/confirmation where needed before execution.

Pattern-detection results must provide stable instrument/pattern/timeframe identity, detection interval and timestamp, state, confidence semantics, algorithm/version references, input-data lineage and structured geometry/evidence required by the chart and explanation UI.

Confidence must have a documented range and interpretation. It must not be represented as a probability unless the detector methodology supports that interpretation.

### 7.5 Common errors and correlation

**Unknown request fields (owner-approved 2027-01-01):** AMI rejects request payloads containing fields/properties that are not defined by the applicable request contract. Return `400 Bad Request` using the approved RFC 9457 Problem Details format and identify each detected unknown field in the itemized `errors` array, following the approved aggregation and deterministic-ordering rules. AMI must not silently ignore an unknown request field or imply that an unsupported option was applied. This decision governs request payloads; response-side handling of unknown fields and enum values remains subject to the separate DTO/compatibility contract.

**Unsupported request enum values (owner-approved 2027-01-01):** When a request supplies a value that is not one of the canonical allowed values for a recognised enum field, AMI rejects the request with `422 Unprocessable Content`. Identify the field and unsupported value in the RFC 9457 `errors[]` array using the approved safe field/code/message structure. Do not silently substitute a default or another value, and do not execute the request or create a partial operation. Supported enum values are defined by the canonical shared contract; validation follows the approved aggregation, deterministic-ordering and all-or-nothing rules. This applies to recognised enum fields and is distinct from an unknown request field, which returns `400 Bad Request`.

Cross-component contracts must define a consistent error envelope for validation failures, authorization failures, missing resources, conflicts, rate limits, unavailable dependencies, unsupported capabilities and processing failures.

The final public HTTP status mapping and detailed API error taxonomy are governed by API PRD O-08. Internal task/event failure categories must remain distinguishable from public HTTP status codes.

Where applicable, errors and messages must carry correlation ID, operation/task ID, stable machine-readable code, safe human-readable message, retryability guidance and structured field details. Never expose secrets, provider tokens, internal stack traces or sensitive payloads in public error messages.

**Retryability indicator in API errors (owner-approved 2027-01-01):** Include an optional `retryable` boolean in the RFC 9457 Problem Details response when retryability is meaningful and can be determined. `true` means retrying the same request may succeed after the transient condition clears without changing the request; `false` means repeating the same request is not expected to succeed and the request or relevant state/credentials must first change. Omit the member when retryability cannot be meaningfully determined. Its absence must not be interpreted as `true`. This is client guidance, not a guarantee of success or an instruction to retry immediately; clients must continue to respect applicable rate limits and retry guidance. The indicator does not replace HTTP status, stable error codes, operation lifecycle/recovery rules or provider-specific retry policy.

**Retry-After response header (owner-approved 2027-01-01):** When AMI can determine a meaningful waiting period before a retry, it may return the standard HTTP `Retry-After` response header. Use the standard HTTP representation appropriate to the situation: delay-seconds for a calculated relative wait, or an HTTP-date when a concrete absolute retry time is appropriate. Do not invent a waiting period or send the header when no meaningful period is known. This header is independent of the optional Problem Details `retryable` member; `retryable: true` does not require `Retry-After` to be present. Clients must respect a supplied wait period and applicable rate limits. The header is guidance, not a guarantee that a subsequent retry will succeed.

---

## 8. Task, event and workflow contracts

### 8.1 Commands/tasks versus events

A command/task requests that a consumer perform work. An event records a fact that has already occurred. They must be distinct contract types with distinct naming and lifecycle semantics.

The previous event names in historical README examples are not approved contracts. The complete API–Jobs command/task/event catalogue must be designed and accepted as part of this workstream.

### 8.2 Required envelope metadata

Each approved command or event must document, as applicable:

- Unique message ID.
- Contract name and schema version.
- Producer and intended consumer.
- Durable operation/workflow/task reference.
- Correlation and causation references.
- Creation timestamp in UTC.
- Payload.
- Delivery and acknowledgement semantics.
- Idempotency/deduplication key or rule.
- Retryability and failure/dead-letter handling.
- Security classification and permitted data.

### 8.3 Delivery and reliability

PostgreSQL-backed records are authoritative for workflow/task identity and state. Redis/Celery is transport, not the source of truth.

The design must account for at-least-once delivery, idempotent consumers, reliable publication through a transactional outbox or equivalent, deduplication/inbox handling where required, bounded retries/backoff, dead-letter handling and controlled replay.

A duplicate message must not cause duplicate committed business effects. A transport acknowledgement must not be mistaken for completion of the underlying operation.

### 8.4 Workflow authority

API authorises and controls the durable workflow lifecycle and user-facing status. Jobs executes authorised work, owns stage progression and checkpoints, and reports execution outcomes. Jobs must not override API authorisation, cancellation or other workflow-control decisions.

Provider-fetch commands, provider credentials and provider connectivity remain API-owned. Do not create Jobs commands that require Jobs to fetch provider data directly.

---

## 9. Versioning and compatibility

Shared contracts must use explicit semantic versioning and a documented compatibility policy.

- PATCH: compatible corrections to documentation, examples or validation that do not change accepted/rejected payload semantics.
- MINOR: backward-compatible additions, such as optional fields or new independently supported enum values, subject to consumer tolerance rules.
- MAJOR: breaking changes, including removing/renaming fields or values, changing field meaning/type, or making an existing optional field required.

The precise compatibility classification must consider real consumer behaviour. Adding an enum value is not automatically safe if an older consumer rejects unknown values; consumers must document whether they tolerate, preserve or reject unknown values.

**Unknown enum values in API responses (owner-approved 2027-01-01):** API consumers must tolerate enum values they do not recognise in a response. Preserve the original unknown value so it is not lost, and present a safe fallback (for example, “Unrecognised status”) rather than crashing, rejecting the entire response or silently mapping it to a known value. A consumer must not infer success, failure, permission or any other semantics from an unknown value. For lifecycle and control-related enums, disable actions whose safety depends on understanding that state until it is recognised. This response-consumption rule does not permit unsupported request enum values; request values outside the canonical allowed set are rejected under the request-validation contract.

**Unknown fields in API responses (owner-approved 2027-01-01):** Consumers must tolerate response fields they do not recognise. They must not reject or crash on an otherwise usable response because it contains additional fields. Ignore unknown fields for application logic and never infer behaviour, permissions or other semantics from a field the client does not understand. Where a payload is transparently forwarded or round-tripped, preserve unknown fields where practical so an intermediary does not unintentionally discard data. Continue validating and using all recognised fields normally. This rule governs response consumption only; unknown fields in requests remain rejected under the request-validation contract.

Every contract artefact must declare its schema version or be governed by a clearly documented package-level version. Producers and consumers must pin and test compatible versions. Breaking changes require a coordinated consumer upgrade plan; do not assume all three repositories deploy atomically.

A changelog must record contract changes, affected consumers, migration guidance and deprecation/removal plans. Public API versioning (for example, /api/v1/) is separately governed by the API PRD and must not be conflated with the shared package version.

**API breaking-version deprecation notice (owner-approved 2027-01-01):** Before retiring a supported public API major version, AMI must provide users with at least 90 days' notice. The notice must identify the affected version, its replacement, migration guidance and the planned retirement date. Ninety days is a minimum notice period, not an automatic retirement deadline; AMI may support the older version longer. A security emergency may justify a shorter period or exceptional retirement, but AMI must communicate the issue and required action clearly as soon as practicable.

---

## 10. Generated language types and source of truth

Where JSON Schema is selected as the canonical schema source:

- JSON Schema is authoritative for payload structure.
- Python/Pydantic and TypeScript types are generated from the canonical schema.
- Generated files must not be hand-edited.
- Generation must be deterministic and checked in CI for drift.
- Generated code must preserve constraints that can be represented in the target language; unsupported constraints require explicit runtime validation and tests.

The source format for each contract family must be stated. Do not maintain independently edited JSON Schema, Python and TypeScript definitions as competing sources of truth.

---

## 11. Validation, testing and CI

The Contracts project must provide automated checks for:

1. JSON/schema syntax and meta-schema validity.
2. Enum uniqueness and canonical spelling.
3. Cross-reference validity between schemas and enums.
4. Required metadata and version declarations.
5. Producer/consumer compatibility fixtures.
6. Generated Python and TypeScript drift.
7. Serialization/deserialization and boundary-value behaviour.
8. Unknown enum values and unsupported capability handling.
9. Task/event envelope requirements and payload validation.
10. Security checks preventing secrets and prohibited sensitive fields from entering contracts.
11. First-release/deferred capability gating.
12. Backward-compatibility checks for supported contract versions.

API, Jobs and Frontend should each run consumer-facing contract tests in their own CI. A shared contract change is not complete merely because the central schema repository passes its own tests.

---

## 12. Security and privacy requirements

Contracts must not carry passwords, access tokens, refresh tokens, private keys, client secrets or raw authentication headers.

Use opaque references for sensitive resources and payloads where possible. Provider-specific secrets remain in API-controlled credential storage and are never sent to Jobs or Frontend.

Data exchanged across services must be minimised to what the consumer needs. Contracts must identify sensitive fields and define whether they may be logged, displayed, exported or retained.

Audit records must preserve trusted identity and correlation context where relevant, but must not embed secrets or unrestricted request/response bodies.

---

## 13. Repository structure and artefact expectations

The intended structure may evolve as actual files are reviewed. Do not assume a file exists because it appears in a proposed tree.

Suggested organisation:

- `enums/`: canonical cross-component enumerations.
- `schemas/`: JSON Schemas or other declared canonical payload schemas.
- `events/`: approved command/task/event envelopes and payload definitions.
- `interfaces/`: stable cross-repository language-neutral or language-specific boundary interfaces.
- `python/`: generated Python package and package metadata.
- `typescript/`: generated TypeScript package and package metadata.
- `scripts/`: deterministic generation and validation tooling.
- `tests/`: shared schema and compatibility tests.
- `CHANGELOG.md`: contract release history.

Keep the README concise and navigational. This PRD defines requirements; the README explains repository usage and links to the canonical artefacts. Individual schemas define exact payloads.

---

## 14. Design and approval workflow

For each contract family:

1. Identify the requirement and authoritative source.
2. Confirm producer, consumer, ownership and first-release status.
3. Review existing artefacts and identify conflicts or gaps.
4. Propose the canonical structure and semantics.
5. Review examples and edge cases with the owner.
6. Define versioning and compatibility impact.
7. Add validation and consumer tests.
8. Update the README, changelog and traceability references.
9. Only then mark the contract approved/stable.

Do not create large speculative catalogues in one step. Work incrementally, review one contract family at a time and keep unresolved details visible.

---

## 15. Initial work sequence

The recommended order is:

1. Reconcile actual repository contents against this PRD and README.
2. Establish core identifiers and enums: exchange, instrument, timeframe, operation/task states, data quality and pattern maturity.
3. Define candle, raw-data-reference and provider-operation contracts.
4. Define scan-definition and pattern-detection contracts.
5. Define common error and correlation metadata.
6. Define API–Jobs command/task/event envelopes and the approved event catalogue.
7. Define API-facing response DTOs required by the Frontend.
8. Add generated Python/TypeScript types, validation tooling and cross-repository tests.
9. Establish release/version pinning and changelog workflow.

This sequence is a plan, not approval of any existing proposed field names or event names.

---

## 16. Open items and dependencies

The following must be resolved in the relevant PRDs or contract design before the affected artefact is marked stable:

- O-08: exact public API routes, request/response schemas, pagination, HTTP status mapping, idempotency-key behaviour, OpenAPI publication, public/internal error taxonomy and correlation metadata.
- O-09: canonical market-data correction/version semantics and lineage.
- O-23: migration governance and operational implementation details, including the table/role ownership matrix.
- Provider-operation and raw-data handoff: exact lifecycle states, batch boundaries, raw reference metadata and failure taxonomy.
- Pattern capability registry: exact representation of implemented, enabled, reserved, deferred and retired patterns.
- Timeframe semantics: provider-supported versus internally aggregated intervals and candle boundary/session rules.
- Task/event catalogue: naming, direction, producer/consumer, envelope, idempotency, retry, replay and compatibility.
- Contract package distribution and version-pinning strategy across the three repositories.
- Exact first-release public DTO inventory and data minimisation requirements.

An open item must not be silently decided by an individual schema.

---

## 17. Acceptance criteria

The Shared Contracts workstream is ready for implementation use when:

- Every first-release cross-repository exchange has an identified canonical contract.
- Contract ownership and producer/consumer direction are explicit.
- Reserved/deferred capabilities cannot be mistaken for implemented first-release features.
- API provider connectivity and raw-data ownership boundaries are preserved.
- API workflow control and Jobs execution ownership are preserved.
- Task/event semantics and reliable-delivery requirements are documented.
- Data provenance, quality and correction lineage are represented where required.
- Versioning and consumer compatibility are explicit.
- Python and TypeScript types are generated or otherwise kept in deterministic conformance with the canonical source.
- Automated validation and consumer contract tests pass.
- Relevant unresolved items are either closed or explicitly marked as non-blocking for the contracts being approved.

---

## 18. Related documents

- `../API/PRD/API-PRD.md` — API responsibilities, first-release scope, provider operations, database ownership and API–Jobs boundaries.
- `../API/PRD/API-Decision-Traceability.md` — confirmed API decisions and their traceability.
- `../API/PRD/API-Open-Items.md` — unresolved API design and implementation dependencies.
- `README.md` — Shared Contracts repository guide and current proposed structure.
- `Contract-Decision-Register.md` — ordered owner-question queue and settlement/verification tracker; it tracks open decisions but does not supersede this PRD or canonical contract artefacts.
- Parent AMI platform PRD — platform-wide product intent, subject to later confirmed decisions.

**Change control:** Any change to this PRD must be reviewed against the API PRD, Jobs PRD, parent platform PRD and confirmed owner decisions. The Shared Contracts PRD must not silently redefine service ownership or product scope.


**Missing candle intervals (owner-approved 2026-12-31):** AMI must preserve missing candle intervals as explicit data gaps. It must not generate or insert synthetic candles to fill gaps, including candles that copy the previous close into OHLC fields and assign zero volume. Missing intervals must remain distinguishable from valid candles with zero volume. Data completeness and any gap diagnostics must be represented separately from the candle records; downstream charts, indicators and scans must not treat a missing interval as an observed candle.
