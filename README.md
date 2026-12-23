# Stock Market API: How to Pick One and Not Regret It in Six Months

If you're searching for a stock market API, you're probably choosing between four things: a free tier to test with, a paid plan you can predict the bill on, data that's actually accurate enough for backtesting, and coverage that matches the tickers you care about. Most comparison pages dance around the awkward details — the plan-gated features, the overage math, the gap between what a homepage claims and what the docs say. This article goes through all of it, using Marketstack as the main reference point and putting it honestly against EODHD, OHLC.io, Alpha Vantage and Twelve Data.

One thing upfront: the Marketstack links in this article are affiliate links. They cost you nothing extra and don't change what you pay. I'm pointing you here because the value-for-money math genuinely holds up for most readers of this page — and where it doesn't, I'll say so.

## Marketstack's plans, as listed right now

Here's the full lineup from the official pricing page:

| Plan | Price | Requests / month | What it unlocks beyond the tier below |
| --- | --- | --- | --- |
| Free | $0 | 100 | End-of-day data, 1 year of history, splits & dividends, exchange info, HTTPS — no credit card, no commercial use |
| Starter | $9.99/mo | 10,000 | 10-year history, US intraday (IEX), 750+ indices, bonds, ETF holdings, commercial use, standard support |
| Professional | $49.99/mo | 100,000 | 15+ years of history, real-time prices (~60-second updates), commodities + commodity history |
| Enterprise | $149.99/mo | 500,000 | Company ratings, financial statements, company details, facts and concepts |

Overage pricing after your monthly cap: $0.003996 per request on Starter, $0.0019996 on Professional, $0.00119992 on Enterprise. Yearly billing shaves up to 15% off, which is why the same site also shows a Business tier at $127.99/month billed annually.

- Just want to test the endpoints? 👉 [grab a free Marketstack API key](https://apilayer.com?fpr=li-5f6bd9) — 100 requests a month, no card required.
- Ready to build something real with intraday data and commercial rights? 👉 [the Starter plan](https://apilayer.com?fpr=li-5f6bd9) is the entry point most developers start on.
- Building a live dashboard or price alerts? 👉 [Professional](https://apilayer.com?fpr=li-5f6bd9) is the first tier where "real-time" becomes real.
- Running anything at volume, or you need SEC EDGAR company fundamentals alongside prices? 👉 [Enterprise](https://apilayer.com?fpr=li-5f6bd9).

Before you click any of those, read the next two sections. Knowing exactly which plan you need is the difference between a $9.99 bill and a $49.99 one.

## The details the pricing table doesn't show

**Real-time means 60-second polling, not a stream.** Marketstack is REST-only. There is no WebSocket at any tier. On Professional and above, the real-time price endpoint updates roughly once a minute, and your app polls it. For a dashboard that refreshes every minute, that's perfectly fine. For an execution engine chasing sub-second signals, it isn't — and no plan upgrade fixes that. If you need streaming, look at EODHD or Twelve Data (both covered below).

**Features are stacked on the request quota.** The request count is the axis everything moves along, and each plan gates features on top of it:

- Intraday data (US tickers, via IEX) starts at Starter.
- Real-time prices and commodities start at Professional.
- Company fundamentals — analyst ratings, financial statements, SEC EDGAR filings (10-K, 10-Q, 8-K, XBRL facts) — are Enterprise-only.

The free plan is a demo, not a prototype: 100 requests, no commercial use, one year of history. Enough to hit every endpoint a handful of times and decide. Not enough to build on.

**One API request = one ticker.** A call with five symbols burns five requests. API errors don't count against your quota, which is a small but genuine kindness when you're debugging.

**What's missing entirely:** no options, no futures, no forex, no crypto. JSON only — no CSV, no flat files, no bulk download endpoint. US crypto and currency needs live in other APILayer products (Coinlayer for crypto), not in this one. And there's no official client library worth using — the vendor's own GitHub repo is archived and hasn't been touched since 2020; the PyPI and npm packages you'll find are third-party. What you do get is a solid Postman collection and documentation with code samples in Python, PHP and Node.js.

**Version matters here.** The v1 API was marked deprecated for new use after 30 June 2025. Everything current is v2, with the base URL `https://api.apilayer.net/marketstack/v2` and your key passed as an `access_key` query parameter. v2 runs HTTPS on every plan, which v1 didn't. Price adjustments follow the CRSP Calculations methodology, and the response includes both raw and adjusted fields (adj_open, adj_close, adj_volume, split_factor, dividend) — which matters more than most people realize until their backtest produces nonsense around a stock split.

## Coverage: read the fine print, then check your own tickers

This is the part almost nobody writing about this API bothers to say: the vendor's own pages disagree with each other about scale, and it's worth knowing which number to trust.

The documentation (revised September 2026) says 125,000+ tickers with end-of-day and adjusted prices across 70+ exchanges, 30,000+ tickers in the search and company endpoints, and 750+ market indices including the S&P 500, Dow Jones and NASDAQ Composite. The homepage still advertises 500,000+ tickers in the EOD endpoint and mentions a metadata lookup covering 2,700+ exchange entries. The product page splits the difference at 170,000+ tickers.

These aren't necessarily contradictions — the EOD database is larger than the searchable ticker universe — but the honest takeaway is this: before you subscribe to any stock market API at any price, hit the ticker lookup endpoint for your actual symbols. Five free requests will settle the question better than any marketing number.

On data provenance, Marketstack is more specific than most: US exchange data is licensed from Tiingo, Inc. out of New York City; international data comes from multiple unnamed "high-authority" providers. The infrastructure claims — several million requests per hour handled, uptime near 100% over the trailing 365 days — are backed by a public status page at status.marketstack.com, which is more than many competitors offer.

One endpoint worth calling out: six SEC EDGAR endpoints (company filings, XBRL facts, submissions). If your use case is financial research or compliance work, having filings and prices behind one key with one response format is a genuine convenience few APIs in this price range match.

## How it actually compares

**EODHD — the better pick if you need streaming or one data source for everything.** Free plan is 20 calls/day (US EOD and limited fundamentals, no card). Paid starts at $19.99/month, up to €79.99/month, with student/academic discounts up to 50%. Coverage: 60+ exchanges, 150,000+ tickers, 20,000 ETFs, 600 indices, 1,100 forex pairs. History: 30+ years for major US exchanges, 15–20 years for most European and Asian markets. Crucially, EODHD offers WebSocket streaming with sub-second latency, 100,000 API calls/day on paid plans, a proper Python library (`pip install eodhd`, native pandas DataFrames), and it's the only financial data provider shipping a full MCP server (72 tools), an OpenAPI 3.1 spec, and pre-built agent skills. If you're building anything AI-native or you need forex/crypto/options in the same API, EODHD is the stronger tool — it just costs more at the entry point.

**OHLC.io — the better pick for careful backtesting on US data.** The free plan is unusually generous: 12,500 credits a day across six symbols (AAPL, NVDA, JNJ, PEP, MSFT, QQQ), covering EOD prices, delayed quotes, fundamentals and SEC filings, no card. But there is no real-time — quotes are delayed at least 15 minutes, international listings refresh hourly. Where OHLC.io genuinely stands out is data hygiene: prices arrive as exact decimal strings you round yourself, there's a retained `as_of` cutoff so you can replay what the data looked like at a given time (which matters when daily bars get corrected later), and a stable instrument ID tracks companies through ticker changes. If you've ever had a backtest silently corrupted by a restated bar, you'll understand why people pay for this. Coverage beyond the US (Toronto, London, Euronext, ASX) starts at higher tiers.

**Alpha Vantage — the better pick if you want precomputed technical indicators.** Its lead is 50+ built-in indicators like RSI and MACD, so you don't compute them yourself. The trade-off: it's heavily US-centric, and global coverage often requires market-specific parameters that are thinly documented. It also doesn't bundle EDGAR filings or the breadth of international exchanges Marketstack does.

**Twelve Data — the overall quality leader on paper.** An independent editorial comparison (FAUN.dev, scoring 13 criteria under ISO/IEC 25010) rates Twelve Data 76/100 against Marketstack's 63/100, with the widest gap in streaming and bulk delivery. If streaming, forex, crypto and polish matter more to you than price, it's worth your shortlist.

**Where Marketstack wins:** price per request at scale, international exchange breadth in a single simple REST API, EDGAR filings plus commodities behind one key, and a pricing model a two-person team can model on a napkin. The first paid tier is $9.99 for 10,000 requests — that's 10,000 ticker lookups for the price of two coffees, with commercial use included.

## Which plan do you actually need?

A few concrete mappings:

- **Personal project, EOD charts, under ~3 tickers refreshed daily:** Free plan. 100 requests covers 3 symbols × 30 days. History limited to 1 year, non-commercial.
- **Side project or MVP with commercial use, or you need intraday US data:** Starter at $9.99. The moment money changes hands — ads, a client, a paid product — you need this tier or above.
- **Live price display with minute-fresh data, commodity quotes, or 15+ years of history for backtesting:** Professional at $49.99. This is the "real-time" tier; nothing below it qualifies.
- **Company fundamentals, EDGAR filings, analyst ratings, or 500,000 requests:** Enterprise at $149.99.

Do the overage math before assuming you need the next tier up. If your real usage is 11,000 requests on Starter, the 1,000 excess costs $3.996 in overage versus $40 more for Professional. If you're consistently hitting 150% of quota, upgrade — if you spike occasionally, overage is the cheaper path. Enterprise overage at $0.00119992 is roughly a third of Starter's, which is part of what you're buying at that tier.

And the renewal question, since it's the one that decides whether people feel cheated later: prices are monthly recurring at the rates above, features don't silently disappear between billing cycles, and the one trap to avoid is sitting on the Free plan while shipping a commercial product. Commercial use is gated to paid tiers, and that's a terms violation, not a technical limit — it will catch up with you.

## The short version

For a developer who wants broad global stock data, EDGAR filings, commodities and indices through one dead-simple REST API, and a bill that starts under $10 and scales in predictable steps — Marketstack is the best value in this comparison, and I'd put my own money there. If your requirements are streaming, sub-second latency, or forex and crypto in the same feed, pay more for EODHD or Twelve Data and be glad you did. If your world is careful US backtesting and you can live with 15-minute delays, OHLC.io's free tier alone deserves a test drive.

Everything here traces to the official pages as of December 2026 — the [plans and pricing](https://apilayer.com?fpr=li-5f6bd9), the v2 documentation, and the product feature table — so every number above is one you can verify yourself before the renewal bill ever arrives.
