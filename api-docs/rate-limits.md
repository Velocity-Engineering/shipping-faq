---
sidebar_position: 3
---

# Rate Limits

Rate limits protect the Velocity Shipping API from excessive traffic and ensure fair usage across all sellers.

## How Rate Limits Work

- Rate limits apply to **most API endpoints**. Each endpoint has its own limit, documented in the endpoint's section.
- Limits are enforced at the **seller (client) level** — your API key's usage is counted independently of other sellers.
- Exceeding a limit returns an `HTTP 429 Too Many Requests` response along with headers that tell you exactly when to retry.

## The Token Bucket Algorithm

Velocity's rate limiter uses a **token bucket** model, which allows short bursts of traffic while still enforcing a sustained throughput cap.

### How it works

Think of a bucket that holds a fixed number of tokens:

- Every request **consumes one token**.
- Tokens **refill continuously** at the configured rate (e.g. 0.4 tokens/sec).
- When the bucket is full (at burst capacity), excess tokens are discarded — they do not accumulate beyond the burst limit.
- If a request arrives and the bucket is **empty**, the API returns `429`.

This means you can send a quick burst of requests (up to the burst limit) without being throttled, as long as you haven't exhausted your bucket. After a burst you need to wait for tokens to refill before sending more.

### Example

Using the values from the Tracking API (`X-RateLimit-Rate: 0.4`, `X-RateLimit-Burst: 5`):

| Time | Action | Tokens before | Tokens after |
|------|--------|--------------|-------------|
| 0 s | Bucket is full at start | 5 | 5 |
| 0 s | Send 5 requests in quick succession | 5 → 0 | 0 |
| 0 s | 6th request → **429** | 0 | 0 |
| 2.5 s | Wait 2.5 s — 1 token refills (1 / 0.4 req/s) | 0 | 1 |
| 2.5 s | Send 1 request | 1 | 0 |
| 5 s | Another 1 token refills | 0 | 1 |

**Takeaway:** After exhausting the burst, you can send at most one request every 2.5 seconds (1 ÷ 0.4 req/s = 2.5 s per token).

### Key values in the headers

| Header | Value in example | What it means |
|--------|-----------------|---------------|
| `X-RateLimit-Rate` | `0.4` | Tokens added per second (sustained refill rate) |
| `X-RateLimit-Burst` | `5` | Maximum tokens the bucket can hold |
| `X-RateLimit-Limit` | `6` | Maximum requests possible in an instant (burst + 1) |
| `X-RateLimit-Remaining` | `0` | Tokens left right now — `0` means next request will 429 |
| `X-RateLimit-Reset` | `15` | Seconds until the bucket is completely full again |

## Rate Limits by Endpoint

| Endpoint | Rate Limit |
|----------|-----------|
| `POST /custom/api/v1/order-tracking` | 24 requests / minute (rate: 0.4 req/s, burst: 5) |

All other endpoints include their rate limit in their respective documentation section.

## 429 Response

When you exceed a rate limit, the API responds with `HTTP 429` and the following headers:

```
HTTP/1.1 429
Retry-After: 3
X-RateLimit-Limit: 6
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 15
X-RateLimit-Rate: 0.4
X-RateLimit-Burst: 5
RateLimit-Policy: "custom_order-tracking";q=6;shazam-rate="0.4";shazam-burst=5
RateLimit: "custom_order-tracking";r=0;t=15
Cache-Control: no-store
Access-Control-Expose-Headers: Retry-After, X-RateLimit-Limit, X-RateLimit-Remaining, X-RateLimit-Reset, X-RateLimit-Rate, X-RateLimit-Burst, RateLimit-Policy, RateLimit

{"message":"Request rate exceeded; retry after the indicated delay."}
```

### Response Headers Reference

| Header | Meaning |
|--------|---------|
| `Retry-After` | Seconds to wait before sending the next request (only present on 429) |
| `X-RateLimit-Limit` | Maximum concurrent capacity: burst + 1 |
| `X-RateLimit-Remaining` | Requests you can still send right now |
| `X-RateLimit-Reset` | Seconds until the limit fully refills |
| `X-RateLimit-Rate` | Configured sustained rate in requests per second |
| `X-RateLimit-Burst` | Configured burst allowance |
| `RateLimit-Policy` | Standard header identifying the active rate-limit policy |
| `RateLimit` | Standard header with remaining capacity (`r`) and reset time in seconds (`t`) |
| `Cache-Control: no-store` | Prevents shared caches from serving one client's limit state to another |
| `Access-Control-Expose-Headers` | Allows browser JavaScript to read these headers |

## How to Avoid Being Rate Limited

### 1. Check headers on every response — not just 429s

`X-RateLimit-Remaining` and `X-RateLimit-Reset` are returned on **all** responses, not only errors. Monitor them proactively so you can slow down before hitting the limit.

```js
const remaining = parseInt(response.headers['x-ratelimit-remaining'], 10);
const resetIn   = parseInt(response.headers['x-ratelimit-reset'],     10); // seconds

if (remaining === 0) {
  // Pause before the next request
  await sleep(resetIn * 1000);
}
```

### 2. Respect `Retry-After` on 429

When you do receive a 429, do not retry immediately. The `Retry-After` header tells you the minimum number of seconds to wait.

```js
if (response.status === 429) {
  const retryAfter = parseInt(response.headers['retry-after'], 10) || 1;
  await sleep(retryAfter * 1000);
  // then retry the request
}
```

### 3. Use exponential back-off with jitter

If you send bursts of requests, add exponential back-off with random jitter to spread load across multiple clients and avoid a synchronised retry storm.

```js
async function requestWithBackoff(fn, maxRetries = 5) {
  for (let attempt = 0; attempt < maxRetries; attempt++) {
    const response = await fn();
    if (response.status !== 429) return response;

    const retryAfter = parseInt(response.headers['retry-after'], 10) || 1;
    const jitter     = Math.random() * 1000; // up to 1 extra second
    await sleep((retryAfter * 1000) + jitter);
  }
  throw new Error('Max retries exceeded');
}
```

### 4. Batch where the endpoint supports it

Endpoints that accept batch input (e.g. the Tracking API accepts up to 50 AWBs per request) let you retrieve more data within your rate limit budget. Prefer one batched request over many individual ones.

## Requesting Higher Limits

The limits above are defaults. If your use case requires a higher quota, email [appdev@velocity.in](mailto:appdev@velocity.in) with a description of your use case. Note that rate limit increases are directly linked to the volume of orders processed through Velocity.
