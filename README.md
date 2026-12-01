# Wayne Henner

I study civil engineering at HKUST in Hong Kong. I build software for two worlds I know well: construction and financial markets. Below are four projects, each with what it does, why I built it, and where it stands today.

---

## 1. NOVA: a civil engineering student building tools for his own industry

![SiteSource turns a tender into three steps: prepare, decide, execute](images/sitesource-workflow.png)

**What it is.** Two tools for Hong Kong construction firms, built for the NOVA competition. SiteClaim helps subcontractors draft payment claims. SiteSource helps contractors work through a tender.

**The problem.** In construction, payment claims and tenders run on messy paperwork. A subcontractor has to file a claim that follows the Security of Payment law (SOPO). A contractor has to read a whole tender, decide what to do in-house and what to give to subcontractors, and then put a price on it. A missed rule or a wrong number costs real money.

**What I built: SiteClaim.** A subcontractor describes the work and uploads invoices, site records and the contract. SiteClaim pulls out the facts and checks them against SOPO, then drafts the claim and audits the draft. A person approves it before anything is served.

**The key design choice.** The AI never decides the law. It reads documents and writes drafts. A separate rules engine, written as plain code, checks the legal deadlines and conditions. A person signs off at every step.

**What I built: SiteSource.** A tender workflow with clear human checkpoints:
1. Split the tender documents and review the contract terms.
2. Fix the scope of work.
3. For each package of work, either price it in-house or collect quotes from subcontractors.
4. Prepare the cost workbook and the offer letter.

**Stack.** Python (FastAPI), a Vite web frontend, LLM document reading, a deterministic rules engine, automated tests.

**Status.** Won the Best Business Award in NOVA Round 2. The project was discontinued in October 2026. The code stays as a record of the work.

---

## 2. Wick: my own TradingView-style charting app

![Wick: a 4-hour Bitcoin chart with trendlines, volume and drawing tools](images/wick-chart.webp)

![Wick: four synced charts in one layout](images/wick-multichart.webp)

**What it is.** A charting workstation I built for my own trading. It covers crypto, US and Indonesian (IDX) stocks, and macro data such as bond yields, the dollar index, oil and gold, all in one place.

**The problem.** I wanted one workstation with the functions of a professional charting platform for every market I follow.

**What I built.** Live crypto prices from Binance and Hyperliquid, and delayed prices for stocks, forex, futures and bonds. On top of that:
- many chart types, including footprint charts and volume profiles;
- a large set of drawing tools and indicators;
- alerts, a watchlist and keyboard shortcuts;
- multi-chart layouts and bar replay.

Everything saves automatically, with daily backups.

**Two versions.** A local app that opens in the browser from a small Python server. A hosted web version with Google sign-in, where each invited user gets their own saved charts.

**Stack.** JavaScript and HTML with the KLineChart engine, Python, Cloudflare Workers with a D1 database, Google sign-in.

**Status.** Active, on version 4.

---

## 3. Algo trading: one tested daily system for US stocks, one research project for crypto

**US stock daily cycle (paper account)**

```mermaid
graph TD
    A["Windows Task Scheduler<br/>22:45 HKT, Mon to Fri"] --> B["run_daily_cycle.bat"]
    B --> C["run_daily_paper_cycle.py<br/>read Alpaca market clock"]
    C --> D{"Market open?"}
    D -- "no" --> E["NOOP_MARKET_CLOSED<br/>exit code 0"]
    D -- "yes" --> F["refresh_latest_signals.py<br/>download_price_data, build_latest_signals"]
    F --> G["paper_trading_monitor.py<br/>positions snapshot"]
    G --> H["adaptive_rotation_alpaca.py preview<br/>build_rotation_plan: stop-loss, no average-down,<br/>cooldown, turnover limit"]
    H --> I{"validate_autosubmit_plan<br/>order count and daily notional caps"}
    I -- "fail" --> J["FAILED<br/>exit code 1"]
    I -- "pass" --> K["submit_paper_orders_fill_aware<br/>client_order_id = hash of date, symbol, side, plan_id<br/>skips symbols already filled today"]
    K --> L["Logs: order ledger, autosubmit summary,<br/>health report, console log with exit code"]
    E --> L
    J --> L
```

**Crypto perpetuals research pipeline (run by hand, no orders)**

```mermaid
graph TD
    P1["dl_binance.py, lighter_dl.py<br/>1h candles and funding"] --> P2["fill_gaps.py<br/>fill missing hours"]
    P2 --> P3["build_panel.py<br/>daily roster and hourly panel"]
    P3 --> P4["gen_trades.py, gen_r2.py<br/>trade lists plus random placebos"]
    P4 --> P5["eval_windows.py, eval_r2.py<br/>pre-registered pass rule per window"]
    P5 --> P6["run_book.py<br/>select sleeves, freeze config"]
    P6 --> P7["Holdout run, opened once"]
    P8["lookahead_test.py<br/>cut data and compare"] -.-> P4
```

The US system is a scheduled job that acts on a paper account every weekday. The crypto project is a research pipeline that runs only when started by hand, with its own checks against look-ahead, and places no orders.

**What it is.** Two separate projects that share one rule: test honestly before trusting a strategy.

**Project A: US stock momentum framework.** A Python framework that ranks large US stocks by momentum and backtests the strategy. It then runs a daily cycle on a **paper** (simulated) brokerage account. Each weekday, shortly after the US market opens, it plans trades and applies:
- stop-losses;
- limits on turnover and order size;
- order IDs that make a re-run unable to place the same order twice.

There is no live-trading path in the code. The project has 448 automated tests.

**Project B: crypto perpetual futures research.** A research codebase that rebuilds my crypto futures strategy from scratch on exchange data going back to 2020. It downloads and cleans price and funding data, generates trades and evaluates them. Two safeguards keep the results honest:
- a test that checks no future data leaks into a signal;
- holdout periods that were opened only once, so no result is tuned on the data it is judged on.

**How they differ.**

| | US stock framework | Crypto perps research |
|---|---|---|
| Market | Large US stocks | Crypto perpetual futures |
| Data | Daily stock prices | Hourly prices and funding rates |
| Strategy style | Momentum ranking with a daily rebalancing check, long only | Trend-following entries, both short and long |
| How it runs | Automated daily paper cycle, 448 tests | Research scripts run by hand; paper testing is the next step |

**An honest limit.** The US backtest has survivorship bias. Its stock list was picked from today's large companies and tested back to 2018, so it leaves out companies that shrank or disappeared. That makes past results look better than they would have been. The next step is a point-in-time universe, meaning the stocks that were actually large at each past date.

**Stack.** Python, pandas, pytest, a broker paper-trading API, scheduled jobs.

**Status.** The US framework runs daily on paper. The crypto research is done, and testing on paper is the next step.

---

## 4. Velra Terminal: a market research platform I built, closed, and learned from

![Velra sector map screen (demo data)](images/velra-sector-map.png)

**What it is.** A side project: a market research and analytics platform for Indonesian and US retail investors. It covered market news, sector maps, broker-flow analysis and research tools.

**The problem.** I wanted to give retail investors research and analytics in one place, built on free or affordable data so the product could stay cheap to run.

**What I built.** A scheduled job collects news from curated sources. An AI model rewrites only the new items, and the result is saved as one snapshot that the web app reads. Around that I built a terminal-style web app, market scanners, payments and a portfolio-report prototype.

**Stack.** Node.js, Python, Google Cloud Run and Cloud Storage, Supabase, Redis, LLM APIs, Docker.

**Status.** Closed in November 2026. I joined a friend's similar platform as product lead instead.

**What I learned.**
- **Cost must not grow with clicks.** The snapshot design means AI runs once per new item, never per page view. I also learned this the hard way: a worker loop once ran the AI calls over and over and the cloud bill spiked. I fixed it with a lock, so only one worker runs at a time.
- **AI should not do the math.** In Velra, language models write and summarize, but every number comes from plain code. NOVA follows the same rule.
- **Know when to stop.** A friend's product already did most of what Velra did, and my edge was small technical details. Joining forces was the better use of my time than competing.

---

*Draft. Images show demo data only.*
