Withdraws lot from auction, to make it available for lot seller to claim

Preconditions:
- lot has no bids

Params:
- caller: seller account
- lot_id: lot to withdraw account name

Example:

```
near call --accountId bob_z.testnet dev_alex_nearnames.testnet lot_withdraw '{"lot_id":"alice_lot.testnet"}'
Scheduling a call: dev_alex_nearnames.testnet.lot_withdraw({"lot_id":"alice_lot.testnet"})
Doing account.functionCall()
Transaction Id H27EdPFm9jyZrYKr8q8pXqVSVLLMoNESsPirBDaAH9jy
To see the transaction in the transaction explorer, please open this url in your browser
https://explorer.testnet.near.org/transactions/H27EdPFm9jyZrYKr8q8pXqVSVLLMoNESsPirBDaAH9jy
true
```

Checking state:
```
% near view dev_alex_nearnames.testnet lot_list '{}'
View call: dev_alex_nearnames.testnet.lot_list({})
[
  {
    lot_id: 'alice_lot.testnet',
    seller_id: 'bob_z.testnet',
    last_bidder_id: null,
    reserve_price: '500000000000000000000000',
    buy_now_price: '4000000000000000000000000',
    start_timestamp: '1640212244054931968',
    finish_timestamp: '1641212244054931968',
    last_bid_amount: null,
    next_bid_amount: null,
    is_active: false,
    is_withdrawn: true,
    status: 'Withdrawn'
  }
]
```

Then account is being claimed, no rewards given to seller, because no bids.

Checking rewards:

```
near view dev_alex_nearnames.testnet profile_get '{ "profile_id": "bob_z.testnet" }'
View call: dev_alex_nearnames.testnet.profile_get({ "profile_id": "bob_z.testnet" })
{
  profile_id: 'bob_z.testnet',
  rewards_available: '3600000000000000000000000',
  rewards_claimed: '0'
}
```