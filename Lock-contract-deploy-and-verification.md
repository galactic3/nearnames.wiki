This is a lifecycle of lock contract in lot account.
All these steps are done from UI/marketplace account, but user might want to perform the steps manually for extra security.
Steps:

## Deploy lock contract

```
$ near deploy --wasmFile ../lock_unlock_account_contract/res/lock_unlock_account.wasm --accountId alice.test_nearnames.testnet
Starting deployment. Account id: alice.test_nearnames.testnet, node: https://rpc.testnet.near.org, helper: https://helper.testnet.near.org, file: ../lock_unlock_account_contract/res/lock_unlock_account.wasm
Transaction Id FUiZZWxXh3NqKsQsvbcMoaU9gU95R3T3ga4AFLtsYddP
To see the transaction in the transaction explorer, please open this url in your browser
https://explorer.testnet.near.org/transactions/FUiZZWxXh3NqKsQsvbcMoaU9gU95R3T3ga4AFLtsYddP
Done deploying to alice.test_nearnames.testnet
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

Check owner:
```
% near view alice.test_nearnames.testnet get_owner '{
}'
View call: alice.test_nearnames.testnet.get_owner({})
'test_nearnames.testnet'
```

## Offer lot

Call marketplace lot_offer method to put the lot on sale. See [[Marketplace contract call lot offer]].

## Remove all access keys

```
$ near delete-key alice.test0_nearnames.testnet 'ed25519:XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX'
...
```

Checking access keys:
```
near keys alice.test_nearnames.testnet
Keys for account alice.test_nearnames.testnet
[
]
```