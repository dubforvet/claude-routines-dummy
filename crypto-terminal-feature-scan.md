# Crypto trading platform feature scan — ideas for the custom terminal

Scan of recent (2026) features across the major crypto trading platforms, filtered to items that could inspire a feature — new or improved — in our custom terminal. Pure bug fixes, UI polish, and non-translatable platform quirks are skipped.

## TradingView (Q1 2026)

### Footprint-related data access in Pine Script + market-structure alerting
- **Platform:** TradingView exposed footprint-style data hooks to Pine and added more granular market-structure alert primitives.
- **Custom terminal:** Add a footprint chart mode where each candle is broken into bid/ask volume cells, with user-defined alerts on imbalance ratios and stacked imbalances at swing points.

## Coinglass

### Multi-timeframe liquidation heatmap (12h → 1y) with draggable display-range slider
- **Platform:** Coinglass lets traders pick a heatmap horizon from 12h to a full year and clamp the displayed leverage band via a slider or numeric input.
- **Custom terminal:** Build a liquidation heatmap layer with the same horizon picker, plus a slider that lets the user hide noise below an adjustable notional/leverage threshold.

### Liquidity heatmap overlaid on candlesticks with per-region volume tooltip
- **Platform:** Coinglass paints real-time order depth directly under candles and shows resting order volume on hover for any region of the heatmap.
- **Custom terminal:** Overlay depth-of-book history as a heatmap behind price, with a hover tooltip that surfaces aggregated resting size in that cell — useful for spotting walls without leaving the chart.

## Bookmap

### 40 fps heatmap with persistent order-book history
- **Platform:** Bookmap redraws the heatmap at 40 fps and preserves the historical book so traders see how liquidity migrated over the session, not just the current snapshot.
- **Custom terminal:** Render the heatmap on a GPU canvas at ≥30 fps with a ring buffer of book snapshots, so users can scrub backwards and replay how walls appeared and got pulled.

### Multibook cross-exchange aggregation (Binance + Bybit + OKX + …)
- **Platform:** Bookmap's Multibook stacks order-book data from multiple venues into a single combined heatmap.
- **Custom terminal:** Add an "aggregate venues" toggle that sums depth from selected exchanges into one synthetic book, with per-venue tint so origin is still visible.

### Iceberg detection, large-lot tracker, imbalance indicator, MM-bot filter
- **Platform:** Bookmap ships separate detectors for icebergs and large prints, and a filter that hides repetitive market-maker layering noise.
- **Custom terminal:** Add a "real liquidity" mode that filters out repeatedly cancelled MM orders and tags icebergs / large lots in the tape with a distinct marker.

## Aggr.trade (V4, 2026)

### Hardware-accelerated tape handling millions of events/sec
- **Platform:** Aggr V4 added hardware acceleration so the live tape and aggregator stay smooth under extreme event rates.
- **Custom terminal:** Move tape/print rendering to WebGL (or a worker + canvas) so the UI doesn't stall during liquidation cascades or thin-book spikes.

### Live trade bubbles + CVD + liquidation overlay
- **Platform:** Aggr's flagship view combines bubble-sized prints, cumulative volume delta, and a liquidation overlay in one chart.
- **Custom terminal:** Offer a single composite view layering bubble prints, CVD ribbon, and a liquidation marker series, with per-layer opacity and exchange filters.

### Whale-only filter (≥ $100k prints)
- **Platform:** Aggr lets users mute small trades and only display prints above a USD threshold.
- **Custom terminal:** Add a notional-threshold filter on the tape and chart, configurable per pair, so big-money flow stands out without manual scanning.

### Velocity-based audio alerts
- **Platform:** Aggr triggers custom sounds when trade velocity (events per unit time) spikes above a threshold.
- **Custom terminal:** Add a "velocity" trigger type to the alert engine — fires when prints/sec or USD/sec crosses a user-set rate — with optional sound.

## TensorCharts

### GPU-accelerated order-book depth heatmap
- **Platform:** TensorCharts uses GPU rendering to display resting depth as a smooth real-time heatmap, including spoofing pull-and-replace patterns.
- **Custom terminal:** If we don't already, target a GPU-rendered depth heatmap with sub-100 ms update latency so spoofing artifacts are visible.

### Counter's Ratio + Delta Divergences + Volume Clusters on footprint
- **Platform:** TensorCharts layers buy/sell counter ratios and delta-divergence markers on top of footprint candles, plus volume clustering.
- **Custom terminal:** On top of footprint mode, add a delta-divergence detector (price HH but delta LH, etc.) and auto-cluster high-volume nodes into visible POC bands.

## OKX API (June 2026)

### TLS-only WebSocket with seqId / prevSeqId integrity validation (checksum deprecated June 23, 2026)
- **Platform:** OKX moved book updates to seqId/prevSeqId chained validation, replacing the legacy checksum field.
- **Custom terminal:** Update the OKX adapter to validate seqId/prevSeqId on every delta and trigger an automatic snapshot resync on any gap — drop checksum code before the deprecation.

### Signal Clone (Order Sharing) via WebSocket
- **Platform:** OKX launched a copy-trading / signal-sharing channel over public, private, and business WS endpoints.
- **Custom terminal:** Optional "shadow a signal" pane that subscribes to a shared signal stream and visualizes the signaller's fills inline with our own — read-only, no auto-exec.

## Binance API (2026)

### SBE market-data stream cadence: 50 ms → 25 ms
- **Platform:** Binance halved the update interval on Simple Binary Encoding market-data streams as of May 2026.
- **Custom terminal:** Switch the Binance adapter to SBE 25 ms streams for depth/trades to feed the heatmap and CVD with finer-grained ticks.

## Laevitas

### Unified WS/REST across Binance, Deribit, Hyperliquid (funding, OI, liquidations, options Greeks)
- **Platform:** Laevitas exposes a normalized multi-venue feed for derivatives data — same schema across exchanges.
- **Custom terminal:** Build (or borrow this pattern for) a normalization layer so funding, OI, and liquidation series from each venue land in identical schemas, making cross-venue overlays trivial.

## Hyperliquid

### Leading perp DEX by activity (~$172B 30d perp volume, $9B+ OI in 2026)
- **Platform:** Not a "feature" per se — Hyperliquid is now a top-tier perp venue most desktop tools (TradingView, Velo) still under-integrate.
- **Custom terminal:** Promote Hyperliquid to a first-class exchange integration (book, trades, funding, liquidations) — being early on this is a real differentiator vs. TradingView/Velo.

---

## Sources

- [TradingView Q1 2026 updates](https://chartwisehub.com/tradingview-updates-q1-2026/)
- [Coinglass Liquidation Heatmap](https://www.coinglass.com/pro/futures/LiquidationHeatMap)
- [Coinglass Liquidity Heatmap guide](https://www.coinglass.com/learn/liquidity-heatmap-en)
- [Bookmap 2026 Review (QuantVPS)](https://www.quantvps.com/blog/bookmap-review)
- [Bookmap Features](https://bookmap.com/en/features)
- [Aggr V4 (Bitget Academy)](https://www.bitget.com/academy/12560603860224)
- [TensorCharts](https://www.tensorcharts.com/)
- [OKX API changelog](https://www.okx.com/docs-v5/log_en/)
- [Binance Spot API docs](https://developers.binance.com/docs/binance-spot-api-docs)
- [Laevitas](https://www.laevitas.ch/)
- [Hyperliquid stats 2026 (Datawallet)](https://www.datawallet.com/crypto/hyperliquid-statistics)
