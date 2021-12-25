List lots that specified account was bidding on (regardless if it was the last bid)

Params:
- caller: NONE, view method
- profile_id: profile that is bidding on the lots to be shown
- limit, optional, for pagination
- offset, optional, for pagination

Example:

```
near view rc0_nearnames.testnet lot_list_bidding_by '{"profile_id": "dan_z.testnet", "limit": 10, "offset": 0}'
View call: rc0_nearnames.testnet.lot_list_bidding_by({"profile_id": "dan_z.testnet", "limit": 10, "offset": 0})
[
  {
    lot_id: 'lot_31.testnet',
    seller_id: 'vinch.testnet',
    last_bidder_id: 'dan_z.testnet',
    reserve_price: '1500000000000000000000000',
    buy_now_price: '5000000000000000000000000',
    start_timestamp: '1640380413090194510',
    finish_timestamp: '1640384013090194510',
    last_bid_amount: '2160000000000000000000000',
    next_bid_amount: null,
    is_active: false,
    is_withdrawn: false,
    status: 'SaleSuccess'
  }
]
```