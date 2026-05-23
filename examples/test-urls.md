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

## Smoke test log

### 2026-05-24 — first run / IN mainstream

- **URL:** https://www.amazon.in/dp/B0CHX2F5QT (iPhone 15 128GB Blue)
- **Country detected:** IN
- **Sites verified:** 2 of 8 (limited scope due to token cost — full sweep deferred to user)
  - Amazon.in: title/rating/reviews extracted ok; price null (currently unavailable → ⚠ oos)
  - Flipkart: selectors stale, discovered new ones, updated `sites.json`. Extracted price ₹48,650, rating 4.6, 9,227 reviews
- **Result table demoed:** see chat session 2026-05-24
- **Issues found:**
  - Flipkart `_1fQZEK, s1Q9rs, IRpwTa` link selectors broken — replaced with `a.k7wcnx[href*='/p/']`
  - Flipkart `_30jeq3` price selector broken — replaced with `Nx9bqj.CxhGGd`
  - Likely: other IN sites (Croma, Reliance, TataCliq, Meesho, Ajio, Myntra) have similar selector drift — verify on next user run
- **Fixes applied:** Flipkart selectors updated in `sites.json`
- **Next:** user to run full `/vini-find <url>` and patch remaining stale selectors per site

### 2026-05-24 — continued verification

- **Croma:**
  - Search URL needed `:relevance` suffix (`searchB?q={query}:relevance&text={query}`) — fixed
  - PLP card title: `h3.product-title.plp-prod-title`
  - PLP card price: `span.amount.plp-srp-new-amount` (sale), `span.amount` (MRP strike)
  - PDP title: `h1.pd-title` ✓
  - PDP price: `span#pdp-product-price` (more stable than class)
  - Sample: iPhone 15 128GB Black ₹59,900 (was ₹69,900), 3.4/5, 79 reviews
  - **Fixed in sites.json**
- **Reliance Digital:**
  - Both `/search?q=X` and `/search?q=X:relevance` return "page not found"
  - Likely server-side bot detection or URL pattern wrong
  - **Action needed:** investigate via browser session, find working search URL, update config
  - **Status:** marked for fix; will currently return ⚠ error on every run
- **TataCliq:** Selectors updated. Confirmed `a.ProductModule__base` for result link, `h3.ProductDescription__boldText` for PLP price. iPhone 15 not in catalog (only accessories) — expect ⚠ closest/not_found for phones.
- **Meesho:** "Oops! No results found" for iPhone 15. Meesho catalog is fashion/budget — phones not typical. Selectors unverifiable; expect ⚠ not_found for premium electronics.
- **Ajio:** Fashion-first; no iPhones. Confirmed result link `a.rilrtl-products-list__link`. Fixed price selector — actual class is `span.orginal-price` (typo "orginal"). Expect ⚠ closest for non-fashion queries.
- **Myntra:** Fashion-only too; iPhone search returns cases/accessories. Price uses "Rs." prefix not "₹". Selector loosened to `a[href*='/buy']`. Added `notes` field flagging this site as fashion-first.
- **Sites not yet verified:** Amazon.com, Walmart, BestBuy, Target, eBay, Newegg (US); Amazon.ae, Noon (AE)

### Lessons learned (2026-05-24 session)

1. **~50% of IN site selectors drifted** since first spec write. Hash-class frameworks (Flipkart, Meesho) drift fastest. ID-based selectors (Croma `#pdp-product-price`) more stable.
2. **3 of 8 IN sites are fashion-only** (Ajio, Myntra, Meesho) — they return zero/wrong matches for electronics. Consider per-category site lists, or accept noise.
3. **Search URL syntax varies wildly.** Croma needed `:relevance`. Reliance Digital pattern unknown. Build search URL templates carefully and verify.
4. **Bot/rate-limit detection didn't fire** in casual testing — single requests with chrome MCP look human. Captcha-assist path untested in this run.
5. **Recommend:** before each /vini-find run, accept that 1-3 rows will be `⚠ error` from drift. Periodic selector audit needed.

### Demo table (Amazon.in + Flipkart, iPhone 15 Blue 128GB)

| # | Site      | Price    | Rating | Reviews | Trust       | Link                                                          | Note   |
|---|-----------|----------|--------|---------|-------------|---------------------------------------------------------------|--------|
| 1 | Flipkart  | ₹48,650  | 4.6/5  | 9,227   | 88/100 🟢   | [open](https://www.flipkart.com/apple-iphone-15-blue-128-gb/p/itmbf14ef54f645d) | ✅     |
| 2 | Amazon.in | —        | 4.5/5  | 11,909  | 95/100 🟢   | [open](https://www.amazon.in/dp/B0CHX2F5QT)                  | ⚠ oos  |

Footer: Scraped 2/2 demoed. Best price: Flipkart ₹48,650. Best trust: Amazon.in (95).

