# IBKR API Technical Setup for a Personal Automated Trading Machine (as of Dec 2026)

Research method note: the www.interactivebrokers.com host could not be fetched directly from this research environment (DNS blocked by the sandbox). Facts attributed to IBKR docs come from search-engine extracts of those pages, not full-page reads. Treat the exact numbers as "verify on the live page". GitHub pages were fetched in full.

## 1. What are the current IBKR API options, and the pros and cons of each for an individual?

### Takeaway
For an individual account in late 2026, there are two practical choices. (a) The socket-based TWS API, which runs through a locally running IB Gateway or TWS. It is still the most capable option, but IBKR is moving it to protobuf and raising the minimum versions. (b) The REST/WebSocket Web API (formerly the Client Portal API). Individuals reach it through the local Client Portal Gateway with username and password. OAuth 2.0 is not available to individual accounts. Third-party libraries such as ibind advertise OAuth 1.0a headless access. FIX was not researched (see Gaps).

### Cited Findings
- **Web API consolidation:** IBKR is merging its web-based APIs (the Client Portal Web API, Digital Account Management and Flex Web Service) into a single "IBKR Web API". — [IBKR Web API changelog](https://www.interactivebrokers.com/campus/ibkr-api-page/web-api-changelog/); [Web API docs changelog](https://www.interactivebrokers.com/docs/web-api/changelog)
- **No OAuth 2.0 for individuals:** The OAuth 2.0 registration page says OAuth 2.0 is not available to Individual account structures. For individuals, Web API authentication runs through the Client Portal Gateway, "a small java program used to route local web requests with appropriate authentication", using IBKR username and password. — [OAuth 2.0 registration](https://www.interactivebrokers.com/docs/web-api/authentication/oauth-2/register); [Web API trading intro](https://www.interactivebrokers.com/campus/ibkr-api-page/web-api-trading/)
- **Recent Web API changelog items (2026):**
  - The Client Portal Gateway was updated to block IBKR LITE account and fractional order submissions. This reaches production beginning Oct 30, 2026.
  - Overnight order submission is tagged as deprecated after Dec 6, 2026.
  - A User-Agent header is now required for WebSockets.
  - The /iserver/account/{accountId}/alert endpoint has been reinstated.
  - Source: [Web API changelog 2026-10-29](https://www.interactivebrokers.com/docs/web-api/changelog/2026/10/29.md); [changelog](https://www.interactivebrokers.com/docs/web-api/changelog)
- **Web API pacing:** There is a global limit of 10 requests/second per authenticated username or session. Exceeding it returns HTTP 429, and violator IPs go into a 15-minute penalty box. `/tickle` is capped at 1 request/second and `/iserver/marketdata/snapshot` at 10 requests/second. A third-party mirror cites 50 requests/second globally, with 10 requests/second for CP Gateway users, so the sources conflict. — [Web API pacing limitations](https://www.interactivebrokers.com/docs/web-api/v1/pacing-limitations)
- **Web API session keepalive:** Sessions time out after roughly 6 minutes without requests, unless `/tickle` is called at least every 5 minutes. IBKR recommends calling it about once a minute. If `/auth/status` shows connected:true and authenticated:false, call `/iserver/auth/ssodh/init` to re-initialize the brokerage session. Only one brokerage session per username can be active. — [Web API auth FAQ](https://www.interactivebrokers.com/docs/web-api/authentication/faq); [Web API v1 session endpoints](https://www.interactivebrokers.com/docs/web-api/v1/endpoints/session/introduction)
- **TWS API protobuf:** "Beginning with TWSAPI version 10.35.01, Interactive Brokers has begun to produce the TWS API using Google's Protocol Buffer." — [TWS API protobuf intro](https://www.interactivebrokers.com/docs/tws-api/protobuf/introduction)
- **TWS/Gateway minimum version history:**
  - IBKR raised the minimum supported TWS/IB Gateway version to 10.30 starting March 20, 2025. — [TWS API changelog](https://www.interactivebrokers.com/docs/tws-api/changelog)
  - A Feb 23, 2026 TWS/API release changed behavior only for clients on API 10.44 and higher. — [TWS API changelog](https://www.interactivebrokers.com/docs/tws-api/changelog)
- **Claimed Dec 2026 minimum (unconfirmed by IBKR):** The ib_async README says that from December 2026, API connections require TWS/IB Gateway 10.51 or later. I could not find an IBKR primary source confirming this. — [ib_async README](https://github.com/ib-api-reloaded/ib_async)
- **TWS API account access:** Fully open and funded accounts may use the Web API and TWS API immediately, with no onboarding or approval. The TWS API requires a logged-in TWS or IB Gateway, and it has an order rate limit of 50 orders/second. — [IBKR FAQ: account needed for APIs](https://www.interactivebrokers.com/support/faq/content/need-particular-kind-account-use-629299109); [IBKR third-party FAQ](https://www.interactivebrokers.com/docs/third-party-integrations/general-third-party-frequently-asked-questions)

### Inferences
- For a personal day-trading and swing-trading machine, the TWS API through IB Gateway is still the default choice. It offers the richest order types and streaming data, and the mature Python libraries (ib_async) target it.
- The Web API through the CP Gateway is simpler (HTTP/JSON) but has tighter pacing (10 req/s) and keepalive and re-auth chores.
- Because OAuth 2.0 is closed to individuals, a "truly headless, no gateway" Web API setup depends on OAuth 1.0a through a third-party flow (ibind). Its availability for individual retail accounts is not confirmed.
- Version pinning matters in 2026. Gateway must be at least 10.30 (official) and, per ib_async, at least 10.51 from December 2026. An old Docker tag will stop connecting.

### Gaps
- **FIX:** Not researched; no 2025-2026 source on FIX/CTCI for individuals was found. Historically FIX at IBKR has carried extra fees and minimums and is aimed at institutions. This is unverified background, not a cited finding.
- **OAuth 1.0a for individuals:** I could not confirm whether an individual retail account can self-register for OAuth 1.0a today.
- **The 10.51 minimum:** No IBKR primary source was found for the "10.51 minimum from Dec 2026" claim.

## 2. Which client libraries are current and maintained, and what is the status of ib_insync?

### Takeaway
ib_async (GitHub org ib-api-reloaded) is the maintained successor to ib_insync. Its v3.0 (Dec 2026) is protobuf-only and needs a recent Gateway. ib_insync itself has been effectively frozen since Ewald de Wit died in early 2024. ibind is the leading Python client for the Web API. The official `ibapi` remains the low-level reference client.

### Cited Findings
- **ib_insync history:** Ewald de Wit created it in 2017 (from `tws_async`) and maintained it until his "unexpected passing in early 2024". The community renamed it ib_async under a new GitHub organization, because they lost access to the original repositories and the packaging and docs infrastructure. — [ib_async README](https://github.com/ib-api-reloaded/ib_async)
- **ib_async maintenance:** Maintained by Matt Stancliff and open to more committers. BSD-2 license, about 1.8k stars. — [ib_async README](https://github.com/ib-api-reloaded/ib_async)
- **ib_async v3.0:**
  - Only the main branch (v3.0) is supported. It targets IBKR's protobuf protocol and supports API server versions 226 to 228 (228 = Gateway 10.53).
  - v2.2.0 (branch `legacy-2.x`) is the last 2.x release and supports server versions up to 178. It gets no further changes.
  - The README version table dates 3.0 to 2026-12-02. It shows the same date for 2.2.0, which looks like an error.
  - Requires Python 3.11+ (3.11 to 3.15 and PyPy supported). An older PyPI listing says 3.10+.
  - Install with `pip install ib_async` or `uv add ib_async`; the optional `ib_async[polars]` extra adds polars support. It does not need the official `ibapi` package.
  - The README recommends a Java heap of at least 4096 MB for Gateway to avoid crashes on bulk data, and enabling "Download open orders on connection".
  - Source: [ib_async README](https://github.com/ib-api-reloaded/ib_async); [PyPI ib_async](https://pypi.python.org/pypi/ib_async)
- **ibind:**
  - An unofficial Python client for the Client Portal Web API 1.0, covering REST (`IbkrClient`) and WebSocket (`IbkrWsClient`).
  - Described as "Now fully headless with OAuth 1.0a support". Without OAuth, it runs alongside IBeam (a CP Gateway container).
  - Features: automated question/answer handling, parallel requests, rate limiting, and WebSocket health monitoring with reconnection.
  - Apache-2.0 license, about 453 stars. Not endorsed by IBKR.
  - Source: [Voyz/ibind](https://github.com/Voyz/ibind)
- **Rust `ibapi` crate:** v3.x is protobuf-only and requires TWS/IB Gateway server version 213 or newer. — [docs.rs ibapi 3.0.1](https://docs.rs/crate/ibapi/3.0.1/source/README.md)

### Inferences
- New Python projects should use ib_async 3.x with Gateway 10.51 or later. Old ib_insync code ports with mostly import renames, but ib_insync will not speak the newer protobuf-only server versions.
- If you use the Web API instead, ibind plus IBeam (or OAuth 1.0a if obtainable) is the community path.

### Gaps
- No current status found for other ecosystems: Java/C#/C++ official clients beyond "official ibapi", NautilusTrader's IB adapter, or ib-insync forks. I did not check them in this pass.

## 3. How do you run the gateway headless and 24x7?

### Takeaway
The standard stack has been IB Gateway plus IBC inside the gnzsnz/ib-gateway-docker image. IBC's daily auto-restart avoids re-entering 2FA during the week, with one manual IBKR Mobile 2FA approval about weekly. The big late-2026 change is that IBC was retired on 1 Sep 2026 and archived. gnzsnz is switching to a new controller ("ibcontroller") not before 2027-01-10, with breaking env-var changes. Pin your image tags now.

### Cited Findings
- **IBC retired:**
  - Retired as of 1 Sep 2026; the repository is archived and read-only. Only work in progress and significant bug fixes continue. Support moved to the IBC User Group on groups.io.
  - What it automates: entering credentials, handling TWS dialogs, auto-restart each weekday without re-authentication, scheduled shutdown, remote shutdown commands, and blocking logins from other devices.
  - 2FA works through IBKR Mobile, with retries if you miss the alert. Fully automatic login is not possible if you use a physical card or device.
  - Use the offline (non-self-updating) TWS installer.
  - Source: [IbcAlpha/IBC](https://github.com/IbcAlpha/IBC); [IBC discussion #347 "The future of IBC"](https://github.com/IbcAlpha/IBC/discussions/347)
- **gnzsnz/ib-gateway-docker bundle:**
  - IB Gateway stable 10.50.1j and latest 10.53.1b. Forks list slightly different pins, such as 10.50.1i/1h and 10.52.1d.
  - Also bundles IBC 3.24.2, Xvfb, x11vnc, socat and an optional SSH tunnel.
  - The stable channel is rebuilt weekly for Ubuntu security patches, so the image digest changes. Pin by digest if you need immutability.
  - Source: [gnzsnz/ib-gateway-docker](https://github.com/gnzsnz/ib-gateway-docker)
- **gnzsnz controller migration:** The image is moving from IBC to "ibcontroller". This breaks existing compose and env files and lands on master "not before 2027-01-10". To stay on IBC, pin an exact tag published before the switch (migration guide referenced as #468). — [gnzsnz README](https://github.com/gnzsnz/ib-gateway-docker); [issue #366 "IBC deprecation"](https://github.com/gnzsnz/ib-gateway-docker/issues/366)
- **gnzsnz key env vars:**
  - Credentials: `TWS_USERID`/`TWS_PASSWORD`, with `_FILE` variants for Docker secrets.
  - Mode: `TRADING_MODE` = paper (default), live, or both.
  - 2FA handling: `TWOFA_TIMEOUT_ACTION` (exit or restart), `TWOFA_EXIT_INTERVAL` (default 60 s), `TWOFA_DEVICE`, `RELOGIN_AFTER_TWOFA_TIMEOUT` (default no).
  - Scheduling: `AUTO_RESTART_TIME` (daily restart without 2FA, `hh:mm AM/PM`) and `AUTO_LOGOFF_TIME`.
  - Other: `READ_ONLY_API`, `JAVA_HEAP_SIZE`, `TIME_ZONE`, `EXISTING_SESSION_DETECTED_ACTION` (default primary), `VNC_SERVER_PASSWORD`.
  - Source: [gnzsnz README](https://github.com/gnzsnz/ib-gateway-docker)
- **gnzsnz ports and security:**
  - Gateway internal ports 4001 (live) and 4002 (paper) are localhost-only. socat relays them to 4003 (live) and 4004 (paper). The sample compose maps these to host 127.0.0.1:4001 and 4002.
  - VNC on 5900 is enabled only if a password is set.
  - The IB API protocol is unencrypted and unauthenticated, so do not expose it. Use a Docker network or an SSH tunnel instead.
  - Source: [gnzsnz README](https://github.com/gnzsnz/ib-gateway-docker)
- **Community IBC replacement, ibg-controller:**
  - A Python controller with an in-JVM agent. It handles login, TOTP 2FA and API config, and speaks IBC command names.
  - It reuses gnzsnz env vars and is opt-in via `USE_IBG_CONTROLLER=yes`. Gateway support is verified; TWS is mostly untested.
  - Source: [JustSogoz/ibg-controller](https://github.com/JustSogoz/ibg-controller); [code-hustler-ft3d/ibg-controller](https://github.com/code-hustler-ft3d/ibg-controller)
- **Weekly re-authentication (sources conflict on timing):**
  - IBKR docs describe a weekly authentication cycle that starts every Monday. They also describe running Sunday to Sunday without re-authenticating when auto-restart is enabled, with credentials needed again after the weekend server reset.
  - IBKR recommends the "Auto restart" and "Never lock Trader Workstation" settings for API users.
  - Third-party guides say tokens are invalidated Sunday 01:00 ET, so the first login after that needs full credentials plus 2FA.
  - Source: [IBKR Daily & Weekly Reauthentication](https://www.interactivebrokers.com/docs/tws-api/doc/tws-settings/daily-weekly-reauthentication); [fintegrationfs headless Gateway guide](https://www.fintegrationfs.com/post/headless-ib-gateway-docker)
- **Community experience:** With IBC, a Sunday-evening 2FA prompt is the norm, and 2FA prompts mid-week usually mean Gateway crashed and restarted. A missed 2FA timeout requires a manual login and can stop a live algorithm. — [Elite Trader thread](https://elitetrader.com/et/threads/questions-on-automating-ib.372642); [IBC issue #194](https://github.com/ibcalpha/ibc/issues/194)

### Inferences
Recommended setup for late 2026:
- Run the gnzsnz image pinned to a pre-2027-01-10 tag with Gateway 10.51 or later, since the ib_async 3.x requirement makes 10.50 stable likely too old.
- Set `AUTO_RESTART_TIME` outside market hours, `TWOFA_TIMEOUT_ACTION=restart` and `RELOGIN_AFTER_TWOFA_TIMEOUT=yes`.
- Approve the weekly IBKR Mobile push on Sunday.
- Alert yourself through monitoring if the API port is down.
- Plan a migration to ibcontroller or ibg-controller in Q1 2027.

### Gaps
- The details of gnzsnz's new "ibcontroller" (its author and whether it supports TOTP-based fully unattended 2FA) were not confirmed. Migration guide #468 was not read.
- The exact weekly reset time (Sunday 01:00 ET vs. Monday) is unresolved between sources.

## 4. How do you set up paper trading, and how does it differ from live?

### Takeaway
A paper account comes with the live account, works with both the TWS API and the Web API, and uses the same simulator as IBKR's platforms. Fills are optimistic, top-of-book simulations; some order types are unsupported or simulated. Market data must be shared from the live user and cannot be used by both at once, which is a classic headless gotcha.

### Cited Findings
- **Simulated fills:** Fills are simulated from top of book with no deep-book access. Stops and complex order types are always simulated, so behavior may differ from production. Combo trading is limited. — [IBKR FAQ: paper limitations](https://www.interactivebrokers.com/support/faq/content/limitations-paper-trading-account-35807733); [TWS API paper trading limitations](https://www.interactivebrokers.com/docs/tws-api/doc/notes-limitations/limitations/paper-trading)
- **Unsupported order types:** VWAP, Auction, RFQ and Pegged to Market are unsupported in paper, per an IBKR glossary entry. — [IBKR campus glossary](https://www.interactivebrokers.com/campus/wp-json/wp/v2/glossary-terms/179994)
- **Market data sharing:** Paper has no subscriptions of its own. Live subscriptions can be shared, but data cannot be used by the live and paper users at the same time. If sharing is off, paper gets delayed data. — [IBKR FAQ: market data for paper](https://www.interactivebrokers.com/support/faq/content/market-data-considerations-paper-trading-1136176599)
- **Error 10197:** A paper gateway in the cloud while the live account is logged in elsewhere with sharing on can get no data and return error 10197. — [fintegrationfs paper API guide](https://www.fintegrationfs.com/post/ibkr-paper-trading-api)
- **Fills vs live:** Paper fills are near-instant and do not capture slippage and partial fills well. — [brokerlistings](https://brokerlistings.com/reviews/interactive-brokers/does-interactive-brokers-have-paper-trading)
- **How to request:** — [IBKR Campus: request paper account](https://www.interactivebrokers.com/campus/trading-lessons/request-paper-trading-account/)

### Inferences
- To run paper and live side by side, consider a second live username with its own data subscriptions. Otherwise data sharing conflicts will cause 10197 errors.
- Backtest and paper P&L will overstate live performance for day-trading strategies.

### Gaps
- I did not verify whether a paper account can be opened without funding a live account in 2026 (a free trial exists per the IBKR FAQ, but details were not read).

## 5. What market data do you need, and what are the limits?

### Takeaway
Non-professionals get free non-consolidated Cboe One/IEX streaming. For NBBO streaming, buy the US Securities Snapshot and Futures Value Bundle (about $10/month, waived at $30 in commissions) plus the US Equity and Options Add-On Streaming Bundle (about $4.50/month). All users get 100 market data lines by default, and the TWS API request pacing is lines ÷ 2 per second (50/s).

### Cited Findings
- **Free streaming:** Free real-time streaming for US stocks and ETFs from Cboe One and IEX. It is non-consolidated and has no NBBO. — [IBKR market data pricing](https://investors.interactivebrokers.com/en/pricing/market-data-pricing.php?menu=B)
- **Value Bundle:** The US Securities Snapshot and Futures Value Bundle is USD 10.00/month, waived once commissions reach USD 30.00. — [IBKR market data pricing](https://investors.interactivebrokers.com/en/index.php?f=14193)
- **Snapshot quotes:** USD 0.01 per request for US equities and ETFs, USD 0.03 for others, with a USD 1.00 monthly waiver. — [IBKR market data pricing](https://investors.interactivebrokers.com/en/pricing/market-data-pricing.php?menu=B)
- **Streaming add-ons (older, undated knowledge-base article):**
  - The US Equity and Options Add-On Streaming Bundle (NYSE/AMEX/NASDAQ/OPRA) is USD 4.50/month for non-professionals. It requires the Value Bundle and replaces its snapshots.
  - The Cboe One Add-On is USD 1/month. Individual NYSE/AMEX/NASDAQ streaming is USD 1.50 each.
  - Source: [IBKB: US market data for non-pros](https://ibkb.interactivebrokers.com/fr/node/2840)
- **Market data lines and API pacing:** All users get 100 market data lines by default. Maximum API requests per second = market data lines ÷ 2, so 50/s at the default. A 2025 changelog entry introduced this formula. If the setting is enabled, pacing violations raise error 100. — [TWS API pacing limitations](https://www.interactivebrokers.com/docs/tws-api/doc/pacing-limitations); [TWS API changelog 2025-01-16](https://www.interactivebrokers.com/docs/tws-api/changelog/2025/1/16); [market data limitations](https://www.interactivebrokers.com/docs/tws-api/doc/md/market-data-limitations)
- **Historical data:**
  - Bars of 30 seconds or less have their own pacing section, and BID_ASK requests count double.
  - The older rule of "no more than 60 historical requests per 10 minutes" (error 162) and "identical requests within 15 s" comes from old IB guides quoted in forums. I could not confirm it on current pages, so it is possibly outdated.
  - IBKR advises waiting and retrying after pacing messages, because aggressive retry loops can get the session disconnected.
  - Source: [Historical data limitations](https://www.interactivebrokers.com/docs/tws-api/doc/market-data-historical/historical-data-limitations/introduction); [IBKR Quant: download bars without pacing violations](https://www.interactivebrokers.com/campus/ibkr-quant-news/ibkr-api-historical-data-how-to-download-bars-without-pacing-violations/); [NinjaTrader forum (old)](https://forum.ninjatrader.com/forum/ninjatrader-7/platform-technical-support/30960-ib-ninja-pacing-violation?p=343036)
- **Third-party apps:** They need their own or shared market data subscriptions, and historical pacing still applies. — [IBKR third-party FAQ](https://www.interactivebrokers.com/docs/third-party-integrations/general-third-party-frequently-asked-questions)

### Inferences
- A typical retail US equity setup costs about $10 + $4.50 per month, or about $4.50 once you trade $30+ in commissions. This gives consolidated streaming for up to about 100 simultaneous symbols.
- Scanning more symbols needs booster packs (not verified) or rotating subscriptions.

### Gaps
- No current price was found for NASDAQ TotalView (Level 2) or other depth-of-book feeds, or for the cost of quote booster packs.
- Not verified from a primary source in this pass: real-time bars (5-second), tick-by-tick and market depth concurrency limits, and delayed data via `reqMarketDataType(3)`.

## 6. Which order types does the API support, and what are the rate limits and common error codes?

### Takeaway
The TWS API order rate limit is 50 orders/second, and general request pacing is market data lines ÷ 2 per second. The Web API limit is 10 req/s. The common message codes to handle are 2104 and similar (informational farm status), 100 (pacing), 162 (historical pacing), 201 (order rejected) and 10197 (competing live session, no market data).

### Cited Findings
- **TWS API order rate:** 50 orders per second. — [IBKR FAQ](https://www.interactivebrokers.com/support/faq/content/need-particular-kind-account-use-629299109)
- **201:** "Order rejected – Reason: An attempted order was rejected by the IB servers." See Order Placement Considerations. — [IBKR message codes](https://www.interactivebrokers.com/docs/tws-api/doc/error/codes); [legacy message codes](https://interactivebrokers.github.io/tws-api/message_codes.html)
- **2104:** Market data farm connection is OK. This is informational and expected at connect, not an error. — [IBKR error codes](https://www.interactivebrokers.com/docs/tws-api/doc/error-handling/error-codes)
- **Error callback:** `EWrapper.error()` carries the reqId or orderId, the code and the message, and is used for both real errors and notifications. — [IBKR error handling (legacy)](https://interactivebrokers.github.io/tws-api/error_handling.html)
- **10197:** No market data during a competing live session. — [fintegrationfs](https://www.fintegrationfs.com/post/ibkr-paper-trading-api)

### Inferences
- Client code should whitelist informational codes (2104, 2106, 2158 and similar) so they do not trigger alerts.

### Gaps
- No 2025-2026 primary source was retrieved listing API order types. From prior knowledge, these are all supported in the TWS API: bracket (parent/child with `transmit` flag), OCA groups, trailing stop and trailing stop-limit, Adaptive (`algoStrategy="Adaptive"`), IBALGOs, and conditional orders. **This list is unverified in this research pass.** See https://interactivebrokers.github.io/tws-api/ and the IBKR docs Orders section.
- No current source was found on how Web API order types differ from the TWS API.

## 7. What are the account requirements, and which commissions matter for active trading?

### Takeaway
Use IBKR Pro. Lite lacks TWS, and the Client Portal Gateway now blocks Lite order submission via the Web API (from Oct 30, 2026). US stock commissions on Pro are Tiered USD 0.0005 to 0.0035/share or Fixed USD 0.005/share. Big regulatory change: FINRA replaced the $25k pattern day trader rule with intraday margin standards, effective June 4, 2026.

### Cited Findings
- **Lite and TWS:** The IBKR comparison page footnote says TWS is not available to brokers' clients enrolled in IBKR Lite. A third party says Lite lacks TWS and SmartRouting in general. — [IBKR Compare Lite/Pro](https://www.interactivebrokers.com/en/general/compare-lite-pro.php); [Traders Union](https://tradersunion.com/brokers/fond/view/interactive_brokers/ibkr-pro-vs-ibkr-lite)
- **Lite and the Web API:** The CP Gateway blocks LITE account submissions from Oct 30, 2026. — [Web API changelog](https://www.interactivebrokers.com/docs/web-api/changelog)
- **API access:** Any fully open and funded account can use the APIs without approval. — [IBKR FAQ](https://www.interactivebrokers.com/support/faq/content/need-particular-kind-account-use-629299109)
- **Pro commissions (US stocks):**
  - Tiered: USD 0.0005 to 0.0035 per share, plus exchange and regulatory fees.
  - Fixed: USD 0.005 per share, minimum USD 1.00 per order, maximum 1% of trade value. Another IBKR page lists a USD 0.35 minimum, likely for tiered, so the sources conflict.
  - Source: [IBKR commissions](https://www.interactivebrokers.com/en/index.php?f=49761); [IBKR commissions home](https://investors.interactivebrokers.com/en/pricing/commissions-home.php)
- **FINRA intraday margin rule:**
  - The SEC approved Rule 4210 amendments on April 15, 2026. They eliminate the "pattern day trader" designation and the $25,000 minimum equity requirement, and replace them with an intraday margin framework. Day trades are no longer counted.
  - Effective June 4, 2026, with a phase-in ending October 20, 2027. Regular maintenance margin is unchanged.
  - Source: [FINRA Regulatory Notice 26-10](https://www.finra.org/rules-guidance/notices/26-10); [FINRA investor insight](https://www.finra.org/investors/insights/intraday-margin-requirements); [King & Spalding](https://www.kslaw.com/Insights/Articles/finra-adopts-sweeping-changes-to-margin-requirements-for-day-trading)

### Inferences
- Because of the phase-in to Oct 2027, IBKR's implementation timing may lag the effective date. Check IBKR's own notice for when PDT flags stop applying to your account.
- For a day-trading bot: Pro Tiered + margin account + the market data bundle.

### Gaps
- I did not verify IBKR's current account minimums (historically $0 for cash accounts and $2,000 for margin) or IBKR's specific implementation date of the FINRA intraday margin rule.

## 8. What are the best tutorials, docs and repos for getting started (2024-2026)?

### Takeaway
There is no authoritative end-to-end 2025-2026 tutorial. The best material is the official docs plus the READMEs of ib_async, gnzsnz/ib-gateway-docker and ibind.

### Cited Findings
- **Official TWS API docs (new site):** — [TWS API docs](https://www.interactivebrokers.com/campus/ibkr-api-page/twsapi-doc/); [TWS API changelog](https://www.interactivebrokers.com/docs/tws-api/changelog)
- **Legacy TWS API docs:** Still indexed, but older. — [interactivebrokers.github.io/tws-api](https://interactivebrokers.github.io/tws-api/)
- **Web API docs:** — [Web API v1](https://www.interactivebrokers.com/campus/ibkr-api-page/cpapi-v1/); [Web API docs](https://ibkrcampus.com/campus/ibkr-api-page/webapi-doc/)
- **IBKR Campus/Quant articles:** — [Historical bars without pacing violations](https://www.interactivebrokers.com/campus/ibkr-quant-news/ibkr-api-historical-data-how-to-download-bars-without-pacing-violations/); [How to sign up for a paper account](https://www.interactivebrokers.com/campus/ibkr-quant-news/how-to-sign-up-for-an-interactive-brokers-paper-trading-account/)
- **Key repos:** [ib-api-reloaded/ib_async](https://github.com/ib-api-reloaded/ib_async); [gnzsnz/ib-gateway-docker](https://github.com/gnzsnz/ib-gateway-docker); [Voyz/ibind](https://github.com/Voyz/ibind); [IbcAlpha/IBC (archived)](https://github.com/IbcAlpha/IBC); [ibg-controller](https://github.com/JustSogoz/ibg-controller)
- **Gateway-from-container connectivity discussion:** — [ib_async discussion #177](https://github.com/ib-api-reloaded/ib_async/discussions/177)
- **Third-party guides (2026; quality not independently assessed):** — [fintegrationfs headless Gateway Docker](https://www.fintegrationfs.com/post/headless-ib-gateway-docker); [fintegrationfs paper API](https://www.fintegrationfs.com/post/ibkr-paper-trading-api)

### Inferences
- Start from the ib_async README examples, but switch the port to the Gateway's paper port (4002, or 4004 via socat in gnzsnz).

### Gaps
- No specific high-quality 2025-2026 courses, Medium tutorials or Reddit consensus threads were reviewed (limited search budget).
