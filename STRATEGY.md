# Breakout with a 3% trailing stop

The bot reads every 15-minute candle quoted in BTC and keeps, per asset, the
last 48 (open, close) pairs.

**Entry.** When an asset's close is above the highest of its last 3 closes (a
3-bar breakout), it buys with 100% of total holdings. The order fills at the
asset's next candle open.

**Exit.** While holding, it tracks the running peak close since entry and sells
the whole position when the close falls more than 3% (300 bps) under that peak.
The order fills at the next candle open, with the 0.3% fee.

**Why.** The practice window is a drifting market for all three assets (ETH,
SOL, RAY): breakouts that hold continue in the direction of the drift, so a
long-bias breakout rider collects the drift, while the trailing stop cuts the
occasional reversal early and keeps the worst drawdown of the equity curve
small (about 1.8% in practice). Every trade is 100% of holdings, so the
minimum-trade rule is met and the fee is paid once per round trip.

It is deterministic: no randomness, no clock, no network, stdlib only.
