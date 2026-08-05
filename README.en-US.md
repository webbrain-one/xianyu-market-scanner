# Xianyu Market Scanner

Provides real market data to support the "Open Source Technology Commercialization Detection Report."

## Features

1. **Data Collection** — Batch scraping of Xianyu product data based on Playwright headless browser + Cookie injection
2. **Competitor Analysis** — Statistics on competition density, price range, and top sellers in each market segment
3. **Demand Heat Map** — Evaluating real demand based on "want" counts and search result volumes
4. **Monetization Feasibility Score** — Automated scoring based on price/competition/demand
5. **Report Generation** — Outputs HTML visual reports + JSON raw data

## Quick Start

```bash
# 1. Install dependencies
pip install -r requirements.txt
playwright install chromium

# 2. Configure Cookie (Required)
# Login to goofish.com → F12 → Cookie → Copy and paste to config/cookies.txt
# See the "Cookie Acquisition" section below for details

# 3. Run collection
python src/scanner.py --config config/keywords.json

# 4. Analyze only existing data
python src/analyzer.py --data data/

# 5. Generate report
python src/report_gen.py --data data/ --output reports/
```

### Optional Parameters

```bash
# Scan only specified market segments
python src/scanner.py --groups pokemon_trade mahjong_soul

# Specify Cookie file
python src/scanner.py --cookies config/cookies.txt

# Use proxy IP pool
python src/scanner.py --proxies config/proxies.txt

# Verbose logging
python src/scanner.py --verbose
```

## Cookie Acquisition

Xianyu search interface requires login state. Acquiring Cookie only requires 3 steps:

1. Open browser at `https://www.goofish.com` and log in
2. Press `F12` → `Application` → `Cookies` → `www.goofish.com`
3. Copy key fields (or copy Cookie header from Network panel in any request) and paste into `config/cookies.txt`

Supports multi-Cookie rotation (one per line), recommended 2-3 accounts to reduce risk control risk. Cookie validity is approximately 24-48 hours.

## Collection Principle

Using **Playwright Chromium headless browser**:

1. Start headless Chromium
2. Inject user-provided Cookie (restore login state)
3. Navigate to `www.goofish.com/search?keyword=...`
4. Wait for product list DOM to render completely
5. Extract product data (title, price, want count, seller, etc.) from DOM via JavaScript
6. Automatically deduplicate + persist as JSON

## Project Structure

```
xianyu-market-scanner/
├── config/
│   ├── keywords.json      # Keyword group configuration (by market segment)
│   └── cookies.txt        # Xianyu Cookie pool (must fill in manually)
├── src/
│   ├── scanner.py         # Core collection module
│   ├── analyzer.py        # Data analysis module
│   ├── report_gen.py      # Report generator
│   └── utils.py           # Playwright client, Cookie management, data storage
├── data/                  # Collected raw data (JSON)
├── reports/               # Generated analysis reports
└── requirements.txt
```

## Anti-Detection Strategy

- Playwright real browser fingerprint (non-requests)
- Multi-Cookie rotation
- Request interval jitter (2-5s configurable)
- Optional: Proxy IP pool rotation (`--proxies` parameter)
- Automatic detection of login walls and reminders to update Cookie

## Scoring System

| Dimension | Weight | Assessment Content |
|-----------|--------|-------------------|
| Demand (需求) | 35% | Want count, sales volume, product density |
| Profit (利润) | 35% | Median price, high-price space, scalability potential |
| Competition (竞争) | 30% | Seller count, top concentration, price war signals |

**Overall Feasibility** = Demand × 0.35 + Profit × 0.35 + (100 - Competition) × 0.30

## Notes

- For market research use only
- Please comply with Xianyu platform rules
- Do not request at high frequency; set reasonable delay
- Cookie expires and needs to be reacquired
- Xianyu frontend structure may change; if collection fails, please check DOM extraction logic in `utils.py`
