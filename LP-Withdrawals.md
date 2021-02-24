Due to the fact that the interest earned by the Maple protocol is earned in discrete large payments of interest rather that steady streams of income, it is important to prevent any possibility for malicious LPs to exploit the interest distribution mechanism in Pools.

To combat this, the Maple protocol has two mechanisms:
* [Pool Lockup Period](https://github.com/maple-labs/maple-core/wiki/LP-Withdrawals#pool-lockup-period)
* [Withdraw Penalty](https://github.com/maple-labs/maple-core/wiki/LP-Withdrawals#withdraw-penalty)

To facilitate these time based calculations and allow for multiple deposits over time by a given LP, an [Effective Deposit Date](https://github.com/maple-labs/maple-core/wiki/LP-Withdrawals#effective-deposit-date) must be used.

## Pool Lockup Period
The Pool Lockup Period is a simple lockup period condition that specifies that if a user hasn't waited a specified period of time after deposit, they cannot withdraw. An example of this is a user who deposits on day 0. That user will not be able to withdraw any funds until day 90 if the lockup period for that Pool is 90 days.

## Withdraw Penalty
The withdraw penalty is a second measure taken by the protocol to account for when a given Pool has a short/non-existent lockup period. The withdraw penalty is a simple linear function:

`penalty = amount - (timeInPool/withdrawDelay) * amount`

* At time = 0, the penalty is the entire amount
* At time = withdrawDelay, the penalty is zero

The amount used is calculated using the following equation:

`amount = totalInterestEarned + withdrawAmount * principalPenalty`

where `principalPenalty` is a configureable percentage of the principal to deduct. 

It is important to note that the interest is still withdrawn no matter what in order to maintain proper FDT accounting, so the interest portion of the penalty is used to cancel that amount out.

In an example where the principal penalty is 5%, a user could make a large deposit of $1m and call `claim()` which would allow them to claim a large portion of interest (10k in this example). With a delay of 5 days, the profits earned by the LP are shown with the following function:

![](https://user-images.githubusercontent.com/44272939/109069234-f3bc4d80-76be-11eb-8ffe-199540368cd5.png)

On Day 0, they are netting -50k of profit, between Day 1 and Day 2, they break even, and then after Day 5 they have a flat profit of 100k, since the penalty becomes zero after the delay has passed. Some calculations are shown below to further demonstrate this.

```
amount = 100k + 1m * 0.05
amount = 150k

Day 0:
penalty = 150k - (0/5 days) * 150k
penalty = 150k 
profit  = 100k - 150k
profit  = -50k

Day 1:
penalty = 150k - (1 days/5 days) * 150k
penalty = 120k
profit  = 100k - 120k
profit  = -20k

Day 2:
penalty = 150k - (2 days/5 days) * 150k
penalty = 90k
profit  = 100k - 90k
profit  = 10k

Day 3:
penalty = 150k - (3 days/5 days) * 150k
penalty = 60k
profit  = 100k - 60k
profit  = 40k

Day 4:
penalty = 150k - (4 days/5 days) * 150k
penalty = 30k
profit  = 100k - 30k
profit  = 70k

Day 5:
penalty = 150k - (5 days/5 days) * 150k
penalty = 0
profit  = 100k - 0
profit  = 100k

After Day 5, penalty is always zero
```

## Effective Deposit Date
In order to properly account for the scenario of a given LP depositing multiple times in a given Pool over time, an effective deposit date must be used. This timestamp value is a weighted representation of the effective single deposit date of the user based on their deposit amounts. This value is determined using the following equation:

```
coefficient = (depositAmount/(currentDeposit + depositAmount))
depositDate = existingDepositDate + (block.timestamp - existingDepositDate) * coefficient
```

As a user deposits a larger amount compared to their existing balance, the effective deposit date asymptotically approaches the current timestamp. The figure below shows a scenario where a user has an existing deposit of 100 USDC deposited on Day 1. The line represents their effective deposit dates for different deposit amounts on Day 10. It can be seen that as the amounts get larger, the effective deposit date approaches Day 10.

![](https://user-images.githubusercontent.com/44272939/109070399-7396e780-76c0-11eb-852e-664b9903467d.png)
