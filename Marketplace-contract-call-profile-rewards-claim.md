Claim all available rewards

Params:
- caller: profile that wants to claim rewards

Example:

```
% near state bob_z.testnet
Account bob_z.testnet
{
  amount: '202086892491219128900000000',
  locked: '0',
  code_hash: '11111111111111111111111111111111',
  storage_usage: 346,
  storage_paid_at: 0,
  block_height: 76015033,
  block_hash: 'EgRaHRYvPQLNYcSe1sXQ8m8jEnh2JJRLnyF3hxiGVdZe',
  formattedAmount: '202.0868924912191289'
}

% near call dev_alex_nearnames.testnet profile_rewards_claim '{}' --accountId bob_z.testnet
Scheduling a call: dev_alex_nearnames.testnet.profile_rewards_claim({})
Doing account.functionCall()
Transaction Id GTjmZ7qCHbL6R9t7e9QnMHLdm27ZM8QkpTP69nvcVBwo
To see the transaction in the transaction explorer, please open this url in your browser
https://explorer.testnet.near.org/transactions/GTjmZ7qCHbL6R9t7e9QnMHLdm27ZM8QkpTP69nvcVBwo
true

% near state bob_z.testnet
Account bob_z.testnet
{
  amount: '205685490916470202900000000',
  locked: '0',
  code_hash: '11111111111111111111111111111111',
  storage_usage: 346,
  storage_paid_at: 0,
  block_height: 76015130,
  block_hash: 'D57K4AJ8YEPASPZjoppPGf8h8J4vY5VKgcoX8MJsgs9G',
  formattedAmount: '205.6854909164702029'
}
```