## Preparations

Building
```
$ ./build.sh
```

Testing:
```
$ ./test.sh
```

Deploying:
```
$ near deploy --wasmFile res/marketplace.wasm --accountId test_name_hub.testnet
Starting deployment. Account id: test_name_hub.testnet, node: https://rpc.testnet.near.org, helper: https://helper.testnet.near.org, file: res/marketplace.wasm
Transaction Id 4KNr5br2jECw5qqLLpzQYv3jYCBKYbTZL9FxWiTSo7GJ
To see the transaction in the transaction explorer, please open this url in your browser
https://explorer.testnet.near.org/transactions/4KNr5br2jECw5qqLLpzQYv3jYCBKYbTZL9FxWiTSo7GJ
Done deploying to test_name_hub.testnet
```

## Lot lifecycle

### Glossary

Roles of accounts in this example:
- marketplace account - test_name_hub.testnet
- lot - account being sold at auction - alice.test_name_hub.testnet
- seller - receiver of rewards paid by bidders - bob.test_name_hub.testnet
- bidder - anyone who places the bid on the lot - carol.test_name_hub.testnet
- buyer - bidder that made the last bid and wins the auction
- claimer - account that gains access to lot account

### Main Flow
- alice calls marketplace lot_offer method
- alice deploys escrow contract, removes all access keys
- carol views marketplace lot_list method, sees alice account
- carol ensures that alice is safe to buy account
- carol calls marketplace lot_bid method
- auction ends, because ending conditions are met
- carol calls marketplace lot_claim method to gain access to the account
- bob views marketplace profile_get to check amount of available rewards
- bob calls marketplace profile_rewards_claim method to gain rewards buyer paid

![Auction flow success](images/auction_flow_success.png)

![Auction flow success](images/auction_flow_success_buy_now.png)

### Alternative flow, withdraw
- alice calls marketplace lot_offer method
- alice deploys escrow contract, removes all access keys
- __*bob reconsiders, doesn't want to sell account anymore*__
- bob calls marketplace lot_withdraw method, noone can make bids after that
- bob calls marketplace lot_claim method to gain access to the account
- bob gets no rewards, since there were no bets

![Auction flow success](images/auction_flow_withdraw.png)

## Safe to buy account

To ensure that buyer will receive control of account after auction finish, we
require lot to be configured in a way that doesn't allow the buyer to regain
access to it during and/or after the auction.

The requirements are the following:
1. The account deployed contract with code_hash of our lock contract
2. The account doesn't have any access keys
3. The account owner (account that can add keys) is marketplace account

## Auction ending conditions

Auction ends by reaching any of the following conditions:
1. time_now > lot_offer call time + auction duration
2. there exists a bid with amount >= buy_now price

## API

### Lot offer

Places account as a lot to the auction

Parameters:
- caller - lot account
- seller_id - seller account name
- reserve_price - minimal allowed bid amount in yoctonear
- buy_now price - minimal bid amount that instantly ends the auction
- duration - duration of the auction in nanoseconds

Example:
```
% near call --accountId alice.test_name_hub.testnet test_name_hub.testnet lot_offer '{
  "seller_id":"bob.test_name_hub.testnet",
  "reserve_price": "0",
  "buy_now_price": "4000000000000000000000000",
  "duration": "1000000000000000"
}'
Scheduling a call: test_name_hub.testnet.lot_offer({"seller_id":"bob.test_name_hub.testnet", "reserve_price": "0", "buy_now_price": "4000000000000000000000000", "duration": "1000000000000000"})
Doing account.functionCall()
Transaction Id Czcmf8TM9yu2u2K97wjG8Cv5gM1R5sh3Hir5rFbMv4op
To see the transaction in the transaction explorer, please open this url in your browser
https://explorer.testnet.near.org/transactions/Czcmf8TM9yu2u2K97wjG8Cv5gM1R5sh3Hir5rFbMv4op
true
```

### Lot list

List all lots
TODO: implement pagination

Params: NONE, view method

Example:
```
% near view test_name_hub.testnet lot_list '{

}'
View call: test_name_hub.testnet.lot_list({})
[
  {
    lot_id: 'alice.test_name_hub.testnet',
    seller_id: 'bob.test_name_hub.testnet',
    last_bidder_id: null,
    reserve_price: '0',
    buy_now_price: '4000000000000000000000000',
    start_timestamp: '1638805831650126150',
    finish_timestamp: '1639805831650126150',
    last_bid_amount: null,
    next_bid_amount: '0',
    is_active: true,
    is_withdrawn: false,
    status: 'OnSale'
  }
]
```

### Lot list offering by

List lots that specified profile is offering

Params:
- caller: NONE, view method
- profile_id: profile that is offering lots to be shown

Example:
```
% near view test_name_hub.testnet lot_list_offering_by '{
  "profile_id":"bob.test_name_hub.testnet"
}'
View call: test_name_hub.testnet.lot_list_offering_by({"profile_id":"bob.test_name_hub.testnet"})
[
  {
    lot_id: 'alice.test_name_hub.testnet',
    seller_id: 'bob.test_name_hub.testnet',
    last_bidder_id: null,
    reserve_price: '0',
    buy_now_price: '4000000000000000000000000',
    start_timestamp: '1638805831650126150',
    finish_timestamp: '1639805831650126150',
    last_bid_amount: null,
    next_bid_amount: '0',
    is_active: true,
    is_withdrawn: false,
    status: 'OnSale'
  }
]
```

### Lot list bidding by

List lots that specified account was bidding on (regardless if it was the last bid)

Params:
- caller: NONE, view method
- profile_id: profile that is bidding on the lots to be shown

Example:
```
% near view test_name_hub.testnet lot_list_bidding_by '{
  "profile_id":"carol.test_name_hub.testnet"
}'
View call: test_name_hub.testnet.lot_list_bidding_by({"profile_id":"carol.test_name_hub.testnet"})
[
  {
    lot_id: 'alice.test_name_hub.testnet',
    seller_id: 'bob.test_name_hub.testnet',
    last_bidder_id: 'dan.test_name_hub.testnet',
    reserve_price: '0',
    buy_now_price: '4000000000000000000000000',
    start_timestamp: '1638805831650126150',
    finish_timestamp: '1639805831650126150',
    last_bid_amount: '1300000000000000000000000',
    next_bid_amount: '1300000000000000000000001',
    is_active: true,
    is_withdrawn: false,
    status: 'OnSale'
  }
]
```

### Safe account configuration

First, lock contract is deployed:
```
$ near deploy --wasmFile ../lock_unlock_account_contract/res/lock_unlock_account.wasm --accountId alice.test_name_hub.testnet
Starting deployment. Account id: alice.test_name_hub.testnet, node: https://rpc.testnet.near.org, helper: https://helper.testnet.near.org, file: ../lock_unlock_account_contract/res/lock_unlock_account.wasm
Transaction Id FUiZZWxXh3NqKsQsvbcMoaU9gU95R3T3ga4AFLtsYddP
To see the transaction in the transaction explorer, please open this url in your browser
https://explorer.testnet.near.org/transactions/FUiZZWxXh3NqKsQsvbcMoaU9gU95R3T3ga4AFLtsYddP
Done deploying to alice.test_name_hub.testnet
```

Checking: 
```
Account alice.test_name_hub.testnet
{
  ...
  code_hash: 'DKUq738xnns9pKjpv9GifM68UoFSmfnBYNp3hsfkkUFa',
  storage_usage: 158973,
  ...
}
```

Lock contract is initialized with owner_id equal to marketplace account
```
$ near call alice.test_name_hub.testnet lock '{"owner_id":"test_name_hub.testnet"}' --accountId alice.test_name_hub.testnet
Scheduling a call: alice.test_name_hub.testnet.lock({"owner_id":"test_name_hub.testnet"})
Doing account.functionCall()
Transaction Id E5Jv7WHWbTysLtnvX41PsouwRmeeetLFwqtG9wwC87vM
To see the transaction in the transaction explorer, please open this url in your browser
https://explorer.testnet.near.org/transactions/E5Jv7WHWbTysLtnvX41PsouwRmeeetLFwqtG9wwC87vM
''
```

Checking:
```
% near view alice.test_name_hub.testnet get_owner '{
}'
View call: alice.test_name_hub.testnet.get_owner({})
'test_name_hub.testnet'
```

All access keys are being removed
```
$ near delete-key alice.test0_name_hub.testnet 'ed25519:XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX'
...
```

Checking:
```
near keys alice.test_name_hub.testnet
Keys for account alice.test_name_hub.testnet
[
]
```

### Lot bid

Registers a bid in parketplace
Params:
- caller: bidder account
- lot_id: lot account name
- deposit: amount of the bid

Example:
```
% near call --accountId carol.test_name_hub.testnet test_name_hub.testnet lot_bid --deposit 0.5 '{
  "lot_id":"alice.test_name_hub.testnet"
}'
Scheduling a call: test_name_hub.testnet.lot_bid({"lot_id":"alice.test_name_hub.testnet"}) with attached 0.5 NEAR
Doing account.functionCall()
Transaction Id Gs78GjHGgRKDe9FdcvXM7n5xZoZqTFpHGtX65n1AUCte
To see the transaction in the transaction explorer, please open this url in your browser
https://explorer.testnet.near.org/transactions/Gs78GjHGgRKDe9FdcvXM7n5xZoZqTFpHGtX65n1AUCte
true
```

### Lot claim

Transfers control over the lot to the buyer, removes lot from lots list

Params:
- caller: buyer account
- public_key

Example:
```
% near keys alice.test_name_hub.testnet
Keys for account alice.test_name_hub.testnet
[
]
% near call --accountId carol.test_name_hub.testnet test_name_hub.testnet lot_claim --gas 120000000000000 '{
  "lot_id":"alice.test_name_hub.testnet", 
  "public_key": "ed25519:9a1QDr6PNoWRgLqHpVdPrE9mEEjvGhuTapHAFBgfNUYU"
}'
Scheduling a call: test_name_hub.testnet.lot_claim({"lot_id":"alice.test_name_hub.testnet", "public_key": "ed25519:9a1QDr6PNoWRgLqHpVdPrE9mEEjvGhuTapHAFBgfNUYU"})
Doing account.functionCall()
Transaction Id GnNszwVY3Jo26LJu6RfFLrUm1zuWHbDinKM3862DUBCo
To see the transaction in the transaction explorer, please open this url in your browser
https://explorer.testnet.near.org/transactions/GnNszwVY3Jo26LJu6RfFLrUm1zuWHbDinKM3862DUBCo
true
% near keys alice.test_name_hub.testnet
Keys for account alice.test_name_hub.testnet
[
  {
    public_key: 'ed25519:9a1QDr6PNoWRgLqHpVdPrE9mEEjvGhuTapHAFBgfNUYU',
    access_key: { nonce: 74041463000000, permission: 'FullAccess' }
  },
]
```

### Profile get

Check info about profile

Params:
- caller: NONE, view method
- profile_id: account name to view info about

Example:
```
% near view test_name_hub.testnet profile_get '{ 
  "profile_id": "bob.test_name_hub.testnet" 
}'
View call: test_name_hub.testnet.profile_get({ "profile_id": "bob.test_name_hub.testnet" })
{
  profile_id: 'bob.test_name_hub.testnet',
  rewards_available: '4000000000000000000000000',
  rewards_claimed: '0'
}
```

### Profile rewards claim

Claim all available rewards

Params:
- caller: profile that wants to claim rewards

Example:
```
% near state bob.test_name_hub.testnet
Account bob.test_name_hub.testnet
{
  amount: '13993988304537379199999999',
  locked: '0',
  code_hash: '11111111111111111111111111111111',
  storage_usage: 182,
  storage_paid_at: 0,
  block_height: 74040918,
  block_hash: 'FgbGbynFP35Je1ajRpSZEhk6J88BQG5i4zY1QPMnH8MA',
  formattedAmount: '13.993988304537379199999999'
}
% near call test_name_hub.testnet profile_rewards_claim '{}' --accountId bob.test_name_hub.testnet --gas 120000000000000
Scheduling a call: test_name_hub.testnet.profile_rewards_claim({})
Doing account.functionCall()
Transaction Id Hb4hL4no2KwidL734Xx3gaTAFwqsJ9nxz8hfzcwRWAXg
To see the transaction in the transaction explorer, please open this url in your browser
https://explorer.testnet.near.org/transactions/Hb4hL4no2KwidL734Xx3gaTAFwqsJ9nxz8hfzcwRWAXg
true
% near state bob.test_name_hub.testnet
Account bob.test_name_hub.testnet
{
  amount: '17992544648045521799999999',
  locked: '0',
  code_hash: '11111111111111111111111111111111',
  storage_usage: 182,
  storage_paid_at: 0,
  block_height: 74040983,
  block_hash: '7BoqSS3zLzAyrKyEEeQ3rWeyonuUqRReYA6qMzBfvrDY',
  formattedAmount: '17.992544648045521799999999'
}
```

### Lot withdraw
Withdraws lot from auction, to make it available for lot seller to claim

Preconditions:
- lot has no bids

Params:
- caller: seller account
- lot_id: lot to withdraw account name

Example:
```
% near call --accountId bob.test_name_hub.testnet test_name_hub.testnet lot_withdraw '{
  "lot_id":"alice.test_name_hub.testnet"
}'
Scheduling a call: test_name_hub.testnet.lot_withdraw({"lot_id":"alice.test_name_hub.testnet"})
Doing account.functionCall()
Transaction Id 4QYDfXMLPKnAJuhXZj5PYZGc3vS33D4mhkiawsgt6JPY
To see the transaction in the transaction explorer, please open this url in your browser
https://explorer.testnet.near.org/transactions/4QYDfXMLPKnAJuhXZj5PYZGc3vS33D4mhkiawsgt6JPY
true
```

Checking state:
```
% near view test_name_hub.testnet lot_list '{
}'
View call: test_name_hub.testnet.lot_list({})
[
  {
    lot_id: 'alice.test_name_hub.testnet',
    seller_id: 'bob.test_name_hub.testnet',
    last_bidder_id: null,
    reserve_price: '0',
    buy_now_price: '4000000000000000000000000',
    start_timestamp: '1638807940953605428',
    finish_timestamp: '1639807940953605428',
    last_bid_amount: null,
    next_bid_amount: null,
    is_active: false,
    is_withdrawn: true,
    status: 'Withdrawn'
  }
]                 
```

Then account is being claimed, no rewards given to seller, because no bids.

Checking rewards:
```
$ near view test_name_hub.testnet profile_get '{ "profile_id": "bob.test_name_hub.testnet" }'
View call: test_name_hub.testnet.profile_get({ "profile_id": "bob.test_name_hub.testnet" })
{
  profile_id: 'bob.test_name_hub.testnet',
  rewards_available: '0',
  rewards_claimed: '0'
}
```

### Lot bid list

Lists bids for specified lot

Params:
- caller: NONE, it's a view call
- lot_id: lot_id to view info about

Example:
```
% near view test_name_hub.testnet lot_bid_list '{
  "lot_id": "alice.test_name_hub.testnet"
}'
View call: test_name_hub.testnet.lot_bid_list({"lot_id": "alice.test_name_hub.testnet"})
[
  {
    bidder_id: 'carol.test_name_hub.testnet',
    amount: '500000000000000000000000',
    timestamp: '1638806096690158911'
  },
  {
    bidder_id: 'dan.test_name_hub.testnet',
    amount: '1300000000000000000000000',
    timestamp: '1638806186425014512'
  }
]
```
