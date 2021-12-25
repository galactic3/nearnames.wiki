List lots that specified account was bidding on (regardless if it was the last bid)

Params:
- caller: NONE, view method
- profile_id: profile that is bidding on the lots to be shown
- limit, optional, for pagination
- offset, optional, for pagination

Example:

```
near view dev_alex_nearnames.testnet lot_list_bidding_by '
{
  "profile_id": "carol_z.testnet",
  "limit": 10,
  "offset": 100,
}
'
View call: dev_alex_nearnames.testnet.lot_list_bidding_by({"profile_id":"carol_z.testnet","limit":10,"offset":100})
[
  {
    lot_id: 'alice_lot.testnet',
    seller_id: 'bob_z.testnet',
    last_bidder_id: 'carol_z.testnet',
    reserve_price: '500000000000000000000000',
    buy_now_price: '4000000000000000000000000',
    start_timestamp: '1640202073078156735',
    finish_timestamp: '1641202073078156735',
    last_bid_amount: '1200000000000000000000000',
    next_bid_amount: '1440000000000000000000000',
    is_active: true,
    is_withdrawn: false,
    status: 'OnSale'
  }
]
```