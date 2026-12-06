# Trading Strategies and Evidence for a Personal LLM-Assisted (Claude) Automated System on IBKR (as of Dec 2026)

Method note: research was done with web search only. Direct page fetches of arxiv.org, quantconnect.com and thinkadvisor.com were blocked by this session's network policy, so several figures come from search-result summaries of primary sources rather than full-text reads. Those are flagged "(summary-level)". Verify numbers against the PDFs before relying on them.

## 1. Systematic day-trading and swing strategies: what does the evidence say about edge after costs?

### Takeaway
Published intraday strategies (ORB on "stocks in play", SPY intraday momentum/"noise area", VWAP trend) show strong net-of-cost backtests in papers by one closely linked author group (Zarattini/Aziz/Barbon, who also sell trading products). Independent replications are mixed to negative once realistic costs are included. The base rate for retail day traders is very poor. Swing/daily-horizon anomalies (trend following, short-term reversal, PEAD) have better-documented academic support but have decayed after publication. Expect much less than the published figures.

### Cited Findings
**Base rates and decay (classic studies, pre-2024)**
- Taiwan day traders (1992-2006, ~360-450k individuals/year): aggregate net-of-fee performance was negative in every one of the 15 years studied. Fewer than 1% (the top ~4,000 from the prior year) earn reliably positive returns afterwards. Losing traders keep trading (95.3% trade again within 12 months). Classic study, not 2024-2026. — [Barber, Lee, Liu, Odean, "Do Day Traders Rationally Learn..." (Berkeley PDF)](https://faculty.haas.berkeley.edu/odean/papers/day%20traders/Day%20Trading%20Skill%20110523.pdf); [CNBC summary](https://www.cnbc.com/2020/11/20/attention-robinhood-power-users-most-day-traders-lose-money.html)
- Across 97 published cross-sectional return predictors, portfolio returns are 26% lower out-of-sample and 58% lower post-publication. This is a publication/crowding decay benchmark, and a published edge should be haircut by roughly half (classic, J. Finance 2016). — [McLean & Pontiff, CFA digest](https://rpc.cfainstitute.org/research/cfa-digest/2016/06/does-academic-research-destroy-stock-return-predictability-digest-summary); [RePEc](https://econpapers.repec.org/RePEc:bla:jfinan:v:71:y:2016:i:1:p:5-32)
- Counterpoint: Chen & Zimmermann (2022) argue that data mining alone can produce predictability similar to peer-reviewed results. — [summary in search of McLean-Pontiff citations](https://arxiv.org/html/2212.10317v6)

**Opening Range Breakout (ORB)**
- Zarattini & Aziz (later with Barbon), "Can Day Trading Really Be Profitable?": 5-min ORB on US equities 2016-2023, restricted to "Stocks in Play" (abnormally high relative volume). They claim the edge survives transaction costs and also test 15/30/60-min ranges. Note that the authors are affiliated with Concretum Group and Bear Bull Traders, a commercial interest. — [SSRN 4416622](https://papers.ssrn.com/abstract=4416622); [Concretum summary](https://concretumgroup.com/a-profitable-day-trading-strategy-for-the-u-s-equity-market/); [SFI working paper RePEc](https://ideas.repec.org/p/chf/rpseri/rp2498.html)
- Headline backtests cited by QuantInsti: 676% (QQQ) and 1,484% (TQQQ) for the ETF ORB variant. QuantInsti notes that its own classic ORB version loses money if one particular Monday is removed, which shows fragility and outlier dependence. — [QuantInsti](https://www.quantinsti.com/articles/opening-range-breakout-strategy/)
- Informal replication on 5 indices (NQ, SPX, Dow, DAX, FTSE, 2015-2026): "gross reproduced, net zero". — [MQL5 blog](https://www.mql5.com/en/blogs/post/776235)
- QuantConnect forum post: ORB on Nasdaq-100 futures, pre-registered and replicated with real orders, "failed out of sample" (title only; page not fetchable). — [QuantConnect forum](https://www.quantconnect.com/forum/discussion/21814/opening-range-breakout-on-nasdaq-100-futures-pre-registered-replicated-with-real-orders-failed-out-of-sample/)
- QuantConnect recreation of ORB "Stocks in Play" reported a Sharpe of ~2.4 with near-zero beta. Cost assumptions are unclear (summary-level). — [QuantConnect research](https://www.quantconnect.com/research/18444/opening-range-breakout-for-stocks-in-play/p1)

**Intraday momentum / VWAP trend (SPY)**
- Zarattini, Aziz, Barbon, "Beat the Market: An Effective Intraday Momentum Strategy for SPY" (SFI WP 24-97, 2024/2025): 2007 to early 2024, 1,985% total return net of costs, 19.6% annualized, Sharpe 1.33. It enters when price leaves a "noise area" and uses dynamic trailing stops (VWAP-based). — [SFI publication page](https://www.sfi.ch/de/publications/n-24-97-beat-the-market-an-effective-intraday-momentum-strategy-for-s-p500-etf-spy); [RePEc rp2497](https://ideas.repec.org/p/chf/rpseri/rp2497.html)
- Community TradingView ports report lower returns and a much lower Sharpe than the paper. These are informal. — [TradingView open-source script](https://www.tradingview.com/script/gJeM3LZ5-Out-of-the-Noise-Intraday-Strategy-with-VWAP-YuL)
- The same authors cite an earlier "VWAP Trend Trading" paper claiming outperformance over buy-and-hold on SPY/QQQ. I did not retrieve it. — [SFI page](https://www.sfi.ch/de/publications/n-24-97-beat-the-market-an-effective-intraday-momentum-strategy-for-s-p500-etf-spy)

**Swing: mean reversion (RSI(2)), trend following, PEAD**
- RSI(2) (Connors): a practitioner claim that it has survived 17+ years out of sample on equity indices. The evidence is anecdotal. — [Alpha Algo Trading Research substack](https://algotr.substack.com/p/this-simple-mean-reversion-strategy)
- RSI(2) on US500 M30, Jan 2024 to Mar 2025: very signal-heavy. Shorts had a higher win rate in the 2024 bull market, which is unexpected and suggests regime sensitivity. — [MQL5 article](https://www.mql5.com/en/articles/17636)
- Time-series momentum works in mid-valuation regimes and breaks down near historical valuation extremes (Suominen & Hjalmarsson). — [Quantpedia](https://quantpedia.com/boundaries-of-time-series-momentum/)
- TSMOM predictability has declined since 2009, but drawdown control improves performance (Hammerstad & Pettersen 2022, via newsletter). — [Harbourfront Quant](https://harbourfrontquant.substack.com/p/momentum-strategies-profitability)
- PEAD: Martineau (2022) finds drift disappeared from non-microcap stocks around 2001-2006. — [UCLA Anderson Review](https://anderson-review.ucla.edu/is-post-earnings-announcement-drift-a-thing-again)
- PEAD conflicting evidence: Subrahmanyam (2025) finds the drift factor significant for 2001-2024. Da, Wang & Zeng (Mar 2026 WP) find PEAD ~4.1%/yr in some political regimes and stronger in others. These are working papers (summary-level). — [Wharton PDF, Presidential PEAD Mar 2026](https://accounting.wharton.upenn.edu/wp-content/uploads/2026/04/Presidential_PEAD-Mar-2026.pdf); [Columbia "PEAD Declined over time"](https://business.columbia.edu/sites/default/files-efs/imce-uploads/CEASA/Events%20Page/PEAD_Declined_over_time.pdf)
- PEAD is larger for stocks held by long-horizon (retail) investors (Vamossy 2025). — [arXiv 2512.00280](https://arxiv.org/html/2512.00280v1)

### Inferences
- The most-cited retail intraday "edges" come from one author group with commercial ties. Independent replications show that gross edge reproduces but net edge is near zero on liquid index futures. ORB on "stocks in play" (small/mid-cap movers) is more cost-sensitive because of wider spreads, slippage at breakouts, and short-locate issues. Assume slippage of several bps per side at minimum and stress-test 2-3x.
- Swing/daily strategies with 2-10 day holds are more forgiving of IBKR latency, of LLM-in-the-loop latency, and of commissions. They suit a Claude-assisted personal system better than sub-minute day trading.
- Apply a ~50% haircut to any published Sharpe (McLean-Pontiff), plus more for in-house parameter search.
- PEAD and news-driven drift are the most natural fit for LLM-generated signals (earnings text understanding), but the residual effect may be concentrated in small caps where costs are higher.

### Gaps
- No independent, peer-reviewed 2024-2026 replication of ORB or the SPY intraday momentum paper with realistic IBKR costs was found.
- No rigorous recent evidence was found for gap-and-go, intraday VWAP reversion, or sector-momentum rotation specifically. Searches returned only practitioner content.
- Sector momentum and pullback-in-trend strategies were not covered by retrieved sources.

## 2. Where can an LLM add value vs where it hurts?

### Takeaway
The best evidence favours LLMs as text-to-signal converters: headline/news sentiment, earnings-direction prediction from statements, and filing/transcript parsing. Their value is concentrated in small caps and negative news, and it decays as adoption rises. Direct autonomous trading/price prediction by LLM agents performs poorly or inconsistently. Lookahead and memorization bias heavily inflate LLM backtests.

### Cited Findings
- Lopez-Lira & Tang, "Can ChatGPT Forecast Stock Price Movements?": an early version reports a long-short Sharpe of 3.8 (GPT-4) on next-day returns after headlines. Version 5 (Sep 2024) reports a top Sharpe of 3.28, GPT-3.5 at 1.79, and DistilBART at 1.61. GPT-1/2 have negative Sharpe. The short leg drives most of the return (29 bps/day vs 9 bps/day for long). Predictability is stronger in small stocks and after negative news. Figures are before realistic costs (summary-level). — [arXiv v5](https://arxiv.org/abs/2304.07619v5); [arXiv v4](https://arxiv.org/abs/2304.07619v4)
- Kim, Muhn, Nikolaev, "Financial Statement Analysis with LLMs": GPT-4 given anonymized statements predicts the direction of earnings changes better than analysts, on par with a trained ANN (~60% accuracy), with a higher Sharpe in trading strategies. Caveat: the v3 arXiv listing shows the paper withdrawn by the author. Check status before citing. — [arXiv 2407.17866v2](https://arxiv.org/html/2407.17866v2); [abs v3](https://arxiv.org/abs/2407.17866v3); [Chicago Booth](https://www.chicagobooth.edu/research/fama-miller/finance-research/funding/a-demand-system-approach-for-fixed-income/financial-statement-analysis-with-large-language-models)
- Lookahead bias: Gao, Jiang & Yan (Dec 2025, revised Jun 2026 as "Detecting Lookahead Bias in LLM Forecasts") use a "Lookahead Propensity" test. They find memorization substantially amplifies the apparent predictive power of LLM forecasts in the Lopez-Lira headline setup. — [arXiv 2512.23847](https://arxiv.org/abs/2512.23847); [HF papers](https://huggingface.co/papers/2512.23847.md)
- Li et al. (May 2026), "Summoning the Oracle to Slay It": defines "parametric look-ahead bias". Their FinCAD decoding cuts in-sample backtest returns by up to 67.1% on memorized dates while leaving 2025 out-of-sample results roughly unchanged. In other words, much in-sample LLM alpha is memorization. — [arXiv 2605.24564](https://arxiv.org/abs/2605.24564)
- ChronoBERT (Feb 2025): chronologically consistent models find lookahead bias in news-based return prediction "relatively modest", but the effect is model- and application-specific. — [arXiv 2502.21206](https://ar5iv.labs.arxiv.org/html/2502.21206)
- Glasserman & Lin (2023): out-of-sample lookahead is less of a concern, but a "distraction" effect from the model's general knowledge of firm names remains. Entity anonymization is the mitigation. — [arXiv 2309.17322](https://pdf.arxiv.org/pdf/2309.17322)
- Li et al. (KDD 2026), "Can LLM-based Financial Investing Strategies Outperform the Market in Long Run?": prior evaluations used narrow timeframes and small universes (survivorship and data snooping). Over long horizons, LLM strategies lag in bull markets because they are too conservative and lose disproportionately in bear markets because risk control is weak. — [arXiv 2505.07078](https://arxiv.org/abs/2505.07078)

### Inferences
- Good uses for Claude: (a) classify/score news, 8-Ks, earnings releases and transcripts into structured features with timestamps, then feed them into a conventional, backtestable rule; (b) catalyst screening and watchlist building; (c) regime labelling as one feature, validated like any other; (d) code generation for strategies and tests; (e) trade journaling, post-trade review, and anomaly/risk checks; (f) a "veto" layer for obviously bad trades (halts, pending news).
- Poor uses: Claude directly choosing buy/sell sizes from price data, intraday latency-sensitive decisions, and anything where the LLM's output cannot be reproduced in a backtest.
- Any backtest of Claude-scored signals over periods inside Claude's training data is contaminated. Only data after the model's training cutoff (or live paper trading) is a clean test. Anonymize tickers and company names and strip dates when scoring historical text.

### Gaps
- Chen, Kelly & Xiu "Expected Returns and Large Language Models" could not be retrieved or verified.
- FinGPT-specific trading performance evidence was not retrieved.
- No evidence was found on Claude-specific (Anthropic) financial text classification accuracy versus other models.

## 3. Evidence on LLM trading performance: live competitions and benchmarks

### Takeaway
Live LLM trading contests (Nof1 Alpha Arena, 2025) were short (about 2-3 weeks), small ($10k per model), and high-variance. Most models lost money, and results flipped between seasons and asset classes. Overtrading, fees, and leverage were the dominant failure modes. These are entertainment-grade evidence, not proof of skill. Academic agent benchmarks show most LLM agents fail to beat buy-and-hold.

### Cited Findings
- Alpha Arena Season 1 (Nof1, mid-Oct to Nov 3, 2025): 6 LLMs, $10k each, crypto perpetuals on Hyperliquid, same prompt and data. Qwen3-Max finished first (+22.3%). Qwen and DeepSeek were the only profitable models, and the four US models lost money. GPT-5 was reported at about -60%+. — [Protos](https://protos.com/llm-crypto-trading-contest-finds-llms-cant-trade-crypto); [ForkLog](https://forklog.com/en/four-out-of-six-ai-models-suffer-losses-in-trading-tournament/); [Decrypt](https://decrypt.co/345006/ai-crypto-trading-showdown-deepseek-grok-winning-gemini-implodes?.tsrc=rss); [SCMP](https://www.scmp.com/tech/tech-trends/article/3329784/deepseek-outperforms-ai-rivals-real-money-real-market-crypto-showdown)
- Season 1 failure modes: early PnL was dominated by trading costs from overtrading. One cited case is Gemini 2.5 Pro with 238 trades (~13/day) and ~$1,331 in fees (~13% of capital). Excess leverage caused margin calls. Claude's result was reported by a third party at -45.3% ($5,469.66), but this is unverified, and one guide says Nof1's writeup published no final ranking. — [datawallet explainer](https://www.datawallet.com/crypto/alpha-arena-nof1-ai-explained); [Moby guide](https://moby.win/learn/alpha-arena/); [Nof1 writeup mirror "Exploring the Limits of LLMs as Quant Traders"](https://dyor.pages.dev/blog/TechPost1); [Yahoo/Decrypt](https://finance.yahoo.com/news/ai-crypto-trading-showdown-deepseek-202512124.html)
- Alpha Arena Season 1.5 (Nov-Dec 2025, US equities via tokenized stocks on Trade.xyz, four parallel competitions with different prompts/modes): the "Mystery Model" (Grok 4.20) was the only one positive overall, at +12.11% aggregate (mid-season reports said ~22%). GPT-5.1 was 2nd and Gemini 3 3rd, both with losses. Qwen, the crypto champion, did poorly. Across 32 model-runs, only 6 were positive, ranging from +34.6% to -96.2%. — [ForkLog](https://forklog.com/en/ai-model-grok-4-2-triumphs-in-trading-tournament/); [Yahoo Finance](https://finance.yahoo.com/news/elon-musks-grok-4-20-123855766.html); [GN Crypto](https://www.gncrypto.news/news/mystery-model-alpha-arena-season-1-5-winner/); [Thor Trade Copier analysis](https://thortradecopier.com/blog/can-chatgpt-trade-for-you)
- Nof1 founder Jay Azhang: "Giving an LLM money right now and just having it go — that's not a thing yet." — [Protos](https://protos.com/llm-crypto-trading-contest-finds-llms-cant-trade-crypto)
- A May 2026 ThinkAdvisor piece, "Why AI bots aren't ready to replace your fund manager" (not fetchable; title only). — [ThinkAdvisor](https://www.thinkadvisor.com/amp/2026/05/06/why-ai-bots-arent-ready-to-replace-your-fund-manager/)
- StockBench (arXiv 2510.02209, revised Mar 2026): a contamination-free, multi-month daily-decision benchmark. The v2 abstract says most LLM agents fail to beat equal-weight buy-and-hold. The v1 results were more favourable, so the conclusion is version-dependent. — [arXiv v2](https://arxiv.org/html/2510.02209v2); [v1](https://arxiv.org/html/2510.02209v1)

### Inferences
- With 2-3 weeks of trading, at most 6-8 models, and high leverage, competition rankings are essentially noise. The rank reversals between seasons (Qwen first in crypto, poor in equities) support this.
- The clearest transferable lesson is to constrain trade frequency, leverage and position size in code (hard limits outside the LLM), and to count fees from day one.
- The weight of evidence argues against an "LLM as autonomous trader" design and for "LLM as analyst/feature generator, with deterministic rules and risk engine executing."

### Gaps
- Nof1's primary data and blog (nof1.ai) could not be accessed. Model-level final numbers (especially for Claude Sonnet 4.5) are secondary and partially conflicting.
- I found no evidence on whether Alpha Arena Season 2 (planned with web search, more data, multi-step tools) ran in 2026, or what its results were.
- No audited, long-horizon (>1 year) live track record for an LLM-driven retail strategy was found.

## 4. Backtesting and validation tooling and practice

### Takeaway
For an IBKR system, QuantConnect LEAN (cloud or self-hosted) and NautilusTrader offer the cleanest backtest-to-live parity with native IBKR adapters. vectorbt is best for fast research sweeps but has no live trading. backtrader's IBKR support is dated. Validation should combine walk-forward/out-of-sample, multiple-testing corrections (Deflated Sharpe, PBO), conservative cost modeling, and a live paper-trading period.

### Cited Findings
- QuantConnect LEAN: "the code you backtest is the code you deploy" to IBKR and others. The cloud costs about $20-200+/month for live trading, and the open-source C# engine can be self-hosted for free. — [DEV comparison 2026](https://dev.to/pickuma/quantconnect-vs-backtrader-vs-vectorbt-which-to-start-with-in-2026-4954); [offbeatforex alternatives](https://offbeatforex.com/best-quantconnect-alternatives/)
- NautilusTrader: Rust core with a Python API, the same strategy code for backtest and live, an Interactive Brokers adapter, and self-hosted (you own the infrastructure). — [groundy overview](https://groundy.com/articles/nautilustrader-building-production-ready-algorithmic/); [CCXT vs NautilusTrader docs](https://docs.ccxt.com/docs/comparisons/ccxt-vs-nautilustrader)
- backtrader: its official IB guide still points to the old IbPy package, and live brokers are community plugins of varying quality. — [DEV comparison](https://dev.to/pickuma/python-backtesting-frameworks-compared-backtrader-vectorbt-and-zipline-reloaded-41l8); [tradingbrokers](https://tradingbrokers.com/backtrader-vs-vectorbt/)
- vectorbt: very fast vectorized research but no native live trading, and its speed comes at the cost of detailed execution modelling. A common workflow is vectorbt for exploration, then an event-driven engine (Nautilus/LEAN) for validation and live trading. — [DEV comparison](https://dev.to/pickuma/quantconnect-vs-backtrader-vs-vectorbt-which-to-start-with-in-2026-4954)
- Probability of Backtest Overfitting (PBO) via combinatorially symmetric cross-validation (Bailey, Borwein, López de Prado, Zhu). — [SSRN 2326253](https://papers.ssrn.com/abstract=2326253)
- Deflated Sharpe Ratio corrects for selection bias across the number of trials and for non-normal returns (skew/kurtosis). Minimum Backtest Length (MinBTL) guards against picking high in-sample Sharpe strategies that fail out of sample. — [SSRN 2460551](https://papers.ssrn.com/abstract=2460551); [Wikipedia DSR](https://en.wikipedia.org/wiki/Deflated_Sharpe_ratio)
- "Implementation risk" (arXiv 2603.20319, 2026): a strategy can pass multiple-testing corrections yet produce materially different Sharpe ratios depending on the backtest engine. Cross-check results on two engines. — [arXiv 2603.20319](https://arxiv.org/pdf/2603.20319)
- Long-horizon LLM strategy evaluation must avoid narrow windows and small universes (survivorship and data snooping). — [arXiv 2505.07078](https://arxiv.org/abs/2505.07078)

### Inferences
- Suggested pipeline: research in vectorbt/pandas, then an event-driven backtest in LEAN or Nautilus with IBKR-like fees, then a cross-check on a second engine, then walk-forward with a pre-registered parameter set, then the DSR/PBO computed using the true number of variants tried (including LLM prompt variants), then 1-3 months of IBKR paper trading, then small live size.
- Paper trading at IBKR does not fully model queue position or partial fills. Slippage at breakouts and opens is typically worse live. Compare paper fills to NBBO and log the difference.
- For LLM signals, freeze the prompt and model version. Log raw model outputs with timestamps, cache them so backtests are reproducible, and only treat post-cutoff data as true out-of-sample.
- Use survivorship-free universes (include delisted names) for any stock-selection backtest.

### Gaps
- Zipline-reloaded's current maintenance status and IBKR live support were not verified (it is generally considered backtest-only).
- No authoritative 2025-2026 head-to-head benchmark of engines was found. Platform comparisons are third-party blogs.
- Current IBKR commission and market-data fee schedules were not retrieved here (likely covered by another researcher).

## 5. Data sources for signals beyond IBKR and costs

### Takeaway
SEC EDGAR is free (10 requests/sec, declared User-Agent required) and is the best primary source for filings and 8-K catalysts. Polygon (renamed Massive in Oct 2025) and Finnhub are low-cost options for news, earnings calendars, and market data. Free tiers are restrictive and Finnhub's free tier is non-commercial. Benzinga Pro/news API pricing was not found.

### Cited Findings
- SEC EDGAR: free. Limit is 10 requests per second per user across all machines, and a declared User-Agent (name plus contact email) is required. Exceeding the limit triggers a temporary IP throttle. The submissions JSON is at data.sec.gov/submissions/CIK##########.json. — [SEC Accessing EDGAR Data](https://www.sec.gov/os/accessing-edgar-data); [SEC developer resources](https://www.sec.gov/developer); [SEC rate-control announcement](https://www.sec.gov/oit/announcement/new-rate-control-limits)
- Polygon.io rebranded as Massive (massive.com) on Oct 30, 2025, and old keys/endpoints keep working. Free tier is ~5 calls/min with EOD/delayed data. Paid plans are flat monthly per asset class, with entry pricing reported between ~$29 and $79/month, depending on the source. — [apicostcalc](https://apicostcalc.com/blog/stock-market-data-api-cost.html); [apiscout 2026](https://apiscout.dev/guides/best-stock-market-financial-apis-2026)
- Finnhub: free tier with ~60 calls/min and WebSocket included, but licensed for non-commercial use only. Commonly recommended for cheap news and quotes. — [apilayer 2026 comparison](https://blog.apilayer.com/analyzing-the-top-free-apis-for-stock-data/); [stackademic 2026](https://blog.stackademic.com/stock-price-api-best-free-vs-paid-options-2026-82370a377819)

### Inferences
- A low-cost stack for a personal system: IBKR for execution, market data, and IBKR's bundled news headlines (subscription-dependent); EDGAR for 8-K/10-Q/10-K/Form 4 catalysts (free, near-real-time via feeds); one paid news and earnings-calendar API (Massive/Finnhub/FMP tier) at tens of dollars a month. Claude API costs for scoring news scale with volume, so filter by watchlist and event type before calling the LLM.
- Timestamp precision matters for news-driven backtests. Free/cheap feeds may have delayed or coarse timestamps, which create lookahead in backtests.

### Gaps
- Benzinga, FMP, Alpha Vantage, and Tiingo current pricing were not verified from official pages. All API pricing above comes from third-party blogs and should be checked on vendor sites.
- Point-in-time historical news archives (needed for clean LLM backtests) and their costs were not researched.
- Earnings-calendar accuracy and timeliness comparisons were not found.
