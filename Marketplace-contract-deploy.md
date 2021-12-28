Before deploy - build first:

$ ./build.sh

Test:

$ ./test.sh

Then deploy with desired commission parameters, find more about them in [[Money flow]]
```
% near deploy --wasmFile res/marketplace.wasm --accountId dev_alex_nearnames.testnet --initFunction new --initArgs '
{
  "seller_rewards_commission":{"num":1,"denom":10},
  "bid_step":{"num":1,"denom":5},
  "prev_bidder_commission_share":{"num":1,"denom":2}
}
'
Starting deployment. Account id: dev_alex_nearnames.testnet, node: https://rpc.testnet.near.org, helper: https://helper.testnet.near.org, file: res/marketplace.wasm
Transaction Id Br3uXoYyfBu2LwSyAzBpzPR5fiRAhQf4tWsdKYdRjN6T
To see the transaction in the transaction explorer, please open this url in your browser
https://explorer.testnet.near.org/transactions/Br3uXoYyfBu2LwSyAzBpzPR5fiRAhQf4tWsdKYdRjN6T
Done deploying and initializing dev_alex_nearnames.testnet
```

Then go on and offer lot via [[Marketplace contract call lot offer]]