# Crypto trading platform features (2024-2026) — inspiration brief for the custom terminal

Recent platform features filtered to the six buckets relevant to the custom terminal. Each entry: what shipped, and how it could apply.

## 1. Order flow visualization

- **TradingView — Footprint Table Summary**: Oct 17, 2025 added a per-bar stats table beneath footprint charts exposing 15 metrics (volume, volume Δ%, delta, HL range, futures OI high/low). Pair a footprint pane with a synced row-per-bar table so traders can scan delta/OI/volume without hovering, and route the same struct to CSV export and alert rules.
- **TradingView — Footprint Imbalance Alerts**: Nov 20, 2025 shipped native alerts for buy/sell imbalance, stacked imbalance, volume delta thresholds, and total buy/sell volume. Encode "diagonal bid-vs-ask ratio crossing N times consecutively" as a first-class alert primitive in the rules engine instead of forcing users to write Pine-style scripts.
- **Hyblock — Trade-size bucketed CVD**: CVD split by notional buckets across 10+ exchanges, separating retail-size flow from whale-size flow on the same chart. Stratify CVD into <$10k / $10k–$100k / >$100k cohorts so divergence between whale and retail flow is visible at a glance.
- **Velo — OI-Normalized CVD + OIWAP + Tape-speed**: Market view normalizes CVD by aggregated OI and ships OIWAP (open-interest-weighted price) plus a tape-speed indicator (prints/sec). Normalize CVD by OI so the signal is scale-invariant across coins, and ship OIWAP as a sibling to VWAP with a prints-per-second tempo indicator.
- **ATAS — Delta Divergence widget + decoupled Bid/Ask Tape**: v8.0.12 (Feb 2026) added a multi-timeframe price-vs-delta divergence watcher (5s–20m) and decoupled the tape from the chart frame rate. Build a sidecar widget that scans multiple TFs for delta/price divergence and a fast tape on its own render loop so chart redraws don't throttle it.
- **Aggr.trade — VWAP-of-cluster in the trade tape**: v3.6.2 (Sep 2024) renders the VWAP of grouped aggregated prints instead of "last." A trade tape should aggregate prints by side/window and display VWAP of the cluster — far better signal for whale sweeps than the raw last tick.

## 2. Liquidation tracking

- **Coinglass — Liquidation Heatmap/Map overlaid on price in Legend**: May 2025 launched the Legend charting suite; Aug 1, 2025 added forward-projected liquidation cluster zones directly on candles. Compute cluster bands from leverage/OI/funding and render as semi-transparent magnet zones on the chart — usable both as a visual layer and proximity-based alert triggers.
- **Bybit — `allLiquidation.{symbol}` websocket**: Feb 20, 2025 launched a 500 ms stream emitting every liquidation across USDT/USDC/Inverse, replacing the throttled 1-per-second-per-symbol feed. Drives an accurate cascade detector and cluster heatmap — previously impossible because the throttled stream dropped most events.
- **Hyperliquid — Public liquidation WS + `liquidatable` accounts query**: Native WS emits coin/price/size/side and `WsUserEvent` liquidation payloads; info REST exposes an `liquidatable` accounts list. Ingest the stream directly for a live "liquidation tape" panel and use the `liquidatable` snapshot for an "at-risk" sidebar — no aggregator required.
- **Hyblock — Anchored Liquidation Levels API (Jun 2025)**: New `/anchoredLiqLevelsCount` and `/anchoredLiqLevelsSize` endpoints expose cluster build-up anchored to events. Mirror anchored-VWAP UX — let users anchor to a swing high/low and visualize liquidation buildup since that pivot.

## 3. Volume profile / VWAP

- **Hyblock — Open Interest Profile (multi-period)**: Reworked to support daily/weekly/monthly/quarterly/max lookbacks with precision-based aggregation — a horizontal profile of OI by price. Add an OI-by-price profile alongside the volume profile; clusters of OI at price often act as stronger S/R than raw volume nodes.
- **Velo — Options page with Deribit DVOL + Greeks denomination toggle**: Prices contracts against perp/dated/interpolated futures, surfaces DVOL, and toggles delta/gamma/vega between coin and USD. For a derivatives-heavy terminal, a Greeks panel with denomination toggle and interpolated-future underlying is critical for accurate hedging math.

## 4. Heatmap / order book depth

- **Hyperliquid — `bbo` topic + L4 individual-order WS (zstd-compressed)**: 2025 added a low-bandwidth top-of-book channel alongside L2; providers expose an L4 per-order stream with ~70% bandwidth reduction. Combine cheap `bbo` for the inside quote with L4 for true per-order resting size — enables iceberg/spoof detection L2-only feeds can't show.
- **ATAS — MBO indicator + SmartDOM Pulling/Stacking modes**: v7.0.9 (May 2025) introduced per-order MBO visualization and three DOM modes isolating pulling, stacking, or both. Render queue position and order-level animations directly in the DOM column to expose pulling/stacking spoof patterns.
- **ATAS — Heatmap Stage 2 with drawing objects**: v8.0.14 (May 2026) made the heatmap a first-class pane with dedicated drawing objects and RAM optimization. Treat the heatmap as a chart pane that supports annotations and persistent drawings, not a static background.
- **Bookmap — MBO Bundle (Stops & Icebergs, Liquidity Tracker Pro, Tradermap Pro)**: 2024–2025 iterations sharpened MBO-driven iceberg, stop-run and stacking detection against CME MBO feeds. Build an analogous detector layer over crypto MBP-1/MBP-10 + trade prints that annotates the heatmap with iceberg refills, stop runs, and stacking patterns.
- **Quantower — DOM Surface aggregation + bid/ask totals with alerts**: Market depth gained "aggregate size by price" with cumulative coloring and threshold alerts. Bake liquidity-bucket aggregation and wall-build-up alerts into the DOM widget so users don't need custom indicators.
- **Binance & Bybit — RPI parallel order books**: Binance shipped `<symbol>@rpiDepth@500ms` + REST on Nov 25, 2025; Bybit added an RPI Orderbook WS (Jul 15, 2025) and REST (Sep 18, 2025). Render two depth layers on the heatmap (standard book vs RPI book) so users can see where price-improvement liquidity is actually resting and route accordingly.
- **OKX — `books-elp` / `books-elp-all` websocket channels**: Nov 26, 2025 added Enhanced Liquidity Program quotes as a separate channel; June 2, 2026 consolidates non-ELP and tradeable ELP into one stream. Visualize institutional ELP depth as a distinct heatmap layer so users see executable institutional liquidity vs the public book.

## 5. Chart rendering improvements

- **TradingView — Volume Footprint with Profile and Ladder display modes**: Mar 14, 2025 shipped pluggable rendering modes (Profile = cell width proportional to volume; Ladder = highlight only the max-volume cell per row). Build the footprint renderer with pluggable display modes so the same per-level aggregation re-skins as bid/ask, delta, profile-width, or ladder without re-aggregating ticks.
- **ATAS — Multithreaded OpenGL Skia 4.0 renderer**: Rolled into the 7.x line to cut CPU load during peak tape on heavy footprint/heatmap workspaces. Inform the renderer choice (Skia/WGPU multithreaded) so footprint and heatmap panes stay smooth under HFT-level tape rates.
- **Exocharts — 16 GB → 250 MB RAM on heavy workspaces (~98.5% cut)**: 3.5 desktop line reworked storage of multi-chart workspaces plus reorderable DOM columns and Pre-Load Background Tabs. Adopt lazy/streaming data structures for footprint and heatmap panes so opening many symbols doesn't blow the heap.
- **Aggr.trade — Per-bar `lastTradeTimestamp` on chart renderer**: v3.6.0 (Jun 2024) refactored the renderer to track per-bar last-trade timestamps, enabling sub-bar precision for delta/CVD overlays. Bake per-tick timestamps into the candle model from day one — it's a prerequisite for footprint, tick-imbalance, and accurate intra-bar CVD.

## 6. Exchange data integrations

- **TradingView — Native Binance/Bybit/OKX derivatives indicators**: Aug 29, 2025 shipped funding rate, liquidations, long/short ratio (accounts and %), and OI as built-in indicators across the three exchanges. Treat funding, OI, and liquidations as first-class series in the data layer so they overlay any chart and feed alerts/screeners without bespoke per-exchange plumbing.
- **Coinglass — API V4 unified schema (L2/L3 depth, liquidation WS, OB heatmap history)**: V4 unifies derivatives/options/spot/ETF/onchain data and adds Futures Trade Order, Liquidation Order WS, Orderbook Heatmap history, and L2/L3 depth endpoints. Standardize the market-data abstraction around a Coinglass-style normalized schema so adding a venue is config, not a new pipeline.
- **Binance — Options OI websocket + `X` trade-type field on trade streams**: Per-expiry options OI streams plus an `X` field tagging each print by category (market/RPI/block/liquidation-derived). Color the tape by print category, exclude synthetic prints from VWAP, and power an options-flow panel with live OI build-up by strike/expiry.
- **OKX — `open-interest` WS channel (3 s push)**: Dedicated per-instrument OI stream across swaps/futures/options. Drives live OI deltas under the price chart (OI ladder for perps, OI-by-strike for options) without polling REST.
- **Bybit — `insurance` WS (1 min cadence) + `ADL Alert` WS**: May 23, 2025 added an insurance-pool stream; Sep 23, 2025 added an ADL-alert topic with matching REST. A risk panel can show insurance drawdown live and pop ADL warnings on the user's positions during cascades — typically only on the exchange's native UI.
- **Hyperliquid — Candle WS + info endpoint funding/OI/liquidatable**: `candle` topic streams full OHLCV with trade-count `n`; info REST exposes funding history, OI, and `liquidatable` accounts. Power the chart, funding strip, and "at-risk accounts" panel from a single venue's native API with no third-party vendor.

## Cross-cutting themes

- **RPI / institutional-tagged liquidity is the new public book layer.** Binance, Bybit, and OKX all shipped separate "retail-improvement" or "institutional ELP" book streams in 2025–26 — heatmaps need to render multiple depth layers, not one.
- **Funding rate and OI are graduating from settlement events to first-class indicator series.** TradingView, Velo, Hyblock, Freqtrade, Quantower, and OKX/Binance all moved in this direction — treat them like EMAs that can be joined, charted, and used in alerts.
- **Liquidation feeds went from rumor to real-time.** Bybit `allLiquidation`, Hyperliquid's native WS, and Coinglass's projected cluster heatmaps mean cascade detection is now a baseline expectation, not a power-user feature.
- **Hyperliquid is the new "default perp venue" in every integration list.** Aggr, Quantower, Hummingbot, and Coinglass all added Hyperliquid in 2025 — a new terminal should ship Hyperliquid at parity with Binance/Bybit/OKX.
- **Per-event sequence IDs are the silent enabler.** Bybit `seq`, OKX `seqId`, and Binance's `X` trade-type field unlock lossless tape reconstruction — designs that ignore them can't build reliable footprint or CVD.
