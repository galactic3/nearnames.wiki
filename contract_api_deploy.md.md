Before deploy - build first:

$ ./build.sh

Test:

$ ./test.sh

Then deploy
```
% near deploy --wasmFile res/marketplace.wasm --accountId dev_alex_name_hub.testnet
Starting deployment. Account id: dev_alex_name_hub.testnet, node: https://rpc.testnet.near.org, helper: https://helper.testnet.near.org, file: res/marketplace.wasm
Transaction Id cCEqgxyuDSmRGki6XbNCqrnLEgB3iyoGFCuTsvK1g4q
To see the transaction in the transaction explorer, please open this url in your browser
https://explorer.testnet.near.org/transactions/cCEqgxyuDSmRGki6XbNCqrnLEgB3iyoGFCuTsvK1g4q
Done deploying to dev_alex_name_hub.testnet
```