:triangular_flag_on_post: :triangular_flag_on_post: :triangular_flag_on_post: - Marketplace contract takes 10% commission from all rewards transferred to the seller. Read more in [[Money Flow#Commissions]]

# Without commissions

Marketplace tracks internal balances of each profile. It is done to simplify code and cut down gas fees by chunking withdrawal transactions.
Any profile can withdraw all available balance at any moment.

Whenever a bid is placed on the lot rewards redistribution happens. 
- First, previous bidder receives amount equal to previous bid amount
- Nest, the seller receives the rest of the next bidder bid

This way, the bidder always receives back paid money, and the seller always has money paid by the latest bidder.

Example:
Let's say profile `bob` sells lot `alice` with buy now price of 40 NEAR and profiles `carol` and `dan` are the bidders.
For simplicity let's assume user balances were:

| Name  | External balance | Internal balance | Total balance |
|-------|------------------|------------------|---------------|
| Alice | 0                | 0                | 0             |
| Bob   | 0                | 0                | 0             |
| Carol | 100              | 0                | 100           |
| Dan   | 100              | 0                | 100           |

`carol` makes the first bid of 12 NEAR. All money go to `bob`, the seller.

| Name  | External balance | Internal balance | Total balance |
|-------|------------------|------------------|---------------|
| Alice | 0                | 0                | 0             |
| Bob   | 0                | 12 (+12)         | 12 (+12)      |
| Carol | 88 (-12)         | 0                | 88            |
| Dan   | 100              | 0                | 100           |

Next, `dan` places bid of 17 NEAR. `carol` receives previous bid of 12 NEAR, and `bob` receives the remaining 5 NEAR, having 17 NEAR in total.

| Name  | External balance | Internal balance | Total balance |
|-------|------------------|------------------|---------------|
| Alice | 0                | 0                | 0             |
| Bob   | 0                | 17 (+5)          | 17 (+5)       |
| Carol | 88               | 12 (+12)         | 100 (+12)     |
| Dan   | 83 (-17)         | 0                | 83 (-17)      |

Next, `carol` makes final bid of 40 NEAR. Dan receives back previous 17 NEAR bid, seller receives extra 23 NEAR.

| Name  | External balance | Internal balance | Total balance |
|-------|------------------|------------------|---------------|
| Alice | 0                | 0                | 0             |
| Bob   | 0                | 40 (+23)         | 40 (+23)      |
| Carol | 48 (-40)         | 12               | 60 (-40)      |
| Dan   | 83               | 17 (+17)         | 100 (+17)     |

Auction finishes, `carol` paid 40 NEAR for awesome domain name `alice`. `bob` received 40 NEAR for the lot. Dan has same balance as in the beginning.

Note that everyone is free to claim rewards at any point of the auction, and convert internal balance into exxternal (real amount on the wallet. Let's assume that now everyone claims the rewards:

| Name  | External balance | Internal balance | Total balance |
|-------|------------------|------------------|---------------|
| Alice | 0                | 0                | 0             |
| Bob   | 40 (+40)         | 0 (-40)          | 40 (=)        |
| Carol | 60 (+12)         | 0 (-12)          | 60 (=)        |
| Dan   | 100 (+17)        | 0 (-17)          | 100 (=)       |

See [[Marketplace contract]] for technical contract overview.

# Commissions

Marketplace contract takes fixed percentage commission from all money transferred to the seller.
The commission is used to pay for storage used for contract operation
and reward bidders for participation (those whose-bids were outbid)
This commission is used **EXCLUSIVELY** for contract sustainability, the creators **DON'T** take any profit from this commission.

Contract configurable commission parameters:

- seller_rewards_commission - commission subtracted from money that are being paid to the seller. Fixed percentage value.
- prev_bidder_commission_share is share of commission taken from seller that goes to previous bidder as an extra reward.
- bid_step: minimum relative increase for a bid.

Example: suppose the following config values
```
{
  seller_rewards_commission: { num: 1, denom: 10 }, // 10%
  bid_step: { num: 1, denom: 5 }, // 20%
  prev_bidder_commission_share: { num: 1, denom: 2 } // 50%
}
```

Let's apply this commission to previous example. This time we don't care about whether the balance is internal or external.

Carol pays the first bid: there is no previous bidder, so all commission goes to the marketplace account.

| descritpion \ account | Alice | Bob   | Carol | Dan | Marketplace |
|-----------------------|-------|-------|-------|-----|-------------|
| Bid                   |       | +12   | -12   |     |             |
| Commission            |       | -1.2  |       |     | +1.2        |
| Total                 |       | +10.8 | -12   |     | +1.2        |
|                       |       |       |       |     |             |

Second bid by by Dan: prev bidder account is carol, it receives share of commission taken from seller

| descritpion \ account  | Alice | Bob   | Carol  | Dan | Marketplace |
|------------------------|-------|-------|--------|-----|-------------|
| Initial balances       |       | +10.8 | -12    | 0   | 1.2         |
| Bid                    |       |       |        | -17 |             |
| Return prev bid        |       |       | +12    | -12 |             |
| Bid increase to seller |       | +5    |        | -5  |             |
| Seller commission      |       | -0.5  |        |     | +0.5        |
| Prev bidder reward     |       |       | +0.25  |     | -0.25       |
| Total diff             |       | +4.5  | +12.25 | -17 | +0.25       |
| Final balance:         |       | +15.3 | +0.25  | -17 | +1.45       |

Third bid by carol again: dan receives back previous bid plus share of commision:

| descritpion \ account  | Alice | Bob   | Carol  | Dan    | Marketplace |
|------------------------|-------|-------|--------|--------|-------------|
| Initial balances       |       | +15.3 | +0.25  | -17    | +1.45       |
| Bid                    |       |       | -40    |        |             |
| Return prev bid        |       |       | -17    | +17    |             |
| Bid increase to seller |       | +23   | -23    |        |             |
| Seller commission      |       | -2.3  |        |        | +2.3        |
| Prev bidder reward     |       |       |        | +1.15  | -1.15       |
| Total diff             |       | +20.7 | -40    | +18.15 | +1.15       |
| Final balance:         |       | +36.0 | -39.75 | +1.15  | +2.6        |

This time initial balances are zero for easier tracking.

With this commission scheme, each bidder either wins the lot, or gets his money back plus some guaranteed increase, equal to:
```
bid * bid_step * seller_rewards_commission * prev_bidder_commission_share
```

For the first bid of 12 near guaranteed reward was:
```
12 * 0.2 * 0.1 * 0.5 = 12 * 1% = 0.12
```

But the actual reward was bigger because next bid was bigger than minimum required next bid (12 + 12 * 0.2 = 14.4).