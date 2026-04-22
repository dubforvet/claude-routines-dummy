# Crypto Trading Platform Feature Scan

Scan of recent / current features across major crypto-trading platforms, filtered to items that could inspire features in a custom crypto trading terminal. Bug fixes, UI polish, and platform-specific items that don't translate were skipped.

**Focus areas:** order flow visualization, liquidation tracking, volume profile / VWAP, heatmap / order book depth, chart rendering improvements, exchange data integrations (Binance, Bybit, OKX).

---

## VWAP / Volume Profile

### 1. TradingView - `ta.vwap()` Pine Script function
- **What they did:** Added an `anchor` parameter (arbitrary reset condition) and a `stdev_mult` parameter that returns a `[vwap, upper_band, lower_band]` tuple directly from the built-in.
- **How it applies:** Expose VWAP in the terminal with user-configurable anchor triggers (session open, daily, swing high/low, custom event) and first-class standard-deviation bands instead of a raw line.

### 2. Coinalyze - Aggregated Open Interest Delta Profile and Liquidations Profile indicators
- **What they did:** Turned OI delta and liquidations into profile-style histograms aggregated across exchanges, rendered on the price axis like volume profile.
- **How it applies:** Ship an "OI Delta Profile" and "Liquidations Profile" panel alongside volume profile / VWAP so levels can be confirmed by three independent distributions.

### 3. Exocharts - Footprint overlay onto a volume profile chart
- **What they did:** Allowed footprint cluster data to be layered directly on top of a profile chart (an unusual combination in order-flow software).
- **How it applies:** Let users stack footprint cells on top of the volume-profile histogram in the same pane, giving per-price buy/sell breakdown and session distribution in one view.

---

## Order Flow Visualization

### 4. TradingView - Footprint chart alerts
- **What they did:** Added native alert conditions on footprint charts for stacked buy/sell imbalances and newly formed imbalances.
- **How it applies:** Build alert primitives into the terminal's footprint engine so users can trigger on imbalance counts, delta thresholds, and stacked clusters without external scripting.

### 5. Bookmap - Iceberg Detector module
- **What they did:** Identifies large limit orders being split into smaller pieces (iceberg orders) and flags them on the heatmap.
- **How it applies:** Add an iceberg / hidden-order detector that watches for repeated refills at the same price level and marks them visually on the depth heatmap.

### 6. Bookmap - Market-maker bot filtering
- **What they did:** Filters out rapid-cycle market-maker bot quoting so the heatmap shows "genuine" resting liquidity.
- **How it applies:** Expose a toggle that filters orders with lifetimes below a configurable threshold, so the heatmap reflects sticky liquidity instead of HFT noise.

### 7. TapeSurf - Real-time whale trade feed with size filters
- **What they did:** Offers a live tape of executed trades with client-side filtering by trade size and exchange.
- **How it applies:** Ship a "large prints" tape panel with configurable minimum size per symbol and per exchange, independent from the main chart.

---

## Heatmap / Order Book Depth

### 8. Coinglass - Interactive liquidity heatmap with draggable scale slider
- **What they did:** Overlays L2 order depth on candles as a color-coded heatmap with a draggable slider (and numerical range input) to zoom the depth scale dynamically.
- **How it applies:** Add a range-slider control on the depth heatmap so users can dial between "see walls 10x median" and "see all resting liquidity" without reloading.

### 9. TradingLite - HD heatmap mode (~5x finer granularity)
- **What they did:** Introduced a high-definition rendering mode using smaller block / increment sizes for the liquidity heatmap.
- **How it applies:** Offer a resolution toggle (standard / HD) on the depth renderer, trading GPU cost for price-level precision when the user zooms in.

### 10. Bookmap - 40fps heatmap rendering
- **What they did:** Refreshes the depth heatmap at 40 frames per second for smooth real-time accuracy.
- **How it applies:** Move heatmap rendering onto a WebGL / Canvas pipeline targeting 30-60fps rather than redrawing on each websocket tick, decoupling data rate from paint rate.

---

## Liquidation Tracking

### 11. Hyblock - Estimated (forward-looking) liquidation heatmap from OI distribution
- **What they did:** Projects where leveraged positions are likely to be force-closed based on current open-interest distribution, rather than only plotting past liquidations.
- **How it applies:** Build a predictive liquidation overlay derived from OI + funding + leverage assumptions, shown alongside the reactive "executed liquidations" layer.

### 12. Tardis.dev - Bybit `allLiquidation` channel (500ms push)
- **What they did:** Exposed a single websocket channel streaming every liquidation event with 500ms push frequency for Bybit.
- **How it applies:** Swap any polling-based or derived liquidation source in the terminal for the direct `allLiquidation` stream to cut latency and noise.

---

## Chart Rendering Improvements

### 13. TradingLite - LitScript library (500+ community indicators)
- **What they did:** Scripting layer and shared indicator library that lets users build custom order-flow-aware studies.
- **How it applies:** Expose a small sandboxed scripting API (TypeScript or Pine-like) with hooks into footprint, depth, and CVD series so power users can extend the terminal.

### 14. MMT (Market Monkey Terminal) - Multi-exchange CVD without high RAM
- **What they did:** Bucketed aggregated CVD across 20+ exchanges with low memory overhead.
- **How it applies:** Precompute CVD in fixed time / price buckets server-side and stream deltas to the client so the browser doesn't hold raw trade tape for aggregation.

---

## Exchange Data Integrations

### 15. Binance - WebSocket order book updates 10x faster (100ms)
- **What they did:** Upgraded the depth diff stream to a 100ms cadence (`<symbol>@depth@100ms`) from the prior 1000ms.
- **How it applies:** Switch the local-order-book maintainer to `@depth@100ms` so the heatmap and depth chart update an order of magnitude more smoothly on Binance pairs.

### 16. Bookmap - Multibook (cross-exchange depth aggregation)
- **What they did:** Aggregates Binance, Bybit, OKX (and others) order books into a single combined heatmap.
- **How it applies:** Normalize depth updates across Binance / Bybit / OKX into one internal book per symbol, then render a unified heatmap with per-exchange color coding toggleable.

### 17. TapeSurf - Aggregated order book across 5+ major exchanges
- **What they did:** Merges depth across Binance, Coinbase, Kraken, Bybit, OKX into one view, exposing "true" liquidity levels hidden on any single venue.
- **How it applies:** Same core idea as Multibook but worth calling out — add Coinbase and Kraken spot to the aggregation plan, not only the perp venues.

---

## Highest-Leverage Picks (First Pass)

- **#1** — Anchored VWAP with stddev bands (TradingView)
- **#8** — Depth-range slider on heatmap (Coinglass)
- **#10** — 40fps GPU heatmap rendering (Bookmap)
- **#11** — Forward-looking liquidation heatmap from OI (Hyblock)
- **#15** — Binance 100ms depth stream
- **#16** — Cross-exchange Multibook aggregation

---

## Sources

- [TradingView Updates Q1 2026](https://chartwisehub.com/tradingview-updates-q1-2026/)
- [TradingView Pine Script Release Notes](https://www.tradingview.com/pine-script-docs/release-notes/)
- [TradingView Volume Footprint Alerts](https://www.tradingview.com/support/solutions/43000726164-volume-footprint-charts-a-complete-guide/)
- [CoinGlass Liquidity Heatmap](https://www.coinglass.com/LiquidityHeatmap)
- [CoinGlass Learn - Liquidity Heatmap](https://www.coinglass.com/learn/liquidity-heatmap-en)
- [Bookmap Crypto Features](https://bookmap.com/en/crypto)
- [Bookmap Review 2026 (BrokersDB)](https://brokersdb.com/learn/bookmap-trading-platform-review)
- [TradingLite Review 2026 (Bitget)](https://www.bitget.com/academy/what-are-the-main-features-of-tradinglite-in-2026-full-comparison-to-other-crypto-trading-dashboards)
- [TradingLite Heatmap Advanced](https://www.tradinglite.com/learn/content/18/heatmap-advanced)
- [Exocharts](https://exocharts.com/)
- [Exocharts Review 2026](https://tradingtoolshub.com/review/exocharts/)
- [Hyblock Terminal](https://hyblockcapital.com/features)
- [Hyblock Liquidation Heatmap](https://academy.hyblockcapital.com/tools/liquidation-levels-1)
- [Coinalyze](https://coinalyze.net/)
- [Coinalyze - Aggregated OI Delta Profile (X)](https://x.com/coinalyzetool/status/1684172555039526913)
- [Tardis.dev - Bybit Derivatives](https://docs.tardis.dev/historical-data-details/bybit)
- [Binance WebSocket Order Book 10x Faster](https://www.binance.com/en/support/announcement/binance-websocket-order-book-updates-now-10x-faster-360032916632)
- [Binance Depth Stream Docs](https://developers.binance.com/docs/binance-spot-api-docs/web-socket-streams)
- [TapeSurf](https://tapesurf.com/)
- [MMT - Market Monkey Terminal](https://mmt.gg/)
