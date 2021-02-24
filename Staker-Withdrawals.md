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
