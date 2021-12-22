List lots that specified profile is offering

Params:

    caller: NONE, view method
    profile_id: profile that is offering lots to be shown

Example:

```
near view dev_alex_name_hub.testnet lot_list_offering_by '{"profile_id":"bob_z.testnet"}'
View call: dev_alex_name_hub.testnet.lot_list_offering_by({"profile_id":"bob_z.testnet"})
[
  {
    lot_id: 'alice_lot.testnet',
    seller_id: 'bob_z.testnet',
    last_bidder_id: null,
    reserve_price: '500000000000000000000000',
    buy_now_price: '4000000000000000000000000',
    start_timestamp: '1640202073078156735',
    finish_timestamp: '1641202073078156735',
    last_bid_amount: null,
    next_bid_amount: '500000000000000000000000',
    is_active: true,
    is_withdrawn: false,
    status: 'OnSale'
  }
]
```