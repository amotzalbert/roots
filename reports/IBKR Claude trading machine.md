# Let Claude propose, let code decide

The winning design for a personal Interactive Brokers (IBKR) and Claude trading machine in December 2026 is not "an AI that trades". Claude Code builds and maintains a deterministic Python bot that runs on ib_async against a headless IB Gateway. At runtime Claude acts only as a slow, low-frequency analyst. It does premarket scans, news and filing scoring, swing theses and trade journaling, and it emits structured JSON proposals. A hard-coded risk engine and broker-side bracket stops have the final say on every order. The landscape changed a lot in 2026. IBKR launched an official Claude connector on June 1, opened its remote MCP server to Claude Code and any MCP client on July 28, and added a cash-only "Autonomous Trading" partition on October 21. FINRA abolished the $25,000 pattern-day-trader rule effective June 4, though brokers have until October 2027 to implement the change. Each of these lowers the barrier to starting. None of them changes the economics. Fewer than 1% of retail day traders are predictably profitable after fees. Live LLM trading contests mostly lost money. Much of the "alpha" in LLM backtests turns out to be memorization. So the realistic goal is a well-guarded system that tests a modest edge cheaply, with swing horizons favored over intraday, and grows capital only after post-cutoff out-of-sample evidence. For an Israel-based user, three things change the plan. Autonomous mode is not listed as available in Israel. Israeli tax applies to worldwide gains, and frequent automated trading risks classification as business income. US market hours fall in the Israeli late afternoon and evening.

## IBKR now offers two very different doors for Claude

### The official remote MCP server suits analysis and drafting, not bots

IBKR's hosted MCP endpoint is `https://api.ibkr.com/v1/api/mcp-public`. You authorize it with OAuth for a **single account**, so the AI platform never sees your credentials ([IBKR release via Nasdaq](https://www.nasdaq.com/press-release/interactive-brokers-opens-ai-connectivity-any-tool-built-mcp-standard-2026-07-28); [IBKR AI integrations](https://www.interactivebrokers.com/en/trading/ai-integrations.php)). In Claude Code it is one command, `claude mcp add --transport http interactive-brokers https://api.ibkr.com/v1/api/mcp-public`. In Claude Desktop and claude.ai it lives under Settings → Connectors ([mcpservers.org](https://mcpservers.org/remote-mcp-servers/ibkr)).

The connector exposes positions, balances, open orders, trade history, margin, entitlement-dependent market data and order drafting ([IBKR Campus guide](https://www.interactivebrokers.com/campus/traders-insight/ibkr-toolbox/how-to-connect-claude-ai-and-chatgpt-to-your-ibkr-account/)). It does not expose charts ([mylinedchart](https://mylinedchart.com/resources/articles/ibkr-claude-chatgpt-certified-connector-what-it-sees-and-the-chart-context-gap)). Drafts are **limit and market orders only**, on equities, ETFs, futures, options and futures options ([IBKR FAQ](https://www.interactivebrokers.com/lib/cstools/faq/content/1437187133)). They land in an "AI Instructions" tab, where you click Review & Submit or Reject. ORATS recommends setting Claude's write tools to "Needs approval" ([ORATS](https://orats.com/blog/set-up-interactive-brokers-and-orats-in-claude)). IBKR itself warns that these instructions "may not be accurate" ([IBKR portal](https://portal.interactivebrokers.com/en/trading/ai-integrations.php)).

The October 21 **Autonomous Trading** release lets the AI place orders without per-order approval, under these conditions ([Morningstar/Business Wire](https://www.morningstar.com/news/business-wire/20261021902894/interactive-brokers-introduces-autonomous-trading); [The TRADE](https://www.thetradenews.com/interactive-brokers-rolls-out-autonomous-ai-trading/)):

- Orders go only into a dedicated "AI Partition".
- The partition is **cash-only**, with no margin and no shorting.
- You must qualify first through the review-and-approve mode.
- A kill switch sits in Client Portal.
- It is offered in the **US, UK, Europe, Singapore and Australia**.

Israel is not on that list. An Israel-based user should assume they are limited to review-and-approve drafting until IBKR says otherwise. Even where autonomy is available, the order types (no brackets) and the long-only constraint rule this path out for real day trading.

### The TWS API through IB Gateway remains the engine room

For programmatic execution the socket-based TWS API is still the default. It offers the richest order types and streaming data, it has a 50 orders/second limit, and it needs no approval beyond a funded account ([IBKR FAQ](https://www.interactivebrokers.com/support/faq/content/need-particular-kind-account-use-629299109)).

The alternative is the REST Web API, which has three drawbacks for individuals:

- OAuth 2.0 is **not available to individual accounts**. You authenticate through the local Client Portal Gateway with username and password ([IBKR OAuth 2.0](https://www.interactivebrokers.com/docs/web-api/authentication/oauth-2/register)).
- It is paced at 10 requests/second, with a 15-minute penalty box for violators ([Web API pacing](https://www.interactivebrokers.com/docs/web-api/v1/pacing-limitations)).
- Sessions die after about 6 minutes without a `/tickle` call ([Web API auth FAQ](https://www.interactivebrokers.com/docs/web-api/authentication/faq)).

IBKR has been moving the TWS API to protobuf since version 10.35.01 ([IBKR protobuf intro](https://www.interactivebrokers.com/docs/tws-api/protobuf/introduction)). That matters for library choice. **ib_async**, the community successor to the frozen ib_insync, released v3.0 in early December 2026. It is protobuf-only, needs Python 3.11 or later, and supports server versions 226 to 228 (228 is Gateway 10.53). Its README states that API connections need Gateway 10.51 or later from December 2026. That threshold is not confirmed by an IBKR primary source ([ib_async](https://github.com/ib-api-reloaded/ib_async)). The practical rule is to start new code on ib_async 3.x with a Gateway of 10.51 or later, and to expect old ib_insync tutorials to need porting.

### Community MCP servers are fragile building blocks

More than 30 community IBKR MCP servers exist. The leader is code-rabi/interactive-brokers-mcp at about 227 stars. It supports paper and read-only modes, but headless login needs the password in an environment variable ([Glama](https://glama.ai/mcp/servers/@code-rabi/interactive-brokers-mcp); [mcpservers.org](https://mcpservers.org/servers/ibkr-mcp-server)). ArjunDivecha's server was archived in April 2026.

Many of the newer servers ship **read-only by default**. Examples are jeffbai996/ibkr-mcp, with 41 read-only tools, and jgalea/ibkr-mcp. That default tells you where the community has landed on safety.

Treat any third-party server as a supply-chain risk. The better pattern is a thin MCP server of your own over ib_async that exposes only read tools. Alpaca's official MCP server is a good template: paper trading by default, toolset filtering, and an explicit warning never to expose the server publicly ([Alpaca docs](https://docs.alpaca.markets/docs/alpaca-mcp-server)).

## Running headless 24/7 means surviving IBC's retirement and weekly 2FA

The standard way to keep a Gateway alive unattended was IB Gateway plus IBC inside the gnzsnz/ib-gateway-docker image. **IBC was retired on September 1, 2026** and its repository is archived ([IbcAlpha/IBC](https://github.com/IbcAlpha/IBC)). gnzsnz will switch to a new controller, with breaking environment-variable changes, "not before 2027-01-10". Until then the image bundles Gateway 10.50.1j stable or 10.53.1b latest with IBC 3.24.2 ([gnzsnz](https://github.com/gnzsnz/ib-gateway-docker)). The stable channel is rebuilt weekly, so pin the image by digest.

The key environment variables are:

- `TRADING_MODE`: paper is the default.
- `AUTO_RESTART_TIME`: a daily restart that does not require 2FA.
- `TWOFA_TIMEOUT_ACTION=restart` and `RELOGIN_AFTER_TWOFA_TIMEOUT`.
- `READ_ONLY_API`.
- `JAVA_HEAP_SIZE`: ib_async recommends at least 4096 MB.

Ports 4001 (live) and 4002 (paper) are bound to localhost and relayed to 4003 and 4004. The API protocol is **unencrypted and unauthenticated**, so never expose it beyond a Docker network or an SSH tunnel. An opt-in community replacement, ibg-controller, supports TOTP 2FA and is verified for Gateway ([ibg-controller](https://github.com/JustSogoz/ibg-controller)).

Weekly re-authentication is unavoidable. IBKR describes a Sunday-to-Sunday cycle when auto-restart is on ([IBKR reauthentication](https://www.interactivebrokers.com/docs/tws-api/doc/tws-settings/daily-weekly-reauthentication)). Third-party guides say tokens are invalidated at about 01:00 ET Sunday ([fintegrationfs](https://www.fintegrationfs.com/post/headless-ib-gateway-docker)). The two sources disagree, so verify the timing on your own account.

Users report a Sunday-evening IBKR Mobile push as the norm. A mid-week 2FA prompt usually means the Gateway crashed, and a missed prompt can halt a live algorithm ([Elite Trader](https://elitetrader.com/et/threads/questions-on-automating-ib.372642)). For an Israel-based user, Sunday is a working day and the US Sunday reset falls in Israeli Sunday morning, so build the weekly approval into the routine. A sleeping host drops the connection (error 1100). After a restart, the API can reconnect while market data silently fails to resume ([IBKR Campus](https://www.interactivebrokers.com/campus/ibkr-quant-news/keeping-an-ibkr-api-system-running-unattended/); [NinjaTrader forum](https://forum.ninjatrader.com/forum/ninjatrader-8/platform-technical-support-aa/1110880-how-to-auto-manage-ib-gateway-daily-restart-without-causing-nt8-to-stop-working?p=1181599)). A heartbeat check on data freshness, not just on the connection, is mandatory.

Paper trading uses the same API but differs from live in four ways:

- Fills are simulated from **top of book**, and stops and complex orders are always simulated ([IBKR paper limitations](https://www.interactivebrokers.com/support/faq/content/limitations-paper-trading-account-35807733)).
- Paper has no data subscriptions of its own. Live data can be shared, but not used by live and paper at the same time ([IBKR FAQ](https://www.interactivebrokers.com/support/faq/content/market-data-considerations-paper-trading-1136176599)).
- Running a paper Gateway in the cloud while you are logged in live elsewhere causes the classic error 10197, which means no market data ([fintegrationfs](https://www.fintegrationfs.com/post/ibkr-paper-trading-api)).
- Paper P&L will overstate live results for anything that trades at breakouts or the open.

On costs, use **IBKR Pro**. Lite has no TWS, and since October 30, 2026 the CP Gateway blocks Lite order submission ([IBKR Compare](https://www.interactivebrokers.com/en/general/compare-lite-pro.php); [Web API changelog](https://www.interactivebrokers.com/docs/web-api/changelog)). Pro Tiered stock commissions run USD 0.0005–0.0035 per share plus fees ([IBKR commissions](https://www.interactivebrokers.com/en/index.php?f=49761)).

Free Cboe One/IEX streaming is not NBBO. Consolidated quotes need two paid bundles:

- The USD 10/month Value Bundle, waived once you pay USD 30 in commissions ([IBKR market data](https://investors.interactivebrokers.com/en/index.php?f=14193)).
- The roughly USD 4.50 Add-On Streaming Bundle, from an older, undated knowledge-base page ([IBKB](https://ibkb.interactivebrokers.com/fr/node/2840)).

The default 100 market-data lines also set API pacing at lines ÷ 2, which is 50 requests per second ([TWS API pacing](https://www.interactivebrokers.com/docs/tws-api/doc/pacing-limitations)). Beyond IBKR, SEC EDGAR filings are free at 10 requests/second with a declared User-Agent ([SEC](https://www.sec.gov/os/accessing-edgar-data)). Cheap news and calendar APIs such as Massive (formerly Polygon) and Finnhub cost tens of dollars a month. Finnhub's free tier is licensed for non-commercial use only ([apilayer](https://blog.apilayer.com/analyzing-the-top-free-apis-for-stock-data/)).

## The evidence favors swing horizons and LLMs as text-to-signal converters

The base rates are harsh. In Taiwan, aggregate day-trader performance was net-negative in every year studied, and fewer than 1% were predictably profitable after fees ([Barber, Lee, Liu & Odean](https://faculty.haas.berkeley.edu/odean/papers/day%20traders/Day%20Trading%20Skill%20110523.pdf)). In Brazil, 97% of those who day-traded futures for more than 300 days lost money ([Chague et al., SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3423101)). Published anomalies lose 58% of their returns after publication ([McLean & Pontiff](https://rpc.cfainstitute.org/research/cfa-digest/2016/06/does-academic-research-destroy-stock-return-predictability-digest-summary)).

The popular intraday setups come mainly from one commercially linked author group:

- **5-minute ORB on "stocks in play"** ([SSRN 4416622](https://papers.ssrn.com/abstract=4416622)).
- **SPY "noise area" intraday momentum**, reported at Sharpe 1.33 net of costs from 2007 to 2024 ([SFI WP 24-97](https://www.sfi.ch/de/publications/n-24-97-beat-the-market-an-effective-intraday-momentum-strategy-for-s-p500-etf-spy)).

Independent checks are less flattering. A replication across five indices found "gross reproduced, net zero" ([MQL5](https://www.mql5.com/en/blogs/post/776235)). A pre-registered ORB test on Nasdaq futures "failed out of sample" ([QuantConnect forum](https://www.quantconnect.com/forum/discussion/21814/opening-range-breakout-on-nasdaq-100-futures-pre-registered-replicated-with-real-orders-failed-out-of-sample/)). QuantInsti's classic ORB loses money if a single Monday is removed ([QuantInsti](https://www.quantinsti.com/articles/opening-range-breakout-strategy/)). Treat these as hypotheses to test, not as strategies to deploy.

Swing anomalies have deeper academic roots but have also decayed. Time-series momentum has weakened since 2009 and breaks down at valuation extremes ([Quantpedia](https://quantpedia.com/boundaries-of-time-series-momentum/)). Post-earnings drift largely vanished from non-microcaps in the early 2000s ([UCLA Anderson Review](https://anderson-review.ucla.edu/is-post-earnings-announcement-drift-a-thing-again)), although 2025–2026 working papers contest that finding.

Multi-day holds tolerate seconds of LLM latency, commissions and Gateway hiccups far better than intraday trading does. That makes swing trading the natural core of a Claude-assisted system, with any intraday module kept strictly rule-based.

The LLM's real comparative advantage is reading text. Headline-sentiment signals produced high pre-cost Sharpe ratios that were concentrated in small caps and negative news ([Lopez-Lira & Tang](https://arxiv.org/abs/2304.07619v5)). Two newer papers show how much of that is contamination:

- Memorization substantially inflates those results ([Gao, Jiang & Yan](https://arxiv.org/abs/2512.23847)).
- De-memorized decoding cuts in-sample LLM backtest returns by up to 67% on memorized dates while leaving 2025 out-of-sample results intact ([Li et al. 2026](https://arxiv.org/abs/2605.24564)).

Direct LLM trading has a poor record. In Nof1's Alpha Arena equities season, only 6 of 32 model-runs were positive ([ForkLog](https://forklog.com/en/ai-model-grok-4-2-triumphs-in-trading-tournament/)). Overtrading fees ate about 13% of one model's capital in Season 1 ([datawallet](https://www.datawallet.com/crypto/alpha-arena-nof1-ai-explained)). StockBench's revised results show most LLM agents fail to beat equal-weight buy-and-hold ([arXiv 2510.02209v2](https://arxiv.org/html/2510.02209v2)).

The implication is precise. Use Claude to convert 8-Ks, earnings releases, transcripts and headlines into timestamped, structured features that feed a backtestable rule. Use it to screen catalysts, to veto trades into halts or pending news, and to journal. Do not let it choose sizes from price data. Validate only on data after the model's training cutoff. Anonymize tickers when you score historical text.

For tooling, three engines matter:

- **QuantConnect LEAN** and **NautilusTrader** both offer backtest-to-live parity with native IBKR adapters ([DEV comparison](https://dev.to/pickuma/quantconnect-vs-backtrader-vs-vectorbt-which-to-start-with-in-2026-4954); [groundy](https://groundy.com/articles/nautilustrader-building-production-ready-algorithmic/)).
- **vectorbt** is for fast research sweeps only.

Results can differ materially between engines ([arXiv 2603.20319](https://arxiv.org/pdf/2603.20319)), so cross-check on two. Correct for the true number of variants you tried, prompt variants included, with the Deflated Sharpe Ratio and the probability of backtest overfitting (PBO) ([SSRN 2460551](https://papers.ssrn.com/abstract=2460551); [SSRN 2326253](https://papers.ssrn.com/abstract=2326253)).

## Hard limits outside the model are the only guardrail that scales

### The AI threat model is real and unsolved

Prompt injection is OWASP's top LLM risk, and **Excessive Agency** reportedly rose to third in the 2026 edition. The mitigations are minimal tools, minimal permissions, and authorization enforced downstream rather than by the model ([OWASP LLM06](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/); [CSA](https://cloudsecurityalliance.org/articles/the-owasp-top-10-for-llm-applications-2026-what-changed-and-why-it-matters)). Researchers showed memory-injection attacks redirecting financial agents, and prompt-based defenses failed to stop them ([arXiv 2503.16248](https://arxiv.org/html/2503.16248v1)). Anthropic notes that users approve about 93% of per-action prompts ([Anthropic Engineering](https://anthropic.com/engineering/how-we-contain-claude)), so a human click is a weak control on its own.

Any news feed, filing or web page the analyst reads is untrusted input. A planted "buy XYZ" headline must not be able to reach the broker.

### The proven architecture keeps the model away from orders

Both practitioners and IBKR converge on the same design. The deployed AllPath agent routes every proposal through one rules engine. Each rule carries an authorization tier: notify, confirm, auto-within-caps, or hard mechanical ([arXiv 2610.26662](https://arxiv.org/pdf/2610.26662)). The kill switch must be unreachable by the agent and must read account state itself ([MQL5 forum](https://www.mql5.com/en/forum/516510)). A builder who lost $8,000 overnight to a hallucinating agent ended up with the same "guardian" pattern ([dev.to](https://dev.to/guardlabs_team/i-lost-8000-overnight-to-a-hallucinating-trading-agent-heres-the-guardian-pattern-that-stops-it-11ok)).

IBKR's own Campus quant content goes further. It advises treating AI as **a code generator, not an autonomous agent**, with reviewed, version-controlled, pinned and logged code ([IBKR Campus/Deltaray](https://www.interactivebrokers.com/campus/ibkr-quant-news/reproducible-quantitative-research-beyond-pure-mcp-workflows/)). Builders who followed that route report the same lessons:

- Gateway connection problems consumed most of the effort ([mikelhsia](https://mikelhsia.github.io/2026/03/29/2026-03-29-claude-w-ibkr/)).
- CLAUDE.md quality determined code quality ([dev.to](https://dev.to/ji_ai/building-an-ai-trading-bot-with-claude-code-14-sessions-961-tool-calls-4o0n)).
- A separate paper sub-account is the place to start ([HumbledTrader](https://www.humbledtrader.com/blog/ai-trading-bot-claude-ibkr/)).

### Knight Capital shows what the safeguards must cover

Knight Capital lost over $460M in 45 minutes in 2012 when stale code fired more than 4 million orders, while 97 pre-open error emails went unread ([SEC 2013-222](https://www.sec.gov/news/press-release/2013-222)). The lessons for a personal bot:

- **Alerts must be automated and actionable**, not an email nobody reads.
- **Leave IBKR's order precautions on.** The TWS setting "Bypass Order Precautions for API orders" sends orders "without warning" ([IBKR Order Precautions](https://www.interactivebrokers.com/docs/tws-api/doc/tws-settings/order-precautions)).
- **Reconcile on every reconnect.** Pull open orders, executions and positions from IBKR before sending anything new.
- **Keep protective stops broker-side** as brackets or OCO orders, so they survive local crashes.
- **Size swing trades for gaps.** A stop does not protect against an overnight gap through it.
- **Never let the bot spoof.** The SEC charged individual retail-scale spoofers in 2025–2026 ([SEC LR-26606](https://www.sec.gov/enforcement-litigation/litigation-releases/lr-26606)). High cancel-to-fill ratios, layered orders or self-crossing between two strategies can look like manipulation even when unintended.

### PDT is "gone" but may still bind

FINRA's Rule 4210 amendments replaced the PDT designation and the $25k minimum with an intraday-margin-deficit standard, effective June 4, 2026. The phase-in runs to October 20, 2027 ([FINRA RN 26-10](https://www.finra.org/rules-guidance/notices/26-10)). IBKR says accounts "may still be subject to" PDT rules during that window ([IBKR FAQ](https://www.interactivebrokers.com/support/faq/content/30120575)). A sub-$25k margin account should keep a hard day-trade counter until IBKR confirms the switch for that account.

Cash accounts avoid PDT but carry a trap. Selling unpaid-for positions triggers an immediate 90-day settled-cash restriction at IBKR ([IBKR free-riding FAQ](https://www.interactivebrokers.com/support/faq/content/free-riding-violation-cash-account-699745149)).

### Where being in Israel matters

**Tax.** Israeli residents are taxed on worldwide gains at a **25% real capital-gains rate plus surtax**. Losses offset all capital gains and carry forward ([PwC Israel](https://taxsummaries.pwc.com/israel/individual/income-determination)). The Tax Authority and courts weigh frequency, volume, holding period, time devoted and expertise when deciding whether trading is a business. A systematic day-trading bot is exactly the profile that risks business classification at marginal rates up to about 47–50% ([Bizportal](https://www.bizportal.co.il/general/news/article/237088); [CA 8942/15 Shiratzki](https://www.capitax.co.il/Attachments/8942-15.pdf)). Get an Israeli tax adviser's view before scaling turnover.

**US forms.** File a W-8BEN and renew it about every three years. Without it, IBKR can withhold 24% of gross proceeds ([IBKR non-US withholding](https://www.interactivebrokers.com/support/faq/content/am-non-us-person-withholding-52477332)). US wash-sale and §475 rules are aimed at US taxpayers and largely fall away for you.

**Still open.** Two questions remain unresolved in the research. The first is which IBKR entity carries an Israeli account, and therefore whether FINRA PDT/IMD rules apply to it. The second is whether the AI Partition will ever be offered in Israel. Confirm both directly with IBKR.

## Reference architecture and phased build plan

The architecture below follows the notes' consensus layering. It puts every money-moving decision in deterministic code and confines Claude to proposals and tooling.

| Layer | Component | Role and key settings |
|---|---|---|
| 1. Broker connectivity | IB Gateway in gnzsnz Docker on an always-on Linux host or VPS | The image is pinned by digest, with Gateway 10.51 or later. The host is local only, with ports reached via a Docker network or SSH tunnel. Auto-restart is outside market hours, `TWOFA_TIMEOUT_ACTION=restart`, and the weekly Mobile 2FA is part of your routine. Plan the migration to ibcontroller or ibg-controller for Q1 2027. |
| 2. Execution service | Python 3.11+ with ib_async 3.x, the only process holding order permissions | It reconciles on connect, uses idempotent `orderRef`, places broker-side bracket and OCO stops, and calls `reqGlobalCancel` from the kill path. |
| 3. Risk gate | Deterministic pre-trade checks | Checks cover a symbol whitelist, per-order share and notional caps, per-symbol and gross exposure, an orders-per-minute throttle, a price collar versus NBBO, a trading-hours window, a no-short and no-options flag, and a day-trade counter. IBKR precautions stay enabled. |
| 4. Watchdog | Separate process, unreachable by Claude | It enforces a daily loss limit (about 1–2%), a drawdown halt (about 10%), and data-staleness and connection heartbeats. It pages you by phone push or Telegram, not email. |
| 5. Strategy engine | Rule-based swing core (for example trend or pullback, or PEAD-style), plus an optional rule-based intraday module | It is backtested in LEAN or Nautilus and cross-checked on a second engine. |
| 6. Claude analyst | Scheduled jobs: premarket, midday, end of day, weekly | It ingests EDGAR, news and IBKR data as untrusted input and outputs typed JSON (symbol, side, thesis, catalyst score, suggested stop). It may only propose, shrink positions or veto. Model version and prompts are pinned, and every prompt and output is logged. |
| 7. Approval | Telegram or CLI queue | Entries need confirmation, especially for new symbols or above size thresholds. Exits are automatic. |
| 8. Dev and ops | Claude Code with a strong CLAUDE.md, git, tests | Claude writes, debugs and reviews code and logs offline. The official IBKR MCP in Claude Desktop serves as a read-only portfolio analyst. |

On model allocation, the notes suggest an Opus-class model for development and weekly theses, a Sonnet-class model for scans and news synthesis, and a Haiku-class model for bulk headline tagging. Use prompt caching for the static strategy context. This split is an inference, so check current Anthropic models and pricing. Claude Code scheduled tasks run in Anthropic's cloud and cannot reach a localhost Gateway ([Claude Code docs](https://code.claude.com/docs/en/routines)). Runtime analyst jobs should therefore run on your own host and call the API, or be limited to research that writes proposals into the repository.

| Phase | Duration | What you build or run | Exit gate before moving on |
|---|---|---|---|
| 0. Accounts and setup | 1–2 weeks | Open IBKR Pro (margin or cash, decided after the PDT and IMD check). File the W-8BEN if you are non-US. Request a paper account and a separate small live sub-account. Buy the NBBO bundles. Connect the official MCP read-only in Claude Desktop. Confirm with IBKR which entity holds your account and its PDT status. Book an Israeli tax consult. | Paper login works and data entitlements are confirmed. |
| 1. Plumbing on paper | 2–4 weeks | Dockerized Gateway, ib_async service, reconciliation, logging, watchdog and kill switch. Fault drills: kill the Gateway mid-order, miss a 2FA prompt, lose the data feed. | Every drill ends in a safe, flat or protected state with an alert on your phone. |
| 2. Research and backtests | 4–8 weeks, overlapping | Swing rules in LEAN or Nautilus with IBKR fees and 2–3x slippage stress, then a second-engine cross-check, then walk-forward. Report DSR and PBO counting every variant. Score Claude text features only on post-cutoff data. | The edge survives costs and haircuts and the parameters are frozen. |
| 3. Paper forward test | 1–3 months | Full loop with the Claude analyst and approval queue, on frozen code, prompts and model. Log paper fills against NBBO. | Paper P&L is within backtest expectations, with zero risk-gate breaches and no unexplained orders. |
| 4. Small live | 3+ months | Live sub-account with capital you can lose. Risk 0.25–0.5% per trade, with daily and weekly loss halts. Swing only, unless intraday has independently passed Phase 3. | Live slippage and expectancy are consistent with paper over a meaningful number of trades. |
| 5. Scale cautiously | Ongoing | Raise size stepwise only after reviewing the statistics, and re-run validation after any code, prompt or model change. Reassess Israeli tax classification as turnover grows. | Drawdown limits are never relaxed to keep trading. |

## Conclusion

The 2026 wave of IBKR AI features makes it easy to talk to your portfolio and hard to build a bot on that conversation. The official connector drafts market and limit orders for one account. Autonomy is cash-only, long-only, and not listed for Israel. The real control plane is still a Gateway you babysit weekly, behind a risk engine you write yourself. Claude's best contributions are the least glamorous ones: compressing the weeks of plumbing that early builders struggled with into well-specified code, and turning unstructured text into features that can actually be backtested.

What determines success is discipline about evidence. Swing horizons, post-cutoff validation, cost haircuts of 50% or more, and limits the model cannot override all point the same way. Two time-sensitive items are worth watching. The first is IBC's January 2027 replacement in the gnzsnz image. The second is IBKR's switch from PDT to intraday-margin rules on your specific account before October 2027. Either can silently break a system that was working the week before.
