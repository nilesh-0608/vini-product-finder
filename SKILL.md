---
name: vini-product-finder
description: Use when user shares a product URL and wants to compare prices/ratings/trust across competitor e-commerce sites in the same country. Scrapes via chrome-devtools MCP and outputs a sorted markdown table. Triggers on URLs from amazon.in, flipkart.com, amazon.com, walmart.com, noon.com, ebay.com, croma.com, reliancedigital.in, meesho.com, tatacliq.com, ajio.com, myntra.com, bestbuy.com, target.com, newegg.com etc.
---

# vini-product-finder

Compare a product across competing e-commerce sites in the same country. Input is a product URL; output is a markdown table sorted by price ascending with site, price, rating, reviews count, and a computed trust score.

## When to Use

Invoke when:

- User pastes a product URL and asks "find better price", "compare", "where else available", "vini find this"
- User runs slash command `/vini-find <url>` with optional flags `--all`, `--export <md|csv>`, `--country <code>`
- User shares URL from any site in `sites.json` `domain_to_country` map

Do NOT invoke for:

- General product search without a specific URL (ask user for URL first)
- Non-product URLs (blog posts, news, reviews)
- Bulk/list pages (category pages, search results) — ask user to pick one product

## Required Tools

This skill requires the `chrome-devtools` MCP to be configured. Tools used:

- `mcp__chrome-devtools__new_page`
- `mcp__chrome-devtools__navigate_page`
- `mcp__chrome-devtools__take_snapshot`
- `mcp__chrome-devtools__evaluate_script`
- `mcp__chrome-devtools__wait_for`
- `mcp__chrome-devtools__take_screenshot` (optional, for captcha-assist)

If not available, tell user: "vini-product-finder requires chrome-devtools MCP. Install via `claude mcp add chrome-devtools` then retry."

## Procedure

Load `sites.json` from the skill directory (same folder as this SKILL.md) at start.

### Step 1 — Parse args

Inputs from user invocation:

| Input | Source | Required | Default |
|---|---|---|---|
| `url` | first positional arg | yes | — |
| `--all` | flag | no | false (top 8 only) |
| `--export <md\|csv>` | flag | no | none (CLI only) |
| `--country <code>` | flag | no | auto-detect |

Validate `url` is well-formed (starts with `http://` or `https://`, has hostname). If invalid, ask user to resend.

### Step 2 — Detect country

Order of precedence:

1. **`--country` flag** — if provided, use it (uppercase). Must exist in `sites.json["countries"]`. If not, list available countries and ask user to pick.
2. **Domain match** — extract hostname from URL; lookup in `sites.json["country_detection"]["domain_to_country"]`.
3. **TLD fallback** — match URL TLD against `tld_fallback` (e.g. `.in` → IN, `.com` → US).
4. **Ask user** — if still unclear, list available countries:
   > "Couldn't detect country from URL. Pick one: IN, US, AE, …"

Store result as `country_code`. Pull `country_sites = sites.json["countries"][country_code]`.

### Step 3 — Extract product anchors from input URL

Open input URL in chrome, extract anchors used for searching other sites.

1. Call `mcp__chrome-devtools__new_page` with `url`.
2. Call `mcp__chrome-devtools__wait_for` with selector for product title (`h1`, `#productTitle`, or page-specific from `sites.json` if input domain matches a configured site).
3. Call `mcp__chrome-devtools__take_snapshot` to get DOM.
4. Extract from snapshot:

   | Anchor | How |
   |---|---|
   | `title` | First `<h1>` text content, trimmed |
   | `brand` | First of: `meta[name='brand']`, breadcrumb second segment, capitalized word at start of title |
   | `model` | Regex on title for SKU-like tokens: `/\b([A-Z0-9]{4,}[-/]?[A-Z0-9]+)\b/`. Also check `meta[itemprop='mpn']`, `[data-asin]` for Amazon, URL path segments like `/dp/XXXX` or `/p/itm…` |
   | `category` | Breadcrumb (top-level), if visible |

5. Build search query string:
   - Prefer: `"{brand} {model}"` if both found
   - Fall back: first 6 words of `title`
   - Strip noise tokens: `"Buy"`, `"Online"`, `"Best Price"`, `"India"`, store-specific suffixes

6. Print to user:
   > "Searching for: **{query}** in country **{country_code}** across {N} sites…"

If title not extractable (page blocked, redirect, generic listing), abort with:
> "Could not extract product info from input URL. Is this a single product page?"

### Step 4 — Pick sites + scrape loop

**Pick sites:**
- If `--all` flag: confirm with user first:
  > "⚠ `--all` will scrape {N} sites for {country_code}. Estimated tokens: ~{N×3500}. Proceed? (y/n)"
  Wait for `y` before continuing.
- Else: take top 8 from `country_sites` sorted by `reputation` descending.

Skip the input URL's own domain (no point comparing site to itself).

**For each site, perform `scrape_site(site, query, anchors)`:**

1. **Build search URL:** `site.search_url.replace("{query}", encodeURIComponent(query))`
2. **Navigate:** `mcp__chrome-devtools__navigate_page` to search URL
3. **Wait:** `mcp__chrome-devtools__wait_for` selector `site.selectors.result_link` with timeout 10s. On timeout → return row marked `⚠ error` and stop scrape for this site.
4. **Click first result:** `mcp__chrome-devtools__evaluate_script`:
   ```js
   const el = document.querySelector("{site.selectors.result_link}");
   if (!el) return { error: "no-results" };
   const href = el.href;
   return { href };
   ```
   If `no-results`, return row marked `⚠ not found`.
5. **Navigate to product page:** `mcp__chrome-devtools__navigate_page` to `href`.
6. **Wait + extract:** wait for `site.selectors.title`, then `evaluate_script`:
   ```js
   const sel = {selectors object};
   const text = (s) => document.querySelector(s)?.textContent?.trim() ?? null;
   return {
     title:    text(sel.title),
     price_raw: text(sel.price),
     rating_raw: text(sel.rating),
     reviews_raw: text(sel.reviews),
     seller:   text(sel.seller),
     stock:    text(sel.stock),
     url:      location.href
   };
   ```
7. **Normalize:**
   - `price` = parse first number from `price_raw`, strip currency/commas. Null if unparseable.
   - `rating` = parse first decimal from `rating_raw` (0–5 scale). Null if missing.
   - `reviews` = parse first integer from `reviews_raw`. Null if missing.
   - `verified` = `true` if `seller` contains site name or "Official"/"Sold by Amazon/Flipkart/etc." Else `false`. Null if seller missing.
8. **Match check:** title similarity between `result.title` and original `anchors.title` using token-set overlap:
   ```js
   const tokens = (s) => new Set(s.toLowerCase().match(/\w+/g));
   const a = tokens(originalTitle), b = tokens(resultTitle);
   const inter = [...a].filter(t => b.has(t)).length;
   const sim = inter / Math.max(a.size, b.size);
   ```
   - `sim > 0.7` → `match_status = "ok"`
   - `0.4 ≤ sim ≤ 0.7` → `match_status = "closest"`
   - `sim < 0.4` → `match_status = "not_found"`, abandon row data, return note only

9. **Captcha / login wall detection:** if page contains text matching `/captcha|robot check|sign in to continue|are you a human/i` (regex on visible text via evaluate_script), invoke captcha-assist (see Step 5).

10. Return row object.

### Step 5 — Captcha-assist path

When a site triggers anti-bot:

1. Print to user:
   > "⚠ {site.name} requires captcha/login. Please solve it in the open browser tab, then reply `ok` to continue (or `skip` to skip site)."
2. Wait for user reply.
3. On `ok` reply, retry scrape from step 6 (extract). If still blocked, return row marked `⚠ blocked`.
4. On `skip` reply, return row marked `⚠ blocked`.

### Step 6 — Compute trust score per row

Trust score 0–100, computed inline per row.

**Inputs per row:** `site.reputation` (0–1), `rating` (0–5 or null), `reviews` (int or null), `verified` (bool or null), `match_status` (string).

**Formula:**

```
reputation_score = site.reputation × 100      // 0..100

if rating == null AND reviews == null:
    product_score = reputation_score          // fall back to site rep
else:
    rating_part  = (rating ?? 0) / 5 × 50              // 0..50
    review_part  = min(log10((reviews ?? 0) + 1) / 4, 1) × 30  // 0..30
    seller_part  = verified == true  ? 20
                 : verified == false ? 0
                 : 10                                    // unknown
    product_score = rating_part + review_part + seller_part

trust = round(0.5 × reputation_score + 0.5 × product_score)

// Apply penalties
if reviews != null AND reviews < 10:
    trust = min(trust, 60)                    // cap "few reviews"
if match_status == "closest":
    trust = max(trust - 15, 0)
if match_status == "not_found":
    trust = 0

trust = clamp(trust, 0, 100)
```

**Color badge:**

| Range | Badge |
|---|---|
| ≥ 80 | 🟢 |
| 60–79 | 🟡 |
| < 60 | 🔴 |

Display as `{trust}/100 {badge}`.

### Step 7 — Sort + render markdown table

**Sort:**
1. Primary: `price` ascending. Rows with `price == null` → bottom.
2. Secondary (ties): `trust` descending.

**Note column rules** (pick first matching):
- `match_status == "not_found"` → `⚠ not found`
- `match_status == "closest"` → `⚠ closest`
- captcha/blocked → `⚠ blocked`
- scrape error → `⚠ error`
- stock contains `out of stock` / `unavailable` → `⚠ oos`
- reviews < 10 → `⚠ few reviews`
- otherwise → `✅`

**Table template:**

```
| # | Site        | Price        | Rating | Reviews | Trust    | Link    | Note      |
|---|-------------|--------------|--------|---------|----------|---------|-----------|
| 1 | {name}      | {sym}{price} | {r}/5  | {revs}  | {t}/100 {badge} | [open]({url}) | {note} |
```

Format helpers:
- `{sym}{price}` — use `site.currency_symbol` from config; format price with thousands separator (e.g., `₹12,499`)
- `{r}` — `rating.toFixed(1)` or `—` if null
- `{revs}` — integer with thousands separator (e.g., `8,421`) or `—` if null
- `{t}` — integer 0–100
- `[open]({url})` — clickable markdown link to product page on that site

**Footer:**

```
Scraped {ok}/{N} sites. {skipped} skipped (blocked: {b}, no-match: {n}, error: {e}).
Best price: {site_min_price} {sym}{min_price}. Best trust: {site_max_trust} ({max_trust}).
Query: "{query}" | Country: {country_code} | Date: {YYYY-MM-DD HH:mm}
```

### Step 8 — Export (if `--export` flag set)

If `--export md`:
- Build filename: `vini-{slug(query)}-{YYYYMMDD-HHmm}.md`
- Write to current working directory
- Content: same markdown table + footer plus a top-of-file header:
  ```
  # vini-product-finder report
  **Query:** {query}
  **Country:** {country_code}
  **Source URL:** {input_url}
  **Generated:** {ISO timestamp}
  ```

If `--export csv`:
- Build filename: `vini-{slug(query)}-{YYYYMMDD-HHmm}.csv`
- Header: `Site,Price,Currency,Rating,Reviews,Trust,Link,Note`
- One row per site. Quote values containing commas.

`slug()` = lowercase, replace non-alphanumerics with `-`, collapse repeats, trim to 40 chars.

After export, print:
> "Exported to `{filename}`."

## Maintenance

- **Selector breaks:** If a site row consistently shows `⚠ error`, the DOM changed. Open the site in chrome, inspect, update the matching entry in `sites.json["countries"][CC][].selectors`.
- **Add a new country:** Add an entry to `countries`, list its sites with the same shape as existing ones. Also add domains to `country_detection.domain_to_country` and TLDs to `tld_fallback`.
- **Reputation tuning:** Review `reputation` values quarterly. Increase for sites with reliable shipping/returns; decrease after scam reports or major outages.
- **Captcha frequency:** If a site triggers captcha every run, reduce its reputation or remove until rate limit cools.

## Out of Scope

- Price history tracking over time
- User accounts / saved searches
- Live FX conversion (mixed-currency rows show original currency only)
- Headless chrome (chrome-devtools MCP is interactive by design)
- Coupon/cashback aggregation
- Image-based product matching
