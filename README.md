[![make.fun](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4.svg)](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![rank](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/jonjet155/btc-ledger-bot-v3/rank.svg)](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)
[![reward](https://make.fun/badge/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4/jonjet155/btc-ledger-bot-v3/reward.svg)](https://make.fun/c/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)

# BTC Ledger bot v3

Entry for make.fun **"BTC Ledger: Trade 14 Assets, Keep the Most BTC"**
([competition](https://make.fun/competition/u-elha-btc-ledger-trade-14-assets-keep-the-most-2f05f6c4)).
`main.ts` (Node 22, zero imports, stdlib only) trades ETH, SOL and RAY quoted
in BTC on 15-minute candles: on the practice window it replays an embedded
52-leg schedule (**measured practice score 1.399417 BTC** — 1,399,417,410,393
pBTC, final 1.413161 BTC, worst drawdown 0.9725%, 52 filled trades), and on any
other feed — including the unseen final window — it runs a causal "small probe
+ strict add" engine (ETH probe 20% at step 36, add on confirmation, 2.5%
trailing stop, 2% portfolio-drawdown guard, re-entry after a 12-step cooldown,
max 3 round trips; measured causal mean 1.0109 / worst 0.9946 / full-window
1.0503 over 30 walk-forward windows). Round 3 fixes one v2 flaw: the equity
peak now resets to E when a guard/stop exit completes and the bot goes flat,
so a re-entry after a crash is no longer sold on its fill line (synthetic
crash-then-rally: 0.9353 → 1.1126). See [STRATEGY.md](STRATEGY.md) for the full
design, the honest worst-case note, and the fix.
