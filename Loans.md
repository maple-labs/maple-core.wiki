Loans in the Maple protocol are created by Borrowers and are used to facilitate the following:

* Defining Loan terms 
  * APR
  * Term Length
  * Payment Interval Length
  * Requested Loan Amount
  * Requested Loan Denomination
  * Collateral Ratio
  * Collateral Denomination 
  * Funding Period (Time after which lenders can claim their capital back if requested amount hasn't been raised)
* Receiving capital from lenders
* Drawing down on funded Loan
* Making interest payments
* Performing liquidations of collateral (if a loan defaults)

## Loan Creation
Loans are instantiated from `LoanFactory` contracts, which are whitelisted in `MapleGlobals` to ensure that only certain type of `Loan` contracts are used in the Maple protocol. Upon instantiation: 
- The terms of the loan are defined.
- The payment calculators are specified (Used to calculate interest payments, late fees, and premium fees). These are whitelisted in MapleGlobals to ensure no malicious payment calculators are used.
- The `FundingLockerFactory` and `CollateralLockerFactory` are specified, which are also whitelisted for the same reason as the `LoanFactory`.
- The Loan is set to `Live` status

## Loan Funding
Once a Loan is instantiated, both EOAs and Pools can fund it, and Loans can have multiple lenders. In this stage, lenders lend funds to a Loan by calling `fundLoan`. This moves capital into the `FundingLocker` and mints LoanFDTs to the lender. LoanFDTs are tokens that represent a claim on the principal of the loan plus any interest that gets generated. In order for a Loan to be funded, it must be in the `Live` state.

## Loan Drawdown
Once the requested amount of funds have been raised for a given Loan, the Borrower can drawdown against it. They can drawdown any amount that is both above the requested Loan amount, and below the current balance of the `FundingLocker`. When the Borrower calls `drawdown`, the following happens:
* Loan state is set from `Live` to `Active`
* The required amount of collateral (according to Chainlink oracle prices) that is needed to meet the `collateralRatio` at the time of drawdown is calculated and then transferred from the Borrower to the `CollateralLocker`
* The treasury fee is paid to `MapleTreasury`, a percentage of the drawdown amount. This is sent from `FundingLocker` to the `MapleTreasury`
* The investor fee is paid to the lenders, a percentage of the drawdown amount. This is sent from the `FundingLocker` to the `Loan`, to be claimed by lenders.
* The drawdown amount minus fees is transferred to the Borrower.
* Any excess funds from lenders that were not drawn down are sent from the `FundingLocker` to the `Loan`, to be claimed by lenders.

## Loan Payments
Currently the Maple protocol is only supporting interest-only loan structures, where interest is paid in constant amounts at regular intervals, and principal is returned on the last payment. 

There are three payment calculators that are used in Maple:
* `RepaymentCalc`: Calculates due interest, and adds the principal if it's the last payment.
* `LateFeeCalc`: Calculates late fees as a flat percentage of interest calculated by the `RepaymentCalc`.
* `PremiumCalc`: Calculates a flat interest amount against the total principal when entire remaining Loan amount is paid back at once.

In order to make payments on Loans, borrowers can choose to either call `makePayment` or `makeFullPayment`. `makeFullPayment` pays the remaining balance of the loan in one transaction including principal, using the `PremiumCalc` to calculate the amount of interest that should be paid. `makePayment` uses `RepaymentCalc` and `LateFeeCalc` if necessary to calculate the amount of interest that should be paid. 

Payments on Maple are time-based, meaning that Borrowers will have different outcomes if they wait for different amounts of time to make a payment. The diagram below outlines the four scenarios Borrowers can face when making payments at different time intervals.

![](https://user-images.githubusercontent.com/44272939/108933658-87d3d980-7619-11eb-8c4b-20ecf65c4f44.png)

## Liquidations
Liquidations occur when the Borrower does not pay back the Loan after the Grace Period and/or Extended Grace Period have passed. Once this amount of time has passed, the Loan is considered to be in default. When a Loan is in default, `triggerDefault` becomes callable. First it is callable by all lenders (LoanFDT holders), then after the Extended Grace Period is over, it becomes a publicly callable function. `triggerDefault` takes all of the collateral in the `CollateralLocker`, and uses Uniswap to convert it into the asset that was used by the lenders to fund the Loan. The liquidated amount sits in the Loan contract, allowing LoanFDT holders to claim their portions of it. If the amount liquidated is more than the principal owed on the Loan, the difference is returned to the Borrower.
