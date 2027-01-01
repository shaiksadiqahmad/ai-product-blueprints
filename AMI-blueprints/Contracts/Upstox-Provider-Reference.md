# Upstox Provider Reference

**Document:** Upstox Provider Reference  
**Version:** 0.1.1 — Historical Candle V3 SDK/schema verification  
**Status:** Working reference; endpoint coverage is intentionally incremental  
**Last reviewed:** 2027-01-01  
**Applies to:** AMI API (.NET) — first provider integration  
**Companion documents:** `Contracts-PRD.md`, `API/PRD/API-PRD.md`, `API/PRD/API-Open-Items.md`

---

## 1. Purpose and authority

This document records the Upstox-specific external interface that AMI's .NET API integrates with: official API endpoint families, HTTP request/response conventions, authentication, provider field names/types, SDK namespaces/methods/models, provider enums, error responses, quotas and source references.

It is a **provider reference**, not an AMI shared contract and not an implementation architecture specification.

Authority for provider facts, in descending order:

1. Current official Upstox endpoint documentation for that endpoint.
2. Official Upstox .NET SDK source/package for the SDK-specific surface.
3. Official Upstox general API documentation (request, response, authentication, error and rate-limit rules).
4. The attached `UpstoxApi-Integration.md` guide as a secondary working aid only.

If the attached guide conflicts with current official documentation or SDK source, record the conflict and follow the official source. Do not silently copy guide assumptions into AMI design.

### 1.1 Evidence labels

| Label | Meaning |
|---|---|
| **Verified — official docs** | Checked against current Upstox developer documentation on the review date. |
| **Verified — SDK source/package** | Checked against official SDK repository source or NuGet package metadata. |
| **Guide claim — not independently verified** | Appears in the attached guide but has not been confirmed against the current official endpoint docs/SDK. |
| **Open validation** | Requires endpoint-level or runtime verification before implementation. |

A verified provider fact is not automatically an AMI product decision.

---

## 2. AMI integration boundary

The following decisions are confirmed in the AMI API PRD:

- AMI API is implemented in **.NET**.
- The API is the only AMI component that authenticates to or communicates directly with Upstox.
- The API uses the official Upstox .NET SDK directly for operations supported by the SDK.
- SDK/provider models, enums, authentication types, exceptions and transport details remain inside the API's Upstox integration boundary.
- The API maps provider models to and from AMI-owned, provider-neutral contracts.
- Shared Contracts must not reference the Upstox SDK or contain Upstox credentials/provider DTOs.
- Jobs does not use the Upstox SDK and does not connect directly to Upstox.
- API persists original, unmodified provider responses in raw-provider storage before publishing provider-neutral raw-data references for Jobs.

This document may describe Upstox DTOs in detail. Those DTOs must not be copied into the canonical Shared Contracts schemas as provider-specific public types.

---

## 3. SDK identity and version tracking

### 3.1 Official SDK

| Property | Verified information |
|---|---|
| Repository | https://github.com/upstox/upstox-dotnet |
| NuGet package | `upstox-dotnet-sdk` |
| Root namespace in source | `UpstoxClient` |
| API namespace | `UpstoxClient.Api` |
| Model namespace | `UpstoxClient.Model` |
| Client namespace | `UpstoxClient.Client` |
| Extension namespace | `UpstoxClient.Extensions` |
| SDK style | Generated .NET API client with API interfaces, model classes and response interfaces |
| Target framework in repository project file reviewed | `.NET 8.0` |

### 3.2 Version discrepancy to resolve at implementation baseline

The public NuGet package page returned version **2.8.0** during this review. The official repository's current `master` project file declares `<Version>2.9.0</Version>`. The repository README and older release metadata may show earlier versions.

Do not infer that a repository project-file version is already published to NuGet. Before creating AMI's package lock/baseline:

1. Check the NuGet Gallery version actually available at that time.
2. Check the matching Git tag/release and source commit.
3. Confirm that the package contains the required V3 APIs and models.
4. Pin the selected package version explicitly and record it in AMI's dependency inventory.

**No final package version is approved by this reference document.**

### 3.3 Verified SDK surface for historical candles

Official .NET example and source show:

- API interface: `IHistoryV3Api`
- API class: `HistoryV3Api`
- Historical range method: `GetHistoricalCandleDataWithFromDateAsync(...)`
- Historical response model: `GetHistoricalCandleResponse`
- Intraday response model: `GetIntraDayCandleResponse`
- API response interfaces include typed success and error status accessors; the generated API interface declares response types for 200, 400, 405, 422, 423, 429 and 500 for these operations in the source reviewed.

Example from the official .NET sample:

```csharp
using UpstoxClient.Api;
using UpstoxClient.Client;
using UpstoxClient.Extensions;
using UpstoxClient.Model;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.DependencyInjection;

var host = Host.CreateDefaultBuilder()
    .ConfigureApi((context, services, options) =>
    {
        options.AddTokens(new OAuthToken("{your_access_token}"));
    })
    .Build();

await host.StartAsync();

var api = host.Services.GetRequiredService<IHistoryV3Api>();

var response = await api.GetHistoricalCandleDataWithFromDateAsync(
    instrumentKey: "NSE_EQ|INE669E01016",
    unit: "minutes",
    interval: 1,
    toDate: "2024-12-04",
    fromDate: "2024-11-28");

await host.StopAsync();
```

This is a provider SDK usage example, not an AMI API controller or Shared Contracts example.

---

## 4. Authentication and request conventions

### 4.1 OAuth 2.0 authorization-code flow

**Verified — official docs.** Upstox documents OAuth 2.0 authorization code flow:

1. Redirect the user to the Upstox authorization page.
2. User authenticates on Upstox.
3. Upstox redirects to the registered callback URI with a single-use authorization code.
4. The backend exchanges that code for an access token.
5. The API uses the access token in subsequent provider calls.

Important documented inputs include:

- `client_id`: Upstox API key.
- `client_secret`: Upstox API secret; server-side only.
- `redirect_uri`: must match the registered URI.
- `response_type`: `code`.
- `state`: optional caller state returned by Upstox.
- `code`: single-use authorization code returned to the callback.

Authorization URLs and token exchange are provider concerns. AMI's own user authentication/session model is separate.

### 4.2 REST request conventions

General Upstox request shape:

- HTTPS endpoint under the documented API host and version.
- HTTP method as documented per endpoint: GET, POST, PUT or DELETE.
- `Accept: application/json`.
- `Authorization: Bearer {access_token}` for protected endpoints.
- `Content-Type: application/json` for JSON request bodies.
- Some endpoints use form-urlencoded data; follow the individual endpoint specification.
- Path and query values must be URL encoded.

Do not assume every endpoint uses the same API version. Upstox currently exposes a mixture of v2 and v3 endpoint paths.

### 4.3 Token types and expiry

The attached guide describes live access tokens, analytics tokens and sandbox tokens. Current authentication and token-generation documentation must be consulted for the exact supported token type, eligibility, expiry and endpoint permissions at implementation time.

**Open validation:** do not adopt the guide's token expiry values, static-IP assumptions or one-flag environment-routing logic as universal rules without checking the current official token documentation and each endpoint's access requirements.

Never log access tokens, refresh tokens, client secrets, authorization codes or raw authentication headers.

---

## 5. Standard response and error conventions

### 5.1 Success response envelope

**Verified — official docs.** Upstox documents a common success envelope for many REST endpoints:

```json
{
  "status": "success",
  "data": {
    "key": "value"
  }
}
```

Some endpoints return an array under `data`; others return an object. The exact nested response structure is endpoint-specific. Do not assume every response uses a single-object payload.

### 5.2 Error response handling

Upstox documents HTTP errors including:

| HTTP status | Provider meaning |
|---:|---|
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 406 | Not Acceptable |
| 410 | Gone |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 503 | Service Unavailable |

Common provider error codes currently listed by Upstox include:

| Error code | Provider description |
|---|---|
| `UDAPI10000` | Request not supported/recognized by Upstox API |
| `UDAPI100016` | Invalid credentials |
| `UDAPI10005` | Rate limit exceeded |
| `UDAPI100015` | API version does not exist |
| `UDAPI100050` | Invalid token |
| `UDAPI100067` | API not permitted with an extended token |
| `UDAPI100036` | Invalid input |
| `UDAPI100038` | Invalid input |
| `UDAPI100073` | Client ID inactive |
| `UDAPI100500` | Unexpected provider error |

The endpoint's own 4XX documentation may add endpoint-specific codes. The common list is not a complete error catalogue.

### 5.3 AMI mapping rule

The API must preserve enough provider error detail for diagnosis while returning AMI's own stable error contract to Frontend/consumers.

- Preserve provider HTTP status, provider error code, safe provider message, endpoint/operation identity and correlation metadata in restricted diagnostics.
- Map to an AMI machine-readable error code and safe public message.
- Never expose provider stack traces, tokens, secrets or internal SDK exception details to Frontend.
- Do not make public AMI status codes identical to Upstox statuses by assumption.
- Distinguish provider throttling, invalid credentials, invalid instrument, unavailable provider, unsupported capability and malformed response.

The exact AMI public/internal taxonomy remains governed by API PRD O-08.

---

## 6. AMI-relevant Upstox endpoint catalogue

This is a first-pass capability catalogue. Individual request and response schemas must be completed from each linked official endpoint page and the pinned SDK version before implementation.

### 6.1 First-release integration candidates

| Upstox capability | Endpoint family / documented path | AMI use | Initial status |
|---|---|---|---|
| OAuth login | `/v2/login/authorization/dialog` | Connect the owner's Upstox account | Required |
| OAuth token exchange | `/v2/login/authorization/token` | Obtain API access token | Required |
| Instrument master | Official BOD JSON instrument files | Resolve NSE/BSE instrument keys and metadata | Required |
| Historical Candle V3 | `GET /v3/historical-candle/{instrument_key}/{unit}/{interval}/{to_date}/{from_date}` | Historical ingestion/backfill | Required |
| Intraday Candle V3 | `GET /v3/historical-candle/intraday/{instrument_key}/{unit}/{interval}` | Current-day candle retrieval where needed | Required/confirm workflow |
| OHLC Quotes V3 | `GET /v3/market-quote/ohlc` | Snapshot/current OHLC quote support | Candidate |
| LTP Quotes V3 | `GET /v3/market-quote/ltp` | Latest-price snapshot support | Candidate |
| Full Market Quotes V3 | `GET /v3/market-quote/quotes` | Quote snapshot and additional fields | Candidate |
| Market holidays | `/v2/market/holidays` and date-specific form | Exchange calendar | Required |
| Market timings | `/v2/market/timings/{date}` | Session calendar | Required |
| Market status | `/v2/market/status/{exchange}` | Market state awareness | Candidate |

The exact HTTP method, path/query/body parameters, response model and SDK method must be confirmed endpoint by endpoint. Do not treat the shorthand paths above as complete OpenAPI definitions.

### 6.2 Later or deferred provider capabilities

| Upstox capability family | AMI relevance | Initial AMI treatment |
|---|---|---|
| Market Data Feed WebSocket V3 | Live ticks and subscription updates | Deferred from first-release processing; retain provider reference |
| Portfolio holdings and positions | Account-specific display/context | Not required for market-wide technical scanning |
| Funds, margins and charges | Account/trading context | Deferred |
| Orders and GTT | Trade execution | Out of scope for AMI first release; AMI is not an execution/trading system |
| Options contracts and option chain | Derivatives analysis | Later phase unless scope changes |
| Expired instruments | Historical derivatives/backtesting | Later phase; Upstox Plus access may be required |
| Fundamentals | Company and financial data | Later release |
| News | News-driven intelligence | Deferred |
| Mutual funds and IPO | Unrelated to first-release technical-equity scanner | Out of scope |
| FII/DII and market information endpoints | Broader market context | Evaluate separately if product scope requires |

This table classifies AMI product relevance; it does not claim that every listed capability is currently enabled for the owner's Upstox app or subscription.

---

## 7. Historical Candle V3 — detailed provider contract

**Verified — official docs.** Historical Candle V3 is the primary historical market-data endpoint for AMI's first-release two-year, one-minute source-history target. AMI derives larger supported timeframes locally from this one-minute source series.

### 7.1 Endpoint

- Method: `GET`
- Path: `/v3/historical-candle/{instrument_key}/{unit}/{interval}/{to_date}/{from_date}`
- Host: `https://api.upstox.com`
- Authentication: Bearer access token.
- `to_date`: required, inclusive, `YYYY-MM-DD`.
- `from_date`: optional, `YYYY-MM-DD`.

### 7.2 Path parameters

| Parameter | Type | Required | Documented values/meaning |
|---|---|---:|---|
| `instrument_key` | string | Yes | Unique Upstox instrument identifier |
| `unit` | string | Yes | `minutes`, `hours`, `days`, `weeks`, `months` |
| `interval` | integer-like path value | Yes | Minutes: 1–300; hours: 1–5; days/weeks/months: 1 |
| `to_date` | string | Yes | Inclusive end date, `YYYY-MM-DD` |
| `from_date` | string | No | Start date, `YYYY-MM-DD` |

### 7.3 Historical availability and maximum request window

| Unit | Interval range | Historical availability | Maximum retrieval window |
|---|---|---|---|
| Minutes | 1–300 | From January 2022 | 1 month for 1–15 minute intervals; 1 quarter for intervals above 15 minutes |
| Hours | 1–5 | From January 2022 | 1 quarter |
| Days | 1 | From January 2000 | 1 decade |
| Weeks | 1 | From January 2000 | No limit stated |
| Months | 1 | From January 2000 | No limit stated |

For AMI's one-minute source series, Upstox documents minute history as available from January 2022 and limits each request for 1–15 minute intervals (including 1-minute candles) to a maximum one-month retrieval window. A two-year initial backfill therefore requires approximately 24 consecutive monthly request windows per instrument (with exact boundaries constructed to avoid overlap or omission), not one two-year request. These batches form one AMI historical-data operation and must be coordinated by the API's shared Upstox rate limiter with bounded retries and fairness controls. The published historical endpoint currently lists 50 requests/second, 500/minute and 2,000 per 30 minutes; revalidate quotas and account entitlements before implementation. The January 2022 availability date means a two-year period is within the currently documented overall history horizon as of this review, but it does not guarantee complete data for every instrument: listing date, instrument eligibility, provider-side gaps, entitlement and future documentation changes must be checked. Preserve/report incomplete ranges rather than claiming two years were fetched when they were not. AMI's two-year target is a local fetch/retention target; its configurable retention design must allow a future increase beyond two years. The API's durable operation design remains authoritative for batching, retry and raw-response persistence.

### 7.4 Candle response shape

Provider response example:

```json
{
  "status": "success",
  "data": {
    "candles": [
      [
        "2025-01-01T00:00:00+05:30",
        53.1,
        53.95,
        51.6,
        52.05,
        235519861,
        0
      ]
    ]
  }
}
```

Each candle is an ordered array with the following documented positions:

| Index | Provider value | Meaning |
|---:|---|---|
| 0 | timestamp string | Candle start timestamp; example uses ISO-8601 with `+05:30` offset |
| 1 | number | Open |
| 2 | number | High |
| 3 | number | Low |
| 4 | number | Close |
| 5 | number | Volume |
| 6 | number | Open interest |

Open interest is present in the documented candle tuple; its business relevance depends on instrument type. Do not assume it is meaningful for ordinary cash-equity instruments.

Important: this is a positional array, not an object with named OHLC fields. The API must map positions deliberately and validate tuple length/types before canonicalisation. Preserve the original response unmodified in raw storage.

### 7.5 SDK mapping

Official .NET SDK source reviewed:

- `UpstoxClient.Api.IHistoryV3Api`
- `GetHistoricalCandleDataWithFromDateAsync`
- `UpstoxClient.Model.GetHistoricalCandleResponse`
- `UpstoxClient.Model.HistoricalCandleData`

The SDK API response interface exposes typed handling for success and selected error statuses. Exact generated method overloads and model properties must be taken from the pinned package/source tag, not copied from this working reference.

### 7.6 Relevant endpoint errors

The V3 intraday documentation lists instrument-key and interval validation errors including `UDAPI1021`, `UDAPI100011`, `UDAPI1146` and `UDAPI1147`. The historical V3 page must be checked for its own current endpoint-specific error table when the full endpoint entry is completed.

---

## 8. Intraday Candle V3 — detailed provider contract

**Verified — official docs.**

- Method: `GET`
- Path: `/v3/historical-candle/intraday/{instrument_key}/{unit}/{interval}`
- Supported units: `minutes`, `hours`, `days`.
- Minutes interval: 1–300.
- Hours interval: 1–5.
- Days interval: 1.
- Returns OHLCV and open-interest values in the same positional candle-array pattern as the historical V3 response.
- The endpoint returns current-trading-day data; use the Market Data Feed for live price updates rather than repeatedly polling this endpoint.
- Standard API rate limit applies.

SDK mapping from source reviewed:

- `UpstoxClient.Api.IHistoryV3Api`
- `GetIntraDayCandleDataAsync`
- `UpstoxClient.Model.GetIntraDayCandleResponse`
- `UpstoxClient.Model.IntraDayCandleData`

The older v2 intraday endpoint is marked deprecated in current documentation. Prefer V3 for new integration work unless a specific compatibility reason is documented.

---

## 9. Instrument master

**Verified — official docs.**

Upstox publishes instrument files including beginning-of-day (BOD) instruments, mutual-fund instruments, MTF, MIS, suspended instruments and global instruments.

The official documentation recommends using `instrument_key` as the unique instrument identifier. It warns that `exchange_token` may be reused by an exchange for another instrument after expiry.

A documented BOD instrument example includes fields such as:

- `segment`
- `name`
- `exchange`
- `isin`
- `instrument_type`
- `instrument_key`
- `lot_size`
- `freeze_quantity`
- `exchange_token`
- `tick_size`
- `trading_symbol`
- `short_name`
- `security_type`
- `cas_eligible`

Example:

```json
{
  "segment": "NSE_EQ",
  "name": "JOCIL LIMITED",
  "exchange": "NSE",
  "isin": "INE839G01010",
  "instrument_type": "EQ",
  "instrument_key": "NSE_EQ|INE839G01010",
  "lot_size": 1,
  "freeze_quantity": 100000.0,
  "exchange_token": "16927",
  "tick_size": 5.0,
  "trading_symbol": "JOCIL",
  "short_name": "JOCIL",
  "security_type": "NORMAL",
  "cas_eligible": true
}
```

AMI must not assume that every BOD row is an active ordinary equity. The platform universe rules (active NSE/BSE ordinary equities, including SME) require AMI-side eligibility filtering and instrument classification. The provider's file is an input source, not the final AMI universe definition.

**Open validation:** exact downloadable file URLs, compression, refresh cadence, full field inventory, suspended/security status semantics, SME identification and delisted/inactive handling must be confirmed against the current Instruments page and actual file content during instrument-master implementation.

---

## 10. Quotes V3 and market snapshots

The official endpoint pages identify:

- LTP Quotes V3: `/v3/market-quote/ltp`
- OHLC Quotes V3: `/v3/market-quote/ohlc`
- Full Market Quotes V3: `/v3/market-quote/quotes`
- Option Greeks V3: `/v3/market-quote/option-greek`

Current documented limits allow up to 500 instrument keys per LTP/OHLC/full-quote request and up to 50 keys per Option Greeks request.

OHLC Quotes V3 documents fields including `live_ohlc`, `prev_ohlc`, `volume` and `ts`. Full Market Quotes V3 adds closing-auction-session fields and other market snapshot fields.

The detailed query parameter syntax, exact response DTOs, nullability and SDK method mappings are open for endpoint-by-endpoint completion. Do not infer them from the endpoint path alone.

---

## 11. Market Data Feed V3 — deferred capability reference

**Verified — official docs.**

The V3 market-data feed:

- Uses a WebSocket connection.
- Uses Protobuf-encoded binary messages; the official `.proto` definition is required for decoding.
- Uses an authorization endpoint/redirect flow.
- Supports subscription methods including `sub`, `change_mode` and `unsub`.
- Supports modes `ltpc`, `option_greeks`, `full` and `full_d30`.

Current documented limits:

| Limit | Standard | Upstox Plus |
|---|---:|---:|
| Connections per user | 2 | 5 |
| LTPC instrument keys | Up to 5,000 | Up to 5,000 |
| Option Greeks instrument keys | Up to 3,000 | Up to 3,000 |
| Full instrument keys | Up to 2,000 | Up to 2,000 |
| Full D30 | Not available | Up to 50 |

The feed documentation also describes combined subscription limits when multiple modes are used. The API must enforce the exact current combined limits rather than treating each individual maximum as simultaneously available.

The AMI first release defers live tick processing/distribution and live candle construction. This section is reference material only; it does not activate the feature or alter the release scope.

---

## 12. Rate limits and operational constraints

Current official rate-limit documentation states:

| API group | Per second | Per minute | Per 30 minutes |
|---|---:|---:|---:|
| Standard APIs (including historical candles) | 50 | 500 | 2,000 |
| Regular algo order APIs (shared order limit) | 10 | 500 | 2,000 |
| SEBI-registered algo order APIs | 50 | 500 | 2,000 |
| Payout read | 10 | 500 | 2,000 |
| Payout write | 1 | 10 | 300 |
| IPO application | 1 | 10 | 300 |
| TOTP login token request | 1 | 10 | 60 |

These quotas are provider facts and may change. Re-check them during implementation and production-readiness review.

AMI integration requirements:

- Centralise rate-limit enforcement in the API provider integration.
- Do not let independent API modules bypass the shared provider quota controller.
- Respect provider responses for throttling and any retry guidance/headers.
- Use bounded retries with backoff and jitter where safe.
- Do not retry non-idempotent operations blindly.
- Backfill batching must account for per-second, per-minute and rolling 30-minute windows.
- Persist provider operation state and raw batches as required by the API PRD.

---

## 13. Sandbox

**Verified — official docs.**

Upstox documents phased sandbox rollout and lists the following sandbox-enabled order APIs:

- Place Order
- Place Order V3
- Place Multi Order
- Modify Order
- Modify Order V3
- Cancel Order
- Cancel Order V3

The sandbox documentation says sandbox tokens are for sandbox orders and describes a 30-day validity period. The list of sandbox-enabled endpoints may change; verify the flag on the individual endpoint page before relying on sandbox support.

**Correction to the attached guide:** the guide's blanket instruction that all read endpoints must use live/analytics credentials whenever a sandbox flag is enabled is not established as a universal current Upstox rule by the sandbox documentation reviewed here. Sandbox support must be decided per endpoint using the current sandbox-enabled marker and token/host requirements. Do not implement a single global routing rule until the exact required behavior has been verified.

The official SDK exposes sandbox configuration in its documented setup examples. The precise SDK behavior and supported endpoint coverage must be verified for the pinned package.

---

## 14. First-pass discrepancy register: attached guide vs current official sources

| Topic | Attached guide | Current official evidence reviewed | AMI treatment |
|---|---|---|---|
| SDK version | Mentions 2.2.0 in guide context | NuGet page showed 2.8.0; current repository project file declares 2.9.0 | Resolve published package/tag before pinning |
| Sandbox scope | States sandbox supports only place/modify/cancel; says reads use live/analytics credentials even when sandbox flag is true | Current sandbox page lists place, place v3, multi-place, modify v2/v3 and cancel v2/v3; phased rollout | Endpoint-by-endpoint sandbox capability; do not adopt global routing assertion |
| Historical V3 | Guide lists V3 history | Current official docs specify expanded units and bounded windows | Use V3 for initial five-minute history |
| Intraday V3 | Guide lists V3 intraday | Current official docs specify minutes/hours/days; old v2 page is deprecated | Prefer V3 |
| Feed limits | Guide cites five connections | Official rate-limit docs specify standard 2, Plus 5; separate mode subscription limits | Record plan-specific limits |
| Provider architecture | Guide proposes a standalone Onion Architecture and provider interfaces in Application | AMI decision says API owns provider connectivity; SDK is used within API integration boundary | Do not transplant guide's separate solution architecture |
| Endpoint catalogue | Guide provides a broad all-API list | Individual current docs are authoritative and endpoint surfaces evolve | Maintain this catalogue by endpoint evidence, not by guide copy |

---

## 15. Endpoint contract completion template

For every endpoint AMI actually intends to call, complete one entry with:

1. Provider capability and AMI use case.
2. Official documentation URL and last-checked date.
3. HTTP method, host, exact path and API version.
4. Authentication/token type and sandbox availability.
5. Path parameters, query parameters and required headers.
6. Request body schema, field types, enums, defaults and validation constraints.
7. Success HTTP status and complete response body schema.
8. Error HTTP statuses and endpoint-specific provider error codes.
9. Pagination, maximum batch size, date-window limits and rate limits.
10. SDK API interface/class, exact method signature and model types for the pinned package.
11. Mapping notes from provider DTO to AMI provider-neutral/internal representation.
12. Raw-payload preservation requirements and sensitive-field handling.
13. Retryability/idempotency considerations.
14. Unit/integration test cases, including malformed and partial provider responses.

Do not mark an endpoint verified merely because it appears in the SDK. Confirm that the current endpoint documentation and SDK version agree.

---

## 16. Open validation items

| ID | Item | Why it remains open |
|---|---|---|
| UPX-01 | Pin exact published .NET SDK version and source tag | NuGet version and repository project-file version differ |
| UPX-02 | Inventory all SDK API interfaces and exact method signatures required by AMI | Must be tied to pinned package |
| UPX-03 | Complete full Historical Candle V3 response/error schema | Positional tuple, endpoint errors and SDK model properties need full field-level verification |
| UPX-04 | Complete Intraday Candle V3 response/error schema | Same tuple/model verification |
| UPX-05 | Verify instrument master download URLs, file variants, fields and update cadence | File content and eligibility semantics need implementation-level inspection |
| UPX-06 | Complete LTP/OHLC/full quote request/response schemas and SDK mappings | Candidate APIs not yet selected as required |
| UPX-07 | Verify token lifecycle, analytics-token permissions, expiry and static-IP constraints | Must follow current authentication/token docs and selected endpoint scopes |
| UPX-08 | Verify sandbox behavior and SDK configuration for every endpoint actually used | Sandbox rollout is endpoint-specific and evolving |
| UPX-09 | Complete provider error catalogue and API-to-AMI mapping | Common errors are not exhaustive |
| UPX-10 | Verify combined WebSocket subscription limits if/when live feed is brought into scope | Live feed is deferred |
| UPX-11 | Verify exact Upstox support and data entitlement for the full NSE/BSE active ordinary-equity universe including SME | Provider instrument universe may not match AMI eligibility rules exactly |

These items do not all block the initial provider-reference baseline. The items relevant to an endpoint must be closed before that endpoint is implemented or its integration contract is marked stable.

---

## 17. Official source register

All links below are official Upstox documentation, official SDK source or the public NuGet package page. Re-check current content before implementation because provider documentation, SDK packages, entitlements and quotas can change.

### General API and authentication

- [Upstox API documentation](https://upstox.com/developer/api-documentation/)
- [Request structure](https://upstox.com/developer/api-documentation/request-structure/)
- [Response structure](https://upstox.com/developer/api-documentation/response-structure/)
- [Error codes](https://upstox.com/developer/api-documentation/error-codes/)
- [Authentication](https://upstox.com/developer/api-documentation/authentication/)
- [Sandbox](https://upstox.com/developer/api-documentation/sandbox/)
- [Rate limits](https://upstox.com/developer/api-documentation/rate-limiting/)

### AMI market-data integration

- [Instruments](https://upstox.com/developer/api-documentation/instruments/)
- [Historical Candle V3](https://upstox.com/developer/api-documentation/v3/get-historical-candle-data/)
- [Intraday Candle V3](https://upstox.com/developer/api-documentation/v3/get-intra-day-candle-data/)
- [OHLC Quotes V3](https://upstox.com/developer/api-documentation/get-market-quote-ohlc-v3/)
- [Full Market Quotes V3](https://upstox.com/developer/api-documentation/get-full-market-quote-v3/)
- [Market Data Feed V3](https://upstox.com/developer/api-documentation/v3/get-market-data-feed/)
- [Market holidays](https://upstox.com/developer/api-documentation/get-market-holidays/)
- [Market timings](https://upstox.com/developer/api-documentation/get-market-timings/)

### Official SDK

- [Upstox .NET SDK repository](https://github.com/upstox/upstox-dotnet)
- [SDK README](https://github.com/upstox/upstox-dotnet/blob/master/README.md)
- [SDK API source directory](https://github.com/upstox/upstox-dotnet/tree/master/src/UpstoxClient/Api)
- [SDK model source directory](https://github.com/upstox/upstox-dotnet/tree/master/src/UpstoxClient/Model)
- [SDK History V3 API source](https://github.com/upstox/upstox-dotnet/blob/master/src/UpstoxClient/Api/HistoryV3Api.cs)
- [SDK releases](https://github.com/upstox/upstox-dotnet/releases)
- [NuGet package](https://www.nuget.org/packages/upstox-dotnet-sdk)

### User-provided secondary source

- `UpstoxApi-Integration.md` — attached .NET integration guide, Version 2.0. It is a secondary reference and is not an authority for AMI architecture or current Upstox provider behavior.

---

## 18. Change control

- Update this document when Upstox changes endpoint paths, payloads, SDK models, token rules, sandbox coverage, rate limits or data entitlements.
- Record the date checked and source URL for every material change.
- Keep provider-specific DTOs and SDK mappings here or in API-owned integration documentation; do not move them into provider-neutral Shared Contracts.
- If an Upstox change affects AMI's cross-service payloads or ownership boundaries, update the relevant AMI PRD/Contracts artefacts separately through their normal approval workflow.
- A provider-reference update does not, by itself, approve a new AMI feature or change first-release scope.

---

## 19. Verification addendum — Historical Candle V3 and .NET SDK (2026-12-30)

This section supersedes any conflicting earlier statements in Sections 3.2, 3.3, 7.5 and 7.6. It records the endpoint and SDK source inspection completed on 2026-12-30.

### 19.1 Published SDK version

- NuGet currently lists `upstox-dotnet-sdk` version **2.9.0**, last updated 2026-12-21.
- The matching official source tag is `v2.9.0`.
- The tagged project file targets `.NET 8.0` and declares package version `2.9.0`.
- The earlier apparent mismatch between NuGet and repository metadata is resolved. The previous 2.8.0/2.9.0 discrepancy was based on an earlier/stale NuGet result.
- This verifies the currently published version; AMI's final package pin remains an implementation/dependency-management decision.

Sources: [NuGet 2.9.0](https://www.nuget.org/packages/upstox-dotnet-sdk), [SDK project file at v2.9.0](https://github.com/upstox/upstox-dotnet/blob/v2.9.0/src/UpstoxClient/UpstoxClient.csproj).

### 19.2 Exact SDK method and request construction

The official SDK source at tag `v2.9.0` defines the range method on `UpstoxClient.Api.IHistoryV3Api` as:

```csharp
Task<IGetHistoricalCandleDataWithFromDateApiResponse>
GetHistoricalCandleDataWithFromDateAsync(
    string? instrumentKey = default,
    string? unit = default,
    int? interval = default,
    string? toDate = default,
    string? fromDate = default,
    CancellationToken cancellationToken = default);
```

Parameter types are nullable strings for instrument key, unit and dates; nullable integer for interval; and a CancellationToken.

The implementation sends GET to `/v3/historical-candle/{instrumentKey}/{unit}/{interval}/{to_date}/{from_date}`, URL-escapes path values and passes the cancellation token to `HttpClient.SendAsync`.

The SDK also exposes a separate `GetHistoricalCandleDataAsync(...)` method for the path without `from_date`. Use the range method when both dates are supplied; use the no-from-date method when intentionally requesting the provider default range. Do not assume that passing null to the range method is equivalent to omitting the path segment.

Source: [HistoryV3Api.cs at v2.9.0](https://github.com/upstox/upstox-dotnet/blob/v2.9.0/src/UpstoxClient/Api/HistoryV3Api.cs). Source file blob SHA: `7efcb7aeef7f9146c04494ddfcea9708949fb5af`.

### 19.3 Exact SDK response model

| SDK member | C# type |
|---|---|
| `GetHistoricalCandleResponse.Status` | `StatusEnum?` |
| `GetHistoricalCandleResponse.Data` | `HistoricalCandleData?` |
| `HistoricalCandleData.Candles` | `List<List<Object>>?` |
| `GetHistoricalCandleResponse.AdditionalProperties` | `Dictionary<string, JsonElement>` |
| `HistoricalCandleData.AdditionalProperties` | `Dictionary<string, JsonElement>` |

The status enum contains `Success`, `Error` and `PartialSuccess`. The generated candle model does not define named timestamp/OHLC/volume/OI properties or strongly typed tuple elements. It exposes a nested generic list.

Reviewed source blobs:
- [GetHistoricalCandleResponse.cs](https://github.com/upstox/upstox-dotnet/blob/v2.9.0/src/UpstoxClient/Model/GetHistoricalCandleResponse.cs) — `a63b77c550df38022042708347e92a4d46e3eada`.
- [HistoricalCandleData.cs](https://github.com/upstox/upstox-dotnet/blob/v2.9.0/src/UpstoxClient/Model/HistoricalCandleData.cs) — `3a6ebb0888bf95b448374ee127faa9d2c0d40d29`.

### 19.4 SDK HTTP response wrapper and error handling

The method returns `IGetHistoricalCandleDataWithFromDateApiResponse`, not the candle model directly. The wrapper inherits `IApiResponse` and exposes HTTP `StatusCode`, `IsSuccessStatusCode`, `RawContent`, `Headers`, `ReasonPhrase`, `RequestUri`, `Path`, `RequestedAt` and `DownloadedAt`. The success body is deserialized through `Ok()` or `TryOk(...)`.

The endpoint-specific response interface provides typed error accessors for HTTP 400, 405, 422, 423, 429 and 500, using `ApiGatewayErrorResponse`. Do not assume this is the complete set of possible HTTP statuses: other statuses remain inspectable through the base HTTP status and raw content, but do not have typed endpoint-specific accessors in this interface.

The normal SDK method returns its response wrapper for HTTP responses and rethrows exceptions from request/transport processing. The convenience method `GetHistoricalCandleDataWithFromDateOrDefaultAsync(...)` catches every exception and returns null. AMI should use the normal method so transport and unexpected failures are not silently collapsed into null.

Source: [ApiResponse`1.cs at v2.9.0](https://github.com/upstox/upstox-dotnet/blob/v2.9.0/src/UpstoxClient/Client/ApiResponse%601.cs).

### 19.5 Official response schema discrepancy

The official Historical Candle V3 response example shows tuple position 0 as an ISO-8601 timestamp string, such as `2025-01-01T00:00:00+05:30`. However, the response field table labels `data.candle[0]` as `number`. This is an inconsistency in the official documentation. The example and SDK model do not establish a numeric timestamp representation; do not coerce it to a number based on the table alone.

The documented/example tuple positions are:

| Index | Example JSON type | Meaning |
|---:|---|---|
| 0 | string | Timestamp |
| 1 | number | Open |
| 2 | number | High |
| 3 | number | Low |
| 4 | number | Close |
| 5 | number | Volume |
| 6 | number | Open interest |

Before canonicalisation, validate HTTP status, provider status, presence/shape of data and candles, tuple length, timestamp parseability and offset, numeric representability, OHLC consistency, non-negative volume/OI where required, and duplicate/out-of-order timestamps. An empty candle array is an empty provider result, not fabricated data. Preserve the raw response body unchanged before mapping.

### 19.6 Historical Candle V3 endpoint-specific error codes

The current official endpoint page lists:

| Provider code | Meaning |
|---|---|
| `UDAPI1021` | Instrument key has invalid format |
| `UDAPI1022` | `to_date` is required |
| `UDAPI100011` | Invalid/unrecognized instrument key |
| `UDAPI1015` | Invalid date format or `to_date` earlier than `from_date` |
| `UDAPI1146` | Invalid unit |
| `UDAPI1147` | Invalid interval for unit |
| `UDAPI1148` | Invalid date range for selected interval |

Source: [Historical Candle V3 endpoint documentation](https://upstox.com/developer/api-documentation/v3/get-historical-candle-data/), checked 2026-12-30.

### 19.7 Updated validation status

- Published SDK version and matching source tag: verified as 2.9.0; AMI's final dependency pin remains open.
- Historical Candle V3 SDK method signature, request path, response wrapper and model property types: verified against v2.9.0.
- Historical Candle V3 documented date-window constraints, tuple example and endpoint-specific error codes: verified against current official endpoint documentation.
- Runtime JSON deserialization value types, provider edge cases and actual empty/malformed response behavior: still require integration tests before production implementation.



### 19.8 AMI handling of provider partial success and incomplete historical operations

**AMI decision confirmed 2026-12-30.** The SDK's `StatusEnum` includes `PartialSuccess`. AMI must not interpret that provider status as completion of the requested historical-data operation.

The following is AMI's handling policy; it is not a claim that Upstox guarantees a particular partial-response shape or identifies every missing candle/range in its response:

1. **Preserve the provider evidence.** The API persists the original, unmodified provider response before processing, including a response whose provider status is `PartialSuccess`. Preserve available provider diagnostics and operation/batch correlation metadata.
2. **Retain valid records.** Validate the returned candle records individually. Valid records may be retained; malformed or invalid records must be rejected/quarantined and counted as data-quality failures. Do not discard all valid records solely because the provider status is partial.
3. **Keep the batch incomplete.** Record the provider batch as partial/incomplete, not successful. Record counts for received, accepted and rejected records, along with diagnostics and any identifiable missing range.
4. **Retry and reconcile.** Retry the missing or uncertain portion when it can be identified reliably. Otherwise retry the affected request range. Retries must be bounded, rate-limit-aware and safe against duplicate ingestion. Reconcile timestamps and duplicates after retrying.
5. **Require completeness for operation success.** The overall AMI historical-data operation may be marked `SUCCESS` only when all required request batches/ranges have completed and passed the applicable validation/completeness checks.
6. **Expose unresolved partial completion.** If retries are exhausted and required data remains missing or invalid, mark the overall operation `PARTIAL_SUCCESS`, not `SUCCESS`. Expose the known missing/uncertain ranges, accepted/rejected counts and reasons. If no usable data was obtained and the operation cannot be completed, use the applicable failure state instead.

This policy distinguishes useful partial data from completion of the user's full request: AMI may retain useful valid candles while still reporting that the requested dataset is incomplete. A later recovery/retry may complete the outstanding ranges and transition the operation according to the durable operation-state contract.

The provider-operation contract remains the place to define the exact cross-service status enum, transitions, retry exhaustion policy, progress fields and recovery semantics. This provider reference records the confirmed Upstox integration handling and does not independently redefine those shared contract schemas.

**Confirmed AMI request-batching and rate-limit handling (2026-12-30):** AMI may split a large historical-data request into multiple provider batches to comply with Upstox date-window limits. For example, a one-year request at an interval whose maximum request window is one month will be divided into month-sized date ranges; those batches remain part of one AMI operation. The API must queue and coordinate provider calls through a central rate limiter shared by all AMI operations using the same Upstox account, rather than allowing individual operations to issue uncoordinated calls. The limiter must enforce the currently documented provider quotas, adapt when provider limits or account entitlements change, and avoid treating a quota as an unlimited-call allowance. Rate-limited calls must be retried with bounded backoff; retries must remain safe against duplicate ingestion. A large backfill must not monopolise the provider-call capacity to the detriment of other work. Exact quota values are provider-reference evidence and must be revalidated against current official documentation before implementation; they are not hard-coded into the provider-neutral shared operation schema.

### 19.9 AMI timestamp normalization policy

The following is the confirmed AMI ingestion/contract policy for Upstox candle timestamps:

1. Preserve the original Upstox response body unchanged in raw provider storage before mapping.
2. Treat the provider candle timestamp as the start of the candle interval; the canonical candle identity uses this interval-start timestamp (for example, 09:15 for a 09:15–09:20 five-minute candle).
3. Parse the candle timestamp as an offset-aware timestamp. The official example uses an ISO-8601 value with an explicit `+05:30` offset; do not infer a timezone if an offset is absent or ambiguous.
4. Store the canonical AMI candle timestamp in UTC.
5. Retain the original timestamp text/representation and supplied offset in provenance where needed for auditability and provider reconciliation.
6. If the timestamp is missing, malformed or cannot be parsed unambiguously with its offset, reject or quarantine that candle and record a data-quality diagnostic. Never silently guess a timezone or substitute one.

This is AMI's normalization policy; it does not imply that the provider response itself is rewritten or that the SDK's generic candle tuple has a strongly typed timestamp property.
