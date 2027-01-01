---
title: DEX Screener API reference
description: Endpoints and response fields from the supplied DEX Screener API reference.
---

Base URL: `https://api.dexscreener.com`

The endpoints below are rate-limited to 60 requests per minute.

## Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/token-profiles/latest/v1` | Get the latest token profiles. |
| `GET` | `/token-profiles/recent-updates/v1` | Get recently updated token profiles. |
| `GET` | `/community-takeovers/latest/v1` | Get the latest token community takeovers. |
| `GET` | `/ads/latest/v1` | Get the latest ads. |
| `GET` | `/token-boosts/latest/v1` | Get the latest token boosts. |
| `GET` | `/token-boosts/top/v1` | Get the top token boosts. |
| `GET` | `/orders/v1/{chainId}/{tokenAddress}` | Get orders for a token on a chain. |
| `GET` | `/latest/dex/pairs/{chainId}/{pairId}` | Get the latest data for a pair. |
| `GET` | `/latest/dex/search` | Search for pairs. |
| `GET` | `/token-pairs/v1/{chainId}/{tokenAddress}` | Get pairs for a token on a chain. |
| `GET` | `/tokens/v1/{chainId}/{tokenAddresses}` | Get token data for one or more addresses on a chain. |
| `GET` | `/metas/trending/v1` | Get trending metas. |
| `GET` | `/metas/meta/v1/{slug}` | Get meta information and pairs for a slug. |

Replace brace-enclosed segments with the corresponding path values.

## Response fields

The following fields are included in the supplied reference. Unless marked otherwise, fields are optional.

### Token profile

Used by the latest and recently updated token profile endpoints.

| Field | Type |
|---|---|
| `url` | URI string |
| `chainId` | String |
| `tokenAddress` | String |
| `icon` | URI string |
| `header` | URI string or `null` |
| `description` | String or `null` |
| `links` | Array of objects or `null`; each object may contain nullable `type` and `label` strings, and a `url` URI string |

### Community takeover

Contains the token profile fields, plus:

| Field | Type |
|---|---|
| `claimDate` | Date-time string |

The endpoint returns an array of community takeovers.

### Ad

The latest ads endpoint returns an array of ads with these fields:

| Field | Type |
|---|---|
| `url` | URI string |
| `chainId` | String |
| `tokenAddress` | String |
| `date` | Date-time string |
| `type` | String |
| `durationHours` | Number or `null` |
| `impressions` | Number or `null` |

### Meta

Meta responses may contain:

| Field | Type |
|---|---|
| `description` | String |
| `icon` | Object with `type` and `value` strings |
| `name` | String |
| `slug` | String |
| `marketCap` | Number |
| `liquidity` | Number |
| `volume` | Number |
| `tokenCount` | Integer |
| `marketCapChange` | Timeframe statistics |
| `marketCapDelta` | Timeframe statistics |

Timeframe statistics contain `m5`, `h1`, `h6`, and `h24` numeric values.

The meta-by-slug response may also include a `pairs` array. Each pair can include chain and DEX identifiers, pair URL and address, base and quote tokens, native and USD prices, transactions, volume, price change, liquidity, FDV, market cap, creation time, token information, and active boosts.

## Scope of this reference

The supplied excerpt does not include response schemas for token boosts, orders, pair lookup, pair search, token-pair lookup, or token lookup. Consult the corresponding API documentation for their complete request parameters and response schemas.
