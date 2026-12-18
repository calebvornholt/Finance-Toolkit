# How the daily data updates work

The website (`index.html`) is static. It reads JSON files from the `data/` folder. Two scheduled Claude tasks write those files every weekday and push them to the `main` branch, and GitHub Pages then serves the new data.

- **Morning run (before 8 a.m. ET):** writes `data/briefing.json`, plus `data/research/<TICKER>.json` and `data/targets/<TICKER>.json` for every ticker in `data/config.json`.
- **After-the-bell run (before 5 p.m. ET):** writes `data/afterbell.json`.

To change which stocks are covered, edit the `tickers` list in `data/config.json`.

## Rules for the updater

1. Read `data/config.json` first. Its `tickers` list is the watchlist and the stocks to research.
2. Research with web search. For research and price targets, use **only The Wall Street Journal (wsj.com) and Yahoo Finance (finance.yahoo.com)**. For the briefings, prefer Yahoo Finance and WSJ, then Reuters, CNBC, Bloomberg, MarketWatch and Barron's.
3. Only use facts found in sources. Use `null` for any number you cannot confirm. Never invent figures, firms or URLs. Every URL must be a real `https://` page you used.
4. Write valid JSON (UTF-8, no comments, no trailing commas) in exactly the shapes below. Validate each file with `python3 -m json.tool FILE` before committing.
5. Set `"date"` to today's date in US Eastern time as `YYYY-MM-DD`.
6. If the market was closed (holiday), still write the files, cover the most recent session, and say so in `asOf`.
7. If one ticker fails, keep that ticker's previous file and continue with the others.
8. Commit with a message like `Morning update 2026-12-21` or `After-the-bell update 2026-12-21`, and push to `main`. If the push is rejected, pull with rebase and push again.
9. Do not edit `index.html` or anything outside `data/`.
10. Write in plain English for a finance student. Explain jargon briefly. The stock lists are ideas for research, not personal investment advice.

## data/briefing.json (morning)

```json
{
 "date": "YYYY-MM-DD",
 "asOf": "date and time of the latest data used",
 "headline": "one sentence: the day's main takeaway",
 "overview": ["3 paragraphs of 4-6 sentences: (1) how the major indexes and futures are moving and the main driver, (2) rates, the Fed, inflation and economic data and why they matter, (3) market leadership, rotations, anything unusual"],
 "indices": [{"name": "S&P 500", "value": "7,293", "change": "+1.34%"}],
 "sectors": [{"name": "Technology", "change": 1.4}],
 "yahoo": {
  "headlines": [{"title": "Yahoo Finance headline", "url": "https://finance.yahoo.com/...", "summary": "1-2 sentences"}],
  "movers": [{"ticker": "XYZ", "change": "+0.0%", "note": "short reason"}]
 },
 "watchlist": [{"ticker": "AAPL", "name": "Apple", "change": "latest move", "news": "2-4 sentences of the latest news, or say there was no notable news"}],
 "news": [{"sector": "Technology", "text": "a paragraph of 5-7 sentences", "sources": [{"title": "Publisher: headline", "url": "https://..."}]}],
 "watch": ["4-6 upcoming events or risks"],
 "term": {"term": "a finance term from the day's news", "definition": "2-3 plain sentences", "today": "how it showed up in today's market"},
 "talking": [{"topic": "a question a client might ask, in quotes", "line": "2-3 plain-English sentences a financial planner could say; educational, no predictions, no buy or sell recommendations"}],
 "picks": [{"ticker": "XYZ", "name": "Company", "change": "latest move", "why": "1-2 sentences on why it could be attractive to research based on the news", "risk": "the main risk"}]
}
```

- `indices`: S&P 500, Nasdaq Composite, Dow Jones, Russell 2000, VIX, 10-year Treasury yield, oil (Brent or WTI), gold, bitcoin. Before the open, use the previous close plus futures.
- `sectors`: as many of the 11 S&P 500 sectors as available, `change` as a number (percent).
- `yahoo`: 4-6 Yahoo Finance headlines and 6-8 movers reported by Yahoo Finance.
- `watchlist`: one entry for every ticker in `data/config.json`.
- `news`: Technology, Financials and rates, Energy, Health care, Consumer, Industrials, Communication services, plus Crypto if notable.
- `talking`: exactly 3 items. `picks`: exactly 10 US-listed stocks across several sectors.

## data/afterbell.json (after the close)

```json
{
 "date": "YYYY-MM-DD",
 "asOf": "e.g. Mon, Dec 21, 2026 · market close",
 "headline": "one sentence on how the day ended",
 "summary": ["3 paragraphs of 4-6 sentences: (1) how the indexes closed and why, (2) rates, the Fed, economic data and commodities, (3) leaders and laggards and what changed during the day"],
 "closes": [{"name": "S&P 500", "value": "closing level", "change": "+0.00%"}],
 "sectors": [{"name": "Technology", "change": 0.0}],
 "movers": [{"ticker": "XYZ", "change": "+0.0%", "why": "short reason"}],
 "afterHours": [{"ticker": "XYZ", "name": "Company", "change": "after-hours move", "text": "2-4 sentences on earnings or news released after the bell", "sources": [{"title": "", "url": "https://..."}]}],
 "watchlist": [{"ticker": "AAPL", "name": "Apple", "close": "$000.00", "change": "+0.0%", "news": "1-3 sentences on why it moved"}],
 "tomorrow": ["3-5 events to watch next trading day: data releases, Fed speakers, earnings"],
 "sources": [{"title": "", "url": "https://..."}]
}
```

- `closes`: S&P 500, Nasdaq Composite, Dow Jones, Russell 2000, VIX, 10-year Treasury yield, oil, gold, bitcoin.
- `movers`: 8-10 of the day's biggest gainers and losers among well-known stocks.
- `afterHours`: notable earnings or news after 4 p.m. ET (empty list if none).
- `watchlist`: one entry for every ticker in `data/config.json`.

## data/research/TICKER.json (morning, one per ticker; WSJ and Yahoo Finance only)

Dollar amounts in `financials` and all market caps are in **billions of US dollars**; `sharesOut` is in **billions**.

```json
{
 "date": "YYYY-MM-DD", "ticker": "AAPL", "name": "", "exchange": "", "sector": "", "industry": "",
 "description": "2-3 sentences on what the company does and how it makes money",
 "asOf": "date/time of the price data",
 "price": 0, "change": 0, "marketCap": 0, "sharesOut": 0, "beta": 0, "dividendYield": 0,
 "week52High": 0, "week52Low": 0, "pe": 0, "forwardPe": 0, "eps": 0,
 "financials": {"period": "Trailing 12 months or FY2025", "revenue": 0, "revenuePrior": 0, "grossProfit": 0, "operatingIncome": 0, "netIncome": 0, "ebitda": 0, "fcf": 0, "cash": 0, "debt": 0, "equity": 0, "currentAssets": 0, "currentLiabilities": 0},
 "analyst": {"targetMean": 0, "rating": "consensus rating"},
 "history": {"monthly": [{"m": "YYYY-MM", "close": 0}], "yearly": [{"y": 2021, "close": 0}]},
 "news": [{"title": "", "source": "WSJ or Yahoo Finance", "date": "", "url": "https://...", "summary": "1 sentence"}],
 "peers": [{"ticker": "", "name": "", "marketCap": 0, "pe": 0, "evEbitda": 0, "ps": 0, "grossMargin": 0, "netMargin": 0}],
 "sources": [{"title": "", "url": "https://..."}]
}
```

- `fcf` is required for the DCF: if the cash-flow statement is available, always fill it.
- `change` and `dividendYield` are percents. `fcf` is operating cash flow minus capital expenditures. `cash` includes short-term investments.
- `history.monthly`: month-end closes for the last 12 months plus the current price as the last entry. `history.yearly`: year-end closes for 5 years plus the current price.
- `news`: 5 recent items. `peers`: 4-5 close competitors (margins in percent).
- Numbers must be numbers, not strings.

## data/targets/TICKER.json (morning, one per ticker; WSJ and Yahoo Finance only)

```json
{
 "date": "YYYY-MM-DD", "ticker": "AAPL", "name": "", "exchange": "NASDAQ or NYSE", "asOf": "", "price": 0,
 "sentiment": "Bullish | Bearish | Mixed (the overall view of analysts and recent news, not your own recommendation)",
 "oneLine": "one sentence on why",
 "targets": {"low": 0, "mean": 0, "median": 0, "high": 0, "count": 0},
 "ratings": {"strongBuy": 0, "buy": 0, "hold": 0, "sell": 0, "strongSell": 0},
 "consensus": "e.g. Overweight",
 "why": ["3 short paragraphs on why the view is bullish, bearish or mixed"],
 "bull": {"thesis": "one sentence", "points": ["4-5 specific arguments with numbers where possible"]},
 "bear": {"thesis": "one sentence", "points": ["4-5 specific arguments with numbers where possible"]},
 "moves": [{"date": "", "firm": "", "action": "Upgraded / Raised target / Downgraded", "rating": "", "target": "$250 (from $220)", "url": "https://..."}],
 "catalysts": ["3-5 upcoming events that could change the view"],
 "sources": [{"title": "", "url": "https://..."}]
}
```
