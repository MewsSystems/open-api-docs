# Inventory write limit

The inventory write limit controls how often an integration can write prices and restrictions for the same rate and resource category. The limit applies per integration and enterprise, to each rate and resource category pair. The limit is 200 writes per pair per hour. The `RateLimit-Policy` response header always contains the current value.

The [demo environment](environments.md#demo-environments) enforces the same limit as the [production environment](environments.md#production-environment).

{% hint style="warning" %}

## Enforcement dates

Enforcement starts on 15 February 2027 in the demo environment and on 15 March 2027 in the production environment. Until then, the operations return the response headers, but they do not reject a request that is over the limit. See [Migration guide: Inventory write limit](../deprecations/migration-guide-inventory-write-limit.md).

{% endhint %}

The inventory write limit is separate from the general [request limits](requests.md#request-limits). Both limits apply.

## Operations

These operations count toward the limit:

- [Update rate price]
- [Set restrictions]
- [Clear restrictions]

More operations can count toward the limit in the future. We announce such changes in the [Changelog](../changelog/README.md).

## How requests count

A request adds 1 to each rate and resource category pair that it names. The number of dates in the request does not change the count.

[Set restrictions] and [Clear restrictions] name pairs through the conditions of each restriction. A restriction covers every combination of its rates and its resource categories:

| Restriction condition | Rates that it covers |
| :-- | :-- |
| `ExactRateId` | That rate. |
| `BaseRateId` | The base rate and all rates that derive from it. |
| `RateGroupId` | All active rates in the rate group. |
| No rate condition | All active rates of the service. |

| Restriction condition | Resource categories that it covers |
| :-- | :-- |
| `ResourceCategoryId` | That resource category. |
| `ResourceCategoryType` | All active resource categories of that type. |
| No resource category condition | All active resource categories of the service. |

[Update rate price] names the rate in `RateId` and all rates that derive from it. It names the resource category of each price update. If a price update has no `CategoryId`, the request names all active resource categories of the service.

For example, a restriction for a rate group with 4 active rates and for the resource category type `Room` with 10 active resource categories names 40 pairs.

These rules apply:

- A request adds 1 to a pair only once, also when several restrictions or price updates in the request name the same pair.
- A request counts each pair that it names, also when the value does not change. An identical request sent again counts again.
- The rate group, rate dependency and resource category membership at the time of the request decide which pairs a request names.
- A request counts after it passes validation. It counts also when the write fails after that, for example with [409 Conflict](responses.md#409-conflict).
- A request that fails validation does not count.

## Window

Each pair has its own fixed window of one hour. The window starts with the first counted write to the pair and ends one hour later. The next write to the pair after that starts a new window.

## Response headers

The operations return the `RateLimit-Policy` and `RateLimit` headers. The headers follow [draft-ietf-httpapi-ratelimit-headers-12](https://datatracker.ietf.org/doc/html/draft-ietf-httpapi-ratelimit-headers-12). We announce changes to the header format, for example when the draft becomes an RFC, in the [Changelog](../changelog/README.md).

```http
RateLimit-Policy: "inventory-writes";q=200;w=3600
RateLimit: "inventory-writes";a=112;w=2140;pk=:AQtmS+3QGUtDk2Ck3i6kLtoXMarj8N+3RrSaLAOR5w/5:
```

`RateLimit-Policy` describes the limit:

- `q` – The number of writes that a pair accepts in one window.
- `w` – The length of the window in seconds.

A request can name many pairs, but `RateLimit` reports one pair only:

- `a` – The number of writes that the reported pair still accepts in its current window.
- `w` – The number of seconds until the window of the reported pair ends.
- `pk` – The key of the reported pair. Each rate and resource category pair has a different key. The key is opaque. Do not parse it.

When the request is under the limit, `RateLimit` reports the pair with the lowest remaining number of writes. When the request is over the limit, `RateLimit` reports the pair over the limit whose window ends last.

A response without the `RateLimit` header did not count toward the limit.

## Exceeding the limit

If a request takes any pair over the limit, the operation rejects the whole request with [429 Too Many Requests](responses.md#429-too-many-requests). The operation writes nothing, and the request does not count toward the limit.

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 2140
RateLimit-Policy: "inventory-writes";q=200;w=3600
RateLimit: "inventory-writes";a=0;w=2140;pk=:AQtmS+3QGUtDk2Ck3i6kLtoXMarj8N+3RrSaLAOR5w/5:
```

```json
{
  "Message": "Inventory write limit exceeded.",
  "RequestId": "2f0c8a5e-6a1b-4b8e-9d3a-6f1e2c7b9a41",
  "Details": {
    "Policy": "inventory-writes",
    "TotalPairCount": 2,
    "Pairs": [
      {
        "RateId": "ed4b660b-19d0-434b-9360-a4de2ea42eda",
        "ResourceCategoryId": "e3aa3117-dff0-46b7-b49a-2c0391e70ff9",
        "UpdatesInWindow": 201
      },
      {
        "RateId": "ed4b660b-19d0-434b-9360-a4de2ea42eda",
        "ResourceCategoryId": "86336eac-4168-46b1-a544-2a47251bf864",
        "UpdatesInWindow": 201
      }
    ]
  }
}
```

- `Retry-After` – The number of seconds until the window of the reported pair ends. After that time, all pairs in `Pairs` accept writes again.
- `Details.Policy` – Always `inventory-writes`.
- `Details.TotalPairCount` – The number of pairs that the request takes over the limit.
- `Details.Pairs` – The pairs over the limit, with the highest `UpdatesInWindow` first. The array contains at most 100 pairs.
- `UpdatesInWindow` – The count that the pair has with the rejected request included.

Do not write to the pairs in `Pairs` until the `Retry-After` time passes. You can continue to write to other pairs. If `TotalPairCount` is larger than the number of items in `Pairs`, more pairs are over the limit than the response lists. A write to such a pair can get another `429` response.

A `429` response from the inventory write limit contains `Details.Policy` set to `inventory-writes` and a `RateLimit` header with `a=0`. A `429` response without them comes from the general [request limits](requests.md#request-limits).

## Stay under the limit

- Send many dates in one request. A request adds 1 to each pair, for any number of dates.
- Send only changed values. An identical request sent again counts again.
- Read the `RateLimit` header. When `a` gets close to 0, wait for the number of seconds in `w` before you write to that pair again.

[Update rate price]: ../operations/rates.md#update-rate-price
[Set restrictions]: ../operations/restrictions.md#set-restrictions
[Clear restrictions]: ../operations/restrictions.md#clear-restrictions
