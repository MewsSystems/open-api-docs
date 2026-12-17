# Migration guide: Inventory write limit

This guide helps API partners prepare for the [inventory write limit] on [Update rate price], [Set restrictions] and [Clear restrictions].

Each write of a price or restriction creates updates that Mews sends to the channels connected to the enterprise. When an integration writes the same rate and resource category many times in a short period, these updates delay the distribution of changes for all integrations at the enterprise. The inventory write limit stops such repeated writes. Most integrations stay under the limit. Integrations that send one request per date can stay under it when they send the dates in one request.

## Key points

- **The limit counts writes per rate and resource category pair.** Each integration and enterprise can write to a pair 200 times per hour. For the full rules, see [Inventory write limit].
- **Enforcement starts on 1 February 2027 in the demo environment and on 15 March 2027 in the production environment.** After these dates, a request that is over the limit gets a `429 Too Many Requests` response.
- **The response headers are available from 6 January 2027.** Use them to find out if your integration goes over the limit before enforcement starts.

## Timeline

| Date | Environment | Change |
| :-- | :-- | :-- |
| 6 January 2027 | Demo and production | The operations return the `RateLimit-Policy` and `RateLimit` headers. No request is rejected. |
| 1 February 2027 | Demo | The operations reject requests over the limit with `429 Too Many Requests`. |
| 15 March 2027 | Production | The operations reject requests over the limit with `429 Too Many Requests`. |

## Before enforcement

Until enforcement starts in an environment, the operations count your writes and return the headers, but they do not reject a request. A successful response with `a=0` in the `RateLimit` header shows that the request is over the limit. After enforcement starts, the same request gets a `429 Too Many Requests` response.

## Migration steps

{% stepper %}
{% step %}

### Log the `RateLimit` header

From 6 January 2027, record the `RateLimit` header of each response from [Update rate price], [Set restrictions] and [Clear restrictions]. Record the enterprise and the request with it.

{% endstep %}
{% step %}

### Find the pairs that reach the limit

Look for responses with `a=0`. The `pk` value identifies the pair. Find the part of your integration that sends the writes to that pair, for example a job that sends one request per day of the year, or a retry loop.

{% endstep %}
{% step %}

### Change how you send updates

Reduce the number of writes to each pair. See [Stay under the limit].

{% endstep %}
{% step %}

### Handle the `429 Too Many Requests` response

When a request gets a `429` response with `Details.Policy` set to `inventory-writes`, do not write to the pairs in `Details.Pairs` until the time in the `Retry-After` header passes. You can continue to write to other pairs. See [Exceeding the limit].

{% endstep %}
{% step %}

### Test in the demo environment

From 1 February 2027, the [demo environment](../guidelines/environments.md#demo-environments) rejects requests over the limit. Test your handling of the `429` response there before enforcement starts in the production environment.

{% endstep %}
{% endstepper %}

## Getting help

If you have questions about the inventory write limit, [contact support](../contact-support/README.md).

[Inventory write limit]: ../guidelines/inventory-write-limit.md
[Stay under the limit]: ../guidelines/inventory-write-limit.md#stay-under-the-limit
[Exceeding the limit]: ../guidelines/inventory-write-limit.md#exceeding-the-limit
[Update rate price]: ../operations/rates.md#update-rate-price
[Set restrictions]: ../operations/restrictions.md#set-restrictions
[Clear restrictions]: ../operations/restrictions.md#clear-restrictions
