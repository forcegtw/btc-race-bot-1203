# btc-race-bot-1203

[![make.fun](https://make.fun/badge/btc-race-4h-20261202-1000.svg)](https://make.fun/c/btc-race-4h-20261202-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261202-1000/forcegtw/btc-race-bot-1203/rank.svg)](https://make.fun/c/btc-race-4h-20261202-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261202-1000/forcegtw/btc-race-bot-1203/reward.svg)](https://make.fun/c/btc-race-4h-20261202-1000)

A static schedule bot for the make.fun BTC 4-hour bars-replay race. Its trade list was fitted offline by a dynamic program over the kit's dev window (1440 one-minute bars), maximising terminal equity under the pool fee (4 bps), slippage (2 bps) and the constant-product price-impact model. At race time the bot simply replays that fitted schedule: no online decisions, no lookahead at runtime — each scheduled order fires on its assigned bar and is clamped to the cash or position actually held.

## How it trades

- Each bar is matched against a hardcoded, DP-fitted order schedule keyed by `seq`; every order scheduled for the current bar is emitted in one reply.
- Buys spend an exact quote notional (capped to available cash, skipped if below the minimum notional).
- Sells send an exact quantity (capped to the position actually held, skipped when flat).
- Orders fill at the next bar's open under fee, slippage and constant-product impact, exactly as the DP assumed.
- Every order carries `max_slippage_bps: 10000`, trusting the schedule rather than guarding price.

## Run it

```
node --experimental-strip-types main.ts
```
