Security is of the utmost importance in the Maple protocol. In order to ensure the safety of the capital held within the system, multiple measures have been taken.

## Trust Assumptions
**The Maple protocol considers Pool Delegates to be trusted actors.** Pool Delegates must be validated by the Maple protocol, have a public reputation, and LPs and Stakers are electing them to manage their funds in a safe and responsible way.

## Unit and Fuzz Testing
The Maple protocol has extensive testing of all functionality, using [HEVM](http://dapp.tools/hevm/) to perform native Solidity unit and fuzz testing against a fork of Ethereum mainnet.

## External Smart Contract Audits
A full scope protocol audit with external auditors was performed on the Maple protocol prior to launch. Post launch, each protocol upgrade must also undergo external auditing. The final reports from these audits are posted below:

| Auditor | Date | Modules | Report link |
|---|---|---|---|
| Dedaub | March 12, 2021 | [maple-core](https://github.com/maple-labs/maple-core/tree/05ef95f4440c587fbb2b539ea46516bedb5f78b3) <br/> [maple-token](https://github.com/maple-labs/maple-token/tree/10d561f712a7733e7050a3a048199c594df79424) | [Dedaub-Audit-Report-Maple-Core.pdf](https://github.com/maple-labs/maple-core/files/6255279/Dedaub-Audit-Report-Maple-Core.pdf) <br/> [Dedaub-Audit-Report-MPL-ERC20.pdf](https://github.com/maple-labs/maple-core/files/6255280/Dedaub-Audit-Report-MPL-ERC20.pdf)
| PeckShield | May 2, 2021 | [maple-core](https://github.com/maple-labs/maple-core/tree/05ef95f4440c587fbb2b539ea46516bedb5f78b3) <br/> [maple-token](https://github.com/maple-labs/maple-token/tree/10d561f712a7733e7050a3a048199c594df79424) | [PeckShield-Audit-Report-Maple-v1.0.1.pdf](https://github.com/maple-labs/maple-core/files/6423601/PeckShield-Audit-Report-Maple-v1.0.1.pdf) <br/> [PeckShield-Audit-Report-MPL-ERC20.pdf](https://github.com/maple-labs/maple-core/files/6255282/PeckShield-Audit-Report-MPL-ERC20.pdf)
| Trail of Bits | Dec 28, 2021 | [debt-locker](https://github.com/maple-labs/debt-locker/tree/05b4f2fe119e2ddf3dc0e441055c602f748e7d52) <br/> [erc20-helper](https://github.com/maple-labs/erc20-helper/tree/60345255086d6af06c92fef17da446f3006edc14) <br/> [liquidations](https://github.com/maple-labs/liquidations/tree/35c628e5ab45fbffaab7aef43a030a98b712a94a) <br/> [loan](https://github.com/maple-labs/loan/tree/e15abbad2e1e7c675acc63db90286f85fe54515f) <br/> [maple-proxy-factory](https://github.com/maple-labs/maple-proxy-factory/tree/ba4475d94fc98a9ab269039dba5fe64ceba6ddda) <br/> [proxy-factory](https://github.com/maple-labs/proxy-factory/tree/0b5968b9d7def2426b4f84cc08e9c77b79e26f1c) | [Maple.Finance.-.Final.Report_v3.pdf](https://docs.google.com/viewer?url=https://github.com/maple-labs/maple-core/files/7847684/Maple.Finance.-.Final.Report_v3.pdf)
| Code 4rena | Jan 5, 2022 | [debt-locker](https://github.com/maple-labs/debt-locker/releases/tag/v2.0.0-beta.1) <br/> [erc20-helper](https://github.com/maple-labs/erc20-helper/releases/tag/v1.0.0-beta.1) <br/> [liquidations](https://github.com/maple-labs/liquidations/releases/tag/v1.0.0-beta.1) <br/> [loan](https://github.com/maple-labs/loan/releases/tag/v2.0.0-beta.1) <br/> [maple-proxy-factory](https://github.com/maple-labs/maple-proxy-factory/releases/tag/v1.0.0-beta.1) <br/> [proxy-factory](https://github.com/maple-labs/proxy-factory/releases/tag/v1.0.0-beta.1) | [https://code4rena.com/reports/2021-12-maple/](https://code4rena.com/reports/2021-12-maple/)
| Trail of Bits | April 12, 2022 | [debt-locker](https://github.com/maple-labs/debt-locker/tree/2734ecaeb83ad57b4331a89fc867026d9fb75806) <br/> [erc20](https://github.com/maple-labs/erc20/tree/08db27b058049117b0503557027833d23f9858eb) <br/> [loan](https://github.com/maple-labs/loan/tree/c3d3506e8e4b220ce33dba793e04bd4cc4741851) <br/> [mpl-migration](https://github.com/maple-labs/mpl-migration/tree/2d228f23c5becbf393904a95444f85f506589e3f) <br/> [revenue-distribution-token](https://github.com/maple-labs/revenue-distribution-token/tree/0fb7a680861338bc10826c13f02b0a54af0f2aad) <br/> [xMPL](https://github.com/maple-labs/xmpl/tree/9604d297132503cb05d74f2998c18b07f345ecc0) | [Maple.Finance.-.Final.Report.-.Fixes.pdf](https://docs.google.com/viewer?url=https://github.com/maple-labs/maple-core/files/8507237/Maple.Finance.-.Final.Report.-.Fixes.pdf)
| Code 4rena | April 20, 2022 | [erc20](https://github.com/maple-labs/erc20/releases/tag/v1.0.0-beta.2) <br/> [loan](https://github.com/maple-labs/loan/releases/tag/v3.0.0-beta.1) <br/> [mpl-migration](https://github.com/maple-labs/mpl-migration/releases/tag/v1.0.0-beta.1) <br/> [revenue-distribution-token](https://github.com/maple-labs/revenue-distribution-token/releases/tag/v1.0.0-beta.1) <br/> [xMPL](https://github.com/maple-labs/xmpl/releases/tag/v1.0.0-beta.1)| [https://code4rena.com/reports/2022-03-maple/](https://code4rena.com/reports/2022-03-maple/)


## Internal Audit
Once the audits from Peckshield were complete, a two-week dedicated internal audit was performed by the smart contracts team.

## Code Arena Competition
After both the external audits and the internal audit were finished, `maple-core` and `maple-token` were audited by [Code Arena](https://code423n4.com/). The report from that audit competition can be found here: [Code Arena April 2021 Audit](https://code423n4.com/reports/2021-04-maple/).

## HEVM Simulation
A full end-to-end simulation of various outcomes of the first three months of protocol launch was performed using HEVM. Financial outcomes were modeled for specific scenarios and were compared to financial models from the Finance team and were found to match exactly.

## Smart Contract Monitoring System
All smart contracts on mainnet are monitored using [OpenZeppelin Defender](https://openzeppelin.com/defender/), integrated with PagerDuty emergency response notifications and Discord webhooks for severe and informational alerts respectively.

## Chainlink Oracle Wrapper
In the event of an oracle outage, all transactions requesting asset prices will be reverted. This behaviour will immediately be reported through the smart contract monitoring tool. To address the issue, the Security Multisig can temporarily provide a manual override on the oracle price for a given asset.

# Emergencies
In the event of a protocol or contract exploit, two emergency fallbacks exist.

## Factory, Pool, and Loan Admins
The first is various admin accounts, which have the following abilities (outside of oracles):
* Pause [`LoanFactory.createLoan()`](https://github.com/maple-labs/maple-core/blob/develop/contracts/LoanFactory.sol#L76) - prevents the creation of new Loans (and dedicated Lockers) (only if Governor grants permission to such an admin in advance)
* Pause [`Loan.fundLoan()`](https://github.com/maple-labs/maple-core/blob/develop/contracts/Loan.sol#L315) - prevents new capital from entering Loans (only if Borrower grants permission to such an admin in advance)
* Pause [`PoolFactory.createPool()`](https://github.com/maple-labs/maple-core/blob/develop/contracts/PoolFactory.sol#L62) - prevents the creation of new Pools (and dedicated Lockers) (only if Governor grants permission to such an admin in advance)
* Pause [`StakeLocker.stake()`](https://github.com/maple-labs/maple-core/blob/develop/contracts/StakeLocker.sol#L164) - prevents new capital from entering StakeLocker (only if the Pool Delegate grants permission to such an admin in advance)

Once again, it is highly encouraged that such admin accounts are multisig wallets.

## Emergency Multisig
In the case of a more serious exploit where immediate emergency action must be taken to prevent a loss of funds, the Global Admin can step in. This account (which will be a multisig wallet from the start) has the simple ability to call [`setProtocolPause`](https://github.com/maple-labs/maple-core/blob/develop/contracts/MapleGlobals.sol#L192), which sets [`Globals.protocolPaused()`](https://github.com/maple-labs/maple-core/blob/develop/contracts/MapleGlobals.sol#L37) to `true`, which stops all external facing functions in the Maple protocol, besides ERC-20 `transfer` and `transferFrom` functionality. It is acknowledged that this is a highly powerful feature, so once the protocol is deemed to be in a stable and safe state, the `globalAdmin` of `Globals` will be set to `address(0)`, by the Governor, after which it cannot be added back.

## Upgradeability
All smart contracts that are deployed to mainnet as part of the v1.0.0 [release](https://github.com/maple-labs/maple-core/releases/tag/v1.0.0) are immutable, meaning their smart contract logic cannot be altered in any way.

