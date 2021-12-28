List all lots

Caler: NONE, view method
Params: 
- limit, optional, for pagination
- offset, optional, for pagination

Example:

```
% near view dev_alex_nearnames.testnet lot_list '{"limit":10,"offset":0}'
View call: dev_alex_nearnames.testnet.lot_list({"limit":10,"offset":0})
[
  {
    lot_id: 'alice_lot.testnet',
    seller_id: 'bob_z.testnet',
    last_bidder_id: null,
    reserve_price: '500000000000000000000000',
    buy_now_price: '4000000000000000000000000',
    start_timestamp: '1640692810256971418',
    finish_timestamp: '1641556757000000000',
    last_bid_amount: null,
    next_bid_amount: '500000000000000000000000',
    is_active: true,
    is_withdrawn: false,
    status: 'OnSale'
  }
]
```

Then place a bid via [[Marketplace contract call lot bid]]