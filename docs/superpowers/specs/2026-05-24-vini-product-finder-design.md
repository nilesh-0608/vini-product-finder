# vini-product-finder — Design Spec

**Date:** 2026-05-24
**Author:** Nilesh
**Status:** Approved (brainstorming complete)

---

## 1. Overview & Invocation

**Skill name:** `vini-product-finder`

**Purpose:** User shares a product URL. Skill scrapes competitor sites within the same country, returns a markdown comparison table sorted by price ascending.

**Invocations:**
- Slash command: `/vini-find <url> [--all] [--export md|csv] [--country IN|US|...]`
- Natural language: "vini find this <url>", "compare prices for <url>"

**Inputs:**
- Required: product URL
- Optional flags:
  - `--all` — scrape every site for country (warn token cost, require confirm)
  - `--export <md|csv>` — write output file
  - `--country <code>` — override auto-detect

**Output:** Markdown table printed to CLI. Columns: `#, Site, Price, Rating, Reviews, Trust, Link, Note`. Export only if flag set.

---

## 2. Architecture & Files

```
vini-product-finder/
├── SKILL.md              # procedure, formulas, output spec
├── sites.json            # per-country site list + search templates + selectors
├── README.md             # install + usage
└── examples/
    └── sample-output.md  # reference table
```

**`sites.json` shape:**
```json
{
  "default_country": "IN",
  "countries": {
    "IN": [
      {
        "name": "Amazon.in",
        "domain": "amazon.in",
        "reputation": 0.95,
        "currency": "INR",
        "search_url": "https://www.amazon.in/s?k={query}",
        "selectors": {
          "result_link": "div[data-component-type='s-search-result'] h2 a",
          "title": "#productTitle",
          "price": ".a-price .a-offscreen",
          "rating": "span.a-icon-alt",
          "reviews": "#acrCustomerReviewText",
          "seller": "#sellerProfileTriggerId",
          "stock": "#availability span"
        }
      },
      { "name": "Flipkart", "domain": "flipkart.com", "reputation": 0.90 }
    ],
    "US": [
      { "name": "Amazon.com", "domain": "amazon.com", "reputation": 0.95 },
      { "name": "Walmart",   "domain": "walmart.com", "reputation": 0.88 },
      { "name": "BestBuy",   "domain": "bestbuy.com", "reputation": 0.85 },
      { "name": "eBay",      "domain": "ebay.com",    "reputation": 0.70 }
    ]
  }
}
```

Initial countries shipped: IN, US. Add more by appending blocks (see Maintenance in §6).

**Country detection order:**
1. `--country` flag (override)
2. URL TLD/domain heuristics (`.in` → IN, `amazon.com` → US, `amazon.ae` → AE)
3. Ask user if ambiguous

**Chrome MCP tools used:**
- `mcp__chrome-devtools__new_page` — open input URL
- `mcp__chrome-devtools__take_snapshot` — extract title/model/brand/image
- `mcp__chrome-devtools__navigate_page` — navigate each search URL
- `mcp__chrome-devtools__evaluate_script` — extract fields via selectors
- `mcp__chrome-devtools__wait_for` — wait for results render

---

## 3. Flow

```
1. Parse args        → URL, flags
2. Detect country    → from URL domain, ask if unclear
3. Open input URL    → chrome MCP new_page + wait_for load
4. Extract anchors   → title, brand, model
                       (snapshot DOM, regex/heuristics for model
                        from title/breadcrumb; image url captured
                        only for export note, not for matching)
5. Load sites.json   → pick country list, slice top 8 by reputation
                       (or all if --all + user confirms warning)
6. For each site:
   a. Build search query: prefer model, fall back to "brand title"
   b. Navigate search_url with query
   c. wait_for results, click first result link
   d. evaluate_script with selectors → {price, rating, reviews, url}
   e. Match check: title-similarity score vs original
      - >0.7  → use as-is
      - 0.4–0.7 → mark "closest match ⚠"
      - <0.4  → mark "not found ⚠"
   f. On captcha/login: retry once asking user to solve in chrome,
      else mark "blocked ⚠"
7. Compute Trust per row (formula in section 4)
8. Sort by price asc (rows with null price → bottom)
9. Render markdown table
10. If --export → write file ./vini-<slug>-<YYYYMMDD>.{md|csv}
```

**Failure modes handled:**
- Network/timeout → row marked "error ⚠", keep going
- Currency mismatch → normalize to country base currency, footnote rate
- Out of stock → still record price, flag in row

---

## 4. Trust Factor Formula

Combined score 0–100. Two parts blended:

```
reputation_score = sites.json["reputation"] × 100      # 0–100
                   # Amazon=95, Flipkart=90, Croma=85,
                   # Reliance=80, Meesho=70, unknown=40

product_score = (rating / 5) × 50                       # 0–50
              + min(log10(reviews + 1) / 4, 1) × 30     # 0–30
              + seller_verified_bonus                    # 0 or 20
                   # verified/official store → 20
                   # third-party seller       → 0
                   # unknown                  → 10

trust = round(0.5 × reputation_score + 0.5 × product_score)
```

**Display:** `87/100 🟢` (≥80 green, 60–79 yellow, <60 red)

**Edge cases:**
- No rating/reviews → product_score = reputation_score (fall back to site rep)
- New listing (<10 reviews) → cap product_score at 60, footnote "few reviews"
- Mismatched product (closest match flag) → subtract 15 trust, min 0

**Why this shape:**
- Site reputation alone misleads (Amazon scam sellers exist)
- Product score alone misleads (new listings on trusted site)
- Blend balances both; log on reviews avoids review-count dominance

---

## 5. Edge Cases & Output Spec

**Row status flags (Note col):**
- `✅` — matched, clean scrape
- `⚠ closest` — sim 0.4–0.7, user verify
- `⚠ blocked` — captcha unresolved
- `⚠ error` — scrape failed (timeout/selector miss)
- `⚠ oos` — out of stock
- `⚠ few reviews` — <10 reviews

**Currency:**
- Detect from input URL country
- Output prices in detected currency, symbol prefix (₹, $, €, AED)
- Mixed currency → show original price + footnote conversion hint (no live FX call — avoids extra dep)

**Token cost warning (--all):**
```
⚠ --all flag will scrape N sites for country IN.
   Estimated tokens: ~Nx3500 = M tokens. Proceed? (y/n)
```

**Sample output table:**
```
| # | Site        | Price    | Rating | Reviews | Trust    | Link    | Note      |
|---|-------------|----------|--------|---------|----------|---------|-----------|
| 1 | Flipkart    | ₹12,499  | 4.3/5  | 8,421   | 88 🟢    | [open]  | ✅        |
| 2 | Amazon.in   | ₹12,899  | 4.4/5  | 24,103  | 91 🟢    | [open]  | ✅        |
| 3 | Croma       | ₹13,499  | 4.1/5  | 312     | 74 🟡    | [open]  | ⚠ few rev |
| 4 | Meesho      | ₹14,200  | 3.8/5  | 56      | 52 🔴    | [open]  | ⚠ closest |
```

**Footer:**
```
Scraped 4/8 sites. 2 skipped (blocked: 1, no-match: 1).
Best price: Flipkart ₹12,499. Best trust: Amazon.in (91).
```

---

## 6. Testing & Install

**Install:**
- Skill lives at `H:\nilesh\custom-skills\vini-product-finder\`
- Symlink or copy to `~/.claude/skills/vini-product-finder/`
- Requires `chrome-devtools` MCP already configured (confirmed available in user env)
- Slash command: drop `vini-find.md` in `~/.claude/commands/` invoking the skill

**Testing strategy** (manual; instruction-based skill, no unit framework):

1. **Smoke test** — known product URL per country
   - `iPhone 15` from amazon.in → expect Flipkart/Croma/Reliance rows
   - `iPhone 15` from amazon.com → expect Walmart/BestBuy/Target rows
2. **Edge cases**
   - URL with no model number (generic listing) → falls back to title search
   - Captcha trigger (rapid retry Amazon) → user-assist path
   - Out-of-stock product → row flagged
   - Niche product (book ISBN) → only Amazon matches, others closest/not-found
3. **Output validation**
   - Table renders correctly in CLI
   - Sort = price asc, nulls bottom
   - Export `--export csv` produces valid CSV
   - Trust scores within 0–100 range

**Maintenance notes** in SKILL.md:
- If site changes DOM → update selector in `sites.json`
- Add new country → append country block in `sites.json`
- Reputation scores reviewed quarterly

---

## 7. Out of Scope (YAGNI)

- Price history / tracking over time
- User accounts / saved searches
- Live FX conversion (footnote only)
- Headless chrome mode (chrome MCP is interactive by design)
- Coupon/cashback aggregation
- Image-based product matching (text anchors only)

---

## 8. Decisions Log

| Decision | Choice | Reason |
|---|---|---|
| Sites scope | Country-specific, auto-detect from URL | User location-aware results |
| Search strategy | Extract title + model + brand + image, use whichever fits site | Higher match accuracy across heterogeneous sites |
| Max sites | 8 default, `--all` opt-in with token warning | Balance coverage vs cost |
| Trust formula | 50/50 site reputation + product score | Neither alone is reliable |
| No-match behavior | Show closest match with warning | More useful than silent skip |
| Captcha | Retry once with user help, else skip | Respect user, avoid hangs |
| Skill structure | SKILL.md + sites.json config | Deterministic + maintainable |
| Output | Markdown CLI + on-demand export | Default light, export when needed |
| Sort | Price ascending | Primary user intent = cheapest |
