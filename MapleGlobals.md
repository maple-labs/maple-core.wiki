MapleGlobals is an administrative contract that acts as a central source for information/parameters needed by various contracts in the protocol. MapleGlobals parameters are governed by the Governor multisig, which will eventually progress to be a token-conrolled DAO contract. 

MapleGlobals will also have the capability to stop every function in the protocol with a security multisig. This is to protect against any possible exploits that could occur. Once the protocol is stable and considered to be in a safe state, this functionality will be revoked. 

MapleGlobals governs the following parameters:
* `gracePeriod`             
* `swapOutRequired`         
* `unstakeDelay`            
* `drawdownGracePeriod`    
* `investorFee`            
* `treasuryFee`             
* `extendedGracePeriod`     
* `maxSwapSlippage` 
* `defaultUniswapPath` 
* `governor` 
* `mapleTreasury` 
* Oracles for each asset

MapleGlobals also governs whitelisting for:
* Loan Assets
* Collateral Assets
* Payment Calculators
* Pool Delegates
* Pool Factories
* Loan Factories
* CollateralLocker Factories
* FundingLocker Factories
* DebtLocker Factories
* LiquidityLocker Factories
* StakeLocker Factories

