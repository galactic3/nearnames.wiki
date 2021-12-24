Registers a bid in marketplace for specific lot
Params:
- caller: bidder account
- lot_id: lot account name
- deposit: amount of the bid

Example:

```
near call --accountId carol_z.testnet dev_alex_nearnames.testnet lot_bid --deposit 1.2 '
{
  "lot_id": "alice_lot.testnet"
}
'
Scheduling a call: dev_alex_nearnames.testnet.lot_bid({"lot_id":"alice_lot.testnet"}) with attached 1.2 NEAR
Doing account.functionCall()
Transaction Id Cm3iRKQbreono12NeToZRrFZeSXoP9h5QFYwiyGQSYF8
To see the transaction in the transaction explorer, please open this url in your browser
https://explorer.testnet.near.org/transactions/Cm3iRKQbreono12NeToZRrFZeSXoP9h5QFYwiyGQSYF8
true
```