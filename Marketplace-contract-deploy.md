Before deploy - build first:

$ ./build.sh

Test:

$ ./test.sh

Then deploy with desired tokenomics parameters, find more about them in [Tokenomics](./Tokenomics)
```
% near deploy --wasmFile res/marketplace.wasm --accountId dev_alex_name_hub.testnet --initFunction new --initArgs '
{
  "seller_rewards_commission": {"num":1, "denom":10 },
  "bid_step": {"num":1, "denom":5 },
  "prev_bidder_commission_share": {"num":1,"denom":2}
}
'
This account already has a deployed contract [ 7AoSNjwdC5Vxmd2vZTaAH51aP1C4Dkq6AjJvKGkWhKYb ]. Do you want to proceed? (y/n) y
Starting deployment. Account id: dev_alex_name_hub.testnet, node: https://rpc.testnet.near.org, helper: https://helper.testnet.near.org, file: res/marketplace.wasm
Transaction Id EjjYeNMR37SgiGCnqeQeWsJe4M5g8QUMhhafNS4qbsDP
To see the transaction in the transaction explorer, please open this url in your browser
https://explorer.testnet.near.org/transactions/EjjYeNMR37SgiGCnqeQeWsJe4M5g8QUMhhafNS4qbsDP
Done deploying and initializing dev_alex_name_hub.testnet
```