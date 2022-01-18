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

## Determining auction winner

Auction winner is:
- the first bidder to place bid with amount higher than buy now price,
- the latest bidder at the moment of auction end, in case buy now price was not reached.
- There is no winner in case there were no bets at the the moment of auction end.
  In this case seller can claim back the lot and put it on auction again.

## Transfer of control

To ensure that buyer will receive control over the account after the sale, we require lot account to give control over itself to the marketplace contract. After full access is given, UI:
- deploys lock contract to lot account
- configures marketplace account as owner
- calls lot_offer to put account on sale
- removes all access keys from the account
After that moment, lot can be only unlocked by call from marketplace account.

After that the lot is safe to bid, profiles place bids, winner is determined. After that:
- winner calls "claim" marketplace method providing new access key
- Marketplace adds winner's key to the account, now winner has full access over the lot

Read more on lock contract in [[Marketplace contract call lot_offer and lock deploy]]

## Checking bid safety

To make sure that account is safe to bid/buy, several checks have to be performed:

- lot has deployed escrow contract
- escrow contract is activated with owner equal to marketplace contract
- there are no access keys for the lot account

See exact steps in [[Marketplace contract call lot_offer and lock deploy#Checking configuration]]

There is currently NO way to list account keys by marketplace contract. To make sure that no-one but marketplace account has control over the lot, there are serveral checks done by the frontend application. Frontend app allows user to place a bid on the lot if and only if the lot is configured correctly, i.e. marketplace account is the only contract that has control over the lot. Other checks can be potentially done from the marketplace contract, but it's more reasonable to perform all checks together on frontend side.

Another thing to note is that the contract has some value by itself, besides the value of the domain name (since it may have FTs, NFTs, NEAR balance (at least the balance locked for storage of escrow contract). We do NOT try to estimate account self-worth and check if the deal is reasonable or not. We may warn the user in some obvious cases, but never prevent them from doing it.

## Account withdrawal

The seller might reconsider selling the account after the offer had been placed. If no bid has been placed yet, In this case seller withdraws lot and then claims it back.

## Money flow

See [[Money flow]]