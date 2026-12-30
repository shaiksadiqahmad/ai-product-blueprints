# market-intel-contracts

**Repo purpose:** Shared source of truth for cross-repo contracts.
No runtime business logic, no DB access, no HTTP endpoints, no UI.
Consumed by `market-intel-api`, `market-intel-jobs`, and `market-intel-frontend`.

**Version:** 1.0 (initial)
**Parent document:** AMIPlatform-PRD.md v1.0 (master specification)

---

## Decision tracking
- [Contract Decision Register](./Contract-Decision-Register.md) — the single queue of unresolved owner questions, confirmed settlements, status and document-verification history. Work through it one question at a time; update it and the affected canonical artefacts after every settlement.

## Provider-specific reference

- [Upstox Provider Reference](./Upstox-Provider-Reference.md) — Upstox-specific endpoints, request/response conventions, SDK surface, authentication, provider errors, rate limits and source register.
- This is a provider reference for the API integration boundary. It is **not** a provider-neutral shared contract and does not authorize Upstox SDK types or provider-specific DTOs in Jobs or Frontend.

---

## 1. Why this exists

Splitting the platform into three separate repos creates a cross-cutting concern that no single repo can own: **shared vocabulary**.

| Thing | Who needs it | Without a shared source |
|---|---|---|
| `pattern_type` enum (42 patterns) | Jobs (detector), API (scanner), Frontend (filter UI) | Silent string mismatches across repos |
| `pattern_state` enum | Jobs (state machine), API (scanner filter), Frontend (status badges) | States rendered with wrong semantics |
| `scan_definition` JSON schema | API (validates LLM output), Frontend (filter UI) | LLM output validated against one shape, UI submits another |
| Provider-operation and raw-data-reference contracts | API (provider operations and raw-data persistence), Jobs (bounded raw-data reads) | Jobs/API disagreement about durable provider work and data handoff |
| `PatternDetector` interface | Jobs (implements), future patterns | Contract drift when adding a pattern |
| Redis event names + payloads | API (publishes/consumes), Jobs (consumes/publishes) | Jobs silently never fires |
| DB migration ownership | API authors, Jobs applies | Schema mismatch on deploy |

This repo is the single source of truth for those. Every consumer pins an exact version of this package.

---

## 2. Repository layout

```
market-intel-contracts/
├── README.md                              ← this file
├── CHANGELOG.md                           ← semver release notes
├── enums/
│   ├── pattern_type.json                  ← 42 canonical pattern identifiers
│   ├── pattern_state.json                 ← developing → confirmed → …
│   ├── timeframe.json                     ← 1m through 1M
│   ├── sentiment.json                     ← positive / negative / neutral / mixed / uncertain
│   ├── impact_category.json               ← potentially_positive / … / uncertain
│   ├── alert_type.json                    ← 11 alert types
│   └── event_type.json                    ← 22 news event categories
├── schemas/
│   ├── candle.schema.json
│   ├── provider_operation.schema.json       ← API-owned provider operation contract
│   ├── raw_data_ref.schema.json              ← stable reference to API-persisted raw payload
│   ├── scan_definition.schema.json
│   ├── pattern_detection.schema.json
│   ├── news_article.schema.json
│   ├── analyst_research.schema.json
│   ├── event_impact.schema.json
│   └── ai_source_ref.schema.json
├── events/
│   └── redis_events.json                  ← event names + payload schemas
├── interfaces/
│   └── pattern_detector.py                ← Protocol definition
├── python/
│   ├── pyproject.toml
│   └── market_intel_contracts/
│       ├── __init__.py
│       ├── enums.py                       ← Python enums generated from enums/*.json
│       └── models.py                      ← Pydantic models generated from schemas/
├── typescript/
│   ├── package.json
│   ├── tsconfig.json
│   └── src/
│       ├── index.ts
│       ├── enums.ts                       ← TS enums generated from enums/*.json
│       └── types.ts                       ← TS types generated from schemas/
├── scripts/
│   ├── generate_python.py                 ← JSON Schema → Pydantic
│   ├── generate_typescript.py             ← JSON Schema → TS types
│   └── validate.py                        ← CI: validate all schemas + enums
└── tests/
    └── test_contracts.py
```

---

## 3. Canonical enums

### 3.1 `pattern_type.json` — 42 patterns

Every pattern emitted by the Jobs detector, accepted by the API scanner, and shown by the Frontend MUST use one of these identifiers. No ad-hoc strings anywhere.

```
HEAD_AND_SHOULDERS
INVERSE_HEAD_AND_SHOULDERS
DOUBLE_TOP
DOUBLE_BOTTOM
TRIPLE_TOP
TRIPLE_BOTTOM
BULLISH_FLAG
BEARISH_FLAG
BULLISH_PENNANT
BEARISH_PENNANT
RECTANGLE
CUP_AND_HANDLE
ASCENDING_TRIANGLE
DESCENDING_TRIANGLE
SYMMETRICAL_TRIANGLE
RISING_WEDGE
FALLING_WEDGE
BULLISH_ENGULFING
BEARISH_ENGULFING
HAMMER
INVERTED_HAMMER
SHOOTING_STAR
DOJI
MORNING_STAR
EVENING_STAR
PIERCING_PATTERN
DARK_CLOUD_COVER
ELLIOTT_WAVE_CANDIDATE
GARTLEY
BUTTERFLY
BAT
CRAB
WOLFE_WAVE
RSI_BULLISH_DIVERGENCE
RSI_BEARISH_DIVERGENCE
MACD_CROSSOVER
MA_CROSSOVER
BOLLINGER_SQUEEZE
VWAP_CONDITION
VOLUME_BREAKOUT
ATR_EXPANSION
SUPERTREND_CHANGE
```

**v1 implements the first 12** (master PRD §3.2). Other identifiers may be reserved for future compatibility, but their declaration does not make them available in the first release. API, Jobs and Frontend must consult the capability registry and release/maturity state before exposing a pattern as selectable, executable or supported. Do not build active filters or alerts around a detector that is not enabled and implemented.

### 3.2 `pattern_state.json`

```
DEVELOPING
NEAR_COMPLETION
NEAR_BREAKOUT
CONFIRMED
FAILED
INVALIDATED
EXPIRED
```

Rule (master PRD §3.2): `DEVELOPING` must never be rendered as `CONFIRMED`.

### 3.3 `timeframe.json`

```
1m, 3m, 5m, 10m, 15m, 30m, 45m, 1h, 2h, 4h, 1D, 1W, 1M
```

Distinguish provider-supported vs internally aggregated timeframes (master PRD §3.1).

### 3.4 `sentiment.json`

```
POSITIVE, NEGATIVE, NEUTRAL, MIXED, UNCERTAIN
```

### 3.5 `impact_category.json`

```
POTENTIALLY_POSITIVE, POTENTIALLY_NEGATIVE, MIXED, NEUTRAL, UNCERTAIN
```

### 3.6 `alert_type.json` (master PRD §10)

```
PATTERN_DEVELOPING
PATTERN_NEAR_COMPLETION
PATTERN_CONFIRMED
PATTERN_INVALIDATED
BREAKOUT_DETECTED
VOLUME_EXPANSION
INDICATOR_CROSSOVER
NEWS_AFFECTING_WATCHLIST
ANALYST_RATING_CHANGE
GLOBAL_EVENT
CUSTOM_SCANNER_MATCH
```

### 3.7 `event_type.json` (master PRD §3.5)

```
EARNINGS
REVENUE
PROFIT
MANAGEMENT_CHANGE
MERGERS_ACQUISITIONS
GOVERNMENT_POLICY
REGULATORY_CHANGE
CORPORATE_GOVERNANCE
LITIGATION
DEBT
FUNDRAISING
DIVIDEND
BUYBACK
PRODUCT_LAUNCH
CONTRACT_ORDER
COMMODITY_MOVEMENT
GEOPOLITICAL_DEVELOPMENT
INTEREST_RATE_DECISION
INFLATION
CURRENCY_MOVEMENT
TRADE_RESTRICTION
NATURAL_DISASTER
SUPPLY_CHAIN_DISRUPTION
```

---

## 4. Canonical task and event contracts

`events/redis_events.json` is the intended single source for approved task/event names, envelopes and payload schemas once each contract is reconciled and accepted. **The event names previously listed in this README are historical examples, not approved contracts.** The API PRD requires the complete API–Jobs task/event naming scheme to be redesigned during contract consolidation.

The contract design must preserve the confirmed boundaries:
- API owns workflow control, authorization, durable operation/workflow identity and user-facing lifecycle state.
- Jobs owns execution orchestration, stage progression, checkpoints and compute-heavy processing.
- A command/task requests work; an event records a fact that has occurred. Do not conflate them.
- PostgreSQL-backed workflow/task records are authoritative. Redis/Celery is transport, with at-least-once delivery, idempotent consumers, reliable publication, deduplication and controlled replay.
- Provider fetch commands and provider credentials remain API-owned. Jobs must not receive provider credentials or connect directly to providers.
- Live-tick distribution, automatic alert evaluation and news/analyst workflows are deferred from the first release; do not publish these as active first-release events.

**Naming rules (to be finalized with the event catalogue):**
- Use a consistent, documented naming convention and versioned payload schemas.
- Every command/event must identify its owner, producer, consumer, delivery/retry semantics and durable correlation/operation references.
- Breaking changes require a coordinated contract-version change and consumer upgrade.

---

## 5. Interfaces

### 5.1 Provider-operation and raw-data handoff contracts

Provider-specific adapters and provider connectivity are **API-owned**. The API alone authenticates to Upstox or any future market-data provider, enforces provider limits, fetches data and persists each original, unmodified provider response before exposing it downstream. Jobs does not implement a provider adapter, include provider SDKs, receive provider credentials or connect directly to a provider.

Shared Contracts defines the provider-neutral boundary between API and Jobs, including:
- Durable provider-operation identifiers and the provider-neutral operation lifecycle/request/result DTOs.
- Stable raw-data references (including raw data ID, parent operation/batch identity and non-secret provenance metadata).
- The metadata Jobs needs to retrieve API-persisted raw payloads from the shared database in bounded reads through its dedicated read-only role.
- Correlation, idempotency and error/status semantics needed for the API–Jobs handoff.

The exact schemas and event/task payloads must be specified against API-PRD §§3–5 and the relevant open items. This is a data/operation contract, not a provider adapter interface.

### 5.2 `interfaces/pattern_detector.py`

```python
from typing import Protocol

class PatternDetector(Protocol):
    """Every pattern detector implements this. Master PRD §3.2.
    Adding a pattern = register in pattern_definitions + implement this + tests."""

    pattern_type: str          # must be a value from enums/pattern_type.json
    version: str               # semver, stored on every detection row

    def detect(
        self,
        candles: list["Candle"],
        params: dict,
    ) -> "PatternDetection | None": ...
```

---

## 6. Schemas

Each JSON Schema is the source of truth for a payload shape. Python (Pydantic) and TypeScript types are **generated** from these — do not hand-edit generated files.

### 6.1 `candle.schema.json` (master PRD §3.1)

Required fields: `instrument_id`, `exchange`, `trading_symbol`, `timeframe`, `open_timestamp`, `open`, `high`, `low`, `close`, `volume`, `provider`, `ingestion_timestamp`, `quality_status`.
Optional: `open_interest`.
Timestamps are UTC ISO-8601; display conversion to Asia/Kolkata is a Frontend concern. Preserve source lineage and data-version references where applicable. The schema must distinguish original provider observations from normalized/canonical or derived candle data; it must not imply that Jobs can write or overwrite raw provider records. Exact correction/version semantics remain governed by the API PRD and O-09 until finalized.

### 6.2 `scan_definition.schema.json` (master PRD §3.3)

The exact shape the LLM must produce and the API scanner executes:

```json
{
  "exchange": ["NSE"],
  "universe": "EQUITY",
  "pattern": "INVERSE_HEAD_AND_SHOULDERS",
  "timeframe": "1D",
  "status": ["DEVELOPING", "NEAR_BREAKOUT"],
  "filters": {
    "volume_trend": "INCREASING",
    "price_near_neckline": true
  }
}
```

Every field is validated by the API before scan execution. The LLM must not emit arbitrary SQL or unknown enum values — validation rejects them.

### 6.3 `pattern_detection.schema.json` (master PRD §3.2)

Required: `instrument_id`, `pattern_type`, `timeframe`, `detection_timestamp`, `start_timestamp`, `end_timestamp`, `pattern_status`, `confidence`, `geometry_json`, `evidence_json`, `algorithm_version`, `input_data_version`.
`geometry_json` carries what the Frontend draws (swing points, trendlines, neckline, boundaries); `evidence_json` carries what the explanation panel shows (supporting criteria, failed criteria, invalidation conditions).

### 6.4 `news_article.schema.json` (master PRD §3.5)

Required: `id`, `provider`, `title`, `original_url`, `publication_timestamp`, `ingestion_timestamp`, `event_type`, `sentiment`, `relevance_score`, `licensing_metadata`.

### 6.5 `analyst_research.schema.json` (master PRD §3.6)

Required: `id`, `instrument_id`, `research_provider`, `publication_timestamp`, `rating`, `target_price`, `source_permissions`.
Optional: `analyst_name`, `previous_target_price`, `previous_rating`, `report_url`.
Never fabricate `rating` or `target_price` — schema-level constraint: `target_price` is nullable, never defaulted.

### 6.6 `event_impact.schema.json` (master PRD §3.7)

Required: `id`, `instrument_id`, `event_id`, `potential_impact`, `confidence`, `rationale`, `assessment_timestamp`, `methodology_version`.
`rationale` must include uncertainty and contradictory evidence — enforced by required `limitations: string[]` field.

### 6.7 `ai_source_ref.schema.json` (master PRD §8.3)

Every AI response includes a `source_refs[]` array where each entry declares:

```json
{
  "kind": "verified_data" | "published_news" | "published_analyst_research" | "algorithmic_technical_analysis" | "ai_interpretation",
  "source_id": "…",
  "source_type": "candle | pattern | news | analyst | event | …",
  "url": "…",
  "timestamp": "…"
}
```

The Frontend renders these visually distinct.

---

## 7. How consumers use this package

Three consumption modes — pick one and stay consistent across all three repos.

### Option A — Git submodule (simplest, no publishing)

```bash
# In api / jobs / frontend repos:
git submodule add ../market-intel-contracts contracts
# Pin to a tag:
cd contracts && git checkout v1.2.0
```

Pros: no registry, no publish step. Cons: submodule bumps are manual.

### Option B — Path dependency in local monorepo workspace (best for single developer)

Each repo's `pyproject.toml` / `package.json` points to a local path:

```toml
# python (api, jobs)
[project]
dependencies = ["market-intel-contracts @ file:///${PROJECT_ROOT}/../market-intel-contracts/python"]

# typescript (frontend)
{
  "dependencies": {
    "market-intel-contracts": "file:../market-intel-contracts/typescript"
  }
}
```

Pros: zero friction, atomic changes. Cons: requires all repos checked out side-by-side.

### Option C — Published package (best when CI / multiple machines)

Publish `market-intel-contracts` to a private registry (GitHub Packages, npm private, or PyPI private), then:

```
pip install market-intel-contracts==1.2.0
npm install @your-org/market-intel-contracts@1.2.0
```

Pros: clean version pinning, CI-friendly. Cons: publish step per release.

**Recommendation for your 3-repo setup:** start with **Option B** (local path dependency) — fastest. Move to Option C when you have CI or a second machine.

---

## 8. Versioning policy

Semver (`MAJOR.MINOR.PATCH`).

| Change | Bump | Who must upgrade |
|---|---|---|
| New enum value (e.g. new `pattern_type`) | MINOR | Optional — old consumers keep working |
| New optional field in a schema | MINOR | Optional |
| New event name | MINOR | Optional |
| New interface method | MAJOR | All consumers, atomically |
| Rename / remove enum value | MAJOR | All consumers, atomically |
| Rename / remove event | MAJOR | All consumers, atomically |
| Type change / required field added to existing schema | MAJOR | All consumers, atomically |
| Schema field rename | MAJOR | All consumers, atomically |

Every release updates `CHANGELOG.md`. A `MAJOR` bump is a coordinated upgrade across all three consumer repos — never merge a breaking change to one consumer without the others ready.

---

## 9. Contribution workflow

1. Open a PR in this repo.
2. Add or change the enum/schema/event/interface.
3. Run `scripts/validate.py` — checks every JSON file against its meta-schema, checks no duplicate identifiers.
4. Run `scripts/generate_python.py` and `scripts/generate_typescript.py` — regenerates typed files. Commit the generated files.
5. Update `CHANGELOG.md`.
6. Bump version in `python/pyproject.toml` and `typescript/package.json` (same version).
7. Tag `vX.Y.Z`.
8. In each consumer repo, bump the pinned version and run tests.

CI in this repo:
- Validate all JSON schemas (`jsonschema`).
- Validate enum files have no duplicates.
- Regenerate Python + TypeScript and assert the generated files match what's committed (no drift).
- Run the contract tests in `tests/`.

---

## 10. Contract tests

`tests/test_contracts.py` asserts:
- All enum values match between `python/market_intel_contracts/enums.py`, `typescript/src/enums.ts`, and the source JSON.
- All schemas round-trip through Pydantic and TS `tsc` without errors.
- Every Redis event name in `events/redis_events.json` has a corresponding payload schema.
- The `pattern_type` enum count matches master PRD §3.2 (42 total, first 12 flagged as `v1_implemented: true`).

Any consumer repo's CI should also import this test suite, so a contract change can't land without consumers passing it.

---

## 11. What is NOT in this repo

- No database access or migrations. API owns schema/migration authority; migrations run through a dedicated deployment step. Jobs never applies migrations.
- No HTTP endpoints.
- No provider credentials, provider SDKs or broker/provider adapters. API owns provider connectivity; this repository defines only provider-neutral cross-service data/operation contracts.
- No pattern implementations (Jobs owns those; only the shared detector contract and identifiers live here).
- No business logic.
- No user-facing code.
- No implication that deferred capabilities (live ticks, automatic alert evaluation, news, analyst research or global-event intelligence) are active in the first release merely because future schemas/enums are present.

If a change doesn't affect more than one repo, it doesn't belong here.

---

## 12. Ticket seeds

1. Bootstrap repo + JSON schema meta-validation + CI.
2. `enums/pattern_type.json` + Python enum generation + TS enum generation.
3. `enums/pattern_state.json`, `timeframe.json`, `sentiment.json`, `impact_category.json`, `alert_type.json`, `event_type.json`.
4. `schemas/candle.schema.json` + generated Pydantic + TS types.
5. `schemas/scan_definition.schema.json` (the LLM contract from master PRD §3.3).
6. `schemas/pattern_detection.schema.json` + `geometry_json`/`evidence_json` shape.
7. `schemas/news_article.schema.json`, `analyst_research.schema.json`, `event_impact.schema.json`.
8. `schemas/ai_source_ref.schema.json` (the source-grounding contract from master PRD §8.3).
9. `events/redis_events.json` + payload schemas + cross-check test.
10. Provider-operation/raw-data-reference schemas and `interfaces/pattern_detector.py`; do not define a Jobs-owned provider adapter Protocol.
11. `scripts/generate_python.py`, `scripts/generate_typescript.py`, `scripts/validate.py`.
12. `tests/test_contracts.py` + wire into CI.
13. Versioning + CHANGELOG + tag `v1.0.0`.
14. Write short consumer integration snippets in `README.md` for api / jobs / frontend.

---

## 13. Reference: which repo consumes what

| Contract | API | Jobs | Frontend |
|---|---|---|---|
| `pattern_type` enum | ✓ scan filter | ✓ detector output | ✓ filter UI |
| `pattern_state` enum | ✓ scanner filter | ✓ state machine | ✓ status badges |
| `scan_definition` schema | ✓ validates LLM output | — | ✓ filter UI builds |
| `candle` schema | ✓ candle endpoint | ✓ ingestion output | ✓ chart data |
| `pattern_detection` schema | ✓ detection endpoint | ✓ detector output | ✓ chart annotations |
| Provider-operation and raw-data-reference contracts | ✓ owns provider operations and raw persistence | ✓ consumes references and reads raw payloads with restricted read-only access | — |
| `PatternDetector` Protocol | — | ✓ implements per pattern | — |
| Redis event names | ✓ publishes/consumes | ✓ consumes/publishes | — (WS only) |
| `ai_source_ref` schema | ✓ AI responses | — | ✓ renders labeled sources |
