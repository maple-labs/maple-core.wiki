This page outlines the full transaction flows that different actors in the system will typically go through, as well as all the prerequisite set up required in the system before these transactions are possible.

## Pool Delegate - Creating a Pool
Creating a Pool in Maple is a multi-step process, which requires the following prerequisite transactions (assuming that the Maple protocol is in a fresh, newly deployed state)

### Governor Transactions (all one-time transactions, prerequisite to the creation of a Pool)
1. Deploy PoolFactory
2. Deploy LiquidityLockerFactory
3. Deploy StakeLockerFactory
4. `globals.setValidPoolFactory(address(poolFactory), true);` - Validate PoolFactory
5. `globals.setValidSubFactory(address(poolFactory), address(llFactory), true);` - Validate LiquidityLockerFactory
6. `globals.setValidSubFactory(address(poolFactory), address(slFactory), true);` - Validate StakeLockerFactory
7. `globals.setPoolDelegateWhitelist(address(poolDelegate), true);` - Whitelist PoolDelegate
8. `globals.setLoanAsset(USDC, true);` - Whitelist ERC-20 to be used by Pool (example: USDC)
9. Create and finalize 50-50 MPL-USDC Balancer Pool (example for USDC, if liquidityAsset is DAI, must create and finalize MPL-DAI 50-50 Balancer Pool. Other pair asset MUST be MPL)

### PoolDelegate Transactions
1. Create a Pool from the PoolFactory:

```
function createPool(
    address liquidityAsset, 
    address stakeAsset,
    address slFactory, 
    address llFactory,
    uint256 stakingFee, 
    uint256 delegateFee,
    uint256 liquidityCap
)
```
Example:
```
poolFactory.createPool(
    USDC,
    address(bPool),
    address(slFactory),
    address(llFactory),
    500,
    100,
    100_000_000 * 10 ** 6
));
```
**NOTE: Once a Pool is created, it is in the `Initialized` state, meaning that it has been deployed successfully, but is not yet operational.**

2. Add liquidity to the Balancer pool, obtaining BPTs. Here is a [link](https://docs.balancer.finance/api/api#joinpool) to the Balancer docs for how to perform this action.
3. Approve the StakeLocker to spend the BPTs
4. Get the minimum stake amount required from `(,,, uint256 minStake,) = pool.getInitialStakeRequirements();`
5. `stake` at least the minimum stake amount into the StakeLocker
6. `finalize` the Pool

Once the Pool is finalized, LPs can start depositing liquidity into the Pool.

## Borrower - Creating a Loan
Creating a Loan in Maple requires the following transactions (assuming that the Maple protocol is in a fresh, newly deployed state).

### Governor Transactions (all one-time transactions, prerequisite to the creation of a Pool)
1. Deploy LoanFactory
2. Deploy CollateralLockerFactory
3. Deploy FundingLockerFactory
4. Deploy RepaymentCalc
5. Deploy LateFeeCalc
6. Deploy PremiumCalc
7. `globals.setValidLoanFactory(address(loanFactory), true);` - Validate LoanFactory
8. `globals.setValidSubFactory(address(loanFactory), address(clFactory), true);` - Validate CollateralLockerFactory
9. `globals.setValidSubFactory(address(loanFactory), address(flFactory), true);` - Validate FundingLockerFactory
10. `globals.setCalc(address(repaymentCalc), true);` - Validate RepaymentCalc
11. `globals.setCalc(address(lateFeeCalc), true);` - Validate LateFeeCalc
12. `globals.setCalc(address(premiumCalc), true);` - Validate PremiumCalc
13. `globals.setPriceOracle(WETH, address(wethOracle));` - Set collateralAsset oracle (example: WETH collateral)
14. `globals.setPriceOracle(USDC, address(usdcOracle));` - Set loanAsset oracle (example: USDC loanAsset)
15. `globals.setCollateralAsset(WETH, true);` - Validate WETH as a collateralAsset
16. `globals.setLoanAsset(USDC, true);` - Validate USDC as a loanAsset

### Borrower Transactions
1. Create a Loan from the LoanFactory:
```
function createLoan(
    address loanAsset,
    address collateralAsset,
    address flFactory,
    address clFactory,
    uint256[6] memory specs,
    address[3] memory calcs
)
```
The calcs array should be set to `[RepaymentCalc, LateFeeCalc, PremiumCalc]`
The specs array should be as follows:
```
specs[0] = apr (basis points)
specs[1] = termDays
specs[2] = paymentIntervalDays
specs[3] = requestAmount (denominated in loanAsset precision)
specs[4] = collateralRatio (basis points)
specs[5] = fundingPeriodDays
```
For example:
```
uint256[6] memory specs = [500, 180, 30, 1000 * 10 ** 6, 2000, 7];
address[3] memory calcs = [address(repaymentCalc), address(lateFeeCalc), address(premiumCalc)];

Loan loan = loanFactory.createLoan(address(loanFactory), USDC, WETH, address(flFactory), address(clFactory), specs, calcs);
```

This would create a Loan with:
* 5% APR
* 180 day term length
* 30 day interest payment intervals
* 1000 USDC requested amount
* 20% collateralized with WETH
* 7 day funding period, after which lenders can withdraw their funds if they were not drawn down

## Pool Delegate - Funding a Loan
