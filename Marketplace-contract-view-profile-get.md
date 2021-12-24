Check info about profile

Params:

    caller: NONE, view method
    profile_id: account name to view info about

Example:

```
% near view dev_alex_nearnames.testnet profile_get '{ "profile_id": "bob_z.testnet" }'
View call: dev_alex_nearnames.testnet.profile_get({ "profile_id": "bob_z.testnet" })
{
  profile_id: 'bob_z.testnet',
  rewards_available: '3600000000000000000000000',
  rewards_claimed: '0'
}
```