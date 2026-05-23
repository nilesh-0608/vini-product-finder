# vini-product-finder Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a Claude Code skill that accepts a product URL, scrapes competitor sites via chrome-devtools MCP, and returns a sorted markdown comparison table with price, rating, reviews, and a computed trust score.

**Architecture:** Instruction-based skill (SKILL.md) drives Claude through scrape/score/render procedure. Site list and CSS selectors live in a separate `sites.json` config per country. Output is markdown to CLI with optional file export. No runtime scripts — Claude executes chrome-devtools MCP tool calls directly per SKILL.md instructions.

**Tech Stack:** Markdown skill spec, JSON config, chrome-devtools MCP tools (`new_page`, `take_snapshot`, `evaluate_script`, `navigate_page`, `wait_for`), slash command stub.

---

## File Structure

| Path | Responsibility |
|---|---|
| `vini-product-finder/SKILL.md` | Skill instructions: invocation triggers, flow procedure, trust formula, output spec |
| `vini-product-finder/sites.json` | Per-country site list with reputation, search URL templates, CSS selectors |
| `vini-product-finder/README.md` | Install, usage, maintenance notes |
| `vini-product-finder/examples/sample-output.md` | Reference output for visual validation |
| `vini-product-finder/examples/test-urls.md` | Curated test URLs per country/category for smoke tests |
| `~/.claude/commands/vini-find.md` | Slash command that invokes the skill with arguments |

All paths absolute root: `H:\nilesh\custom-skills\vini-product-finder\`.

Note: this is an instruction-driven skill, not a code project. "Tests" are manual smoke runs with curated URLs (Task 11) — no unit-test framework.

---

## Task 1: Scaffold project directory

**Files:**
- Create: `H:\nilesh\custom-skills\vini-product-finder\examples\`
- Create: `H:\nilesh\custom-skills\vini-product-finder\.gitignore`

- [ ] **Step 1: Create examples directory**

```bash
mkdir -p "H:\nilesh\custom-skills\vini-product-finder\examples"
```

Expected: directory exists, no error.

- [ ] **Step 2: Write `.gitignore`**

```
# OS
.DS_Store
Thumbs.db

# Editor
.vscode/
.idea/

# Local exports from skill runs
vini-*.md
vini-*.csv

# Logs
*.log
```

- [ ] **Step 3: Init git repo**

```bash
cd "H:\nilesh\custom-skills\vini-product-finder" && git init && git add .gitignore && git commit -m "chore: init repo + gitignore"
```

Expected: git initialized, first commit made.

---

## Task 2: Author sites.json — IN sites

**Files:**
- Create: `H:\nilesh\custom-skills\vini-product-finder\sites.json`

- [ ] **Step 1: Write sites.json with IN block**

```json
{
  "version": 1,
  "default_country": "IN",
  "country_detection": {
    "domain_to_country": {
      "amazon.in": "IN",
      "flipkart.com": "IN",
      "myntra.com": "IN",
      "croma.com": "IN",
      "reliancedigital.in": "IN",
      "meesho.com": "IN",
      "tatacliq.com": "IN",
      "ajio.com": "IN",
      "amazon.com": "US",
      "walmart.com": "US",
      "bestbuy.com": "US",
      "ebay.com": "US",
      "target.com": "US",
      "newegg.com": "US",
      "amazon.ae": "AE",
      "noon.com": "AE"
    },
    "tld_fallback": {
      ".in": "IN",
      ".com": "US",
      ".ae": "AE",
      ".co.uk": "UK"
    }
  },
  "countries": {
    "IN": [
      {
        "name": "Amazon.in",
        "domain": "amazon.in",
        "reputation": 0.95,
        "currency": "INR",
        "currency_symbol": "₹",
        "search_url": "https://www.amazon.in/s?k={query}",
        "selectors": {
          "result_link": "div[data-component-type='s-search-result'] h2 a",
          "title": "#productTitle",
          "price": ".a-price .a-offscreen",
          "rating": "span[data-hook='rating-out-of-text'], span.a-icon-alt",
          "reviews": "#acrCustomerReviewText",
          "seller": "#sellerProfileTriggerId, #merchant-info",
          "stock": "#availability span"
        }
      },
      {
        "name": "Flipkart",
        "domain": "flipkart.com",
        "reputation": 0.90,
        "currency": "INR",
        "currency_symbol": "₹",
        "search_url": "https://www.flipkart.com/search?q={query}",
        "selectors": {
          "result_link": "a._1fQZEK, a.s1Q9rs, a.IRpwTa",
          "title": "span.B_NuCI, h1._6EBuvT",
          "price": "div._30jeq3, div.Nx9bqj",
          "rating": "div._3LWZlK, div.XQDdHH",
          "reviews": "span._2_R_DZ, span.Wphh3N",
          "seller": "div#sellerName span span",
          "stock": "div._16FRp0"
        }
      },
      {
        "name": "Croma",
        "domain": "croma.com",
        "reputation": 0.85,
        "currency": "INR",
        "currency_symbol": "₹",
        "search_url": "https://www.croma.com/searchB?q={query}",
        "selectors": {
          "result_link": "a.product-img, h3.product-title a",
          "title": "h1.pd-title, h1.product-title",
          "price": "span.amount, span.new-price",
          "rating": "span.rating-text, div.bv_avgRating_component_container",
          "reviews": "span.review-count, div.bv_numReviews_text",
          "seller": "span.seller-name",
          "stock": "div.pd-stock, span.availability"
        }
      },
      {
        "name": "Reliance Digital",
        "domain": "reliancedigital.in",
        "reputation": 0.80,
        "currency": "INR",
        "currency_symbol": "₹",
        "search_url": "https://www.reliancedigital.in/search?q={query}",
        "selectors": {
          "result_link": "a.sp__product",
          "title": "h1.pdp__title",
          "price": "span.pdp__offerPrice, span.TextWeb__Text-sc-1cyx778-0",
          "rating": "div.pr__rating__txt",
          "reviews": "div.pr__rating__count",
          "seller": "span.sold-by-name",
          "stock": "div.stock-status"
        }
      },
      {
        "name": "TataCliq",
        "domain": "tatacliq.com",
        "reputation": 0.78,
        "currency": "INR",
        "currency_symbol": "₹",
        "search_url": "https://www.tatacliq.com/search/?searchCategory=all&text={query}",
        "selectors": {
          "result_link": "a.ProductModule__base, a[data-testid='product-card']",
          "title": "h1.ProductDetailsMainCard__productName",
          "price": "h3.ProductDetailsMainCard__price, span.PriceFromHistoryCard__offerPrice",
          "rating": "div.ProductDescriptionPage__rating",
          "reviews": "div.ProductDescriptionPage__reviews",
          "seller": "span.SellerInfo__sellerName",
          "stock": "div.OutOfStock"
        }
      },
      {
        "name": "Meesho",
        "domain": "meesho.com",
        "reputation": 0.70,
        "currency": "INR",
        "currency_symbol": "₹",
        "search_url": "https://www.meesho.com/search?q={query}",
        "selectors": {
          "result_link": "a.ProductList__GridCol-sc-8lnc8o-0, a[data-testid='product-card']",
          "title": "h1[data-testid='product-name']",
          "price": "h4[data-testid='product-price']",
          "rating": "span[data-testid='rating-text']",
          "reviews": "span[data-testid='rating-count']",
          "seller": "div[data-testid='supplier-name']",
          "stock": "div.OutOfStockBanner"
        }
      }
    ]
  }
}
```

- [ ] **Step 2: Validate JSON parses**

```bash
node -e "JSON.parse(require('fs').readFileSync('H:/nilesh/custom-skills/vini-product-finder/sites.json'))"
```

Expected: no output (silent success). If error, fix JSON syntax.

- [ ] **Step 3: Commit**

```bash
git add sites.json && git commit -m "feat: add sites.json with IN site config"
```

---

## Task 3: Author sites.json — US sites + AE

**Files:**
- Modify: `H:\nilesh\custom-skills\vini-product-finder\sites.json`

- [ ] **Step 1: Add US and AE country blocks**

Open `sites.json`. After the closing `]` of the `"IN"` block, before the closing `}` of `countries`, insert:

```json
    ,
    "US": [
      {
        "name": "Amazon.com",
        "domain": "amazon.com",
        "reputation": 0.95,
        "currency": "USD",
        "currency_symbol": "$",
        "search_url": "https://www.amazon.com/s?k={query}",
        "selectors": {
          "result_link": "div[data-component-type='s-search-result'] h2 a",
          "title": "#productTitle",
          "price": ".a-price .a-offscreen",
          "rating": "span[data-hook='rating-out-of-text'], span.a-icon-alt",
          "reviews": "#acrCustomerReviewText",
          "seller": "#sellerProfileTriggerId, #merchant-info",
          "stock": "#availability span"
        }
      },
      {
        "name": "Walmart",
        "domain": "walmart.com",
        "reputation": 0.88,
        "currency": "USD",
        "currency_symbol": "$",
        "search_url": "https://www.walmart.com/search?q={query}",
        "selectors": {
          "result_link": "a[link-identifier], a.absolute.w-100",
          "title": "h1[itemprop='name']",
          "price": "span[itemprop='price'], div[data-testid='price-wrap'] span",
          "rating": "span.rating-number, span.f7",
          "reviews": "a[itemprop='ratingCount'], span.f7.gray",
          "seller": "a[data-testid='seller-name']",
          "stock": "div[data-testid='fulfillment-shipping-text']"
        }
      },
      {
        "name": "BestBuy",
        "domain": "bestbuy.com",
        "reputation": 0.85,
        "currency": "USD",
        "currency_symbol": "$",
        "search_url": "https://www.bestbuy.com/site/searchpage.jsp?st={query}",
        "selectors": {
          "result_link": "h4.sku-title a, a.image-link",
          "title": "h1.heading-5",
          "price": "div.priceView-customer-price span[aria-hidden='true']",
          "rating": "span.c-ratings-reviews-v4 p.visually-hidden",
          "reviews": "span.c-reviews-v4",
          "seller": "div.sold-by-msrkt",
          "stock": "button[data-button-state='ADD_TO_CART']"
        }
      },
      {
        "name": "Target",
        "domain": "target.com",
        "reputation": 0.85,
        "currency": "USD",
        "currency_symbol": "$",
        "search_url": "https://www.target.com/s?searchTerm={query}",
        "selectors": {
          "result_link": "a[data-test='product-title']",
          "title": "h1[data-test='product-title']",
          "price": "span[data-test='product-price']",
          "rating": "span[data-test='ratings']",
          "reviews": "span[data-test='ratings-count']",
          "seller": "a[data-test='@web/SellerName']",
          "stock": "div[data-test='inStockOnlineText']"
        }
      },
      {
        "name": "eBay",
        "domain": "ebay.com",
        "reputation": 0.70,
        "currency": "USD",
        "currency_symbol": "$",
        "search_url": "https://www.ebay.com/sch/i.html?_nkw={query}",
        "selectors": {
          "result_link": "a.s-item__link",
          "title": "h1.x-item-title__mainTitle span",
          "price": "div.x-price-primary span",
          "rating": "div.x-star-rating, span.review-item-stars",
          "reviews": "a[href*='reviews'] span.ux-textspans",
          "seller": "div.x-sellercard-atf__info a",
          "stock": "div.x-quantity__availability"
        }
      }
    ],
    "AE": [
      {
        "name": "Amazon.ae",
        "domain": "amazon.ae",
        "reputation": 0.92,
        "currency": "AED",
        "currency_symbol": "AED ",
        "search_url": "https://www.amazon.ae/s?k={query}",
        "selectors": {
          "result_link": "div[data-component-type='s-search-result'] h2 a",
          "title": "#productTitle",
          "price": ".a-price .a-offscreen",
          "rating": "span[data-hook='rating-out-of-text'], span.a-icon-alt",
          "reviews": "#acrCustomerReviewText",
          "seller": "#sellerProfileTriggerId, #merchant-info",
          "stock": "#availability span"
        }
      },
      {
        "name": "Noon",
        "domain": "noon.com",
        "reputation": 0.85,
        "currency": "AED",
        "currency_symbol": "AED ",
        "search_url": "https://www.noon.com/uae-en/search/?q={query}",
        "selectors": {
          "result_link": "a.productContainer, a[data-qa='product-name']",
          "title": "h1[data-qa='pdp-name-title']",
          "price": "div[data-qa='div-price-now'], span.priceNow",
          "rating": "div[data-qa='ratings-average-text']",
          "reviews": "div[data-qa='ratings-total-text']",
          "seller": "div[data-qa='vendor-link']",
          "stock": "div.outOfStock"
        }
      }
    ]
```

- [ ] **Step 2: Validate JSON parses**

```bash
node -e "JSON.parse(require('fs').readFileSync('H:/nilesh/custom-skills/vini-product-finder/sites.json'))"
```

Expected: silent success.

- [ ] **Step 3: Commit**

```bash
git add sites.json && git commit -m "feat: add US and AE site configs"
```

---

## Task 4: Write SKILL.md — frontmatter + invocation triggers

**Files:**
- Create: `H:\nilesh\custom-skills\vini-product-finder\SKILL.md`

- [ ] **Step 1: Write frontmatter + Invocation section**

```markdown
---
name: vini-product-finder
description: Use when user shares a product URL and wants to compare prices/ratings/trust across competitor e-commerce sites in the same country. Scrapes via chrome-devtools MCP and outputs a sorted markdown table. Triggers on URLs from amazon.in, flipkart.com, amazon.com, walmart.com, noon.com, ebay.com etc.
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
```

- [ ] **Step 2: Commit**

```bash
git add SKILL.md && git commit -m "feat: SKILL.md frontmatter and invocation triggers"
```

---

## Task 5: SKILL.md — argument parsing + country detection

**Files:**
- Modify: `H:\nilesh\custom-skills\vini-product-finder\SKILL.md` (append)

- [ ] **Step 1: Append Procedure → Step 1 (parse args) and Step 2 (detect country)**

```markdown

## Procedure

Load `sites.json` from the skill directory (`H:\nilesh\custom-skills\vini-product-finder\sites.json`) at start.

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
   > "Couldn't detect country from URL. Pick one: IN, US, AE, … "

Store result as `country_code`. Pull `country_sites = sites.json["countries"][country_code]`.
```

- [ ] **Step 2: Commit**

```bash
git add SKILL.md && git commit -m "feat: SKILL.md arg parsing and country detection"
```

---

## Task 6: SKILL.md — anchor extraction from input URL

**Files:**
- Modify: `H:\nilesh\custom-skills\vini-product-finder\SKILL.md` (append)

- [ ] **Step 1: Append Step 3 (extract anchors)**

```markdown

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
```

- [ ] **Step 2: Commit**

```bash
git add SKILL.md && git commit -m "feat: SKILL.md product anchor extraction"
```

---

## Task 7: SKILL.md — per-site scrape loop

**Files:**
- Modify: `H:\nilesh\custom-skills\vini-product-finder\SKILL.md` (append)

- [ ] **Step 1: Append Step 4 (scrape loop)**

```markdown

### Step 4 — Pick sites + scrape loop

**Pick sites:**
- If `--all` flag: confirm with user first:
  > "⚠ `--all` will scrape {N} sites for {country_code}. Estimated tokens: ~{N×3500}. Proceed? (y/n)"
  Wait for `y` before continuing.
- Else: take top 8 from `country_sites` sorted by `reputation` descending.

**For each site, perform:**

```
results = []
for site in selected_sites:
    row = scrape_site(site, query, original_anchors)
    results.append(row)
```

**`scrape_site(site, query, anchors)` procedure:**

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
     title:   text(sel.title),
     price_raw: text(sel.price),
     rating_raw: text(sel.rating),
     reviews_raw: text(sel.reviews),
     seller:  text(sel.seller),
     stock:   text(sel.stock),
     url:     location.href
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

9. **Captcha / login wall detection:** if page contains text `/captcha|robot check|sign in to continue/i` (regex on visible text via evaluate_script), invoke captcha-assist (see Step 5).

10. Return row object.

### Step 5 — Captcha-assist path

When a site triggers anti-bot:

1. Print to user:
   > "⚠ {site.name} requires captcha/login. Please solve it in the open browser tab, then reply `ok` to continue."
2. Wait for user reply.
3. On `ok` reply, retry scrape from step 6 (extract). If still blocked, return row marked `⚠ blocked`.
4. On `skip` reply, return row marked `⚠ blocked`.
```

- [ ] **Step 2: Commit**

```bash
git add SKILL.md && git commit -m "feat: SKILL.md per-site scrape loop and captcha path"
```

---

## Task 8: SKILL.md — trust score calculation

**Files:**
- Modify: `H:\nilesh\custom-skills\vini-product-finder\SKILL.md` (append)

- [ ] **Step 1: Append Step 6 (compute trust)**

```markdown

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
```

- [ ] **Step 2: Commit**

```bash
git add SKILL.md && git commit -m "feat: SKILL.md trust score formula"
```

---

## Task 9: SKILL.md — render output + export

**Files:**
- Modify: `H:\nilesh\custom-skills\vini-product-finder\SKILL.md` (append)

- [ ] **Step 1: Append Step 7 (render) and Step 8 (export)**

```markdown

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
```

- [ ] **Step 2: Commit**

```bash
git add SKILL.md && git commit -m "feat: SKILL.md render output and export"
```

---

## Task 10: SKILL.md — maintenance notes + closing

**Files:**
- Modify: `H:\nilesh\custom-skills\vini-product-finder\SKILL.md` (append)

- [ ] **Step 1: Append Maintenance + Out of Scope sections**

```markdown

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
```

- [ ] **Step 2: Commit**

```bash
git add SKILL.md && git commit -m "docs: SKILL.md maintenance and out-of-scope"
```

---

## Task 11: Write README.md

**Files:**
- Create: `H:\nilesh\custom-skills\vini-product-finder\README.md`

- [ ] **Step 1: Write README**

````markdown
# vini-product-finder

Claude Code skill that takes a product URL and returns a price/rating/trust comparison across competitor e-commerce sites in the same country.

## Features

- Auto-detects country from URL domain (IN, US, AE — extensible)
- Scrapes top 8 sites by reputation (or all with `--all` flag)
- Computes 0–100 trust score blending site reputation + product rating/reviews/seller-verification
- Sorts by best price first
- Optional `md`/`csv` export
- Handles captcha walls with user-assisted retry

## Install

1. Clone or symlink this directory into `~/.claude/skills/`:

   **Windows:**
   ```powershell
   New-Item -ItemType SymbolicLink -Path "$env:USERPROFILE\.claude\skills\vini-product-finder" -Target "H:\nilesh\custom-skills\vini-product-finder"
   ```

   **macOS/Linux:**
   ```bash
   ln -s "$PWD" ~/.claude/skills/vini-product-finder
   ```

2. Ensure `chrome-devtools` MCP is installed:
   ```bash
   claude mcp add chrome-devtools
   ```

3. Install the slash command:
   ```bash
   cp commands/vini-find.md ~/.claude/commands/vini-find.md
   ```

4. Restart Claude Code.

## Usage

**Slash command:**
```
/vini-find https://www.amazon.in/dp/B0CHX2F5QT
/vini-find https://www.flipkart.com/iphone-15/p/itm6ac6485515ae4 --all
/vini-find https://www.amazon.com/dp/B0CHX1W1XY --export csv --country US
```

**Natural language:**
```
vini find this https://www.amazon.in/dp/B0CHX2F5QT
compare prices for https://www.flipkart.com/iphone-15/...
```

## Flags

| Flag | Description |
|---|---|
| `--all` | Scrape every site for the country (warns token cost first) |
| `--export md\|csv` | Write output to a file in CWD |
| `--country <CODE>` | Override auto-detection (IN, US, AE, …) |

## Sample output

See `examples/sample-output.md`.

## Maintenance

Update `sites.json` when:
- A site's DOM changes (selectors break → all `⚠ error`)
- You want to add a new country (extend `countries` + `country_detection`)
- You want to adjust site `reputation` scores

See SKILL.md → Maintenance section for details.

## License

MIT
````

- [ ] **Step 2: Commit**

```bash
git add README.md && git commit -m "docs: README with install and usage"
```

---

## Task 12: Create slash command file

**Files:**
- Create: `H:\nilesh\custom-skills\vini-product-finder\commands\vini-find.md`

- [ ] **Step 1: Create commands directory**

```bash
mkdir -p "H:\nilesh\custom-skills\vini-product-finder\commands"
```

- [ ] **Step 2: Write slash command**

````markdown
---
description: Compare a product URL across competitor e-commerce sites in same country. Args: <url> [--all] [--export md|csv] [--country CODE]
---

Invoke the `vini-product-finder` skill with these arguments: $ARGUMENTS

If `$ARGUMENTS` is empty, ask user for a product URL.

Follow the skill's procedure exactly. Do not skip captcha-assist or token-cost confirmation steps. Always print the markdown table at the end, even if some sites were skipped.
````

- [ ] **Step 3: Commit**

```bash
git add commands/vini-find.md && git commit -m "feat: add /vini-find slash command"
```

---

## Task 13: Add sample output + test URLs

**Files:**
- Create: `H:\nilesh\custom-skills\vini-product-finder\examples\sample-output.md`
- Create: `H:\nilesh\custom-skills\vini-product-finder\examples\test-urls.md`

- [ ] **Step 1: Write `examples/sample-output.md`**

```markdown
# Sample output — vini-product-finder

Query for an iPhone 15 starting from `https://www.amazon.in/dp/B0CHX2F5QT`:

| # | Site             | Price    | Rating | Reviews | Trust         | Link    | Note      |
|---|------------------|----------|--------|---------|---------------|---------|-----------|
| 1 | Flipkart         | ₹12,499  | 4.3/5  | 8,421   | 88/100 🟢     | [open](https://flipkart.com/...) | ✅ |
| 2 | Amazon.in        | ₹12,899  | 4.4/5  | 24,103  | 91/100 🟢     | [open](https://amazon.in/...)    | ✅ |
| 3 | Croma            | ₹13,499  | 4.1/5  | 312     | 74/100 🟡     | [open](https://croma.com/...)    | ⚠ few reviews |
| 4 | Reliance Digital | ₹13,799  | 4.2/5  | 1,205   | 79/100 🟡     | [open](https://reliancedigital.in/...) | ✅ |
| 5 | TataCliq         | ₹13,999  | 4.0/5  | 88      | 65/100 🟡     | [open](https://tatacliq.com/...) | ⚠ few reviews |
| 6 | Meesho           | ₹14,200  | 3.8/5  | 56      | 52/100 🔴     | [open](https://meesho.com/...)   | ⚠ closest |
| 7 | Ajio             | —        | —      | —       | 40/100 🔴     | —       | ⚠ blocked |
| 8 | Myntra           | —        | —      | —       | 0/100 🔴      | —       | ⚠ not found |

Scraped 6/8 sites. 2 skipped (blocked: 1, no-match: 1).
Best price: Flipkart ₹12,499. Best trust: Amazon.in (91).
Query: "iphone 15" | Country: IN | Date: 2026-05-24 14:32
```

- [ ] **Step 2: Write `examples/test-urls.md`**

```markdown
# Curated test URLs — use for smoke testing after selector changes

## IN

| Category | URL |
|---|---|
| Mainstream electronics | https://www.amazon.in/dp/B0CHX2F5QT (iPhone 15) |
| Generic listing | https://www.flipkart.com/samsung-galaxy-m14-5g/p/itmf7d39c9c84f9b |
| Niche / few reviews | https://www.croma.com/jbl-flip-6-portable-bluetooth-speaker-blue-/p/263573 |
| Likely blocked | https://www.meesho.com/product/abc123 (rapid retry → captcha) |

## US

| Category | URL |
|---|---|
| Mainstream electronics | https://www.amazon.com/dp/B0CHX1W1XY |
| Walmart-exclusive | https://www.walmart.com/ip/onn-roku-tv/123456 |
| Book ISBN | https://www.amazon.com/dp/0735619670 (only Amazon should match) |

## AE

| Category | URL |
|---|---|
| Mainstream | https://www.amazon.ae/dp/B0CHX1W1XY |
| Noon-original | https://www.noon.com/uae-en/example-product/N12345/p |

## Expected outcomes

- Mainstream electronics: 6+ rows matched, `✅` notes
- Generic listing: most rows matched but several `⚠ closest`
- Niche / few reviews: 1–3 rows matched, rest `⚠ not found`
- Book ISBN: only Amazon-family rows, rest `⚠ not found`
- Likely blocked: captcha-assist prompt fires
```

- [ ] **Step 3: Commit**

```bash
git add examples/ && git commit -m "docs: sample output and curated test URLs"
```

---

## Task 14: Smoke test — mainstream IN product

**Files:**
- Read only

- [ ] **Step 1: Install skill locally (Windows / PowerShell)**

Run PowerShell as Administrator (required for symlinks on Windows):

```powershell
New-Item -ItemType SymbolicLink `
  -Path "$env:USERPROFILE\.claude\skills\vini-product-finder" `
  -Target "H:\nilesh\custom-skills\vini-product-finder"
```

If symlink fails (no admin or filesystem restriction), copy instead:

```powershell
Copy-Item -Recurse "H:\nilesh\custom-skills\vini-product-finder" "$env:USERPROFILE\.claude\skills\vini-product-finder"
```

Also install the slash command:

```powershell
Copy-Item "H:\nilesh\custom-skills\vini-product-finder\commands\vini-find.md" "$env:USERPROFILE\.claude\commands\vini-find.md"
```

Restart Claude Code so the skill loads.

- [ ] **Step 2: Verify chrome-devtools MCP available**

In Claude Code, type:
```
/mcp
```

Expected: `chrome-devtools` listed as connected. If not, install and retry.

- [ ] **Step 3: Run smoke test 1 — IN mainstream electronics**

Use a URL from `examples/test-urls.md` IN section, mainstream electronics row.

In Claude Code:
```
/vini-find <that URL>
```

Expected:
- Country detected as IN
- Query printed: `Searching for: "Apple iPhone 15 …" in country IN across 6 sites…`
- 4+ rows return with `✅` status
- Table sorts by price ascending
- Footer shows scrape counts

- [ ] **Step 4: Document result**

Append to `examples/test-urls.md` under a new `## Smoke test log` section:

```markdown
## Smoke test log

### 2026-05-24 — Task 14 / IN mainstream
- URL: <URL>
- Sites scraped: X/8
- Match quality: N ✅, M ⚠ closest, K ⚠ blocked
- Issues found: <list any selector or flow problems>
- Fixes applied: <list selectors updated, or "none">
```

- [ ] **Step 5: Commit**

```bash
git add examples/test-urls.md && git commit -m "test: log IN mainstream smoke test result"
```

If any selectors needed fixing, also stage `sites.json`.

---

## Task 15: Smoke test — US mainstream + captcha-assist path

**Files:**
- Read only

- [ ] **Step 1: Run smoke test 2 — US mainstream**

Use a URL from `examples/test-urls.md` US mainstream row.

```
/vini-find <US URL>
```

Expected:
- Country detected as US
- Walmart, BestBuy, Target, eBay rows returned
- At least 3 with `✅`

- [ ] **Step 2: Run smoke test 3 — force captcha**

Use the "Likely blocked" URL or run a rapid second query against amazon.in for the same product.

Expected:
- Skill prints `⚠ … requires captcha/login. Please solve in browser tab, then reply ok`
- After user solves + replies `ok`, scrape resumes
- If skipped, row marked `⚠ blocked`

- [ ] **Step 3: Run smoke test 4 — `--export csv`**

```
/vini-find <any working URL> --export csv
```

Expected:
- Table prints to CLI as usual
- File `vini-<slug>-<timestamp>.csv` written to CWD
- Open file: header line present, one row per site, commas inside values are quoted

- [ ] **Step 4: Run smoke test 5 — `--all` flag**

```
/vini-find <any working URL> --all
```

Expected:
- Skill prompts: `⚠ --all will scrape N sites for {country}. Estimated tokens: ~M. Proceed? (y/n)`
- On `n`, skill aborts cleanly
- On `y`, full sweep proceeds

- [ ] **Step 5: Document and commit**

Append to `examples/test-urls.md` smoke test log with results from each of the 4 tests. Then:

```bash
git add examples/test-urls.md && git commit -m "test: log US + edge case smoke tests"
```

---

## Task 16: Final review pass

**Files:**
- Read all skill files

- [ ] **Step 1: Read every skill file end-to-end**

Files to read in order:
- `SKILL.md`
- `sites.json`
- `README.md`
- `commands/vini-find.md`
- `examples/sample-output.md`
- `examples/test-urls.md`

Verify:
- SKILL.md procedure steps reference each other consistently (Step 1 → 2 → 3 …)
- All site entries in `sites.json` have the same selector keys (`result_link`, `title`, `price`, `rating`, `reviews`, `seller`, `stock`)
- All domains used in `country_detection.domain_to_country` have a matching entry under `countries.{code}` (or are noted as detection-only)
- README install commands work as written (no typos in paths)
- Trust formula in SKILL.md matches the one in `docs/superpowers/specs/2026-05-24-vini-product-finder-design.md`
- `examples/sample-output.md` table format matches the rendering rules in SKILL.md Step 7

- [ ] **Step 2: Fix any drift inline**

If you find inconsistencies, fix them in the offending file. Common fixes:
- Selector key missing → add with placeholder `null` and TODO comment in `sites.json` referencing the site URL to inspect
- Rendering format drift → bring `sample-output.md` in line with SKILL.md
- Path typo → correct

- [ ] **Step 3: Commit fixes**

```bash
git add -A && git commit -m "chore: post-implementation consistency fixes"
```

If no fixes needed, skip commit.

---

## Done

Skill is installed, smoke-tested, and committed. Hand back to user to run real queries.
