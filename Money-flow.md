Marketplace contract takes fixed percentage commission from money paid to the seller.
Those money are used to reward bidders for participation and pay for contract storage.
Let's review money flow with zero commissions first.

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

More technical overview can be found in [[Marketplace contract]]