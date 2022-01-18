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
  prev_bidder_commission_share: { num: 1, denom: 2 }
}
```

See [[Money Flow#Commissions]] for meanings of parameters.