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

(Append entries here after each manual smoke test run.)
