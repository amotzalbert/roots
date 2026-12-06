# Claude + Interactive Brokers Integration: Setups, Tools, Patterns (as of Dec 2026)

Research note: web page fetches (interactivebrokers.com, businesswire.com, mylinedchart.com) were blocked in this environment. Findings come from search-result summaries of those pages and from the GitHub search API (`gh search repos`, run 2026-12-06). Treat details shown only in snippets as moderately reliable.

## Which MCP servers for IBKR exist, what do they expose, and how mature are they?

### Takeaway
There is now an **official, IBKR-hosted remote MCP server** (`https://api.ibkr.com/v1/api/mcp-public`, OAuth login). It is listed as a certified connector in Claude's marketplace and has been open to any MCP client, including Claude Code, since July 28, 2026. It reads account and market data and drafts orders that you approve. Optional autonomous trading inside a cash-only "AI Partition" arrived in October 2026. More than 30 community MCP servers wrap TWS/IB Gateway or the Client Portal API. Most are small (single to low double-digit stars). The clear leader is code-rabi/interactive-brokers-mcp (~227 stars).

### Cited Findings
**Official IBKR MCP server**
- Endpoint: `https://api.ibkr.com/v1/api/mcp-public`. You add it through "add MCP server"/"custom connector", sign in on IBKR's page, and authorize a **single account** — [IBKR press release 7/28/26 via Nasdaq](https://www.nasdaq.com/press-release/interactive-brokers-opens-ai-connectivity-any-tool-built-mcp-standard-2026-07-28); [IBKR media release](https://www.interactivebrokers.com/en/general/about/mediaRelations/7-28-26.php)
- One third-party directory gives a different URL (`/v1/api/mcp`). The `mcp-public` URL in the press release should be treated as canonical — [mcpservers.org](https://mcpservers.org/remote-mcp-servers/ibkr)
- Claude Code example: `claude mcp add --transport http interactive-brokers https://api.ibkr.com/v1/api/mcp-public`. In Claude Desktop/claude.ai it goes under Settings → Connectors — [mcpservers.org](https://mcpservers.org/remote-mcp-servers/ibkr)
- Claude marketplace listing: "Interactive Brokers (IBKR)". Claude never submits orders directly to the market. Drafted orders go to the account for approval — [claude.com connector page](https://claude.com/connectors/interactive-brokers); [marketplace](https://claude.com/marketplace/connectors/interactive-brokers)
- Capabilities: positions, balances, open orders, trade history, margin info, market data (subject to your entitlements), order status, and drafting trade instructions. No API keys are needed and the AI platform never sees your credentials — [IBKR Campus: How to connect Claude/ChatGPT](https://www.interactivebrokers.com/campus/traders-insight/ibkr-toolbox/how-to-connect-claude-ai-and-chatgpt-to-your-ibkr-account/); [IBKR AI integrations page](https://www.interactivebrokers.com/en/trading/ai-integrations.php)
- No formal list of tool names was found. IBKR's pages describe only categories of capability. One AI platform connects to one IBKR account. IBKR replied to a reader comment that multi-account support is "planned" — [IBKR Campus guide](https://www.interactivebrokers.com/campus/traders-insight/ibkr-toolbox/how-to-connect-claude-ai-and-chatgpt-to-your-ibkr-account/)
- The connector covers account and market data but **no charts** — [mylinedchart.com](https://mylinedchart.com/resources/articles/ibkr-claude-chatgpt-certified-connector-what-it-sees-and-the-chart-context-gap)
- Order instructions in the current phase are limited to **Limit and Market** orders on equities, ETFs, futures, options and futures options — [IBKR FAQ](https://www.interactivebrokers.com/lib/cstools/faq/content/1437187133). At the June launch it was equities/ETFs only, with more asset classes promised soon after — [fintech.global 6/2/26](https://fintech.global/2026/06/02/interactive-brokers-links-claude-to-live-trading-and-portfolio-management/)
- Drafts appear under an "AI Instructions" tab (Orders & Trades, or Portfolio > AI Instructions in IBKR Desktop), with Review & Submit or Reject buttons. ORATS recommends setting Claude's "Write/delete tools" permission to "Needs approval" — [ORATS/IBKR Campus setup guide](https://orats.com/blog/set-up-interactive-brokers-and-orats-in-claude); [QuantVPS](https://www.quantvps.com/blog/agentic-trading-brokers)
- IBKR warns that Instructions are created from information provided by the AI service and "may not be accurate" — [IBKR portal AI integrations](https://portal.interactivebrokers.com/en/trading/ai-integrations.php)

**Community servers** (stars and last push are from GitHub search on 2026-12-06)
| Repo | Stars | Last push | Notes |
|---|---|---|---|
| [code-rabi/interactive-brokers-mcp](https://glama.ai/mcp/servers/@code-rabi/interactive-brokers-mcp) | 227 | 2026-07-21 | TS/npm, MIT, unofficial. Tools include get_account_info, get_positions, get_market_data, plus order placement and monitoring. `IB_PAPER_TRADING=true` flag, read-only mode, headless login (2FA may still trigger). Earlier self-described as "Alpha" — [Glama](https://glama.ai/mcp/servers/@code-rabi/interactive-brokers-mcp); [mcpservers.org](https://mcpservers.org/servers/ibkr-mcp-server); [playbooks](https://playbooks.com/mcp/code-rabi/interactive-brokers-mcp) |
| seriallazer/ibkr-mcp-server | 65 | 2026-03-19 | "MCP Server for IBKR Client" (GitHub search) |
| [ArjunDivecha/ibkr-mcp-server](https://github.com/ArjunDivecha/ibkr-mcp-server) | 36 | 2025-07-23 | Claude Desktop/Code, multi-account, short selling, market data. **Archived Apr 11, 2026** |
| xiao81/IBKR-MCP-Server | 23 | 2025-06-13 | TWS API |
| happy-shine/ibkr_mcp | 18 | 2026-04-15 | "Let AI trade with IBKR" |
| patrickpxp/ibkr-mcp-server | 9 | 2026-05-08 | TWS API, ships a Claude skill |
| YoungMoneyInvestments/ibkr-mcp | 8 | 2026-08-16 | |
| GaoChX/ibkr-mcp-server | 8 | 2025-12-25 | FastMCP 2.0, StreamableHTTP; account, trading, market data |
| axiom-iq-labs-mark-franco/ibkr-mcp-server | 7 | 2025-10-22 | 0DTE SPX options focus |
| omdv/ibkr-mcp-server | 6 | 2026-03-24 | TWS API |
| kelvingao/ibkr-mcp | 5 | 2026-01-05 | Portfolio, options analysis, risk monitoring |
| [henrysouchien/ibkr-mcp](https://github.com/henrysouchien/ibkr-mcp) | 4 | 2026-09-16 | pip install, IB Gateway, 7 tools for market data and account access |
| jeffbai996/ibkr-mcp | 4 | 2026-11-01 | **41 read-only tools** for margin, risk, markets |
| jinyiabc/ibkr-mcp | 4 | 2026-01-19 | Includes order placement ("use with caution") — [search summary](https://www.mcpgee.com/servers/interactive-brokers) |
| SignalSenseUK/ibkr-mcp | 1 | 2026-08-05 | Read-only: account, positions, market data, option chains, Greeks, order status, alerts |
| jgalea/ibkr-mcp | 0 | 2026-07-07 | **Read-only by default**: positions, PnL, market data, full trade history |
| kpeesapaty/ibkr-assistant | 0 | 2026-04-28 | Read-only. Gateway/TWS plus **Flex Web Service** for historical activity |
| pekka-ahosola/ibkr-mcp | 0 | 2026-11-19 | Supports TWS, Gateway and Client Portal Web API |
| jluzny/ibkr-mcp-rs | 0 | 2026-11-10 | Rust |
| [danielkristofik/mcp_claude_ibkr](https://glama.ai/mcp/servers/danielkristofik/mcp_claude_ibkr) | n/a | n/a | ib_insync-based. Shows order details and waits for explicit approval in chat |

**Underlying libraries**
- [ib-api-reloaded/ib_async](https://github.com/ib-api-reloaded/ib_async): ~1,819 stars, pushed 2026-12-05. This is the maintained successor of ib_insync. It connects to TWS/Gateway (e.g., 127.0.0.1:7497 for paper) and needs "Enable ActiveX and Socket Clients" turned on — [README](https://raw.githubusercontent.com/ib-api-reloaded/ib_async/main/README.md)
- wboayue/rust-ibapi: ~412 stars, pushed 2026-12-06. It ships a CLAUDE.md in-crate — [docs.rs](https://docs.rs/crate/ibapi/2.3.0/source/CLAUDE.md)

### Inferences
- For a personal machine, the official server is the lowest-friction choice for interactive analysis and drafting orders. It has no local gateway, no keys and OAuth login. It does not suit a programmatic bot: drafts need clicks unless you use the AI Partition, which is cash-only, has no shorting and holds only one account.
- Community servers built on TWS/Gateway give the richest toolsets (options chains, Greeks, bracket orders), but they are mostly single-maintainer projects. Either fork and pin one, or write a thin MCP server of your own over ib_async with only the tools you need.
- Several 2026 servers default to read-only, which reflects the community's view on safety.

### Gaps
- No exact tool names or schema for the official IBKR MCP server were found. The pages were not fetchable.
- No rate limits or market-data latency figures for the official server were found.
- Stars and push dates are only a rough maturity signal. Open issues and test coverage were not checked.

## Has IBKR or Anthropic announced an official integration?

### Takeaway
Yes. IBKR launched a Claude-linked agentic trading integration on **June 1, 2026**, opened it to any MCP client on **July 28, 2026**, and added **Autonomous Trading** (AI places orders in a funded partition without per-order approval) on **October 21, 2026**. Anthropic's own financial-services push (2025 Claude for Financial Services; Sept 2026 Claude for Financial Advisors) centers on institutional and advisor connectors such as Schwab Advisor Services. Its announcements do not name IBKR specifically.

### Cited Findings
- **June 1, 2026**: IBKR announced direct integration with Claude through Claude's certified connector marketplace. Users research, review performance and draft trades, and the client approves every trade. Existing login, no extra cost, 170+ markets, same APIs IBKR users already build on — [Business Wire 6/1/26](https://www.businesswire.com/news/home/20260601336232/en/Interactive-Brokers-Integrates-AI-into-Client-Portfolios-Informed-by-Agentic-Technology-Controlled-by-the-Client); [fintech.global](https://fintech.global/2026/06/02/interactive-brokers-links-claude-to-live-trading-and-portfolio-management/); [Finance Magnates/TradingView](https://www.tradingview.com/news/financemagnates:d0bbb62e7094b:0-interactive-brokers-opens-accounts-to-claude-letting-ai-draft-trades-for-client-sign-off/); [Yahoo](https://sg.finance.yahoo.com/news/interactive-brokers-offers-claude-ai-144653714.html)
- **July 28, 2026**: "Interactive Brokers Opens AI Connectivity to Any Tool Built on the MCP Standard." Previously it ran only via certified marketplaces (ChatGPT, Claude, Grok). Now Claude Code, Cursor, Perplexity, Windsurf and others are supported. AI screeners rank matches from more than 70,000 global stocks — [IBKR release](https://www.interactivebrokers.com/en/general/about/mediaRelations/7-28-26.php); [Yahoo](https://ca.finance.yahoo.com/news/interactive-brokers-opens-ai-connectivity-140000830.html); [City AM](https://www.cityam.com/interactive-brokers-opens-ai-connectivity-to-any-tool-built-on-the-mcp-standard/)
- **October 21, 2026**: "Interactive Brokers Introduces Autonomous Trading"
  - The AI Partition is a dedicated partition under a parent General Investment Account, funded with cash from the parent. It is cash-only, so no margin and no shorting.
  - You must first use Review & Approve mode to qualify. The feature is open in the US, UK, Europe, Singapore and Australia.
  - A "kill switch" in Client Portal disconnects the AI. Standard commissions apply.
  - Sources: [Morningstar/Business Wire](https://www.morningstar.com/news/business-wire/20261021902894/interactive-brokers-introduces-autonomous-trading); [Yahoo](https://finance.yahoo.com/markets/options/articles/interactive-brokers-introduces-autonomous-trading-140000378.html); [The TRADE](https://www.thetradenews.com/interactive-brokers-rolls-out-autonomous-ai-trading/); [IBKR FAQ](https://www.interactivebrokers.com/lib/cstools/faq/content/1437187133); [IBKR Campus: AI Order Placement Is Here](https://www.interactivebrokers.com/campus/traders-insight/ibkr-toolbox/traders-toolbox-ai-order-placement-is-here/)
- QuantVPS says autonomous mode is available to "eligible individual non-margin accounts" — [QuantVPS](https://www.quantvps.com/blog/agentic-trading-brokers)
- IBKR has an "AI Hub" page — [IBKR AI Hub](https://www.interactivebrokers.com/en/trading/ai-hub.php)
- Anthropic: Claude for Financial Services (July 2025) added market-data connectors (S&P Capital IQ, Daloopa, Morningstar, PitchBook) — [Anthropic](https://www.anthropic.com/news/claude-for-financial-services); [Advancing Claude for FS](https://anthropic.com/news/advancing-claude-for-financial-services)
- Anthropic: Claude for Financial Advisors (Sept 14, 2026) is a Cowork plugin with connectors to BlackRock, Schwab, Addepar, Envestnet, iCapital, Orion and others. It requires an Enterprise license — [Claude blog](https://claude.com/blog/claude-for-financial-advisors)

### Inferences
- The IBKR–Claude relationship works like a marketplace listing, not a co-announced Anthropic partnership. The announcements came from IBKR.
- Autonomous mode uses a cash-only partition with no shorts or margin. That rules it out as the execution path for short-side day trading. It fits long-only swing ideas with a capped budget.

### Gaps
- No funding caps or partition size limits for the AI Partition were found.
- No Anthropic-side press release naming IBKR was found.

## Tutorials, videos and write-ups: what people built and learned

### Takeaway
Most practical builds use **Claude Code to write Python bots over ib_async/ib_insync against TWS/Gateway on a paper sub-account**. The model is not in the runtime loop. A second group uses the official connector in Claude Desktop for research and option-workflow analysis. Recurring lessons: connection and gateway problems take up most of the effort, CLAUDE.md/spec quality drives code quality, and you should start on paper.

### Cited Findings
- **HumbledTrader**: Claude Code + Python + IBKR.
  - What it builds: a TWS connection, a bot that reads strategy rules from JSON, and an S&P 500 gapper scanner that runs every 30 minutes. It scans premarket, places trades via the API, manages risk, sends Telegram alerts and runs on a schedule.
  - Advice: use a separate paper-trading sub-account.
  - Source: [humbledtrader.com](https://www.humbledtrader.com/blog/ai-trading-bot-claude-ibkr/)
- HumbledTrader also published a premarket analyst using Claude + Codex. Screens: gap >3%, price >$3, market cap >$1B, premarket RVOL >1.5 — [humbledtrader.com](https://www.humbledtrader.com/blog/claude-codex-ai-premarket-analyst/). A separate guide covers connecting Claude to TradingView via MCP — [humbledtrader.com](https://www.humbledtrader.com/blog/connect-claude-to-tradingview-mcp/)
- **mikelhsia (Mar 29, 2026)**: first experience using Claude Code on IB connection timeouts, with heavy log-driven debugging done side by side with Claude. A Medium follow-up covers sub-accounts and IB Gateway client-ID collisions — [blog](https://mikelhsia.github.io/2026/03/29/2026-03-29-claude-w-ibkr/); [Medium](https://medium.com/@mikelhsia/how-2-escape-interactive-brokers-connection-trap-with-the-help-of-ai-905fc773ec10)
- **Vibe Trading Lab**: Claude Code writes an EMA-crossover stock bot for TWS on ib_insync (now superseded by ib_async). Includes paper setup and prompts — [vibetradinglab](https://vibetradinglab.pages.dev/ai-bots/claude-code-interactive-brokers-bot/)
- **Mika Reyes**: "How to Setup Trades with Interactive Brokers & Claude" — [mikareyes.com](https://mikareyes.com/ai/how-to-setup-trades-with-interactive-brokers-and-claude)
- **IBKR Campus/ORATS**: setting up IBKR + ORATS (options data) connectors together in Claude, plus "An AI Options Research Workflow with the IBKR AI Integration" — [IBKR Campus](https://www.interactivebrokers.com/campus/ibkr-quant-news/how-to-set-up-interactive-brokers-and-orats-in-claude/); [options workflow](https://www.interactivebrokers.com/campus/ibkr-quant-news/an-ai-options-research-workflow-with-the-ibkr-ai-integration/); IBKR "Talk to your portfolio" — [Campus](https://www.interactivebrokers.com/campus/traders-insight/ibkr-toolbox/talk-to-your-portfolio/)
- **IBKR Campus/Deltaray (Oct 2025)**: "Reproducible Quantitative Research — Beyond Pure MCP Workflows."
  - Recommends treating AI as a **code generator, not an autonomous agent**: generate code you review, version-control and run in pinned environments, and log every run.
  - Includes a "danger zone" section on open-source agentic-trading MCPs.
  - Source: [IBKR Campus](https://www.interactivebrokers.com/campus/ibkr-quant-news/reproducible-quantitative-research-beyond-pure-mcp-workflows/)
- Reader comments on IBKR Campus call AI-simplified trading "Extremely dangerous" — [IBKR Campus](https://www.interactivebrokers.com/campus/traders-insight/ibkr-toolbox/talk-to-your-portfolio/)
- **DEV.to (jidong)**: crypto bot built over 14 Claude Code sessions and 961 tool calls. Key lesson: CLAUDE.md quality determines code quality — [dev.to](https://dev.to/ji_ai/building-an-ai-trading-bot-with-claude-code-14-sessions-961-tool-calls-4o0n). Related: a 4,000-line production bot built with Claude Code — [dev.to](https://dev.to/chudi_nnorukam/i-built-a-4000-line-production-trading-bot-with-claude-code-1l5p); a crypto bot after 94 sessions — [dev.to](https://dev.to/cart0ne/i-used-claude-code-to-build-a-crypto-trading-bot-94-sessions-later-heres-what-works-1i2j)
- **Video (Apr 17, 2026)**: "I Turned Claude Opus 4.7 Into a 24/7 Trading Agent Using Routines" (Alpaca-based) — [summary](https://opcldatabase.pages.dev/news/videos/2026-04-17-claude-opus-47-trading-agent-routines/); [summyt](https://summyt.app/summaries/ai/i-turned-claude-opus-47-into-a-247-trader-6MC1XqZSltw)
- Other examples: "AI in Trading" Substack on how Claude Code works for trading — [Substack](https://aiintrading.substack.com/p/how-claude-code-actually-works-for); peterc.org trading bot notes — [peterc.org](https://peterc.org/misc/tradingbot.html)

### Inferences
- The most common successful pattern is a "Claude Code as developer" setup: deterministic Python bot on ib_async, with Claude used offline to write, debug and review. IBKR's own quant content backs this pattern.

### Gaps
- No Reddit (r/algotrading, r/interactivebrokers, r/ClaudeAI) or Hacker News threads were surfaced by the searches. Community sentiment there is unverified.
- No reports of live P&L outcomes from Claude+IBKR setups were found.

## Architecture patterns

### Takeaway
The consensus pattern is: **LLM proposes, deterministic code disposes.** Claude does research, summarization and signal/idea generation, and produces structured order proposals. A hard-coded risk engine (sizing, max loss, exposure, kill switch that reads broker state itself) gates every order. Human approval sits on top, through IBKR's AI Instructions tab or a custom Telegram/CLI approval queue. Use Claude Code to build and maintain the system. Use Claude at runtime only for low-frequency judgment steps.

### Cited Findings
- AllPath (arXiv, 2026) is a deployed personal LLM trading agent. A deterministic rules engine routes all proposals through one approval queue. Each rule has an authorization tier: notify / confirm (queue for human) / auto (within risk caps) / hard (mechanical, no agent discretion) — [arXiv 2610.26662](https://arxiv.org/pdf/2610.26662)
- The deterministic pre-trade lane stays authoritative. LLM output is an extra signal (risk score or classification), never the sole authority to pass an order — [Gravitee corpus](https://gravitee.io/corpus/gen-1134/electronic-trading/pre-trade-risk-controls-and-llm-governed-order-validation-in-electronic-trading.html)
- Keep action separate from conversation. The LLM chats and proposes, and state changes go through a hardened action layer with typed tools and policy authorization — [dev.to coreprose](https://dev.to/olivier-coreprose/ai-financial-agents-hallucinating-with-real-money-how-to-build-brokerage-grade-guardrails-af5); "Guardian pattern" after an $8k overnight loss to a hallucinating agent — [dev.to guardlabs](https://dev.to/guardlabs_team/i-lost-8000-overnight-to-a-hallucinating-trading-agent-heres-the-guardian-pattern-that-stops-it-11ok)
- The kill switch should be unreachable by the agent. The risk layer reads account state itself rather than trusting the agent's reports — [MQL5 forum](https://www.mql5.com/en/forum/516510)
- Monotone constraints: the model may only shrink positions, tighten stops or exit earlier, and the broker never receives raw model output — [lablab deepsees](https://lablab.ai/ai-hackathons/alpaca-ai-trading-agents-hackathon/deepsees/deepsees-options-agent)
- A safeguards study of open-source LLM options agents found some run on fixed intervals with no human approval and unchecked inputs — [arXiv 2610.24289](https://arxiv.org/pdf/2610.24289)
- IBKR's own design follows the same pattern. The AI writes "instructions", not orders. Autonomy is limited to a capped cash partition with a kill switch — [IBKR FAQ](https://www.interactivebrokers.com/lib/cstools/faq/content/1437187133)

### Inferences
Suggested layering for a day/swing machine:
1. **Data/execution layer**: IB Gateway (with IBC or similar for auto-restart) + ib_async service.
2. **Deterministic strategy and risk engine**: position sizing, max daily loss, per-symbol caps, bracket/OCO stops placed broker-side.
3. **Claude analyst**: premarket scan narrative, news/earnings digest, swing thesis, post-trade journal review. It returns structured JSON proposals.
4. **Approval**: Telegram or CLI confirm for entries, with exits automated by the deterministic engine.
5. **Claude Code**: maintains the codebase, backtests, and reviews logs offline.

The official IBKR connector can serve as a parallel read-only "portfolio analyst" in Claude Desktop.

### Gaps
- No Claude Agent SDK–specific trading reference architecture was found.

## Practical tips: models, cost/latency, caching, structured output, scheduling, logging, credentials

### Takeaway
LLM latency (seconds per call) rules out scalping and HFT. Claude belongs in premarket, intraday-checkpoint and EOD loops, while tick-level logic stays in deterministic code. Cloud Claude Code routines can schedule research. A cloud routine cannot reach a local TWS/Gateway, so execution should run on your own always-on host or go through the official remote MCP server.

### Cited Findings
- Claude Code routines (now called "scheduled tasks") are saved configurations (prompt + repos + connectors). They run on a schedule, via API, or on GitHub events, on Anthropic's cloud, so the laptop can be closed — [Claude Code docs: routines](https://code.claude.com/docs/en/routines); [web scheduled tasks](https://code.claude.com/docs/en/web-scheduled-tasks); [announcement](https://claude.com/resources/articles/introducing-routines-in-claude-code); [Better Stack guide](https://betterstack.com/community/guides/ai/claude-code-routines.md)
- Example routine schedule (Alpaca): pre-market research, market-open execution, midday scan, end-of-day summary, Friday weekly review — [summary](https://ccm-design-engineer.netlify.app/summaries/build-24-7-trading-agent-with-claude-routines-summary); a stateless memory architecture (state kept in repo files between runs) — [summary](https://ccm-design-engineer.netlify.app/summaries/build-24-7-claude-trading-bot-with-routines-summary)
- HumbledTrader's IBKR bot connects to TWS on 127.0.0.1, which implies a local host — [humbledtrader](https://www.humbledtrader.com/blog/ai-trading-bot-claude-ibkr/)
- Credentials: the official IBKR connector uses OAuth, and the AI platform never sees keys or passwords. You disconnect it via Manage Third-Party Consents or the kill switch — [IBKR AI integrations](https://www.interactivebrokers.com/en/trading/ai-integrations.php); [IBKR FAQ](https://www.interactivebrokers.com/lib/cstools/faq/content/1437187133)
- Claude-side tool permissions: set write tools to "Needs approval" — [ORATS](https://orats.com/blog/set-up-interactive-brokers-and-orats-in-claude)
- code-rabi's IBKR MCP headless mode needs the password in an env var, and 2FA may still trigger — [mcpservers.org](https://mcpservers.org/servers/ibkr-mcp-server)
- Alpaca MCP warns against exposing the server to the public internet: it has no built-in remote auth — [Alpaca docs](https://docs.alpaca.markets/docs/alpaca-mcp-server)
- Reproducibility: pin environments and data, version-control generated code, log every run — [IBKR Campus/Deltaray](https://www.interactivebrokers.com/campus/ibkr-quant-news/reproducible-quantitative-research-beyond-pure-mcp-workflows/)

### Inferences
- **Model split** (inference, not sourced; check current Anthropic model and pricing docs):
  - Top-tier Opus model: weekly or swing thesis work and Claude Code development.
  - Sonnet-class model: premarket scans and news synthesis.
  - Haiku-class model: high-volume classification such as headline tagging.
- Prompt caching of a large static system prompt (strategy rules, watchlist context) cuts repeated-run cost.
- Use tool use or structured JSON output for order proposals, so the risk engine parses typed fields rather than prose.
- **Credentials and sandboxing**:
  - Run Gateway on a dedicated box or VM.
  - Give the LLM-facing MCP server read-only tools.
  - Route order tools only through your risk service.
  - Use a paper account and a separate live sub-account with small capital.

### Gaps
- No sourced latency benchmarks for Claude calls or for the official IBKR MCP were found.
- No sourced cost figures were found. Model pricing was intentionally not quoted from memory.
- It is unverified whether Claude Code cloud routines can attach the official IBKR remote connector. Since it is a standard remote MCP with OAuth, this seems plausible but is unconfirmed.

## Comparable setups with other brokers (Alpaca etc.)

### Takeaway
Alpaca's official MCP server is the most mature broker MCP: ~1,160 stars, active as of Nov 2026, v2 auto-generated from OpenAPI, paper-trading by default. Most "Claude trading agent with routines" tutorials use Alpaca, and their patterns carry over to IBKR. Schwab is reachable only via Anthropic's advisor-grade connector.

### Cited Findings
- [alpacahq/alpaca-mcp-server](https://github.com/alpacahq/alpaca-mcp-server): ~1,160 stars, pushed 2026-11-24 (GitHub search) — [repo](https://github.com/alpacahq/alpaca-mcp-server)
- V2 is a full rewrite on FastMCP `from_openapi()`, so new API endpoints appear automatically. It covers 61–65 tools (sources differ: the launch post says 43→61, current docs say 65). `ALPACA_TOOLSETS` filters tools. `ALPACA_PAPER_TRADE=true` is the default. Install via `claude mcp add alpaca --scope user --transport stdio uvx alpaca-mcp-server` — [Alpaca V2 blog](https://alpaca.markets/blog/alpaca-launches-mcp-server-v2/); [docs](https://docs.alpaca.markets/docs/alpaca-mcp-server); [Crowdfund Insider Apr 2026](https://www.crowdfundinsider.com/2026/04/273501-alpaca-ai-mcp-server-now-enables-improved-connectivity-between-ai-tools-and-trading-infrastructure/)
- Alpaca tutorials: Claude + Alpaca + Google Sheets (June 2026) — [Alpaca learn](https://alpaca.markets/learn/mcp-trading-with-claude-alpaca-google-sheets); Claude Code Alpaca trading agent — [MindStudio](https://www.mindstudio.ai/blog/build-ai-trading-agent-claude-code-alpaca)
- Broker landscape for agentic trading in 2026 — [QuantVPS](https://www.quantvps.com/blog/agentic-trading-brokers)
- Schwab Advisor Services connector (advisors only, Enterprise) — [Claude for Financial Advisors](https://claude.com/blog/claude-for-financial-advisors)

### Inferences
- Alpaca's toolset-filtering and paper-by-default design is a good template for a custom IBKR MCP: expose read tools by default, gate trading tools behind an env flag, and never expose the server publicly without auth.
- Day-trade prototyping can start on Alpaca paper or IBKR paper. IBKR is better for global markets, options and futures.

### Gaps
- Did not research the Tradier, Schwab retail (non-advisor), tastytrade or Robinhood MCPs in depth.
