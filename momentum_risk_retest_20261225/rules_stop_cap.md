# Rules for the 15% maximum stop, written before the run

Written 25 December 2026, after the risk-sized retest (`../risk_sized_retest_20261225/`) and before any capped run.

## Why

In the retest, 3 daily ranges could mean a stop 45% below the buy price after a crash, and one stop fell below zero. Nobody would place such a stop.

## The one change

Stop distance = the smaller of the retest's distance and 15% of the buy price. The buy price is the next morning's open. This applies to the new stop and its two neighbours, for every idea, and to the random comparison stocks. The old design and the "no stop" run stay as they were.

Position size follows as before: a loss at the stop costs about 1% of the account, with no position above 10%.

Everything else is unchanged: corrected prices, signals, holding time, exits on locked days, costs, the seven checks and the pass marks. Only 15% is run. No other cap value will be tried.

## What this can show

The cap was chosen after seeing results on this history, so it makes trades practical and adds no proof that an idea works. If results get worse, the cap is still reported as run.

## Results (added after the run; the rules above were not changed)

| Version | Growth a year / worst fall, no cap | With 15% cap | Checks passed, no cap to cap | Verdict |
|---|---|---|---|---|
| Steady momentum, monthly | 14.3% / -40% | 12.5% / -42% | 7 to 7 | Follow new signals |
| Steady momentum, weekly | 16.8% / -49% | 16.4% / -57% | 7 to 7 | Follow new signals |
| Plain momentum | 12.4% / -54% | 9.6% / -61% | 7 to 3 | Drop |
| Jumpy momentum | 5.1% / -50% | 4.0% / -60% | 2 to 1 | Drop |
| One-year momentum | 9.8% / -37% | 9.7% / -38% | 6 to 6 | Watch |
| Loud drop, high delivery | 3.4% / -39% | 2.8% / -37% | 2 to 3 | Drop |
| Heavy volume, high delivery | 6.7% / -25% | 6.8% / -25% | 6 to 6 | Watch |
| Heavy volume, low delivery | 2.9% / -19% | 3.0% / -19% | 3 to 3 | Drop |

Run with `scripts/run_cap.py run_idea <code>`, then `luck <code>` and `score`.

Known flaw, inherited from the retest: the per-trade averages include recent trades that hit the stop while their holding time was still running, and leave out those still open. This understates steady momentum's lead by about 0.2 points. Account results value open positions at the last price and are not affected.
