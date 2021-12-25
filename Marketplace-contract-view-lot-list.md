List all lots

Caler: NONE, view method
Params: 
- limit, optional, for pagination
- offset, optional, for pagination

Example:

```
near view rc0_nearnames.testnet lot_list '{"limit":10,"offset":1}'
View call: rc0_nearnames.testnet.lot_list({"limit":10,"offset":1})
[
  {
    lot_id: 'red_raccoon.testnet',
    seller_id: 'dan_z.testnet',
    last_bidder_id: 'bettester1.testnet',
    reserve_price: '1500000000000000000000000',
    buy_now_price: '10000000000000000000000000',
    start_timestamp: '1640427581695038345',
    finish_timestamp: '1643019581695038345',
    last_bid_amount: '1690000000000000000000000',
    next_bid_amount: '2028000000000000000000000',
    is_active: true,
    is_withdrawn: false,
    status: 'OnSale'
  }
]
```