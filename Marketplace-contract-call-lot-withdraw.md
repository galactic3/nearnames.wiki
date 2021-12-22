Withdraws lot from auction, to make it available for lot seller to claim

Preconditions:
- lot has no bids

Params:
- caller: seller account
- lot_id: lot to withdraw account name

Example:

```
near call --accountId bob_z.testnet dev_alex_name_hub.testnet lot_withdraw '{"lot_id":"alice_lot.testnet"}'
Scheduling a call: dev_alex_name_hub.testnet.lot_withdraw({"lot_id":"alice_lot.testnet"})
Doing account.functionCall()
Transaction Id H27EdPFm9jyZrYKr8q8pXqVSVLLMoNESsPirBDaAH9jy
To see the transaction in the transaction explorer, please open this url in your browser
https://explorer.testnet.near.org/transactions/H27EdPFm9jyZrYKr8q8pXqVSVLLMoNESsPirBDaAH9jy
true
```