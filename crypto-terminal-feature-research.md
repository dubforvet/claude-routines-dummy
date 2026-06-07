# Recent Platform Features Worth Stealing for the Terminal

Scanned what shipped recently across the major crypto trading / analytics platforms. Filtered to items that could inspire a new feature or upgrade an existing one in our terminal — order flow, liquidations, volume profile / VWAP, heatmap / depth, chart rendering, and exchange data integrations. Skipped pure bug fixes, UI polish, and platform-locked stuff that doesn't translate.

One sentence on what they did, one on how it applies to us.

---

## TradingView (Q1 2026)

- **Brought footprint-style cluster analysis natively into the browser via premium add-ons.**
  *Apply:* Build WebGL-rendered footprint candles directly in our web terminal so users don't need a desktop app for bid/ask-per-price breakdowns.

- **Shipped an AI-powered chart analysis layer.**
  *Apply:* An AI sidebar that summarizes live order-flow context ("delta flipped negative on the VWAP retest, 3 stacked ask imbalances above") would be a clear differentiator.

---

## Coinglass — Prime tier (2026)

- **Auto-refreshing liquidation heatmap with all-coin coverage and 6 / 12 / 24-month historical ranges.**
  *Apply:* Persist our own liquidation-cluster history server-side so users can scrub across long horizons without re-querying exchanges every load.

- **Multiple selectable liquidation prediction models (Model 1 / 2 / 3).**
  *Apply:* Ship leverage-assumption presets (25x / 50x / 100x clusters) as switchable overlays instead of locking users into a single estimation model.

---

## Bookmap (2026)

- **Heatmap rendering bumped to 40 FPS for live order-book replay.**
  *Apply:* Target 30–60 FPS WebGL canvas for our depth heatmap — the current DOM-driven approach will not keep up during fast tape.

- **Filter layer that strips market-maker bot quotes to reveal "real" resting liquidity.**
  *Apply:* Add a quote-lifetime filter (hide orders living < 200 ms) as a one-click toggle on the heatmap.

- **Multibook aggregation fusing Binance + Bybit + OKX depth into a single combined heatmap.**
  *Apply:* Build an aggregated cross-venue depth layer with per-venue color tinting, instead of making users flip exchange tabs.

- **Iceberg order detection.**
  *Apply:* A passive iceberg detector that watches for replenishing prints at a single price and tags those levels on the chart automatically.

---

## Aggr.trade V4 (2026)

- **Hardware-accelerated rendering that holds up at millions of trade events per second.**
  *Apply:* Move our tape/CVD rendering off DOM and onto WebGL / OffscreenCanvas so liquidation cascades and listing pumps don't drop frames.

- **Audio alerts mapped to trade size so users can "hear" tape activity.**
  *Apply:* Optional audio layer mapping bid/ask aggression and large-print thresholds to distinct sounds — valuable for multi-monitor and away-from-screen traders.

- **Liquidation Map aggregated across exchanges.**
  *Apply:* A unified liquidation-flow ticker combining Binance, Bybit, OKX, Hyperliquid into one stream with venue-of-origin tagging.

---

## Exocharts (2026)

- **Footprint-cluster overlay rendered on top of volume profile in the same pane.**
  *Apply:* Let our volume-profile overlay optionally render per-price bid/ask split within each row, instead of forcing a separate chart.

- **Smart DOM + Smart Tape highlighting pulls, refreshes, and stacked imbalances inline.**
  *Apply:* Annotate the DOM ladder with pull/refresh badges and color-code stacked imbalances as they form in real time.

- **Trade-Size VWAP and arbitrarily anchored VWAP variants.**
  *Apply:* Offer a "whale VWAP" computed only from prints above a size threshold, plus user-anchored VWAP from any chart click.

---

## Hyblock Capital (2026)

- **Liquidation levels enriched with market-impact estimation based on current book depth.**
  *Apply:* Beyond plotting clusters, estimate "expected slippage if this level trips" so users see which liquidation zones are actually dangerous vs. easily absorbed.

- **CVD broken out by trade-size buckets.**
  *Apply:* Render CVD as a stacked line by retail / mid / whale buckets so users can see who is driving delta, not just net flow.

---

## Exchange APIs — Binance / Bybit / OKX (2026)

- **Binance: new WebSocket stream for Block Trades (large off-book prints).**
  *Apply:* Pipe the block-trades stream into our tape with a distinct visual flag so users can separate institutional prints from regular book activity.

- **Binance: SBE market data refresh cut from 50 ms to 25 ms.**
  *Apply:* Upgrade our Binance feed handler to 25 ms and expose it as a "low-latency mode" toggle — doubles our effective refresh ceiling.

- **Bybit: "All Liquidations" WebSocket replacing the throttled 1-per-second feed (now ~500 ms, every liquidation).**
  *Apply:* Swap our Bybit liquidation ingestion to the new topic immediately — the old feed was dropping the majority of liquidations on busy symbols.

- **OKX: WebSocket integrity via seqId / prevSeqId so dropped or out-of-order messages are detectable.**
  *Apply:* Add a per-venue feed-health indicator that surfaces gap detection and triggers automatic resync on discontinuities.

---

## Priority shortlist (if we only pick a handful)

1. **Bybit "All Liquidations" feed swap** — pure data quality win, low effort.
2. **Multi-exchange aggregated depth heatmap** (Bookmap Multibook idea).
3. **WebGL footprint candles in browser** (TradingView / Exocharts direction).
4. **Quote-lifetime filter on heatmap** (Bookmap MM-strip idea).
5. **CVD broken out by trade-size buckets** (Hyblock idea).

---

## Sources

- [TradingView Updates Q1 2026](https://chartwisehub.com/tradingview-updates-q1-2026/)
- [CoinGlass Prime](https://www.coinglass.com/prime)
- [Bookmap Features](https://bookmap.com/en/features)
- [Aggr.trade V4 overview](https://www.bitget.com/academy/how-to-get-started-with-aggr-trade-v3-v4-for-cryptocurrency-trading-in-2026-complete-america-guide)
- [Exocharts Features](https://exocharts.com/features.html)
- [Hyblock Capital](https://hyblockcapital.com/)
- [Binance API Changelog](https://developers.binance.com/docs/binance-spot-api-docs)
- [Bybit All Liquidation WebSocket](https://bybit-exchange.github.io/docs/v5/websocket/public/all-liquidation)
- [OKX API changelog](https://www.okx.com/docs-v5/log_en/)
