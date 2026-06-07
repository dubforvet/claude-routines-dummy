# Crypto Trading Platform Features — Filtered for Custom Terminal Inspiration

Recent / current features across major crypto trading platforms, filtered for ideas that could inform a custom crypto trading terminal. Each item: what the platform did + how it could apply to our terminal.

---

## TradingView

### 1. Volume Candles chart style
- **What:** Added a candlestick mode where each candle's WIDTH scales with the trading volume of that period.
- **How:** Render variable-width candles in our chart engine so volume context is visible at a glance without a separate sub-pane.

### 2. Anchored Volume Profile
- **What:** A volume profile that attaches to any user-picked bar/event and grows forward in time, instead of using a fixed window.
- **How:** Let users anchor a VP to discrete catalysts (liquidation cascade start, funding flip, CPI bar) to measure distribution from a specific trigger.

### 3. Footprint imbalance alerts
- **What:** Native alert conditions on footprint charts for events like "stacked buy imbalances" or "new imbalance detected".
- **How:** Add programmable alert conditions on our footprint cells so traders can be notified on stacked imbalances without watching the chart.

---

## Coinglass

### 4. Liquidity Heatmap overlaid on candles
- **What:** Real-time L2/L3 order book depth rendered as an intensity heatmap directly on the candlestick chart.
- **How:** Combine our order-book snapshots into a chart overlay so resting liquidity shows up in price-time space, not just in a separate DOM.

### 5. Cross-exchange aggregated liquidation heatmap
- **What:** Estimates liquidation clusters by combining leverage ratios, long/short data, and volume across Binance, Bybit, and OKX.
- **How:** Pull funding + OI + leverage stats from each connected exchange and compute aggregated liquidation zones in our terminal.

---

## Bookmap

### 6. Multibook aggregated order book
- **What:** Combines L2 streams from up to 5 crypto exchanges into a single aggregated DOM and heatmap.
- **How:** Build a venue-agnostic aggregated order book view (Binance + Bybit + OKX in one heatmap) as a first-class chart type.

### 7. Iceberg / spoofing detection
- **What:** Flags orders that disappear before fill, refresh repeatedly at the same level, or cause sudden depth changes.
- **How:** Add a detection layer that highlights candidate iceberg and spoof patterns directly on the order book heatmap.

### 8. 40fps continuous heatmap rendering
- **What:** Order book heatmap renders at 40fps so depth changes look fluid rather than stepped.
- **How:** Target a WebGL / WebGPU pipeline for our heatmap so high-frequency depth updates render smoothly instead of janking.

### 9. Large Lot Tracker / Imbalance / Strength Level indicators
- **What:** Dedicated side indicators that surface large individual prints and persistent bid/ask imbalances.
- **How:** Add a side pane with configurable "large print" thresholds and a rolling imbalance meter pulled from the live tape.

---

## Hyblock

### 10. Liquidation levels with market-impact estimate
- **What:** Not just where liquidations cluster, but a forward-looking estimate of whether they'd be absorbed vs. trigger cascades, weighted by current liquidity.
- **How:** Score each liquidation level by surrounding order book depth so the heatmap distinguishes "absorbable" from "cascade-likely" zones.

### 11. True Volume Delta
- **What:** A cleaned delta metric that filters out tape artifacts and exchange-side noise.
- **How:** Implement a corrected delta that strips out wash/maker self-trades and obvious print errors before plotting.

---

## Quantower

### 12. Multi-column cluster charts with custom coloring
- **What:** Up to 4 metric columns per footprint cell, custom coloring modes, and a "show total" row.
- **How:** Let users configure footprint cells to show 2-4 metrics side-by-side (volume / delta / trade count / imbalance) with per-column color rules.

### 13. Imbalance zones on any data type
- **What:** Imbalance detection works across time, tick, range, and renko charts — not just time-based candles.
- **How:** Make our imbalance logic chart-type-agnostic so it works on tick / range / volume bars too.

### 14. Bid Counts / Ask Counts in DOM
- **What:** Added order COUNT columns alongside size columns in the DOM ladder.
- **How:** Show order count next to size at each price level so traders can distinguish "many small orders" from "one large iceberg".

---

## TensorCharts

### 15. GPU-accelerated order book heatmap
- **What:** Order book heatmap rendered via GPU for real-time liquidity visualization.
- **How:** Build the heatmap renderer on WebGL/WebGPU from the start rather than Canvas2D, so it scales to many symbols and high update rates.

### 16. Whales Tracking + Counter's Ratio
- **What:** Per-trade size bucketing and live ratio meters surfaced as standalone widgets.
- **How:** Add a configurable whale-size threshold and a buyer/seller ratio widget tied to the trade feed.

---

## ATAS

### 17. 400+ footprint cluster display variants
- **What:** Many rendering styles for the same underlying cluster data — numeric, profile-shaped, heatmap, bubble.
- **How:** Support multiple footprint render modes (numeric / bubble / gradient / mini-profile) togglable per chart instead of a single fixed style.

---

## Exchange APIs (Binance / Bybit / OKX)

### 18. WebSocket order placement
- **What:** All three exchanges now expose order entry over WebSocket, not just REST, with lower roundtrip latency.
- **How:** Route order entry through each exchange's WS endpoint in our terminal to cut entry latency vs. REST.

### 19. Delta order book streams with snapshot resync
- **What:** WS pushes incremental deltas plus periodic snapshots; client must reset local book on snapshot.
- **How:** Implement robust local order book maintenance per venue with proper diff + snapshot resync handling, so our aggregated book stays consistent under reconnect / gap conditions.

---

## Sources

- [TradingView Volume Footprint Guide 2026](https://www.flowly.tools/tradingview-volume-footprint)
- [TradingView Charting Library Release Notes](https://www.tradingview.com/charting-library-docs/latest/releases/release-notes/)
- [Coinglass Liquidation Heatmap](https://www.coinglass.com/pro/futures/LiquidationHeatMap)
- [Coinglass Liquidity Heatmap](https://www.coinglass.com/LiquidityHeatmap)
- [Bookmap Crypto Order Flow](https://bookmap.com/en/crypto)
- [Bookmap Features](https://bookmap.com/en/features)
- [Bookmap Review 2026 (QuantVPS)](https://www.quantvps.com/blog/bookmap-review)
- [Hyblock Capital](https://hyblockcapital.com/)
- [Hyblock Liquidation Levels](https://academy.hyblockcapital.com/tools/liquidation-levels)
- [Quantower Release Notes](https://www.quantower.com/release-notes)
- [Quantower Charts & Analytics](https://www.quantower.com/charting-and-analytics-features)
- [TensorCharts](https://tensorcharts.com/)
- [TensorCharts Review 2026](https://tradingtoolshub.com/review/tensorcharts/)
- [ATAS Review 2026](https://tradingtoolshub.com/review/atas/)
- [Bybit Orderbook WS Docs](https://bybit-exchange.github.io/docs/v5/websocket/public/orderbook)
- [Binance Futures WS API](https://developers.binance.com/docs/derivatives/usds-margined-futures/market-data/websocket-api)
- [OKX API v5 Guide](https://www.okx.com/docs-v5/trick_en/)
