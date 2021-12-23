This document describes lifecycle of a lot in NameHub auction.

## Glossary

- Lot - an account that is being offered at an auction
- Profile - an account performing actions on the Lot.
- Seller - profile that "owns" the Lot and receives rewards after it is sold
- Bidder - profile that places Bid on the Lot in order to acquire it after the auction ends.
- Buyer - the Bidder that wins auction by meeting ending conditions.
- Bid - payment made by a Bidder for specific Lot.
- Withdrawal - removal of the Lot from auction by Seller's request.
- Reserve price - minimal price that the Seller accepts for the Lot. The Bid amount can not be lower than Reserve price.
- Buy now price - minimal price that the Bidder must bid to instantly win the auction and claim the Lot.
- Locking - transfer of control over the Lot to the marketplace account for the duration of auction.
- Claiming - transfer of control over the Lot to designated owner (auction winner in case of successful sale or Seller in case of withdrawal)

## Lot lifecycle

- Seller offers the Lot on the marketplace, specifying configurable parameters:
  - auction duration
  - reserve price
  - buy now price
- Potential Bidders view list of Lots currently on sale
- Bidders place higher bids on the Lot one after another. After each bid the Buyer immediately receives rewards to internal balance.
- Auction ends and auction winner is determined.
- Auction winner claims the Lot, all data necessary for auction process is cleaned up.

## Determining auction winner.

Auction winner is:
- the first bidder to place bid with amount higher than buy now price,
- the latest bidder at the moment of auction end, in case buy now price was not reached.
- There is no winner in case there were no bets at the the moment of auction end.
  In this case seller can claim back the lot and put it on auction again.

## Control transfer

To ensure that buyer will receive control of the account after the sale, we require lot account transfer control over it to the marketplace contract. This is done by deploying special "escrow" contract and removing all access keys. After the winner is determined, marketplace contract adds public key provided by buyer to the lot account.

## Safety checks

To make sure that account is safe to bid/buy, several checks have to be performed:
- lot has deployed escrow contract
- escrow contract is activated with owner equal to marketplace contract
- there are no access keys for the lot account

There is currently NO way to list account keys by marketplace contract. To make sure that no-one but marketplace account has control over the lot, there are serveral checks done by the frontend application. Frontend app allows user to place a bid on the lot if and only if the lot is configured correctly, i.e. marketplace account is the only contract that has control over the lot. Other checks can be potentially done from the marketplace contract, but it's more reasonable to perform all checks together on frontend side.

Another thing to note is that the contract has some value by itself, besides the value of the domain name (since it may have FTs, NFTs, NEAR balance (at least the balance locked for storage of escrow contract). We do NOT try to estimate account self-worth and check if the deal is reasonable or not. We may warn the user in some obvious cases, but never prevent them from doing it.

## Account withdrawal

The seller might reconsider selling the account after the offer had been placed. If no bid has been placed yet, In this case seller withdraws lot and then claims it back.

## Money flow (without commissions)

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