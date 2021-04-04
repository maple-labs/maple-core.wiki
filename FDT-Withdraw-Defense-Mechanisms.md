The Maple protocol must have defensive functionality to manage how LPs and Stakers enter and exit Pools and StakeLockers. This is for two reasons:

- Profit is earned in large discreet chunks (interest payments) rather than a steady stream of income, so short term exploits of the interest distribution mechanism must be avoided.
- Defaults will cause losses for LP and Stakers, so premature withdrawals to avoid losses must be avoided.

To combat this, the Maple protocol uses two mechanisms:
* **Lockup Period** - A strict condition where all funds are locked for a certain amount of time.
* **Cooldown** - A condition where the user must "intend" to exit the contract and wait a specified amount of time before exiting, and must exit within a certain window. This is similar to AAVE's cooldown implementation.

It should be noted that the Pool and StakeLocker use these concepts in the same way, but they are managed in different contexts with different variables so they will each have dedicated sections on this page.

# PoolFDT Defense Mechanisms

To facilitate the use of the lockup period and allow for multiple deposits over time by a given LP, an [Effective Deposit Date](https://github.com/maple-labs/maple-core/wiki/LP-Withdrawals#effective-deposit-date) was used to prevent a strict reset on each deposit/transfer.

## Pool Lockup Period
The Pool Lockup Period is a simple lockup period condition that specifies that if a user hasn't waited a specified period of time after deposit, they cannot withdraw. An example of this is a user who deposits on day 0. That user will not be able to withdraw any funds until day 90 if the lockup period for that Pool is 90 days.

## Effective Deposit Date
In order to properly account for the scenario of a given LP depositing multiple times in a given Pool over time, an effective deposit date must be used. This timestamp value is a weighted representation of the effective single deposit date of the user based on their deposit amounts. This value is determined using the following equation:

```
coefficient = depositAmount / (currentDeposit + depositAmount)
depositDate = existingDepositDate + (block.timestamp - existingDepositDate) * coefficient
```

As a user deposits a larger amount compared to their existing balance, the effective deposit date asymptotically approaches the current timestamp. The figure below shows a scenario where a user has an existing deposit of 100 USDC deposited on Day 1. The line represents their effective deposit dates for different deposit amounts on Day 10. It can be seen that as the amounts get larger, the effective deposit date approaches Day 10.

![](https://user-images.githubusercontent.com/44272939/109070399-7396e780-76c0-11eb-852e-664b9903467d.png)

## Withdraw Cooldown

![](https://user-images.githubusercontent.com/44272939/113522795-8b8c4180-9571-11eb-8c96-dc11eafadec5.png)

# StakeLockerFDT Defense Mechanisms

Withdrawals of BPTs are controlled in a similar way to Pool withdrawals for two reasons:
* Preventing Stakers from taking advantage of large discrete interest payments in the same way an LP would (outlined in this [page](https://github.com/maple-labs/maple-core/wiki/LP-Withdrawals)
* Preventing Stakers from withdrawing right before a default is handled using BPT burning

## Unstakeable Balance
The amount of BPTs that a Staker can unstake is a linear time-based equation that is governed by a parameter set in MapleGlobals, `unstakeDelay`:

`unstakeableBalance = ((block.timestamp - stakeDate)/unstakeDelay) * stakedBalance`

The figure below shows the unstakeable balance of a staker over time that has staked on Day 1 given a 10 day `unstakeDelay`. It can be seen that on Day 1, their unstakeable balance is zero, on Day 11 (10 days later), their unstakeable balance is 100 BPTs.

![](https://user-images.githubusercontent.com/44272939/109077411-143dd500-76ca-11eb-9160-6500f1073c1d.png)

## Effective Stake Date
In order to properly account for the scenario of a given Staker depositing multiple times in a given StakeLocker over time, an effective stake date must be used. This timestamp value is a weighted representation of the effective single stake date of the user based on their stake amounts. This value is determined using the following equation:

```
coefficient = stakeAmount/(currentStake + stakeAmount)
stakeDate = existingStakeDate + (block.timestamp - existingStakeDate) * coefficient
```

As a user stakes a larger amount compared to their existing balance, the effective stake date asymptotically approaches the current timestamp. The figure below shows a scenario where a user has an existing stake of 100 BPTs deposited on Day 1. The line represents their effective deposit dates for different deposit amounts on Day 10. It can be seen that as the amounts get larger, the effective stake date approaches Day 10.

![](https://user-images.githubusercontent.com/44272939/109070399-7396e780-76c0-11eb-852e-664b9903467d.png)

