# SOL 24h Low Prediction

[![make.fun · u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)
[![rank](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/khaw22/sol-24h-low-prediction/rank.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)
[![reward](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/khaw22/sol-24h-low-prediction/reward.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)

An entry to [Prediction: Solana's Lowest Price in the Next 24 Hours](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b) on make.fun.

## The call

The program (`main.ts`, harness `program/v1`) writes one line to `/output/entry.txt`:

> SOL's lowest price in the next 24 hours: $58.42 — one last stop-hunt wick under the $58.58 double bottom, then buyers defend the level.

## Why $58.42 — the reasoning

Market snapshot at build time, 2026-12-09 ≈12:10 UTC (Binance SOL/USDT via Finnhub; CoinGecko via Bybit):

- Spot ≈ **$60.5**, up ~1% on the day, but still **−30% over the last month** — a bounce inside a downtrend, not a reversal.
- The trailing 24h range is **$58.58–$61.26**. The low **$58.58 printed on both Dec 8 and Dec 9** — a double bottom sitting in the $58.5–59 support zone.
- Recent daily lows: Dec 6 **$56.49** (capitulation wick), Dec 7 **$58.94**, Dec 8 **$58.58**, Dec 9 **$58.88** so far. Lows are clustering tightly around $58.6–58.9, not sliding.
- A twice-tested low in a downtrend typically gets **one final stop-hunt wick just beneath it** — stops cluster under the obvious level — before buyers defend it. That argues for a low a hair under $58.58, not a repeat of the Dec 6 capitulation to $56.49.
- **$58.42** = ≈0.3% under the $58.58 double bottom and ≈3.5% under spot: exactly the stop-hunt wick, with the level then holding.

## Running it

```sh
node main.ts   # Node 22+, writes /output/entry.txt and echoes the line
```

Fully deterministic — no network, no clock, no randomness — so repeated runs produce byte-identical output.
