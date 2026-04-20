# Changelog

All notable changes to this project are documented here.

## v0.0.4 — April 2026

**Feature Expansion + OpenWebUI Tools + Refactoring**

- Added `crawl4ai_tools.py` — OpenWebUI Tool with Deep Research, Reading Mode, and Stealth Mode toggles
- Added `/md` endpoint for markdown-only extraction with filter type control (`fit`, `raw`, `bm25`)
- Added `/screenshot` endpoint for page screenshot capture
- Added `/execute_js` endpoint for executing JavaScript on pages
- Added `/health` endpoint with `?deep=true` upstream connectivity check
- Added `/metrics` endpoint with `?reset=true` counter reset
- Content filter type: `CONTENT_FILTER_TYPE` (`pruning`, `bm25`, `none`)
- BM25 query support: `BM25_USER_QUERY` + per-request `bm25_query` override
- Pruning threshold: `PRUNING_THRESHOLD`, `MIN_WORD_THRESHOLD`
- CSS/DOM targeting: `CSS_SELECTOR`, `EXCLUDED_TAGS`, `TARGET_ELEMENTS`
- JavaScript execution: `JS_CODE`, `WAIT_FOR`
- Page scanning: `SCAN_FULL_PAGE`, `SCROLL_DELAY`
- Content source selection: `CONTENT_SOURCE` (`fit_html`, `raw_html`, `cleaned_html`)
- Stealth mode: `ENABLE_STEALTH`, `USER_AGENT`
- Deep crawling: `DEEP_CRAWL`, `DEEP_CRAWL_MAX_DEPTH`, `DEEP_CRAWL_MAX_PAGES`
- Upstream timeouts: `CRAWL_CONNECT_TIMEOUT_SECONDS`, `CRAWL_TOTAL_TIMEOUT_SECONDS`
- Upstream retries with exponential backoff: `UPSTREAM_RETRIES`, `UPSTREAM_RETRY_DELAY_MS`
- Response cache: `CACHE_ENABLED`, `CACHE_TTL_SECONDS`, `CACHE_MAX_ENTRIES`
- Rate limiting: `RATE_LIMIT_RPS`, `RATE_LIMIT_BURST`
- Server timeouts: `SERVER_READ_TIMEOUT_SECONDS`, `SERVER_WRITE_TIMEOUT_SECONDS`, `SERVER_IDLE_TIMEOUT_SECONDS`
- Logging: `LOG_FORMAT` (`text`, `json`)
- Feature flags: `PROCESS_IFRAMES`, `ONLY_TEXT`, `CHECK_ROBOTS_TXT`, `VERIFY_SSL`, `TEXT_MODE`, `LIGHT_MODE`, `CAPTURE_NETWORK_REQUESTS`, `CAPTURE_CONSOLE_MESSAGES`, `PRESERVE_HTTPS_FOR_INTERNAL_LINKS`
- Auto-generated `X-Request-ID` forwarded upstream
- Code refactored into multi-file layout

## v0.0.3 — April 2026

**Hardening + Crawl4AI 0.8.6 Alignment**

- Downstream auth: `CRAWL4AI_AUTH_TOKEN`, `CRAWL4AI_AUTH_SCHEME`, `CRAWL4AI_AUTH_HEADER`
- Overlay removal: `REMOVE_OVERLAY_ELEMENTS`
- CSS blocking: `AVOID_CSS`
- Anti-bot retries: `MAX_RETRIES` with proxy rotation
- Proxy pass-through: `PROXY_CONFIG_JSON`
- Batch guard: `MAX_URLS_PER_REQUEST`
- Body size guard: `MAX_REQUEST_BODY_BYTES`

## v0.0.2 — April 2026

**Crawl4AI 0.8.5 Feature Integration**

- Consent popup removal: `REMOVE_CONSENT_POPUPS`
- Shadow DOM flattening: `FLATTEN_SHADOW_DOM`
- Ad blocking: `AVOID_ADS`
- Memory saving mode: `MEMORY_SAVING_MODE`
- Browser recycling: `MAX_PAGES_BEFORE_RECYCLE`
- Content pruning: `PRUNING_THRESHOLD`
- References: `INCLUDE_REFERENCES`

## v0.0.1 — April 2026

**Initial Release — Crawl4AI 0.8.x Compatibility**

- Forked from [lennyerik/crawl4ai-proxy](https://github.com/lennyerik/crawl4ai-proxy/) (Crawl4AI v0.6.x)
- Updated for Crawl4AI 0.8.x API format
- Basic `/crawl` proxy endpoint
- `CRAWL4AI_ENDPOINT`, `LISTEN_PORT`, `LISTEN_IP` configuration