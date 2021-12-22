## Preparations

Build, deploy and init can be found in [Marketplace contract deploy](./Marketplace-contract-deploy)

## Lot lifecycle

### Glossary

Roles of accounts in this example:
- marketplace account - test_name_hub.testnet
- lot - account being sold at auction - alice.test_name_hub.testnet
- seller - receiver of rewards paid by bidders - bob.test_name_hub.testnet
- bidder - anyone who places the bid on the lot - carol.test_name_hub.testnet
- buyer - bidder that made the last bid and wins the auction
- claimer - account that gains access to lot account

### Main Flow
- alice calls marketplace lot_offer method
- alice deploys escrow contract, removes all access keys
- carol views marketplace lot_list method, sees alice account
- carol ensures that alice is safe to buy account
- carol calls marketplace lot_bid method
- auction ends, because ending conditions are met
- carol calls marketplace lot_claim method to gain access to the account
- bob views marketplace profile_get to check amount of available rewards
- bob calls marketplace profile_rewards_claim method to gain rewards buyer paid

![Auction flow success](images/auction_flow_success.png)

![Auction flow success](images/auction_flow_success_buy_now.png)

### Alternative flow, withdraw
- alice calls marketplace lot_offer method
- alice deploys escrow contract, removes all access keys
- __*bob reconsiders, doesn't want to sell account anymore*__
- bob calls marketplace lot_withdraw method, noone can make bids after that
- bob calls marketplace lot_claim method to gain access to the account
- bob gets no rewards, since there were no bets

![Auction flow success](images/auction_flow_withdraw.png)

## Safe to buy account

To ensure that buyer will receive control of account after auction finish, we
require lot to be configured in a way that doesn't allow the buyer to regain
access to it during and/or after the auction.

The requirements are the following:
1. The account deployed contract with code_hash of our lock contract
2. The account doesn't have any access keys
3. The account owner (account that can add keys) is marketplace account

## Auction ending conditions

Auction ends by reaching any of the following conditions:
1. time_now > lot_offer call time + auction duration
2. there exists a bid with amount >= buy_now price

## API

### Lot offer

[Marketplace contract call lot offer](./Marketplace-contract-call-lot-offer)

### Lot list

[Marketplace contract view lot list](./Marketplace-contract-view-lot-list)

### Lot list offering by

[Marketplace contract view lot list offering by](./Marketplace-contract-view-lot-list-offering-by)

### Lot list bidding by

[Marketplace contract view lot list bidding by](./Marketplace-contract-view-lot-list-bidding-by)

### Safe account configuration

[Lock contract deploy and verification](./Lock-contract-deploy-and-verification)

### Lot bid

[Marketplace contract call lot bid](./Marketplace-contract-call-lot-bid)

### Lot claim

[Marketplace contract call lot claim](./Marketplace-contract-call-lot-claim)

### Profile get

[Marketplace contract view profile get](./Marketplace-contract-view-profile-get)

### Profile rewards claim

[Marketplace contract call profile rewards claim](./Marketplace-contract-call-profile-rewards-claim)

### Lot withdraw

[Marketplace contract call lot withdraw](./Marketplace-contract-call-lot-withdraw)

### Lot bid list

[Marketplace contract view lot bid list](./Marketplace-contract-view-lot-bid-list)