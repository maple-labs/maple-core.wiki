Due to the fact that the interest earned by the Maple protocol is earned in discrete large payments of interest rather that steady streams of income, it is important to prevent any possibility for malicious LPs to exploit the interest distribution mechanism in Pools.

To combat this, the Maple protocol has two mechanisms:
* [Pool Lockup Period](https://github.com/maple-labs/maple-core/wiki/LP-Withdrawals#pool-lockup-period)
* Withdraw Cooldown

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
