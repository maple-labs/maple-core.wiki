## Smart Contracts
* `LoanLib`: Library that performs calculations for Loan
* `PoolLib`: Library that performs calculations for Pool
* `TokenUUID`: Library that generates a unique identifier for token symbols
* `Util`: Library that calculates minAmount for Uniswap trades
* `SafeMathInt`: SafeMath
* `SafeMathUint`: SafeMath
* `ChainlinkOracle`: Wrapper for Chainlink oracles that allows for manual price overrides
* `UsdOracle`: Constant USD price oracle
* `BasicFDT`: Basic FDT implementation for revenue, abstract
* `ExtendedFDT`: Extension of FDT that accounts for losses, abstract
* `FDT`: ERC-2222 token for distributing funds to token holders
* `PoolFDT`: Pool inheritance of ExtendedFDT
* `StakeLockerFDT`: StakeLocker inheritance of ExtendedFDT
* `CollateralLocker`: Holds custody of collateral for loans
* `CollateralLockerFactory`: Deploys CollateralLockers
* `DebtLocker`: Holds custody of Loan FDT tokens on behalf of Pools
* `DebtLockerFactory`: Deploys DebtLockers
* `FundingLocker`: Holds custody of funds from Pools for Loans, before a drawdown is made
* `FundingLockerFactory`: Deploys FundingLockers
* `LateFeeCalc`: Calculates late fee payments for Loans
* `LiquidityLocker`: Holds custody of the liquidityAsset of a Pool
* `LiquidityLockerFactory`: Deploys LiquidityLockers
* `Loan`: Contains all logic for funding, drawing down, making payments, and defaulting on loans. Issues FDT tokens to Loan funders so they make claims
* `LoanFactory`: Deploys Loans
* `MapleGlobals`: Central contract for managing whitelists (factories, pool delegates, calculators, assets) and general parameters for the protocol. Controlled by the governor multisig
* `MapleToken`: MPL token. Inherits FDT so that it can distribute funds from the treasury.
* `MapleTreasury`: Treasury that collects fees denominated in the loanAsset, converts them to USDC and then transfers to the MapleToken
* `Pool`: Contains all logic for LP deposits, withdrawals, Pool funding, claiming, all accounting related to Pool
* `PoolFactory`: Deploys Pools
* `PremiumCalc`: Calculates premium payment if entire loan is paid back early
* `RepaymentCalc`: Calculates payments for Loans
* `StakeLocker`: Holds custody of staked MPL/loanAsset BPTs, to be used to burn and recover loanAsset in the case of a shortfall after liquidation during a default
* `StakeLockerFactory`: Deploys StakeLockers
* `StakingRewards`: Fork of SNX liquidity mining contract

## Terminology/Variables
### Tokens
* `collateralAsset`: ERC-20 contract of asset used as collateral for Loans
* `liquidityAsset`: ERC-20 contract of asset used as liquidity for Pools
* `loanAsset`: ERC-20 contract of asset requested for Loans (same as liquidityAsset)
* `stakeAsset`: ERC-20 contract of Balance Pool Tokens (BPTs) used for staking
* `BPT`: Balancer Pool Token
* `FDT`: Funds Distribution Token - used to distributed gains/losses to token holders
* `LoanFDT`: FDT issued to Loan lenders to claim funds from Loan
* `PoolFDT`: FDT issued to Pool Liquidity Providers to register gains/losses from a Pool
* `StakeLockerFDT`: FDT issued to Pool Stakers to register gains/losses from a StakeLocker

### Accounting - Loan
* `apr`: APR in basis points        
* `paymentsRemaining`: Number of payments remaining on the Loan
* `termDays`: Total length of the Loan term in days
* `paymentIntervalSeconds`: Time between Loan payments in seconds
* `requestAmount`: Total requested amount for Loan
* `collateralRatio`: Percentage of value of drawdown amount to post as collateral in basis points
* `fundingPeriodSeconds`: Time for a Loan to be funded in seconds
* `createdAt`: Timestamp of when Loan was instantiated
* `principalOwed`: The principal owed (initially the drawdown amount)
* `drawdownAmount`: The amount the borrower drew down, historical reference for calculators
* `principalPaid`: Amount of principal that has been paid by borrower since Loan instantiation
* `interestPaid`: Amount of interest that has been paid by borrower since Loan instantiation
* `feePaid`: Amount of fees that have been paid by borrower since Loan instantiation
* `excessReturned`: Amount of excess that has been returned to lenders after Loan drawdown
* `amountLiquidated`: Amount of collateral that has been liquidated after default
* `amountRecovered`: Amount of loanAsset  that has been recovered  after default
* `defaultSuffered`: Difference between `amountRecovered` and `principalOwed` after liquidation
* `liquidationExcess`: If `amountRecovered > principalOwed`, amount of loanAsset that is to be returned to borrower



