# Hawky platform history

This document is a user-facing summary of documented Hawky platform release checkpoints and bug-fix work. It describes repair areas without exposing internal implementation details, runtime measurements, credentials, or service/provider names.

Entries are ordered newest first. Hawky platform versions and Android app versions are separate release tracks. Android app v1.0.0 was introduced alongside Hawky platform v2.6.0; Android version numbers are not platform version numbers. This history does not imply that every feature is enabled for every account or distribution channel.

## Hawky platform v2.9.0 — early December 2026

Set everything from the Terminal, save your best setups, and see every armed exit right on the chart. Plus new safety filters, a sharper Hawky Check, and Recent Wins on the public site.

### New: Trading Setup in the Terminal
- A **Trading Setup** button in the Live Scanning header (**Setup** on phones) opens your full setup in one large panel: Entry Filters, Execution and Protection.
- Change anything while you watch the market. The Trading Setup card in Local and the Terminal panel update each other instantly.
- Full screen width on desktop. On phones: Close at the top and at the end, or swipe it away.
- The same plan rules as before: you get exactly the settings your plan includes, wherever you open them.

### New: Saved Strategies
- **Save** up to 5 named setups for Entry Filters and Execution, and **Restore** any of them in one tap.
- Available on Pro plans.

### New: Weak start exit
- Cuts a trade that starts badly: if a position is still at −5% or lower after the seconds you set, and TP1 has not been hit yet, Hawky sells it in full.
- On by default at 30 seconds for every account. Change it, or set 0 to turn it off, in Trading Setup → Stop Loss.
- Presets and Hawky Adaptive never change it; it stays your setting.

### Exits you can see
- Every armed exit is drawn on your position charts: take-profit levels, stop loss, floor and break-even.
- Drag **Floor** and **Break-even** straight on the chart, lot by lot.
- When an exit fires, it gets a colored **HIT** dot on the live chart and in the Recorded Chart.

### Safety filters
- **Transfer tax:** tokens that charge more than 3% on every transfer are skipped, and hidden transfer traps are checked before every buy.
- **Dev wallet** and **Largest holder** share of supply are checked for every account.
- New **Snipers** slider in your setup.
- **Top 10 holders** always stays yours: Hawky never changes it, even when it runs your Entry Filters.
- **Same-CA cooldown** slider: how long Hawky waits before buying the same token again.

### Hawky Adaptive
- A change is kept only when your own trades prove it works; otherwise Hawky rolls it back.
- Hawky also watches the tokens it turned down, so it does not loosen a filter that would have let losers in.
- You get a notification when a change is kept.

### Hawky Check
- Shows the full net result in SOL, not only the percent.
- Names the best entry on the token, and when it happened.
- Tells Hawky's view at the time of your check.

### Charts and Live Scanning
- Smoother candles with no gaps, on live charts and in the Recorded Chart.
- Take-profit zones filled in color; **Volatility 5m** shown in the Recorded Chart.
- Quick **VIEW** link next to tokens in Recent closed, Best PnL and Sells; choose which site VIEW opens.
- Live Scanning shows tokens stopped before analysis, with the reason.
- Turn the projection **Cone** on or off.

### Public site
- **Recent Wins:** open it from the Hawky Pulse header to see recent closed wins with their charts, red below the entry price and green above.

Results in Paper Mode are simulations on real market data. Trading involves risk. Not financial advice.

## Hawky platform v2.8.1 and Android app v1.2.3 — late November 2026

Autonomous adaptation arrives across Local, Website, and Android, alongside a major mobile polish pass and Android 15/16 status-bar fixes.

### New: Hawky Adaptive Engine
Let Hawky continuously calibrate your Entry Filters and Execution protection to live market conditions, while keeping your capital limits and security rules strictly under your control.
- Independent **Hawky** switches for Entry Filters and Execution & Protection in Quick Settings, plus an explicit **CUSTOM** mode when you want full manual control.
- Automatic market-posture detection (**Defensive**, **Balanced**, **Momentum**, **Calibrating**) with Automatic Break-Even protection, dynamic trailing adjustments, and automatic take-profit consolidation.
- **Hawky Decisions Journal:** every automatic adjustment and safety rollback is logged with exact before → after values and a one-tap **Undo** button.
- **Hawky Pulse** on the public site: a live, anonymized feed showing recent autonomous posture shifts.

### Charts, Projections, and Plans
- **Post-Close window extended up to 30 seconds** so you can watch how a token behaves right after exit.
- Improved Watchlist price-projection corridor with fresher market-context updates and smoother multi-minute calibration.
- Updated **Free**, **Pro**, and **Pro + Hawky** plans (plus standalone **Hawky Engine**), with color-coded account plan and Free Trial badges in the top bar across Local and Terminal.

### Mobile, iOS PWA, and Android 1.2.3
- Fixed Android 15 & 16 and iOS PWA top-bar safe-area spacing so the header never sits under system status icons.
- Added floating quick-action buttons while scrolling on phones, instant tap-outside dismissal on every menu and dialog, and a cleaner landscape Trading Terminal layout.
- Fixed Hawky Decisions unread counters resetting cleanly on Website and mobile when closing the journal, and simplified Website system alerts to keep them clear and account-focused.

Results in Paper Mode are simulations on real market data. Trading involves risk. Not financial advice.

## Hawky platform v2.8.0 and Android app v1.2.0 — late November 2026

The biggest update since launch: a full Trading Terminal, manual execution next to Hawky's own trades, a recorded chart for every closed position, and three free tools anyone can use without an account.

### New: Trading Terminal
Everything on one screen, for when you trade fast.
- Open positions, a large live chart, live scanning and your stats side by side.
- Live chart in candles or line, USD or SOL, timeframes from 1s to 15m. Zoom and drag the market-cap axis.
- Move your take-profit and stop-loss levels straight on the chart.
- Recent closed, Best PnL and Sells next to the chart. Click any closed position to open its Recorded Chart.
- Performance by day, week and month, exits and signal sources over 7 days. Turn a source on or off from its status light.
- Post-Close: when a position closes, its chart stays for a few seconds and keeps drawing the market after the exit. Set the seconds (0 to 20) right on the chart bar.
- Top bar with Hawky on/off, warmup timer, entry pauses, active strategy, scan rate, Hawky list and connection status.
- Resizable panels and columns. Your layout is remembered.
- On phones and tablets the Terminal opens in landscape, with Positions, Chart, Scan and Stats tabs.

### New: Manual Execution
Act on the position on the chart without waiting for Hawky, while Hawky keeps trading by your rules.
- Six BUY buttons: buy the token on the chart on every active wallet, the amount on each wallet.
- Six SELL buttons: sell part of the position on the chart, from 10% to 100%.
- One tap, with the result shown under the buttons.
- Set all twelve amounts in Execution.
- SELL 100% always closes the position, even when the token has no market price at that moment.
- Paper Mode for now.

### New: per-wallet buy size
- Every Paper wallet can buy its own amount. Set it in Wallets or in the Terminal, any time, wallet by wallet.
- Leave it empty to use your strategy's amount.

### New: Recorded Chart
- Every closed position gets its own chart, from the BUY to the last sell, with every take-profit and stop-loss level of its plan and the exact point where each sell happened.
- Line or candles, BUY size and full PnL in SOL, % and USD.
- SAVE IMAGE and SHARE: a branded card ready for X, Telegram or your gallery. On phones it goes straight to the share sheet.

### New free tools
No wallet connection and no account needed for the first two.
- **Hawky Check:** paste a token and see the red flags I find, in seconds.
- **Trade Autopsy:** paste a wallet and see its habits over the last 30 days, and whether it is worth copying.
- **Bag Guard:** alerts on tokens you already hold, when liquidity drains, the creator moves out, it crashes or it reaches your own lines. Free account; nothing is traded.

### Strategy and filters
- Quick settings: sliders for what decides entries and exits. The full filter list stays one click away.
- Entry Hours in your own time zone, with one-click "apply winning hours" from the Algorithm.
- New entry filters: dev and team share, bundle share, minimum sells in 5 minutes, holder concentration and insiders.
- Stronger protection at launch against scam patterns, and risky token types are rejected.
- Algorithm: "What the data says" in four clear sections, winning settings, a performance breakdown and recommendations grouped with their evidence.

### Positions and charts
- Candle charts everywhere positions are shown, with the same level editing as the line chart.
- Take profits are labelled TP1, TP2, TP3 everywhere.
- Closed-position lists show today's positions in your local time, with pages.
- Open-position charts load instantly.

### Speed and reliability
- More tokens checked per minute, with steadier and faster position prices.
- No more pauses while history pages, reports or removals load.
- Before a server update every screen shows a 15-second notice and reconnects by itself.
- The menu you had open stays open after a refresh or an update.

### Website and account
- New public page: what Hawky does, explained menu by menu, with real screenshots; the free tools open right on the page.
- Pricing page with live prices; Pro package with a free Pro trial for new paying accounts; numbered payment receipts.
- One-tap Terms and Privacy agreement at first sign-in. Password managers no longer fill fields that are not logins.
- Checkboxes change only from their own box. Swipe closes cards, menus and dialogs on phones.

### Android 1.2.0
- Everything above, including the Trading Terminal in landscape and Manual Execution.
- Recorded Chart with save to your gallery and share.
- Pricing, FAQ, Glossary, Privacy and Terms open inside the app.
- End-of-trial and end-of-access notices.

Results in Paper Mode are simulations on real market data. Trading involves risk. Not financial advice.

## Hawky platform v2.7.0 update — late November 2026

### Faster with many traders online

- Hawky stays fast when many accounts are online at the same time, so new signals are checked and acted on sooner.
- More consistent service availability throughout the month.

### Open positions

- Open Paper positions now update their price in near real time, so take-profit and stop-loss react sooner.
- More accurate exits during sudden price moves.
- Position prices are available again faster after maintenance.

### New entry filters

- Added an Entry Hours filter: new entries can be switched on or off for each hour of the day, in the account's own time zone.
- Algorithm can apply its winning hours to the Entry Hours filter automatically, or on request.
- Added a bundled-launch check that helps keep suspicious token launches out of new entries.

### Charts and Watchlist

- Added candle charts for open positions next to the existing line view, with zoom, drag, automatic timeframe and the price-projection corridor.
- Take-profit and stop-loss levels can be selected and moved directly on the chart.
- Chart history is now kept across restarts and page refreshes.

### Website and mobile

- Added "Why did Hawky skip this?" in Brain, with a plain-language explanation of why a token was not bought.
- Suggestions and bug reports get faster replies.
- Checkboxes now change only when the box itself is tapped or clicked, so settings are not changed by accident.
- First sign-in now uses a single checkbox for the Terms of Service and the Privacy Policy.
- Added an Android early-access page with the steps to join the test.

### Reliability

- Improved stability when many accounts are active at the same time.
- Fewer interruptions and quicker recovery from service issues.
- Clearer incident reports and maintenance notices in Diagnostics.
- Fixed cases where new signals could arrive late.

## Android app v1.1.0 — November 2026, version code 14

- Much faster scanning and decisions when many accounts are active at the same time.
- Open positions update in near real time, so take-profit and stop-loss react sooner.
- New filters: Entry Hours lets you choose when Hawky may open trades (or apply the Algorithm's winning hours), plus a new check against suspicious bundled launches.
- "Why did Hawky skip this?" explanations, smoother checkboxes and many stability fixes.

This is an Android app milestone, separate from Hawky platform v2.7.0.

## Hawky platform v2.7.0 update — November 2026

### Strategy and analysis intelligence

- Added a Performance Breakdown to Algorithm that groups closed Paper positions by signal source, pool type, exit reason and holding time, so the sources and exits that make or lose money are visible at a glance.
- Added Winning Settings to Algorithm: it compares the filter and exit settings of an account's best and worst recent strategies with the current configuration and marks each setting as matching the winners or sitting closer to the losers. It is advice only and never changes settings automatically.
- Introduced a self-calibrating entry score that runs alongside the existing Hawky score in observation mode. It retrains from closed Paper positions on a rolling window and only replaces its active calibration with one that performed better on positions it had not seen; if results regress, it searches for a better calibration on its own. It does not block or size entries.
- Added observation-mode regime guards in Algorithm: a performance pause after a losing streak and a self-calibrated trading-hours filter. Each Paper entry records what the guards would have done, so their value can be measured before either is allowed to act.
- Edge now provides an entry advisory for Hawky Local: every Local Paper entry shows a calibrated win probability and a Favorable / Neutral / Unfavorable verdict relative to the strategy's recent entries. In automatic mode the advisory earns influence step by step (observe, then reduced size, then skipping the weakest entries) only after closed positions prove it right, and steps back when newer results stop confirming it. Influence applies to Paper only.
- Improved Edge probability estimates and added a discrimination measure next to calibration, so it is clear whether Edge can actually tell stronger entries from weaker ones. Default Edge Paper exit settings were updated based on recorded position behavior.
- Added a Realized Risk panel to Risk Center with drawdown from the equity peak, losing streaks, average win versus average loss, tail loss, the real result of stop-loss exits compared with the configured stop, daily results, and a position-size guide.
- Filtered Signals now show each entry's return, exit type, holding time, advisory verdict and score, with a win-rate and net summary of the listed entries.
- Wallet Behavior Drift now includes a wallet value summary showing which followed wallets contributed the most and the least to Paper results. Nothing is unfollowed automatically.

### Entry safeguards

- The first-minute launch guard (anti-scam) now receives real launch evidence more often and rejects confirmed oversized launches earlier, before they reach the candidate list. When evidence is not available, the check never blocks an entry, and implausible values are ignored.
- On-chain structural checks no longer mark tokens from other launch venues as unknown when a source suggested a different venue.

### Website, mobile and public site

- Introduced a new public landing page with Paper-mode guidance, store badges and a compact mobile layout.
- Website Portfolio now shows the account's virtual Paper wallets, active-wallet status and closed-position results instead of an on-chain view.
- Unified card frames, typography and symmetry across Website, mobile, Android and iOS views, including the square summary cards, Watchlist alignment and header layout.
- Improved the desktop account toolbar and mobile layouts for Strategy Lab tables and dashboard cards.

### Reliability and performance

- Candidate scanning now continues immediately while eligible signals are waiting instead of pausing between cycles, so queued signals are analyzed sooner.
- Static token facts resolved by one workspace are now shared with the other workspaces for the lifetime of the signal, reducing repeated work in the shared analysis queue. Prices, liquidity, volume and every account decision remain specific to each workspace.
- Fixed Strategy Ranking staying in a pending state while trading was active.
- Fixed the low-score strategy cleanup so it applies to every eligible strategy profile, runs periodically and when the threshold changes, and always keeps the strategy that is currently trading.
- Corrected the Brain confirmed-entry counter, which counted each entry twice, and stopped position lifecycle events from inflating candidate statistics.
- Corrected stop-loss labels in Risk Center, research history retention and multi-timeframe research statistics, and Prefilter source switches that did not reflect their live state immediately.

## Hawky platform v2.7.0 — November 2026

### New and expanded capabilities

- Added an experimental Watchlist price-projection corridor for supported open Paper positions when the available history is sufficient. The projection can update as valid position data arrives, follows the configured holding horizon, and remains informational: it does not control entries, exits, or execution.
- Added configurable RSI entry bounds alongside the existing signal-analysis controls.
- Strengthened liquidity-related candidate safeguards and made security-review outcomes easier to identify.
- Expanded position review and sharing, including result cards based on the combined outcome of a closed Paper position.
- Expanded strategy and risk research with Strategy Lab, Strategy Library, Strategy Ranking, and Risk Center for accounts with access.
- Improved password setup and activation feedback, notification preferences, mobile position controls, navigation, and responsive layouts.
- Expanded Paper wallet management with virtual balances that track realized Paper results, per-wallet deletion, and preservation of recorded position history.
- Improved PNL and Sells history review with paginated closed-position results and performance summaries for the selected daily, weekly, or monthly period.

### Reliability and bug fixes
- Fixed history pagination and period-selection persistence across navigation and refreshes.
- Corrected issues in candidate intake, review status, and the handoff from signal analysis to position monitoring.
- Improved quote freshness and recovery, chart refresh behavior, and position updates during open and close transitions.
- Fixed account activation, session recovery, notification-state, and menu-loading issues.
- Corrected inconsistencies in position summaries, shared results, and mobile layouts.

## Android app v1.0.9 — November 2026, version code 13

- New risk protection filters in Entry Filters to help avoid high-risk tokens, including an optional advanced filter that is off by default.
- Faster analysis when many accounts are active, with shorter waiting times.
- Paper Portfolio for Website accounts now shows virtual wallets and closed-trade results.
- Algorithm adds new performance and risk insights, including best-settings comparisons and drawdown tracking.
- Stronger protection against suspicious new tokens.
- More reliable signal sources, with clearer status when a source has no data.
- Phone layout improvements across every menu: uniform cards, easier-to-read help text and cleaner navigation.
- Stability and accuracy fixes across trading statistics and the scanner.

This is an Android app milestone, separate from Hawky platform v2.7.0.

## Android app v1.0.7 — October 2026 test build, version code 11

- Grouped navigation into expandable sections and improved visual consistency and loading feedback.
- Refined position, session, and alert controls for mobile screens.
- Improved responsiveness when opening analysis tools.

This is an Android app milestone, separate from Hawky platform v2.7.0.

## Hawky platform v2.6.0 — October 2026

### Website accounts and signal tools

- Expanded Website account activation, account-specific Paper workspaces, menu permissions, and account data controls.
- Improved tracked-wallet signal summaries and follow-up review.
- Expanded research and strategy tools, including wallet performance, Strategy Lab, and account-level review surfaces.
- Improved account menu defaults and the consistency of account settings across sessions.

### Reliability and bug fixes

- Corrected account-isolation, account-cleanup, and account-lifecycle issues affecting Website workspaces.
- Fixed signal delivery and attribution problems, including inconsistencies in account-specific activity and Paper summaries.
- Corrected history counters, transaction and quote presentation, and refresh behavior.
- Fixed mobile navigation and execution-layout overlaps, along with post-close chart polling issues.
- Unified card typography, table alignment, and other interface details across Local and Website surfaces.

## Hawky platform v2.5.0 — October 2026

### Analysis and review

- Expanded Edge Paper evaluation and qualification workflows while keeping unqualified automation disabled by default.
- Improved activity and history review, source-quality summaries, and the responsiveness of analysis views.
- Added additional transaction context to tracked-wallet activity where available.

### Reliability and bug fixes

- Improved candidate and inbox handling, including bounded history views and more predictable processing under load.
- Corrected quote-waiting and position-evidence handling, and improved recovery during startup and replay.
- Reduced unnecessary work in history and analytics views to keep the active analysis and position-monitoring experience responsive.
- Clarified qualification states so an unqualified Paper strategy is not presented as ready for autonomous use.

## Hawky platform v2.4.0 — October 2026

### Signal and position workflow

- Improved signal delivery between Local and Website Paper workspaces while keeping each Website account's settings and position history separate.
- Strengthened coordination of candidate analysis and improved quote continuity for open positions.
- Refined Edge analysis and Paper review workflows.

### Reliability and bug fixes

- Fixed signal handoff and ordering issues affecting concurrent workers.
- Improved recovery from quote gaps and transitions between market states.
- Refined startup readiness and background warm-up so active workflows can resume more predictably.

## Hawky platform v2.3.0 — October 2026

### Website workspaces

- Introduced isolated Paper workspaces for Website accounts, with account-specific settings, activity, positions, and history.
- Added delivery of admitted signals to active Website workspaces, where each account applies its own configured analysis and Paper rules.
- Expanded account lifecycle, access controls, menu permissions, and account-level activity review.
- Improved Website Watchlist, position monitoring, realized-Paper summaries, and mobile navigation.

### Reliability and bug fixes

- Repaired Website worker startup and recovery paths, including cases where a worker failed to become ready or did not recover cleanly after a delayed response.
- Corrected account-specific quote continuity, closed-position summaries, counters, and chart behavior.
- Fixed account cleanup and Paper-history integrity issues.
- Improved sign-in protection, menu access consistency, and mobile navigation and layout.

## Hawky platform v2.2.0 — September 2026

### Candidate review and position controls

- Expanded Prefilter candidate review, queue visibility, and signal-status presentation.
- Improved the Watchlist for multiple open positions and refined real-time position and exit-trigger displays.
- Expanded configurable position targets and review of Paper exit plans.
- Improved candidate security and market-quality review.

### Reliability and bug fixes

- Corrected quote and snapshot consistency used during candidate decisions and position updates.
- Fixed trigger revalidation, position PNL receipts, and closed-position records to keep displayed outcomes aligned with accepted position data.
- Repaired chart handoffs between active and recently closed positions and improved post-close updates.
- Cleaned up invalid legacy records and corrected Paper history and deletion behavior.

## Hawky platform v2.1.0 — September 2026

### Candidate analysis and research

- Expanded Prefilter status review, candidate pagination, and security-analysis visibility.
- Improved Research outcome processing and compact performance summaries.
- Refined the Watchlist labels and presentation of position and candidate information.

### Reliability and bug fixes

- Improved handling of delayed security results so late information cannot silently change an already completed decision.
- Corrected rejected-candidate cleanup and Paper deletion consistency.
- Reduced unnecessary work in history, analytics, and summary views while preserving position monitoring and execution behavior.
- Improved candidate-processing responsiveness and recovery from temporary analysis delays.

## Hawky platform v2.0.0 — September 2026

### Major platform expansion

- Introduced the Prefilter signal-review workflow and its candidate-management interface.
- Added completed snapshot handoff into downstream candidate review.
- Expanded the Watchlist to display and regroup multiple open Paper positions.
- Expanded Edge analysis and position-risk review.

### Reliability and bug fixes

- Corrected quote integrity and market-state routing used by candidate and position workflows.
- Improved handling of stale, missing, and inconsistent position updates, including recovery after quote gaps.
- Fixed Paper PNL and risk-state presentation and strengthened safeguards around position closure.
- Improved chart layout and position grouping when the number of open positions changes.

## Hawky platform v1.0.1 — September 2026

- Improved Research outcome processing so older pending reviews continue to be handled during busy periods.
- Refined Algorithm, Brain, and Research views, including labels, help text, counters, and layout.
- Improved configuration clarity and persistence across the analysis interface.
- Continued targeted fixes to candidate review and the consistency of displayed analysis results.

## Hawky platform v1.0.0 — September 2026

- Established the first documented platform release checkpoint for Hawky's signal-to-position workflow.
- Added lifecycle review surfaces for following Paper activity and understanding candidate progression.
- Introduced a reference-strategy view for reviewing historical Paper outcomes.
- Improved the reliability of starting and restarting the platform workspace.

## Bug-fix work across releases

Across the documented releases, focused repair work covered these user-visible areas:

- **Signals and candidate decisions:** clearer status transitions, more reliable handoffs, improved rejection and follow-up visibility, and better handling of delayed or incomplete analysis.
- **Quotes and open positions:** fresher position updates, recovery from gaps, safer handling of market-state changes, and more consistent charts while positions open, change, and close.
- **Paper results and history:** more consistent PNL, counters, exit records, deletion, and account-specific history.
- **Website accounts:** account activation and session recovery, isolated account workspaces, access permissions, cleanup, and worker startup reliability.
- **Interface and mobile use:** responsive layouts, navigation, chart controls, readable tables, consistent typography, and more predictable loading and refresh behavior.
- **Analysis responsiveness:** reduced unnecessary work in historical and summary views so that active signal and position workflows remain responsive.

These are summaries of documented release checkpoints, not a claim that every individual internal patch is listed or that all features are enabled on every distribution track.

## Android app milestones — separate version track

- **Android app v1.0.9, version code 13:** update with new risk protection filters, faster analysis, Website Paper Portfolio and phone layout improvements.
- **Android app v1.0.7, version code 11:** test build with navigation, loading, and mobile-control refinements.
- **Android app v1.0.4:** early-access update focused on mobile layout, position exposure, session controls, and notification presentation.
- **Android app v1.0.1:** Solana Mobile dApp Store launch milestone.
- **Android app v1.0.0:** introduced alongside Hawky platform v2.6.0.

Android app versions do not identify Hawky desktop/Website platform releases. Availability and release status depend on the relevant distribution channel.
