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
