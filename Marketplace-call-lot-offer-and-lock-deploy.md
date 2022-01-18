To place lot account to auction, it's required to deploy lock contract to the lot account. It is done to ensure that buyer will be able to take control over the lot.

UI application checks that account is configured correctly before placing bids, and prevents bidding on unsafe account.

Lot offer steps:
- Deploy lock contract
- Initialize it with marketplace as the owner
- Call lot offer on marketplace account
- Remove all access keys - **from this moment only marketplace account can add keys to the lot and unlock it.**

## Deploy lock contract

```
$ near deploy --wasmFile ../lock_unlock_account_contract/res/lock_unlock_account.wasm --accountId alice.test_nearnames.testnet
Starting deployment. Account id: alice.test_nearnames.testnet, node: https://rpc.testnet.near.org, helper: https://helper.testnet.near.org, file: ../lock_unlock_account_contract/res/lock_unlock_account.wasm
Transaction Id FUiZZWxXh3NqKsQsvbcMoaU9gU95R3T3ga4AFLtsYddP
To see the transaction in the transaction explorer, please open this url in your browser
https://explorer.testnet.near.org/transactions/FUiZZWxXh3NqKsQsvbcMoaU9gU95R3T3ga4AFLtsYddP
Done deploying to alice.test_nearnames.testnet
```

## Initialize lock contract

Initialize lock contract with owner_id equal to marketplace account:
```
$ near call alice.test_nearnames.testnet lock '{"owner_id":"MARKTEPLACE ACCOUNT PLACEHOLDER.testnet"}' --accountId alice.test_nearnames.testnet
Scheduling a call: alice.test_nearnames.testnet.lock({"owner_id":"MARKTEPLACE ACCOUNT PLACEHOLDER.testnet"})
Doing account.functionCall()
Transaction Id E5Jv7WHWbTysLtnvX41PsouwRmeeetLFwqtG9wwC87vM
To see the transaction in the transaction explorer, please open this url in your browser
https://explorer.testnet.near.org/transactions/E5Jv7WHWbTysLtnvX41PsouwRmeeetLFwqtG9wwC87vM
''
```

## Offer lot

Call marketplace lot_offer method to put the lot on sale.

Places lot account to the auction

Parameters:
- caller - lot account
- seller_id - seller account name
- reserve_price - minimal allowed bid amount in yoctonear
- buy_now price - minimal bid amount that instantly ends the auction
- duration - duration of the auction in nanoseconds

```
% near call --accountId alice_lot.testnet $CONTRACT_NAME lot_offer '
{
  "seller_id":"bob_z.testnet", 
  "reserve_price": "600000000000000000000000", 
  "buy_now_price": "1000000000000000000000000", 
  "duration": "86400000000000000"
}'
Scheduling a call: dev-1642531097269-52746549130875.lot_offer({"seller_id":"bob_z.testnet", "reserve_price": "600000000000000000000000", "buy_now_price": "1000000000000000000000000", "duration": "86400000000000000"})
Doing account.functionCall()
Transaction Id 4v1eronKGqrtSzkmjzgoAS99hzgXCW2MdEfXfvHGxWsE
To see the transaction in the transaction explorer, please open this url in your browser
https://explorer.testnet.near.org/transactions/4v1eronKGqrtSzkmjzgoAS99hzgXCW2MdEfXfvHGxWsE
true
```

## Remove all access keys

```
$ near delete-key alice.test0_nearnames.testnet 'ed25519:XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX'
...
```

Check code hash
```
Account alice.test_nearnames.testnet
{
  ...
  code_hash: 'DKUq738xnns9pKjpv9GifM68UoFSmfnBYNp3hsfkkUFa',
  storage_usage: 158973,
  ...
}
```

Check owner:
```
% near view alice.test_nearnames.testnet get_owner '{
}'
View call: alice.test_nearnames.testnet.get_owner({})
'test_nearnames.testnet'
```

Checking access keys:
```
near keys alice.test_nearnames.testnet
Keys for account alice.test_nearnames.testnet
[
]
```

Check that lot is on sale via [[Marketplace contract view lot list]]