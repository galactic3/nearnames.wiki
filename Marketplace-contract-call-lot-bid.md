# WARNING

**:triangular_flag_on_post: :triangular_flag_on_post: :triangular_flag_on_post: 
This contract method DOESN'T check if the lot is safe to bid on.
UI app implements off-blockchain checks to ensure bid safety, see [[Auction-flow#checking-bid-safety]].
Use at your own risk.**


Registers a bid in marketplace for specific lot


Params:
- caller: bidder account, any account except lot, seller
- lot_id: lot account name
- deposit: amount of the bid, must be:
  + `>= next_bid_amount` from lot_list view method
  + `<= buy_now_price` from lot_list view method

Example:

```
near call --accountId carol_z.testnet dev_alex_nearnames.testnet lot_bid --deposit 1.2 '
{
  "lot_id":"alice_lot.testnet"
}
'
Scheduling a call: dev_alex_nearnames.testnet.lot_bid({"lot_id":"alice_lot.testnet"}) with attached 1.2 NEAR
Doing account.functionCall()
Transaction Id BUijhzUBc27kuUtmSqE8vfjqPyaUDwwwTAEUyw8KR1Sd
To see the transaction in the transaction explorer, please open this url in your browser
https://explorer.testnet.near.org/transactions/BUijhzUBc27kuUtmSqE8vfjqPyaUDwwwTAEUyw8KR1Sd
true
```

See also 
- [[Marketplace contract view lot list]] to see lot state update
- [[Marketplace contract view lot list bidding by]] to list lots you're bidding on
- [[Marketplace contract call lot claim]] to claim lot after auction ends