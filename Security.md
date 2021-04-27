Security is of the utmost importance in the Maple protocol. In order to ensure the safety of the capital held within the system, multiple measures have been taken.

## Trust Assumptions
**The Maple protocol considers Pool Delegates to be trusted actors.** Pool Delegates must be validated by the Maple protocol, have a public reputation, and LPs and Stakers are electing them to manage their funds in a safe and responsible way.

## Unit and Fuzz Testing
The Maple protocol has extensive testing of all functionality, using [HEVM](http://dapp.tools/hevm/) to perform native Solidity unit and fuzz testing against a fork of Ethereum mainnet.

## External Smart Contract Audits
The Maple protocol will be undergoing a full scope protocol audit with external auditors [Dedaub](https://www.dedaub.com/) and [Peckshield](https://peckshield.com/en). The final reports from these audits are posted below:
- [Dedaub-Audit-Report-Maple-Core.pdf](https://github.com/maple-labs/maple-core/files/6255279/Dedaub-Audit-Report-Maple-Core.pdf)
- [Dedaub-Audit-Report-MPL-ERC20.pdf](https://github.com/maple-labs/maple-core/files/6255280/Dedaub-Audit-Report-MPL-ERC20.pdf)
- [PeckShield-Audit-Report-Maple-Core.pdf](https://github.com/maple-labs/maple-core/files/6255281/PeckShield-Audit-Report-Maple-Core.pdf)
- [PeckShield-Audit-Report-MPL-ERC20.pdf](https://github.com/maple-labs/maple-core/files/6255282/PeckShield-Audit-Report-MPL-ERC20.pdf)

## Code Arena Competition
After audits are conducted and all necessary changes have been made to the smart contracts, the protocol will be made public and will be submitted for a [Code Arena](https://code423n4.com/) competition.

## Smart Contract Monitoring System
Once all smart contracts are deployed to mainnet, a smart contract monitoring system will be used to immediately identify any suspicious/malicious behaviour against the protocol. The team is still evaluating which product to use for this, but [Tenderly](https://tenderly.co/) will probably be used.

## Chainlink Oracle Wrapper
In the event of an oracle outage, all transactions requesting asset prices will be reverted. This behaviour will immediately be reported through the smart contract monitoring tool. To address the issue, the Security Multisig can temporarily provide a manual override on the oracle price for a given asset.

## Security Multisig
In the event of a protocol exploit, two multisigs are available to use. The first is the security multisig, which has the following capabilities (outside of oracles):
* Pause `LoanFactory.createLoan()` - prevents the creation of new Loans (and dedicated Lockers) (only if Governor grants permission to the multisig in advance)
* Pause `Loan.fundLoan()` - prevents new capital from entering Loans (only if Borrower grants permission to the multisig in advance)
* Pause `PoolFactory.createPool()` - prevents the creation of new Pools (and dedicated Lockers) (only if Governor grants permission to the multisig in advance)
* Pause `StakeLocker.stake()` - prevents new capital from entering StakeLocker (only if Pool Delegate grants permission to the multisig in advance)

## Emergency Multisig
In the case of a more serious exploit where immediate emergency action must be taken to prevent a loss of funds, the emergency multisig can be used. This multisig has the simple ability to call `setProtocolPause`, which sets `Globals.protocolPaused()` to `true`, which stops all external facing functions in the Maple protocol besides ERC-20 `transfer` and `transferFrom`. It is acknowledged that this is a highly powerful feature, so once the protocol is deemed to be in a stable and safe state, the `admin` of `Globals` will be set from the Emergency Multisig to `address(0)`, after which it cannot be added back.

