Lists bids for specified lot

Params:
- caller: NONE, it's a view call
- lot_id: lot_id to view info about

Example:

```
% near view dev_alex_nearnames.testnet lot_bid_list '{"lot_id": "alice_lot.testnet"}'
View call: dev_alex_nearnames.testnet.lot_bid_list({"lot_id": "alice_lot.testnet"})
[
  {
    bidder_id: 'carol_z.testnet',
    amount: '1200000000000000000000000',
    timestamp: '1640213286461720715'
  },
  {
    bidder_id: 'dan_z.testnet',
    amount: '1700000000000000000000000',
    timestamp: '1640213300487136101'
  },
  {
    bidder_id: 'carol_z.testnet',
    amount: '4000000000000000000000000',
    timestamp: '1640213307449016976'
  }
]
```