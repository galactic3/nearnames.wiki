Places account as a lot to the auction

Parameters:
- caller - lot account
- seller_id - seller account name
- reserve_price - minimal allowed bid amount in yoctonear
- buy_now price - minimal bid amount that instantly ends the auction
- duration - duration of the auction in nanoseconds

```
% near call --accountId alice_lot.testnet dev_alex_nearnames.testnet lot_offer '
{
  "seller_id":"bob_z.testnet", 
  "reserve_price": "500000000000000000000000", 
  "buy_now_price": "4000000000000000000000000", 
  "finish_timestamp": "1641556757000000000"
}
'
Scheduling a call: dev_alex_nearnames.testnet.lot_offer({"seller_id":"bob_z.testnet", "reserve_price": "500000000000000000000000", "buy_now_price": "4000000000000000000000000", "finish_timestamp": "1641556757000000000"})
Doing account.functionCall()
Transaction Id Dwm3A5i9u3JEbwiSbrVcWHCjRoxFdYtYUUV6sP1LegWa
To see the transaction in the transaction explorer, please open this url in your browser
https://explorer.testnet.near.org/transactions/Dwm3A5i9u3JEbwiSbrVcWHCjRoxFdYtYUUV6sP1LegWa
true
```

Then check that lot is on sale via [[Marketplace contract view lot list]]