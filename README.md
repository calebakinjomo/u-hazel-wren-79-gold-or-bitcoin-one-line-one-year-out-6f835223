# Gold or Bitcoin: One Line, One Year Out

[![make.fun](https://make.fun/badge/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223.svg)](https://make.fun/bounty/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223)
[![rank](https://make.fun/badge/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223/calebakinjomo/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223/rank.svg)](https://make.fun/bounty/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223)
[![reward](https://make.fun/badge/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223/calebakinjomo/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223/reward.svg)](https://make.fun/bounty/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223)

Entry for the [make.fun bounty "Gold or Bitcoin: One Line, One Year Out"](https://make.fun/bounty/u-hazel-wren-79-gold-or-bitcoin-one-line-one-year-out-6f835223).

## What it does

`main.ts` reasons about the store-of-value question from structured data — a
pick, a supply mechanism with figures, an implication, and the named risk to
the pick — scores candidate phrasings, and composes the strongest one-line
entry that fits the 1–140 character gate. The entry is generated at runtime
and written to `/output/entry.txt`.

## The entry

> Bitcoin: post-halving issuance trails gold's ~1.5% yearly mine supply, so scarcity favours it — if ETF flows reverse, volatility bites.

The case: after the April 2024 halving, Bitcoin's new supply grows at ~0.85%
a year and falling, below gold's ~1.5% yearly mine-supply growth — the
issuance race now favours Bitcoin. The honest risk over a single year is not
dilution but demand: ETF inflows can reverse, and Bitcoin's volatility then
bites far harder than gold's.

## Run it

```sh
node main.ts
cat /output/entry.txt
```

Requires Node 22.18+ (TypeScript runs as-is).
