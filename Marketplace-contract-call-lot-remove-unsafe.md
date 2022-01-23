:triangular_flag_on_post: :triangular_flag_on_post: :triangular_flag_on_post: This is an utility method to free used storage space in account. 

This method will remove lot from the marketplace if:
- it's been more than 2 hours since lot_offer for this account happened
- lot has no bids
- cross contract call `lot.get_owner` doesn't return marketplace account name as result

Example usage:
```
% near call --accountId alice_lot.testnet rc1_nearnames.testnet lot_remove_unsafe '
{
  "lot_id": "accc0001.testnet"
}
' --gas 300000000000000
Scheduling a call: rc1_nearnames.testnet.lot_remove_unsafe({"lot_id":"accc0001.testnet"})
Doing account.functionCall()
Receipt: 13FcQqgDTdNam2jEVrVEHzGRLo1wMgDF3CwWfPRFE2wM
        Failure [rc1_nearnames.testnet]: Error: Cannot find contract code for account accc0001.testnet
Receipt: 2a6ABn9jJ6Uus7AkKr18Mai9zSNpK1HLGnDTdi1Nx64w
        Log [rc1_nearnames.testnet]: lot_after_remove_unsafe_remove: promise_unsuccessful
Transaction Id 4mX5vZjAWygmNUWj5phAyH217bkT9JrUDp8iNT5RpTtG
To see the transaction in the transaction explorer, please open this url in your browser
https://explorer.testnet.near.org/transactions/4mX5vZjAWygmNUWj5phAyH217bkT9JrUDp8iNT5RpTtG
true
```

Check that lot has disappeared via [[Marketplace contract view lot list]]