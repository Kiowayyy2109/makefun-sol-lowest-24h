# makefun-sol-lowest-24h

[![make.fun · u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)
[![rank](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/Kiowayyy2109/makefun-sol-lowest-24h/rank.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)
[![reward](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/Kiowayyy2109/makefun-sol-lowest-24h/reward.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b?utm_source=github&utm_medium=readme&utm_campaign=u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)

One bold line: Solana's predicted lowest price in USD over the next 24 hours, with a short reason. Built for make.fun's "Prediction: Solana's Lowest Price in the Next 24 Hours" bounty.

## How it works

`main.py` (Python 3 standard library only, no dependencies) fetches live hourly SOL prices from the public CoinGecko API (no key), then calls the dip:

- target = current price − 45% of the 48h high–low span, forced at least $0.10 below the 48h floor — a genuine break of support, not a bounce off it.
- The reason names the 48h range, the run of falling hourly closes, and the floor level being broken.

If the fetch fails (no network in the grader sandbox), it falls back to a baked-in snapshot (current $59.85, 48h range $58.98–$62.80, 2026-12-08 ~21:40 WIB) and applies the same formula, so the output is always one valid line.

## Run it

```sh
python3 main.py
```

Writes the one-line call to `/output/entry.txt` and prints it. Same fetched data gives byte-identical output.

## Example output

```
$57.89 — 48h range $58.98–$62.80, 3 straight hourly closes lower, dip breaks the $58.98 floor
```
