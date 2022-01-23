Updates lot offer terms.

This is a helper method, used to simplify lot offer after auction for lot has finished unsuccessfully (without sale).

Parameters:
- caller - seller account
- reserve_price - minimal allowed bid amount in yoctoNEAR
- buy_now price - minimal bid amount that instantly ends the auction
- duration - duration of the auction in nanoseconds, starting from now

Preconditions:
- No bids on lot were made yet

Example call:
```
% near call --accountId bob_z.testnet $CONTRACT_NAME lot_reoffer '
{
  "lot_id":"alice_lot.testnet", 
  "reserve_price": "3000000000000000000000000", 
  "buy_now_price": "3000000000000000000000000", 
  "duration": "1000000000000000"
}
'
Scheduling a call: dev-1642955999590-66757613835771.lot_reoffer({"lot_id":"alice_lot.testnet", "reserve_price": "3000000000000000000000000", "buy_now_price": "3000000000000000000000000", "duration": "1000000000000000"})
Doing account.functionCall()
Transaction Id CsEfJu1AM4DtGD15HLqB2Ez7NZoQr7GJahwCgbQrnRiM
To see the transaction in the transaction explorer, please open this url in your browser
https://explorer.testnet.near.org/transactions/CsEfJu1AM4DtGD15HLqB2Ez7NZoQr7GJahwCgbQrnRiM
true
```