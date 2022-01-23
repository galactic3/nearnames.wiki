Show marketplace config values that were set during contract initialization, see [[Marketplace contract deploy]]

Params:
- Caller: NONE, it's a view method

Example:

```
% near view dev_alex_nearnames.testnet config_get '{}'
View call: dev_alex_nearnames.testnet.config_get({})
{
  seller_rewards_commission: { num: 1, denom: 10 },
  bid_step: { num: 1, denom: 5 },
  prev_bidder_commission_share: { num: 1, denom: 2 },
  lot_offer_min_reserve_price: '500000000000000000000000',
  lot_offer_max_duration: '7776000000000000',
  lot_remove_unsafe_grace_duration: '7200000000000'
}
```

- lot_offer_min_reserve_price - minimum allowed reserve price for lot offer call
- lot_offer_max_duration - max duration allowed for lot offer call
- lot_remove_unsafe_grace_duraton: duration during which it's impossible to remove unsafe account from auction, see [[Marketplace contract lot remove unsafe]] 

See [[Money Flow#Commissions]] for meanings of other parameters.

See also:
- [[Marketplace contract call lot_offer and lock deploy]]