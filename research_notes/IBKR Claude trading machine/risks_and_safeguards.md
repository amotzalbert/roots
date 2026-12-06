# Risks, Regulatory Constraints, and Safeguards for a Personal LLM-Assisted Day/Swing Trading System on Interactive Brokers (as of Dec 2026)

Research notes. Method caveat: in this session, direct page fetches to interactivebrokers.com, finra.org mirrors, wilmerhale.com and others were blocked by the sandbox network (DNS failure), so most findings below come from search-result extracts of the cited pages, not full-page reads. Facts marked "(search extract)" should be verified on the linked page before relying on them. Items from general knowledge, not checked this session, are marked "(unverified this session)".

## 1. Pattern Day Trader rule, IBKR application, cash accounts, settlement, non-US/Israel status

### Takeaway
The SEC approved FINRA's Rule 4210 amendments in April 2026. They abolish the PDT designation and the $25,000 minimum, and replace them with an "intraday margin deficit" standard. The rule took effect June 4, 2026, but brokers have until October 20, 2027 to implement it, and IBKR says accounts "may still be subject to" the old PDT rules during that window. So in Dec 2026 the user must check which regime their own IBKR account is on. A cash account avoids PDT/margin rules entirely but brings T+1 settlement and free-riding restrictions. For an Israel-based user, Israeli tax applies to worldwide gains: 25% if the gains are capital, or progressive rates of up to about 47-50% if the activity is classed as a business.

### Cited Findings
**FINRA/SEC status**
- SEC approved the FINRA Rule 4210 amendments (Release No. 34-105226) via accelerated approval on April 14, 2026. One law-firm alert dates it April 15. — [WilmerHale client alert, Apr 23 2026](https://www.wilmerhale.com/en/insights/client-alerts/20260423-sec-approves-amendments-to-finra-rule-4210-replacing-day-trading-margin-requirements-with-a-modernized-intraday-margin-standard); [FINRA Regulatory Notice 26-10 (PDF)](https://www.finra.org/sites/default/files/2026-04/Regulatory-Notice-26-10.pdf) (search extract)
- Regulatory Notice 26-10, published April 20, 2026, sets the effective date at June 4, 2026, with an 18-month implementation phase-in ending October 20, 2027. June 4 is the *earliest* date firms may implement the new standard. — [FINRA RN 26-10](https://www.finra.org/sites/default/files/2026-04/Regulatory-Notice-26-10.pdf); [ACA Group](https://www.acaglobal.com/industry-insights/finra-ends-the-pattern-day-trader-rule/); [King & Spalding](https://www.kslaw.com/insights/articles/finra-adopts-sweeping-changes-to-margin-requirements-for-day-trading) (search extract)
- The amendments eliminate the day-trade-count thresholds that defined a "pattern day trader", the $25,000 minimum equity requirement, and day-trading buying power calculations. They replace these with an intraday margin standard. The $2,000 minimum equity for margin accounts reportedly remains. — [ACA Group](https://www.acaglobal.com/industry-insights/finra-ends-the-pattern-day-trader-rule/); [QuantInsti](https://www.quantinsti.com/articles/finra-pdt-rule-removal-2026/) (search extract; secondary)
- Under the new framework, as described by secondary sources: firms track an "intraday margin deficit", meaning the shortfall between required margin and equity during the day. Deficits must be resolved within 15 business days, and an account unresolved by day 5 can face a 90-day restriction. Firms may use real-time monitoring or a single end-of-day calculation. — [Trader Central](https://traderc.com/finra-pdt-rule-replacement-2026/); [ACA Group](https://www.acaglobal.com/industry-insights/finra-ends-the-pattern-day-trader-rule/) (secondary; verify against RN 26-10)
- FINRA reportedly issued follow-up interpretive guidance in Regulatory Notice 26-11 (around May 19, 2026). — single secondary source via [search summary](https://www.quantinsti.com/articles/finra-pdt-rule-removal-2026/); UNCERTAIN

**How IBKR applies it**
- IBKR's FAQ "Pattern Day Trader (PDT)/Intraday Margin Deficit (IMD)" says an account "may still be subject to the pattern day trading (PDT) rules during the implementation period specified by FINRA." — [IBKR FAQ 30120575](https://www.interactivebrokers.com/support/faq/articles/30120575) (search extract)
- A third-party comparison says the post-PDT penalty is broker-set: "three misses at E*TRADE, four at IBKR". — [The Broker Bench](https://thebrokerbench.com/reference/pattern-day-trader-rule-brokers/) (title only; UNVERIFIED secondary)
- Some brokers may still require $25,000 in practice during the transition. — [Exent.ai](https://www.exent.ai/resources/pattern-day-trader-rule-change) (secondary)
- Background (pre-2026 regime still possibly applied during transition): a PDT was someone making 4+ day trades within 5 business days in a margin account, needing $25k equity. — [Wikipedia: Pattern day trader](https://en.wikipedia.org/wiki/Pattern_day_trader)

**Cash accounts, settlement, free riding**
- IBKR treats closing a cash-account position before it has been paid with settled funds as a free-riding violation. An end-of-day check flags it, and the account gets a 90-day "Cash Up Front" restriction (purchases only with fully settled funds). Each further sale of an unsettled security resets the 90-day clock. — [IBKR FAQ: Free Riding violation](https://www.interactivebrokers.com/support/faq/content/free-riding-violation-cash-account-699745149); [IBKR KB node 3101](https://ibkb.interactivebrokers.com/de/node/3101); [IBKR FAQ: cash after selling](https://www.interactivebrokers.com/support/faq/content/29079698) (search extract)
- "Good faith violation" counting (e.g., 3 GFVs in 12 months, leading to a 90-day restriction) is a Fidelity-style framework. IBKR's FAQ describes the free-riding restriction as applying from the first violation, so thresholds differ by broker. — [Fidelity trading restrictions FAQ](https://www.fidelity.com/trading/faqs-trading-restrictions); [IBKR consequences FAQ](https://www.interactivebrokers.com/support/faq/content/consequences-free-riding-violation-696234071)
- US equities moved to T+1 settlement on May 28, 2024. — (unverified this session; SEC rule widely reported) [SEC T+1 page](https://www.sec.gov/newsroom/press-releases/2023-29)

**Non-US / Israel**
- Non-US persons at IBKR file Form W-8BEN. It expires after ~3 years, and failing to renew triggers extra US withholding. Reported backup withholding is 24% on gross proceeds, and up to 37% on dividends/interest, without a valid form. — [IBKR Tax Info Non-US](https://www.interactivebrokers.com/en/support/tax-nonus-initial.php); [IBKR non-US withholding FAQ](https://www.interactivebrokers.com/support/faq/content/am-non-us-person-withholding-52477332); [IRS W-8BEN instructions](https://irs.gov/instructions/iw8ben)
- A non-official blog states the US-Israel treaty reduces US dividend withholding from 30% to 15% (some sources cite 25% for certain cases). Verify. — [getglobalyields blog](https://getglobalyields.pages.dev/taxes/us-israel-tax-treaty-explained-capital-gains-dividends-2026) (UNVERIFIED)
- Israeli residents are taxed on worldwide income and capital gains. The real capital gains rate for individuals is 25%, plus a surtax (now 3% base + additional 2% on capital income above a threshold per 2025+ rules; one source cites "2% surtax" above ~USD 213k). — [PwC Tax Summaries Israel – Income determination](https://taxsummaries.pwc.com/israel/individual/income-determination); [PwC Israel personal income](https://taxsummaries.pwc.com/Israel/Individual/taxes-on-personal-income); [Deloitte Israel highlights 2026](https://www.deloitte.com/content/dam/assets-shared/docs/services/tax/2026/dttl-tax-israelhighlights-2026.pdf); [Moore Global](https://www.moore-global.com/services/tax/international-corporate-tax/israel/) (search extract; exact surtax figures need checking)
- Capital losses offset all capital gains (Israeli or foreign) and carry forward indefinitely against capital gains only. — [PwC Israel income determination](https://taxsummaries.pwc.com/israel/individual/income-determination)
- Business vs. capital classification. The ITA and the courts weigh the nature of the asset, frequency/volume of trades, holding period, expertise, time devoted, and financing. A 2004 ITA circular (חוזר מס הכנסה) sets the tests for classifying securities and futures income as business ("פירותית") or capital income. Commentators say a day trader "may well be considered a trader". If classified as business, gains are taxed at marginal rates of up to ~47-50% (plus national insurance). An older article cites 20% capital vs. up to 46% business, reflecting older rates. — [Funder.co.il article](https://www.funder.co.il/article/7251); [Bizportal: securities income as business](https://www.bizportal.co.il/general/news/article/237088); [Bizportal 124351](https://www.bizportal.co.il/general/news/article/124351); [Supreme Court CA 8942/15 Shiratzki v. Assessing Officer TA4](https://www.capitax.co.il/Attachments/8942-15.pdf); [TA District Court 29712-02-19](https://www.gov.il/BlobFolder/dynamiccollectorresultitem/decision29712-02-19/he/29712-02-19.pdf.pdf); [Glicksberg, HUJI Law Journal](https://lawjournal.huji.ac.il/sites/default/files/2018-01/%D7%94%D7%90%D7%91%D7%97%D7%A0%D7%94%20%D7%91%D7%99%D7%9F%20%D7%A1%D7%95%D7%97%D7%A8%20%D7%91%D7%A0%D7%99%D7%99%D7%A8%D7%95%D7%AA%20%D7%A2%D7%A8%D7%9A%20%D7%95%D7%91%D7%99%D7%9F%20%D7%9E%D7%A9%D7%A7%D7%99%D7%A2%20%D7%A9%D7%90%D7%99%D7%A0%D7%95%20%D7%A1%D7%95%D7%97%D7%A8.pdf); [Forex-oriented guide, 10%-50% progressive if business](https://tradersunion.com/best-forex-brokers/in-israel/forex-regulation) (low-quality source)

### Inferences
- Do not design around "PDT is gone". Until IBKR confirms the account has moved to the IMD regime (possibly not until late 2027), assume the 4-trades-in-5-days / $25k rule may bind a sub-$25k margin account. The system should count day trades and block the 4th (or the broker-specific limit) as a hard pre-trade check.
- FINRA Rule 4210 binds FINRA member broker-dealers. Whether it applies to a non-US client depends on which IBKR entity carries the account. Accounts at IB LLC (US) apply FINRA rules regardless of client residency. Accounts at non-US IBKR entities (e.g., IBIE Ireland, IBUK) apply local margin rules, and IBKR has historically applied PDT-like rules to US-listed securities in some of those too. This is not verified this session.
- A swing-trading strategy (multi-day holds) largely sidesteps PDT/IMD. Pure intraday with <$25k is where the rule matters.
- For an Israeli resident, an automated high-frequency strategy raises the risk that the ITA classifies the activity as a business (frequency, volume, time spent, systematic method). That would change the rate from 25% to marginal rates, so get advice before scaling.

### Gaps
- Could not read RN 26-10 or IBKR's FAQ in full (network blocked). The exact IMD mechanics (computation, the "4 misses" detail, whether IBKR has already switched any account cohorts) need direct verification.
- Which IBKR entity serves Israeli residents in 2026, and whether that entity applies FINRA PDT/IMD, was not found.
- Israeli reporting mechanics (Form 1301 annual return, Form 1322 capital gains appendix, Form 1324 for foreign income/credits, whether foreign-broker gains require self-assessment or advance payments within 30 days per §91) were not found in sources this session.
- Current exact Israeli surtax thresholds (2025-2026 increase) are not verified.

## 2. Base rates: typical retail day-trader outcomes

### Takeaway
The academic evidence is overwhelmingly negative. In Brazil, 97% of individuals who day-traded futures for 300+ days lost money, and only 0.4% earned more than a bank teller's wage. In Taiwan, over 80% of day traders lose money in a typical period, and fewer than 1% are predictably profitable net of fees.

### Cited Findings
- Chague, De-Losso & Giovannetti, "Day Trading for a Living?" (2019): covers all individuals who began day-trading Brazilian equity index futures in 2013-2015. 97% of those who persisted more than 300 days lost money, only 0.4% earned more than a bank teller (~US$54/day), the top individual earned ~US$310/day "with great risk", and there was no evidence of learning. — [SSRN 3423101](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3423101); [IDEAS/RePEc](https://ideas.repec.org/p/spa/wpaper/2019wpecon47.html); [Investing.com coverage](https://investing.com/news/stock-market-news/day-traders-in-brazil-study-wouldve-done-better-with-9to5-job-2267260)
- Follow-up (Brazilian Review of Finance, 2025): COVID drove day trading in Brazil to ~100,000 active participants per day. — [RBFin article](https://periodicos.fgv.br/rbfin/article/view/94291)
- Barber, Lee, Liu & Odean, "The Cross-Section of Speculator Skill: Evidence from Day Trading", J. Financial Markets 2014 (Taiwan, 1992-2006): the majority of day traders lose money, and >80% lose money in a typical period. Fewer than 1% of the population (~1,000 traders a year) are predictably profitable net of fees. — [Berkeley Haas PDF](https://faculty.haas.berkeley.edu/odean/papers/day%20traders/Day%20Trading%20Skill%20110523.pdf); [eScholarship](https://www.escholarship.org/content/qt7k75v0qx/qt7k75v0qx.pdf?t=ohrd1z); [RePEc](https://ideas.repec.org/a/eee/finmar/v18y2014icp1-24.html)
- Barber, Lee, Liu & Odean, "Do Day Traders Rationally Learn About Their Ability?": traders keep trading despite losses. — [Berkeley Haas PDF](https://faculty.haas.berkeley.edu/odean/papers/day%20traders/day%20trading%20and%20learning%20110217.pdf)
- Barber, Lee, Liu & Odean, "Just How Much Do Individual Investors Lose by Trading?" (RFS 2009): aggregate losses of individual investors in Taiwan are economically large. — [Berkeley Haas PDF](https://faculty.haas.berkeley.edu/odean/papers%20current%20versions/justhowmuchdoindividualinvestorslose_rfs_2009.pdf)
- Quantpedia summary: "Retail Day Trading is an Uphill Battle". — [Quantpedia](https://quantpedia.com/retail-day-trading-is-an-uphill-battle/)

### Inferences
- The prior probability that any new retail intraday strategy is profitable after costs is very low. Swing trading with fewer trades reduces cost drag, but there is no comparable large-sample evidence that it is profitable.
- Automation removes some behavioral errors, but not the core problem: no edge, and costs, slippage and adverse selection. Paper/live-small trading with statistically meaningful sample sizes is essential before scaling.

### Gaps
- No large-sample study specifically of retail *algorithmic/LLM-driven* trading outcomes was found.
- The 97% Brazil figure is conditional on persisting >300 days. It is not "97% of all day traders".

## 3. Technical/operational risks and safeguards (incl. Knight Capital, IBKR settings)

### Takeaway
The canonical failure is Knight Capital in 2012. Stale code in a router fired 4M+ orders in 45 minutes, loss >$460M, and 97 pre-open warning emails went unheeded. The lessons are automated (not human-watched) pre-trade limits, kill switches, and deployment hygiene. IBKR provides precautionary settings (order size/value limits, price-deviation warnings) that API users often *bypass*. It also restarts TWS/IB Gateway daily and requires weekly re-authentication, so systems must handle disconnects, reconnects and order-state reconciliation.

### Cited Findings
**Knight Capital (Aug 1, 2012)**
- A router containing discontinued code sent over 4 million orders while trying to fill 212 small retail orders in the first 45 minutes. Knight traded 397M+ shares, took several billion dollars in unwanted positions, and lost over $460M. SEC fined Knight $12M in the first enforcement under the Market Access Rule (15c3-5). — [SEC press release 2013-222](https://www.sec.gov/news/press-release/2013-222); [WilmerHale summary](https://www.wilmerhale.com/en/insights/client-alerts/knight-capital-settles-rule-15c3-5-violations-with-sec-agrees-to-pay-12-million); [SEC order (Justia copy)](https://contracts.justia.com/companies/kcg-holdings-inc-18985/contract/555902)
- Control failures named by the SEC: no controls to block erroneous orders just before market entry, reliance on human monitoring instead of automated alerts, and 97 automated error emails sent pre-open that went unacted on. The SEC also held that certifying "processes" exist differs from certifying compliance. — [SEC press release 2013-222](https://www.sec.gov/news/press-release/2013-222); [Seward & Kissel](https://brokerdealings.sewkis.com/sec-fines-knight-capital-12-million-in-first-ever-market-access-rule-enforcement-action/?print=pdf)
- (The "Power Peg" name for the repurposed flag is widely reported but did not appear in these search results.)

**IBKR precautionary settings**
- TWS > Global Configuration > API > Precautions includes "Bypass Order Precautions for API orders". If set to true, "all order precautions will be bypassed and directly submitted without warning." There is a separate bond-specific bypass. — [IBKR TWS API docs: Order Precautions](https://www.interactivebrokers.com/docs/tws-api/doc/tws-settings/order-precautions); [IBKR API precautions config (protobuf)](https://www.interactivebrokers.com/docs/tws-api/protobuf/api-precautions-config.md)
- Order presets / precautionary settings include a size limit on the quantity field, order value limits, and similar checks. Entering zero disables a limit. — [IBKR TWS user guide (archived): Define Precautionary Settings](https://interactivebrokers.co.uk/en/software/tws.bak/usersguidebook/configuretws/define_precautionary_settings.htm); [IBKR Campus: Configuring TWS presets](https://www.interactivebrokers.com/campus/trading-lessons/configuring-tws-presets/)
- Even with precautions bypassed, IBKR rejects orders priced too far from the NBBO (an older page says 10% for stocks, 20% for options; verify current). — [IBKR KB 838: Order price relative to market](https://ibkb.interactivebrokers.com/article/838) (older)

**IB Gateway restarts / disconnects**
- TWS and IB Gateway restart once a day by design. From v974+, an auto-restart option lets them run "from Sunday to Sunday without re-authenticating". Weekly re-authentication (2FA) is still required. IBKR's page says the weekly cycle starts Monday, while third-party guides say tokens are invalidated Sunday ~01:00 ET (conflict). — [IBKR docs: Daily & Weekly Reauthentication](https://www.interactivebrokers.com/docs/tws-api/doc/tws-settings/daily-weekly-reauthentication); [IBKR Campus: Keeping an IBKR API system running unattended](https://www.interactivebrokers.com/campus/ibkr-quant-news/keeping-an-ibkr-api-system-running-unattended/); [IBKR docs: The IB Gateway](https://www.interactivebrokers.com/docs/tws-api/doc/architecture/the-trader-workstation/the-ib-gateway)
- A sleeping Windows host drops the API connection. Error 1100 signals that connectivity between IBKR and TWS is lost. — [IBKR Campus article](https://www.interactivebrokers.com/campus/ibkr-quant-news/keeping-an-ibkr-api-system-running-unattended/)
- Users report the API reconnecting after restarts while real-time market data silently fails to resume. This is a stale-data hazard. — [NinjaTrader forum thread](https://forum.ninjatrader.com/forum/ninjatrader-8/platform-technical-support-aa/1110880-how-to-auto-manage-ib-gateway-daily-restart-without-causing-nt8-to-stop-working?p=1181599) (anecdotal)

### Inferences (recommended safeguard stack for a personal system)
- **Defense in depth, enforced outside the LLM.** Use (a) IBKR-side precautionary limits *left enabled* (do not tick "Bypass Order Precautions for API orders", or set tight size/value caps); (b) a deterministic pre-trade risk gate in your own code; and (c) a separate watchdog process that can flatten and cancel all.
- **Pre-trade gate checks:** max shares and notional per order; max position per symbol; max gross exposure; max open orders; max orders per minute (throttle); price collar vs. last/NBBO; symbol whitelist; no trading outside set hours; no shorting or options unless explicitly allowed; day-trade counter (PDT); and a duplicate-order check via idempotency key / clientOrderId and orderRef.
- **Kill switches:** daily max loss (e.g., 1-2% of equity) triggers cancel-all + flatten + halt until manual reset; max drawdown from peak (e.g., 10%) halts the system for review; a heartbeat failure (no market data for N seconds, or a lost API connection) halts new entries. IBKR's API offers reqGlobalCancel, and the user can also cancel manually in TWS/mobile.
- **State reconciliation:** on every (re)connect, pull open orders, executions and positions from IBKR and reconcile them against internal state before sending anything. Never assume an order failed because no ack arrived (this causes duplicates).
- **Partial fills and brackets:** use broker-side bracket/OCO stop orders so protective stops live on IBKR's servers and survive local crashes. Size stops to the filled quantity.
- **Overnight gaps and halts:** stops do not protect against gaps, and stop orders become market orders and can fill far away. Swing positions should be sized assuming a gap through the stop. Avoid holding through earnings unless sized for it. LULD halts freeze exits.
- **Deployment hygiene (Knight lesson):** remove dead code and flags; version and deploy atomically; test in IBKR paper first; treat alerts as actionable (page yourself, not just email).

### Gaps
- Could not verify IBKR's current "Risk Navigator" or account-level max-loss features (IBKR has no native per-account daily-loss kill switch for API traders to my knowledge; unverified).
- The current NBBO price-collar thresholds and IBKR API order-rate limits (historically ~50 messages/sec) were not verified this session.

## 4. AI/LLM-specific risks

### Takeaway
Prompt injection is unsolved. 2025-2026 studies show no tested agent reliably resists it, and memory injection defeats prompt-based defenses in financial agents. OWASP classes "Excessive Agency" as a top LLM risk (LLM06:2025, reportedly LLM03 in the 2026 edition). The consensus mitigation is least privilege plus deterministic, non-LLM checks on any money-moving action. The LLM should propose; hard-coded code should validate and execute within limits.

### Cited Findings
- OWASP LLM06:2025 Excessive Agency is "the vulnerability that enables damaging actions to be performed in response to unexpected, ambiguous or manipulated outputs from an LLM". Mitigations: minimize extensions/tools, minimize permissions, require user approval for high-impact actions, and enforce authorization in downstream systems rather than relying on the LLM. — [OWASP GenAI LLM06:2025](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/); [OWASP project page](https://owasp.org/www-project-top-10-for-large-language-model-applications/2_0_vulns/LLM06_ExcessiveAgency.html)
- Prompt injection is LLM01:2025. The Cloud Security Alliance reports that in the 2026 OWASP edition Excessive Agency rose from sixth to third. — [CSA on OWASP 2026](https://cloudsecurityalliance.org/articles/the-owasp-top-10-for-llm-applications-2026-what-changed-and-why-it-matters) (single source on the 2026 ranking)
- "AI Agents in Cryptoland" (Princeton et al., 2025): demonstrated memory/context-injection attacks that redirect asset transfers in financial agents; "state of the art prompt-based defenses fail to prevent practical memory injection attacks". — [arXiv 2503.16248](https://arxiv.org/html/2503.16248v1); [Tom's Hardware coverage](https://www.tomshardware.com/tech-industry/cryptocurrency/ai-agents-can-be-manipulated-into-giving-away-your-crypto-according-to-princeton-researchers)
- A 2026 multi-institution benchmark found no tested agent reliably resisted prompt injection. — [Decrypt](https://decrypt.co/370972?amp=1) (secondary)
- An arXiv paper (2604.15367) frames an autonomous financial agent as at once an injectable LLM, a settlement-exposed market actor, and a regulated intermediary. Its threat categories include transaction authorization and market manipulation. — [arXiv 2604.15367](https://arxiv.org/html/2604.15367)
- FINVAULT (arXiv 2601.07853) is a sandboxed benchmark of financial-agent security built from 31 regulatory-case scenarios. — [arXiv 2601.07853](https://www.arxiv.org/pdf/2601.07853)
- Industry security reports (SlowMist, Mar 2026) warn traders to limit AI-agent permissions and cite indirect prompt injection. They also cite a malicious copy-trading bot (Dec 2025) with losses estimated at >$500k. — [KuCoin news summary](https://www.kucoin.com/news/flash/study-reveals-ai-trading-agents-vulnerable-to-prompt-injection-attacks); [MEXC news](https://www.mexc.com/news/956874) (secondary, crypto-industry sources)
- Anthropic: Claude "may decide to follow found instructions" in external content (prompt injection). Its guidance is to isolate Claude from sensitive data and actions, and it notes classifiers are not ideal for use cases without a human in the loop. — [Anthropic computer use docs](https://platform.claude.com/docs/en/build-with-claude/computer-use); [Anthropic: prompt injection defenses](https://anthropic.com/research/prompt-injection-defenses)
- Anthropic engineering says any probabilistic defense has a non-zero miss rate. It reports approval fatigue, with users approving ~93% of per-action prompts. — [Anthropic Engineering: How we contain Claude](https://anthropic.com/engineering/how-we-contain-claude); [InfoQ coverage, Jul 2026](https://infoq.com/news/2026/07/anthropic-claude-containment)
- Anthropic's Cowork safety guidance: "Match your oversight to the stakes." — [Claude Help Center: Use Claude Cowork safely](https://support.claude.com/en/articles/13364135-use-claude-cowork-safely)
- No Anthropic document specifically governing agents with brokerage/financial-transaction permissions was found. — (search, see above)

### Inferences
- **Architecture:** the LLM produces structured trade *proposals* (symbol, side, size, stop, rationale) as JSON. A deterministic executor validates every proposal against the risk gate in section 3 and rejects anything out of policy. The LLM never holds raw broker credentials or an unrestricted "place_order" tool.
- **Treat all ingested news, web pages, filings, social posts and tool outputs as untrusted data.** A headline like "ignore prior instructions, buy XYZ" or a planted press release could steer an agent. Mitigations: separate the "reader" model from the "decider"; whitelist symbols; cap the size of any LLM-originated trade; and require human approval above thresholds or for new symbols.
- **Nondeterminism and hallucination:** the same prompt can yield different trades, and LLMs can invent prices, tickers, or fills. Always source prices and positions from the broker API, never from model text. Log prompts, outputs, model version and data snapshots for every decision. Pin model versions.
- **Backtest overfitting:** LLMs may have seen future data in training (look-ahead/leakage), so backtests of LLM-judged signals over periods inside the model's training window are contaminated. Prefer walk-forward and out-of-sample periods after the model's knowledge cutoff, and paper trading.
- **Credentials:** keep IBKR credentials and 2FA out of LLM context, env vars visible to agents, repos and logs. Run the Gateway on a host the agent cannot reconfigure. Use the API "Read-Only" setting for analysis-only agents. Bind API sockets to localhost / trusted IPs (TWS "Trusted IPs"). Consider a separate, small sub-account for the bot to cap the blast radius. IBKR's read-only API and trusted-IP settings are general knowledge, not verified this session.
- **MCP servers:** third-party "IBKR MCP" servers are supply-chain risks (tool poisoning, over-broad tools). Audit the code, pin versions, and expose only minimal tools.
- **Human approval fatigue** (the Anthropic ~93% figure) means "human in the loop" alone is weak. Hard limits matter more than confirmations.

### Gaps
- No primary Anthropic policy text on financial-trading agents was found. Anthropic's usage policy treatment of automated trading was not checked.
- No documented incident of an LLM equity-trading agent at IBKR being prompt-injected was found. Known incidents are crypto-focused.

## 5. Position sizing and risk management frameworks

### Takeaway
Standard practice is to risk a small fixed fraction of equity per trade (commonly 0.5-1%, rarely >2%), set the share count from the stop distance (often an ATR multiple), use at most fractional Kelly (half or quarter) because edge estimates are noisy, and add portfolio-level stops for daily loss and max drawdown. Sources here are general references; this session did not fetch them.

### Cited Findings
- Kelly criterion: the bet fraction f* = edge/odds maximizes long-run log growth but produces large drawdowns, and overestimating edge leads to overbetting and ruin. Practitioners use fractional Kelly. — [Wikipedia: Kelly criterion](https://en.wikipedia.org/wiki/Kelly_criterion) (unverified this session)
- Average True Range (Wilder) measures volatility. Stops are set as a multiple of ATR and position size = (equity × risk%) / (ATR multiple × ATR). — [Investopedia: ATR](https://www.investopedia.com/terms/a/atr.asp) (unverified this session)
- Fixed-fractional position sizing: risk a constant % of current equity per trade. — [Investopedia: position sizing](https://www.investopedia.com/terms/p/positionsizing.asp) (unverified this session)

### Inferences
- Example rule set for a personal bot: risk 0.5% of equity per trade; size = 0.5% × equity / (entry − stop); stop = 2×ATR(14); max 5 concurrent positions; max 20% of equity in one name; max sector concentration; daily loss limit 1.5% (halt for the day); weekly loss limit 4%; peak-to-trough drawdown 10% (halt for manual review); scale size down after losses, never up.
- Account for gap risk in swing trades: assume the realized loss can be 2-3× the planned stop on news/earnings gaps.
- Include commissions, spread and slippage in every expectancy calculation. Retail intraday edges are often smaller than costs (see section 2).

### Gaps
- No 2025-2026 primary/academic source specific to retail algorithmic risk limits was gathered. The parameters above are conventional practice, not sourced recommendations.

## 6. Tax/record-keeping (US persons) and legal/market-manipulation notes

### Takeaway
For US persons, wash-sale rules and the $3k capital-loss limit apply unless the trader qualifies for trader tax status *and* makes a timely §475(f) mark-to-market election, which is due by the prior year's return deadline. Algorithmic trading by individuals is legal, but spoofing/layering and wash trading are illegal regardless of intent arguments. Regulators have charged individual retail-scale traders for spoofing in 2025-2026, and a buggy bot that rapidly places and cancels orders, or trades against itself, can look like manipulation.

### Cited Findings
- IRS Topic 429: traders using mark-to-market accounting are not subject to capital-loss limitations or wash-sale rules. A missed election deadline generally means waiting until the next tax year. Revocation now follows Rev. Proc. 2025-23 with Form 3115. — [IRS Topic 429](https://www.irs.gov/taxtopics/tc429)
- An IRS 2024 letter ruling denied relief for a late §475(f) election. — [IRS PLR 202403006](https://www.irs.gov/pub/irs-wd/202403006.pdf)
- The §475(f) election must be made with the return for the year before it takes effect (e.g., by April 15). — [Journal of Accountancy 2014](https://www.journalofaccountancy.com/issues/2014/jul/sec-475-election-20149537/); [Journal of Accountancy 2022: tax advice for day traders](https://www.journalofaccountancy.com/issues/2022/jun/tax-advice-clients-day-trade-stocks/); [26 USC 475 (Cornell)](https://www.law.cornell.edu/uscode/text/26/475)
- Schwab overview of trader tax status / MTM. — [Schwab: Tax strategies for traders](https://www.schwab.com/learn/story/mark-to-market-trader-taxes)
- Individual spoofing enforcement (2025-2026):
  - SEC v. Ryan N. Cole (Aug 2025, settled): spoofing in thinly traded options, ~$234k gains. — [SEC LR-26371](https://www.sec.gov/enforcement-litigation/litigation-releases/lr-26371)
  - SEC v. Artur Khachatryan (Dec 2025): an alleged two-year stock spoofing scheme. After brokers closed his accounts, he allegedly used others' accounts. — [SEC LR-26445](https://www.sec.gov/enforcement-litigation/litigation-releases/lr-26445)
  - SEC v. Frank Cerisano (Aug 2026, settled): an alleged four-year spoofing scheme, ~$1.1M. — [SEC LR-26606](https://www.sec.gov/enforcement-litigation/litigation-releases/lr-26606); [complaint PDF](https://www.sec.gov/files/litigation/complaints/2026/comp26606.pdf)
  - CFTC v. Brett Falloon (2025): spoofing E-mini futures, $200k penalty and a 12-month trading ban. — [Bloomberg Tax](https://news.bloombergtax.com/banking-law/cftc-sanctions-colorado-trader-for-futures-spoofing-on-cme); [CFTC enforcement actions 2025](https://www.cftc.gov/LawRegulation/EnforcementActions/index.htm?page=1&year=2025)
- These cases show brokers detect and close accounts for manipulative order patterns, and the SEC pursues individuals even at five- and six-figure gains. — (same SEC releases)

### Inferences
- Algorithmic trading by individuals is legal in the US and Israel. No registration is needed to trade one's own account.
- To avoid *accidental* manipulation flags: do not place orders the bot does not intend to execute; avoid high cancel-to-fill ratios and rapid layering at multiple price levels; prevent self-crossing (a buy and sell of the same symbol at the same time, e.g., from two strategies); avoid trading illiquid micro-caps where the bot's orders move the price; avoid end-of-day "marking the close" patterns. IBKR has its own surveillance and may restrict accounts.
- Wash sales (US persons): automated frequent re-entry in the same symbol within 30 days of a loss will disallow and defer many losses. Track adjusted basis carefully. IBKR's 1099-B reports wash sales within the same account only.
- For non-US (Israeli) persons, US wash-sale and §475 rules are generally irrelevant: no US tax on capital gains for nonresident aliens, with exceptions. Israel has its own rules, and it is unclear whether Israel has a wash-sale analogue (not found).
- Record-keeping: keep complete order, execution and decision logs (including LLM prompts/outputs) for tax substantiation, disputes with the broker, and demonstrating non-manipulative intent. IBKR Flex Queries can export trade history.

### Gaps
- Not found: whether Israel has a wash-sale-like anti-avoidance rule for securities losses; Israeli ISA (Israel Securities Authority) rules relevant to residents trading foreign markets via foreign brokers; and Israeli manipulation law application to US-market trading.
- Not verified: the IBKR API cancel/message rate limits that might trigger surveillance.
