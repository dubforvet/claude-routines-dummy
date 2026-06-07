# Crypto Trading Platform Feature Scan — Ideas for Custom Terminal

_June 2026_

Scan of recent / new features across major crypto trading & charting platforms, filtered for relevance to a custom crypto trading terminal. Pure bug fixes, UI polish, and broker-only changes excluded.

---

## TradingView (Q1 2026 + Charting Library v31.0.0)

**1. Crypto fundamentals across 500+ tokens** (on-chain activity, ETF flows, staking metrics, transfers, institutional data).
- _Platform_: Expanded from 30+ to 500+ token coverage as native indicators inside the chart.
- _Custom terminal_: Surface on-chain + staking + ETF flow data as toggleable overlays beside price action, instead of forcing users to context-switch to Dune/Glassnode.

**2. New derivatives feeds added** (CoinEx perp, BYDFi perp, Antarctic Exchange).
- _Platform_: Continual expansion of exchange-specific derivatives pricing in the chart environment.
- _Custom terminal_: Architect the data layer so adding a new perp venue is config-only — small/mid exchanges often have the cleanest liquidations and least-arbed funding.

**3. Charting Library v31.0.0 — multiple TP/SL exit levels per position.**
- _Platform_: `supportMultipleExitLevels` flag lets a position carry multiple TPs/SLs at different prices and quantities, native to the chart.
- _Custom terminal_: Build laddered TP/SL as a first-class chart object you can drag on the price axis, not a separate order dialog.

**4. AI Chart Copilot (April 2026 beta)** — side-panel that reads the current chart and narrates MAs, RSI, MACD, S/R, can switch symbols/timeframes/indicators.
- _Platform_: Browser-extension AI that controls the chart and explains technical state.
- _Custom terminal_: An AI sidebar that ingests the currently displayed orderbook + footprint + funding state and writes a one-paragraph "what's happening right now" feed — much higher value than commenting on MAs.

---

## Coinglass

**5. Liquidity Heatmap rendered directly on the candlestick chart** with real-time L2/L3 order depth from Binance/Bybit/OKX.
- _Platform_: Overlays current resting bids/asks as a color-graded heatmap on the same chart as price.
- _Custom terminal_: Treat the heatmap as the default background layer of every chart (Bookmap-style) rather than a separate "tool" — chart-without-heatmap should feel incomplete.

**6. Liquidation Heatmap** calculated from volume + leverage ratios + long/short ratios across major exchanges.
- _Platform_: Projects likely liquidation price clusters as a forward-looking heat overlay.
- _Custom terminal_: Compute liquidation magnets locally from OI + funding + long/short skew, and draw them as horizontal magnet zones on the chart with a confidence shading.

---

## Bookmap

**7. Multibook** — aggregate order book across up to 5 crypto exchanges in real time.
- _Platform_: Sums resting liquidity from Binance / Coinbase / OKX / etc. into a single consolidated DOM and heatmap.
- _Custom terminal_: Ship cross-venue aggregated DOM as the default view, with per-venue toggles — crypto liquidity is fragmented and a single-venue book is usually misleading.

**8. Iceberg Order Detection + Large Lot Tracker + market-maker-bot filter.**
- _Platform_: Flags hidden replenishing orders, prints whale trades, and suppresses noise from MM quoting bots so the heatmap reflects "real" intent.
- _Custom terminal_: Run a server-side iceberg detector on the trade tape (refill pattern at same price) and tag the print stream + heatmap with an "iceberg here" marker; offer a toggle to filter out sub-threshold MM quoting churn.

**9. AI-driven delta divergence alerts + automated pattern recognition on the heatmap.**
- _Platform_: ML layer watching for absorption, exhaustion, spoofing patterns and pushing alerts.
- _Custom terminal_: A lightweight pattern-alert engine for absorption / spoof-pull / stacked-imbalance events, alerting via WS push to the terminal's notification panel.

**10. 40 FPS heatmap rendering.**
- _Platform_: Continuous high-frame-rate redraw of the order book heatmap.
- _Custom terminal_: Target a WebGL2/WebGPU heatmap renderer at 30–60 FPS — most browser-based crypto terminals stutter at 5–10 FPS and that alone is a differentiator.

---

## TensorCharts

**11. GPU-accelerated order book heatmap rendering.**
- _Platform_: Offloads the orderbook depth heatmap to the GPU for smooth high-FPS display.
- _Custom terminal_: Use WebGPU for the heatmap layer specifically; CPU-canvas redraws can't keep up with BTC/ETH book churn at sub-second resolution.

---

## Quantower (2026)

**12. Footprint Imbalance upgrade** — multiple imbalance ratios, stacked imbalances, unfinished auctions detection.
- _Platform_: Lets users configure what ratio counts as an imbalance and auto-flags stacked / unfinished-auction conditions on the footprint.
- _Custom terminal_: Expose the imbalance ratio as a user setting (not hardcoded 3x), and auto-mark stacked imbalances + unfinished auctions on the bid/ask footprint columns.

**13. Three cluster chart modes: Single, Double, Imbalance.**
- _Platform_: Each footprint cell can render one metric, two metrics side-by-side (e.g. Volume + Delta), or imbalance-only.
- _Custom terminal_: Let users pick any two metrics from {bid vol, ask vol, delta, trade count, avg trade size} per footprint cell — the Double mode is genuinely more information-dense than classic footprints.

---

## ATAS X (April 2026 Beta — full rewrite)

**14. Full architectural rewrite** with a lightweight core, cross-platform (Win + macOS native).
- _Platform_: Rebuilt ground-up after ~10 years on legacy stack.
- _Custom terminal_: Reinforces the case for a modern rendering core (WebGPU + worker threads) from day one — retrofits don't go well.

**15. 400+ footprint display variants and Cluster Statistics** (per-candle volume summary row).
- _Platform_: Massive customization of footprint visualization plus a vertical summary strip beside the chart for fast bar-to-bar comparison.
- _Custom terminal_: Add a "cluster stats sidebar" — for each visible candle, a vertical strip showing volume, delta, max trade, imbalance count, so traders can scan bars without zooming in.

---

## Exocharts (2026)

**16. True Renko Orderflow candles.**
- _Platform_: Renko bricks that carry full bid/ask footprint data, not just OHLC.
- _Custom terminal_: Build footprint-enabled Renko + range bars from the start — most crypto terminals only do time-based footprints, but Renko-footprint is a real edge for noisy alt markets.

**17. Tick Imbalance Bars, Notional Value Bars, Entropy Bars (Shannon-information based).**
- _Platform_: Alternative bar types that close on information content rather than time or volume.
- _Custom terminal_: Offer information-driven bar types (TIB, NVB, dollar bars) — these are well-known in quant lit but almost never exposed in retail crypto terminals.

**18. Anchored VWAP fully configurable + customizable stacked imbalance rules + advanced delta divergences + TPO overlay on volume profile.**
- _Platform_: VWAP anchored to any user-chosen event, with full styling and band control; TPO (Market Profile) drawn on top of volume profile.
- _Custom terminal_: Anchored VWAP from arbitrary events (liquidation spike, funding flip, news ts) as a first-class object; allow stacked TPO + volume-profile overlays in the same profile pane.

**19. New exchange data: Bitget, OKX, Woox (spot + futures).**
- _Platform_: Continual venue expansion.
- _Custom terminal_: Prioritize Bitget + OKX in the integration roadmap — they're underserved by most retail terminals despite carrying real volume.

---

## Aggr.trade V4 (2026)

**20. Hardware acceleration for millions of trade events per second.**
- _Platform_: V4 rewrite uses GPU/WebGL to keep the print tape smooth under extreme bursts.
- _Custom terminal_: Treat the trade tape as a streaming visualization, not a DOM list — WebGL trade bubbles scale where a virtualized React list will choke during liquidation cascades.

**21. Trade bubbles with size/color = aggressor side + notional, plus liquidation-only filter.**
- _Platform_: Each trade is a bubble on the price axis; users can isolate just liquidation prints.
- _Custom terminal_: Add a "liquidations-only" mode to the print stream and a bubble visualization keyed on notional — much faster pattern recognition than a numeric tape.

**22. Whale tracking with sub-threshold trade noise filtering.**
- _Platform_: Server-side filter that drops sub-N USD trades so only large prints reach the visualization.
- _Custom terminal_: User-set notional threshold + per-symbol auto-thresholds — the same $50k print means very different things on BTC vs a mid-cap alt.

---

## Hyblock + Velo Data

**23. Hyblock: estimated liquidation heatmaps + true volume delta + OI changes + funding across exchanges, plus a screener and backtester over those metrics.**
- _Platform_: Cross-venue derivatives metrics plus tooling to scan and backtest on them.
- _Custom terminal_: Bake a screener over derivatives metrics (OI delta, funding extreme, long/short skew, liquidation magnitude) — most crypto screeners only filter on price/volume.

**24. Velo Data: aggregated OI + funding + liquidations into a single dashboard across all major venues.**
- _Platform_: Cross-exchange derivatives consolidation as a primary view.
- _Custom terminal_: A "derivatives overview" dashboard widget — aggregated OI line, weighted funding rate, 24h liquidation totals per side — visible without leaving the chart.

---

## Sources

- [TradingView Q1 2026 updates](https://chartwisehub.com/tradingview-updates-q1-2026/)
- [TradingView Charting Library release notes](https://www.tradingview.com/charting-library-docs/latest/releases/release-notes/)
- [TradingView AI Chart Copilot](https://blog.traderspost.io/article/tradingview-ai-features-chart-copilot-documents-news)
- [Coinglass Liquidity Heatmap](https://www.coinglass.com/LiquidityHeatmap)
- [Coinglass Liquidation Heatmap](https://www.coinglass.com/pro/futures/LiquidationHeatMap)
- [Bookmap crypto features](https://bookmap.com/en/crypto)
- [Bookmap 2026 review](https://www.quantvps.com/blog/bookmap-review)
- [TensorCharts](https://www.tensorcharts.com/)
- [Quantower footprint update](https://www.quantower.com/blog/imbalance-footprint-chart-and-rithmic-plugin)
- [ATAS X review 2026](https://completetradersedge.com/atas-review/)
- [Exocharts release notes](https://help.exocharts.com/hc/en-us/articles/5760224909201-Desktop-release-notes)
- [Aggr.trade V4 guide](https://www.bitget.com/academy/how-to-get-started-with-aggr-trade-v3-v4-for-cryptocurrency-trading-in-2026-complete-america-guide)
- [Hyblock](https://hyblockcapital.com/)
- [Velo Data](https://www.traderslist.io/platform-trade-analytics-crypto-velo-data)
