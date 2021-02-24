Due to the fact that the interest earned by the Maple protocol is earned in discrete large payments of interest rather that steady streams of income, it is important to prevent any possibility for malicious LPs to exploit the interest distribution mechanism in Pools.

To combat this, the Maple protocol has two mechanisms:
* Pool Lockup Period
* Withdraw Penalty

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

In an example where the principal penalty is 5%, a user could make a large deposit of $1m and call `claim()` which would allow them to claim a large portion of interest (10k in this example). With a delay of 5 days, this function would function as follows:

```
Day 0:

amount = 100k + 1m * 0.05
amount = 150k
penalty = 150k - (0/5 days) * 150k
penalty = 150k (they would net a loss of 50k, since the 100k of interest is still withdrawn)

Day 1:
amount = 100k + 1m * 0.05
amount = 150k
penalty = 150k - (1 days/5 days) * 150k
penalty = 120k (they would net a loss of 20k, since the 100k of interest is still withdrawn)

Day 2:
amount = 100k + 1m * 0.05
amount = 150k
penalty = 150k - (2 days/5 days) * 150k
penalty = 90k (they would net a gain of 10k, since the 100k of interest is still withdrawn)

Day 3:
amount = 100k + 1m * 0.05
amount = 150k
penalty = 150k - (3 days/5 days) * 150k
penalty = 60k (they would net a gain of 40k, since the 100k of interest is still withdrawn)

Day 4:
amount = 100k + 1m * 0.05
amount = 150k
penalty = 150k - (4 days/5 days) * 150k
penalty = 30k (they would net a gain of 70k, since the 100k of interest is still withdrawn)

Day 5:
amount = 100k + 1m * 0.05
amount = 150k
penalty = 150k - (5 days/5 days) * 150k
penalty = 0 (they would net a gain of 100k, since the 100k of interest is still withdrawn)

After Day 5, penalty is always zero
```
