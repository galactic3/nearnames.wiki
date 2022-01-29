To place lot account to auction, it's required to deploy lock contract to the lot account. It is done to ensure that buyer will be able to take control over the lot.

UI application checks that account is configured correctly before placing bids, and prevents bidding on unsafe account.

Lot offer steps:
- Deploy lock contract
- Initialize it with marketplace as the owner
- Call lot offer on marketplace account
- Remove all access keys - **from this moment only marketplace account can add keys to the lot and unlock it.**

## Deploy lock contract

:triangular_flag_on_post: :triangular_flag_on_post: :triangular_flag_on_post: This step overwrites contract previously deployed to this account. If your account uses 2FA (multisig) - create full access key first and then perform actions using full access key. If you deploy new code without creating full access key **YOU WILL LOSE ACCESS TO YOUR ACCOUNT**.

```
near deploy --wasmFile ../lock_unlock_account_contract/res/lock_unlock_account_v1.wasm --accountId alice_lot.testnet
This account already has a deployed contract [ DKUq738xnns9pKjpv9GifM68UoFSmfnBYNp3hsfkkUFa ]. Do you want to proceed? (y/n) y
Starting deployment. Account id: alice_lot.testnet, node: https://rpc.testnet.near.org, helper: https://helper.testnet.near.org, file: ../lock_unlock_account_contract/res/lock_unlock_account_v1.wasm
Transaction Id Bqzu3siq5zNcUruioJhwi6md267K3gCgPk45KdFY2Eez
To see the transaction in the transaction explorer, please open this url in your browser
https://explorer.testnet.near.org/transactions/Bqzu3siq5zNcUruioJhwi6md267K3gCgPk45KdFY2Eez
Done deploying to alice_lot.testnet
```

## Initialize lock contract

:triangular_flag_on_post: :triangular_flag_on_post: :triangular_flag_on_post: Make sure you specify correct marketplace account. **OTHERWISE YOU WILL LOSE ACCESS TO YOUR ACCOUNT!**

Initialize lock contract with owner_id equal to marketplace account:
```
$ near call --accountId alice_lot.testnet alice_lot.testnet lock '{"owner_id":"MARKETPLACE ACCOUNT PLACEHOLDER.testnet"}'
Scheduling a call: alice_lot.testnet.lock({"owner_id":"dev-1642531097269-52746549130875"})
Doing account.functionCall()
Transaction Id Fjyz4nFpZjcHT68jfjnQ1xNfWPYJGGpr9CD82qUTHC5v
To see the transaction in the transaction explorer, please open this url in your browser
https://explorer.testnet.near.org/transactions/Fjyz4nFpZjcHT68jfjnQ1xNfWPYJGGpr9CD82qUTHC5v
''
```

## Offer lot

:triangular_flag_on_post: :triangular_flag_on_post: :triangular_flag_on_post: Make sure you specify account you have access to as a seller. Otherwise **YOU WILL LOSE ACCESS TO YOUR ACCOUNT AND REWARDS PAID FOR LOT**.

Call marketplace lot_offer method to put the lot on sale.

Places lot account to the auction

Parameters:
- caller - lot account
- seller_id - seller account name
- reserve_price - minimal allowed bid amount in yoctonear
- buy_now price - minimal bid amount that instantly ends the auction
- duration - duration of the auction in nanoseconds

```
% near call --accountId alice_lot.testnet "MARKETPLACE ACCOUNT PLACEHOLDER.testnet" lot_offer '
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

:triangular_flag_on_post: :triangular_flag_on_post: :triangular_flag_on_post: After this action you will lose control over lot, and only marketplace account (specified as owner during lock contract initialization) will be able to add keys to the account.

```
$ near delete-key alice.test0_nearnames.testnet 'ed25519:XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX'
...
```

# Lot offer via scripts

All the steps of this process are implemented in [contract/scripts/script.js](https://github.com/galactic3/nearnames/blob/master/contract/scripts/lot_offer.js).
Please READ the script first. Then run it via NEAR REPL.

Example usage:
```
MARKETPLACE_ACCOUNT=rc1_nearnames.testnet LOT_ACCOUNT=trash034.lotpool.testnet SELLER_ACCOUNT=bob_z.testnet RESERVE_PRICE_NEAR=0.6 BUY_NOW_PRICE_NEAR=0.9 DURATION_DAYS=7 near repl < scripts/lot_offer.js
```

# Checking configuration

To check that account is save to bid on auction:

Check code hash
```
Account alice.test_nearnames.testnet
{
  ...
  code_hash: 'CNsF8T5rXcnexk5Ac9Roy6mejRbV7XBQvuXdA2FqnkHj',
  storage_usage: 52017,
  ...
}
```
Code hash must correspond to one of the files in this [dir](https://github.com/galactic3/nearnames/tree/master/lock_unlock_account_contract/res), hashes and corresponding sources can be found in the [list](https://github.com/galactic3/nearnames/blob/master/lock_unlock_account_contract/HASHES.md)

Check owner:
```
% near view alice.test_nearnames.testnet get_owner '{
}'
View call: alice.test_nearnames.testnet.get_owner({})
'test_nearnames.testnet'
```
Owner name must be equal to marketplace contract.

Checking access keys:
```
near keys alice.test_nearnames.testnet
Keys for account alice.test_nearnames.testnet
[
]
```
Must be empty.

Check that lot is on sale via [[Marketplace contract view lot list]]