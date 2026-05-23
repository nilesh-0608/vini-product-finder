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

   **Windows (PowerShell as Administrator):**
   ```powershell
   New-Item -ItemType SymbolicLink `
     -Path "$env:USERPROFILE\.claude\skills\vini-product-finder" `
     -Target "H:\nilesh\custom-skills\vini-product-finder"
   ```

   If no admin rights, copy instead:
   ```powershell
   Copy-Item -Recurse "H:\nilesh\custom-skills\vini-product-finder" "$env:USERPROFILE\.claude\skills\vini-product-finder"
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

   **Windows:**
   ```powershell
   Copy-Item "H:\nilesh\custom-skills\vini-product-finder\commands\vini-find.md" "$env:USERPROFILE\.claude\commands\vini-find.md"
   ```

   **macOS/Linux:**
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

## Supported countries

| Code | Sites |
|---|---|
| IN | Amazon.in, Flipkart, Croma, Reliance Digital, TataCliq, Meesho, Ajio, Myntra |
| US | Amazon.com, Walmart, BestBuy, Target, eBay, Newegg |
| AE | Amazon.ae, Noon |

## Maintenance

Update `sites.json` when:
- A site's DOM changes (selectors break → all `⚠ error`)
- You want to add a new country (extend `countries` + `country_detection`)
- You want to adjust site `reputation` scores

See SKILL.md → Maintenance section for details.

## Design + Plan

- Design spec: `docs/superpowers/specs/2026-05-24-vini-product-finder-design.md`
- Implementation plan: `docs/superpowers/plans/2026-05-24-vini-product-finder.md`

## License

MIT
