# Rules for the risk-sized retest

Written 25 December 2026, after the prices were corrected and before any test ran on them. Any later change goes in "Changes after the first run" at the bottom, with its reason.

## Why this retest

The earlier studies gave every trade the same share of the account and reported percent per trade. That hid how far away the momentum stop was: about 23% below the buy price on a typical trade. This retest sizes each position by what it can lose.

## What had already been seen

On 24 December 2026 I tried several stops and account settings on the old, uncorrected trades. The main settings below were picked after seeing those numbers, so this history cannot prove them. It can only show whether they survive corrected prices, realistic exits and a fair comparison. New signals from January 2027 are the real test.

## Price corrections

- Demergers and schemes in the exchange record since 2010, where the price opened more than 5% lower (or more than 22% higher): earlier prices are scaled so the holder neither gains nor loses overnight. In real life the holder receives shares in the new company.
- False steps, where official traded prices show no such move: same scaling.
- Companies stored under two names are kept once.
- Breaks over 22% before 2010 have no local record to check. Prices stay as they are, and the stock cannot be bought for the next 252 trading days.
- Large real moves stay, for example YESBANK in March 2020.

The price files themselves are not changed. The corrected copy lives in `cache/`.

## Buy rules, unchanged from the earlier studies

Signal at the close, buy at the next open. 60-day median turnover at least Rs 10 crore, price at least Rs 20, 252 days of history.

| Code | Idea | When | Hold |
|---|---|---|---|
| S4a | Steady momentum, monthly. Main momentum version | First trading day of the month | 63 days |
| S4w | Steady momentum, weekly | First trading day of the week | 63 days |
| N0 | Plain momentum, monthly | First trading day of the month | 63 days |
| S4b | Jumpy momentum, monthly | First trading day of the month | 63 days |
| S4c | One-year steady momentum, monthly | First trading day of the month | 63 days |
| S2_lh | Loud drop with high delivery. Main version | Daily | 21 days |
| S3b | Heavy volume, flat price, high delivery. Main version | Daily | 21 days |
| S3c | Heavy volume, flat price, low delivery | Daily | 21 days |

## Stops

"Daily range" is the 14-day average true range on the signal day, measured down from the buy price.

| Idea | Old stop | New main stop | Neighbours, to check the choice is not a fluke |
|---|---|---|---|
| Momentum | 50-day low | 3 daily ranges | 2.5 and 4 |
| Loud drop | 2 daily ranges | 2 daily ranges, unchanged | 1.5 and 3 |
| Heavy volume | Low of the signal day | 3 daily ranges | 2.5 and 4 |

"No stop" is also run at trade level, for comparison only.

## Exits

- A gap below the stop fills at the open.
- If the sale falls on a day when the stock traded at one price all day and was down, nobody was buying. The sale waits for the next day that is not locked and fills at that day's open.
- A stock at one price all day cannot be bought.

## Position size and account

- Rs 10 lakh, whole shares, no borrowing, 0.15% cost on each side. Idle cash earns nothing.
- **New sizing:** the loss at the stop is 1% of the account. No position above 10% of the account, at most 30 stocks. New buys at most 10 a month for monthly ideas and 3 a week for the weekly idea.
- **Old sizing:** 10 equal positions, at most 4 new a month for monthly ideas and 1 a week for the weekly idea.
- **Control:** 20 equal positions, at most 7 new a month or 2 a week. It shows how much comes from holding more stocks.
- Each stop is run with each sizing, so the effects can be told apart.
- Risk of 0.5% and 1.5% is run as a check.

## Comparisons

- **Trade level:** 10 random easily traded stocks from the same day, with the same stop rule and holding time. The lead is the trade's result minus their average. The likely range is 90%, from reshuffling whole months.
- **Account level:** 100 accounts that buy random easily traded stocks on the same dates, with the same stop rule and sizing.
- The Nifty 500 price index.

## Periods

Momentum: 2006 to 2015 and 2016 to 18 December 2026. Loud drop and heavy volume need delivery data, so: 2014 to 2019 and 2020 to 18 December 2026. Sideways periods are reported as well.

## Question 1: is the new design better than the old one?

New stop and new sizing against old stop and old sizing. **Better** needs both of these in both halves of the history:

1. The worst account fall is at least 5 points smaller.
2. Growth a year is no more than 1 point lower.

Meeting them in one half only is **mixed**. Anything else is **no better**. For the loud drop the stop is unchanged, so this tests sizing alone.

## Question 2: is the idea worth following with new signals?

Seven checks on the new design:

1. The average lead over random stocks is above zero, and its 90% range excludes zero, over the full history.
2. The lead is above zero in both halves.
3. The lead stays above zero without the best 10 stocks.
4. The average trade still makes money at double the cost (0.60% a round trip).
5. The lead is above zero at both neighbouring stops.
6. The account grows faster than 95 of the 100 random accounts over the full history.
7. The account grows faster than the Nifty 500 over the full history.

All seven: **follow new signals**. Five or six: **watch**. Four or fewer: **drop**.

## Limits known in advance

- Failed companies are mostly missing from the data, which flatters buying in general. The random-stock comparison shares that flaw, so leads are fairer than raw growth.
- Eight versions are tested, so one good result can be luck.
- No tax and no dividends, in the accounts or in the index.
- A daily bar cannot show whether a stock was locked for only part of a day.

## Changes after the first run

The rules above were not changed. Two checks were added on 25 December 2026 after seeing the first results, and neither affects a verdict:

- **Luck check** (`luck.py`): 200 paired accounts that each miss 20% of signals at random, old design against new, because one account's path depends on which signals it happens to catch.
- **Price fix effect** (`fix_effect.py`): the same rules on the prices as stored, to show what the corrections changed.
