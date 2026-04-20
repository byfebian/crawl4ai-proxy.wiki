# API Reference

This page documents every endpoint, request format, and response format with `curl` examples.

## Table of Contents

- [Endpoints Overview](#endpoints-overview)
- [/crawl — Main Proxy Endpoint](#crawl--main-proxy-endpoint)
- [/md — Markdown-Only Extraction](#md--markdown-only-extraction)
- [/screenshot — Screenshot Capture](#screenshot--screenshot-capture)
- [/execute\_js — Execute JavaScript](#execute_js--execute-javascript)
- [/health — Health Check](#health--health-check)
- [/metrics — Request Metrics](#metrics--request-metrics)
- [Error Responses](#error-responses)

---

## Endpoints Overview

| Endpoint | Method | Content-Type | Description |
|----------|--------|-------------|-------------|
| `/crawl` | POST | `application/json` | Main proxy endpoint — accepts `{"urls": [...]}` from OpenWebUI |
| `/md` | POST | `application/json` | Markdown-only extraction — accepts `{"url": "...", "filter_type": ...}` |
| `/screenshot` | POST | `application/json` | Screenshot capture — accepts `{"url": "..."}` |
| `/execute_js` | POST | `application/json` | Execute JavaScript — accepts `{"url": "...", "scripts": ["..."]}` |
| `/health` | GET | — | Health check — returns `{"status": "healthy"}` |
| `/metrics` | GET | — | Request metrics — returns JSON counters |

---

## /crawl — Main Proxy Endpoint

The primary endpoint used by OpenWebUI's External Web Loader. Accepts a list of URLs and returns page content as markdown.

### Request Format

```json
{
  "urls": ["https://example.com"]
}
```

### Per-Request Overrides

All crawl behavior can be overridden per-request by adding optional fields:

```json
{
  "urls": ["https://example.com"],
  "content_filter_type": "bm25",
  "bm25_query": "artificial intelligence",
  "css_selector": "article",
  "excluded_tags": ["nav", "footer"],
  "target_elements": [".main-content"],
  "js_code": ["document.title"],
  "wait_for": ".content",
  "content_source": "raw_html",
  "enable_stealth": true,
  "user_agent": "MyBot/1.0",
  "deep_crawl": true,
  "deep_crawl_max_depth": 3,
  "deep_crawl_max_pages": 50
}
```

See the [Configuration Reference](/byfebian/crawl4ai-proxy/wiki#per-request-variable-overrides-at-a-glance) for a complete table of override fields.

### Response Format

Returns `application/json` with a list of results, one per URL:

```json
[
  {
    "url": "https://example.com",
    "markdown": "# Example Domain\nThis domain is for use in illustrative examples...",
    "success": true,
    "status_code": 200
  }
]
```

When a crawl fails for a specific URL:

```json
[
  {
    "url": "https://unreachable.example.com",
    "markdown": "",
    "success": false,
    "status_code": 502,
    "error": "upstream timeout"
  }
]
```

### Examples

**Basic crawl:**

```bash
curl -X POST http://crawl4ai-proxy:8000/crawl \
  -H "Content-Type: application/json" \
  -d '{"urls":["https://example.com"]}'
```

**Crawl with BM25 query (focused extraction):**

```bash
curl -X POST http://crawl4ai-proxy:8000/crawl \
  -H "Content-Type: application/json" \
  -d '{"urls":["https://example.com"],"content_filter_type":"bm25","bm25_query":"artificial intelligence"}'
```

**Crawl with CSS selector (extract only article body):**

```bash
curl -X POST http://crawl4ai-proxy:8000/crawl \
  -H "Content-Type: application/json" \
  -d '{"urls":["https://example.com"],"css_selector":"article","excluded_tags":["nav","footer"]}'
```

**Crawl with stealth mode (bypass bot detection):**

```bash
curl -X POST http://crawl4ai-proxy:8000/crawl \
  -H "Content-Type: application/json" \
  -d '{"urls":["https://protected-site.com"],"enable_stealth":true}'
```

**Deep crawl (follow links from the initial page):**

```bash
curl -X POST http://crawl4ai-proxy:8000/crawl \
  -H "Content-Type: application/json" \
  -d '{"urls":["https://docs.example.com"],"deep_crawl":true,"deep_crawl_max_depth":3,"deep_crawl_max_pages":50}'
```

**Execute JavaScript before extraction:**

```bash
curl -X POST http://crawl4ai-proxy:8000/crawl \
  -H "Content-Type: application/json" \
  -d '{"urls":["https://spa.example.com"],"js_code":["document.querySelector(\".cookie-banner\").remove()"],"wait_for":".content-loaded"}'
```

---

## /md — Markdown-Only Extraction

A simpler endpoint for extracting markdown from a single URL, with explicit filter type control.

### Request Format

```json
{
  "url": "https://example.com",
  "filter_type": "fit",
  "bm25_query": "climate change"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `url` | string | Yes | The URL to extract markdown from |
| `filter_type` | string | No | `fit` (default), `raw`, or `bm25` |
| `bm25_query` | string | No | Required when `filter_type` is `bm25` |

### Response Format

Returns `application/json`:

```json
{
  "url": "https://example.com",
  "markdown": "# Example Domain\n...",
  "filter_type": "fit",
  "success": true
}
```

### Examples

**Get fit markdown (pruned, high quality):**

```bash
curl -X POST http://crawl4ai-proxy:8000/md \
  -H "Content-Type: application/json" \
  -d '{"url":"https://example.com","filter_type":"fit"}'
```

**Get raw markdown (full unfiltered content):**

```bash
curl -X POST http://crawl4ai-proxy:8000/md \
  -H "Content-Type: application/json" \
  -d '{"url":"https://example.com","filter_type":"raw"}'
```

**Get BM25-filtered markdown (content matching a query):**

```bash
curl -X POST http://crawl4ai-proxy:8000/md \
  -H "Content-Type: application/json" \
  -d '{"url":"https://example.com","filter_type":"bm25","bm25_query":"climate change"}'
```

---

## /screenshot — Screenshot Capture

Capture a screenshot of a web page.

### Request Format

```json
{
  "url": "https://example.com"
}
```

### Response Format

Returns `application/json` with a base64-encoded screenshot:

```json
{
  "url": "https://example.com",
  "screenshot": "data:image/png;base64,iVBORw0KGgo...",
  "success": true
}
```

### Example

```bash
curl -X POST http://crawl4ai-proxy:8000/screenshot \
  -H "Content-Type: application/json" \
  -d '{"url":"https://example.com"}'
```

---

## /execute_js — Execute JavaScript

Execute custom JavaScript on a page and return the results.

### Request Format

```json
{
  "url": "https://example.com",
  "scripts": ["document.title", "document.querySelectorAll('a').length"]
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `url` | string | Yes | The URL to execute JavaScript on |
| `scripts` | string[] | Yes | Array of JavaScript expressions to evaluate |

### Response Format

Returns `application/json`:

```json
{
  "url": "https://example.com",
  "results": ["Example Domain", "1"],
  "success": true
}
```

### Example

```bash
curl -X POST http://crawl4ai-proxy:8000/execute_js \
  -H "Content-Type: application/json" \
  -d '{"url":"https://example.com","scripts":["document.title"]}'
```

---

## /health — Health Check

Returns the health status of the proxy and optionally checks upstream connectivity.

### Request Format

No request body needed. Optional query parameter:

| Parameter | Type | Description |
|-----------|------|-------------|
| `deep` | boolean | When `true`, also checks connectivity to the Crawl4AI upstream |

### Response Format

**Shallow check (proxy only):**

```json
{"status": "healthy"}
```

**Deep check (proxy + upstream):**

```json
{"status": "healthy", "upstream": "reachable"}
```

**Deep check when upstream is down:**

```json
{"status": "degraded", "upstream": "unreachable", "upstream_error": "connection refused"}
```

### Examples

```bash
curl http://crawl4ai-proxy:8000/health
# {"status":"healthy"}

curl http://crawl4ai-proxy:8000/health?deep=true
# {"status":"healthy","upstream":"reachable"}
```

---

## /metrics — Request Metrics

Returns request counters for monitoring. Optionally reset counters after reading.

### Request Format

No request body needed. Optional query parameter:

| Parameter | Type | Description |
|-----------|------|-------------|
| `reset` | boolean | When `true`, resets all counters to zero after returning current values |

### Response Format

```json
{
  "total_requests": 42,
  "total_errors": 1,
  "cache_hits": 15,
  "cache_misses": 27,
  "upstream_timeouts": 0,
  "rate_limited": 3,
  "active_requests": 1
}
```

### Examples

```bash
curl http://crawl4ai-proxy:8000/metrics
# {"total_requests":42,"total_errors":1,...}

curl http://crawl4ai-proxy:8000/metrics?reset=true
# {"total_requests":0,"total_errors":0,...}
```

---

## Error Responses

All endpoints return errors in a consistent JSON format:

| Status Code | Meaning | When |
|-------------|---------|------|
| 400 | Bad Request | Malformed JSON, missing required fields |
| 413 | Payload Too Large | Request body exceeds `MAX_REQUEST_BODY_BYTES` |
| 429 | Too Many Requests | Rate limit exceeded; includes `Retry-After` header |
| 502 | Bad Gateway | Upstream Crawl4AI returned an error or was unreachable |
| 504 | Gateway Timeout | Upstream Crawl4AI did not respond within timeout |

**Error response body:**

```json
{
  "error": "description of the error",
  "status_code": 502
}
```