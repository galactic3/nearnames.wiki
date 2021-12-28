Registers a bid in marketplace for specific lot
Params:
- caller: bidder account
- lot_id: lot account name
- deposit: amount of the bid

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