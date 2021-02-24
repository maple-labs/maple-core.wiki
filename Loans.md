Loans in the Maple protocol are created by Borrowers and are used to facilitate the following:

* Defining Loan terms 
  * APR
  * Term Length
  * Payment Interval Length
  * Requested Loan Amount
  * Collateral Ratio
  * Funding Period (Time after which lenders can claim their capital back if requested amount hasn't been raised)
* Gathering capital from lenders
* Drawing down on funded loan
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
Once the requested amount of funds have been raised for a given Loan, the borrower can drawdown against it. They can drawdown any amount that is both above the requested Loan amount, and below the current balance of the `FundingLocker`.



