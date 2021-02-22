Liquidity Pools, referred to as "Pools" in the Maple protocol are in charge of aggregating funds from liquidity providers and using them to earn interest. There are three main actors that interact with Pools:
- Liquidity Providers
- Stakers
- Pool Delegates

## Liquidity Providers
Liquidity providers are meant to provide their capital for the Pool Delegate to use for loaning to borrowers.

Liquidity providers are able to perform the following actions:
- `deposit`: Deposits funds (e.g. USDC) into the Pool (funds are actually held in the LiquidityLocker).
- `withdraw`: Withdraws funds (e.g. USDC) from the Pool, plus any interest, minus any losses
- `withdrawFunds`: Claims interest



## Stakers
Stakers stake MPL/USDC Balancer Pool Tokens (BPTs) into the StakeLocker. This acts as an insurance policy against loan defaults. In the case of a loan default, BPTs from the StakeLocker will be burnt in exchange for USDC to cover the losses. In exchange for the higher risk that the stakers are taking, they earn a high percentage of the yield that is generated from the Pool.

Stakers are able to perform the following actions:
- `stake`: Deposits BPTs into the StakeLocker
- 

![](https://user-images.githubusercontent.com/44272939/108762504-2bd85a80-751e-11eb-987b-5e0cce86c3b3.png)