Transfers control over the lot to the buyer, removes lot from lots list

Params:
- caller: buyer account
- public_key

Example:

```
% near keys alice.test_nearnames.testnet
Keys for account alice.test_nearnames.testnet
[
]

% near call --accountId carol_z.testnet dev_alex_nearnames.testnet lot_claim --gas 300000000000000 '{"lot_id":"alice_lot.testnet", "public_key": "ed25519:8tuqXNbJ2CqrjCgnxkNTfHgnNXJQvFm9BRgrDgyoA9RF"}'
Scheduling a call: dev_alex_nearnames.testnet.lot_claim({"lot_id":"alice_lot.testnet", "public_key": "ed25519:8tuqXNbJ2CqrjCgnxkNTfHgnNXJQvFm9BRgrDgyoA9RF"})
Doing account.functionCall()
Transaction Id Co57tbd3h9wftJRjLBwBnHroo4MuRqF6pHSARm9SCFsA
To see the transaction in the transaction explorer, please open this url in your browser
https://explorer.testnet.near.org/transactions/Co57tbd3h9wftJRjLBwBnHroo4MuRqF6pHSARm9SCFsA
true

% near keys alice_lot.testnet
Keys for account alice_lot.testnet
[
  {
    public_key: 'ed25519:8tuqXNbJ2CqrjCgnxkNTfHgnNXJQvFm9BRgrDgyoA9RF',
    access_key: { nonce: 76013262000000, permission: 'FullAccess' }
  }
}
```