Security is of the utmost importance in the Maple protocol. In order to ensure the safety of the capital held within the system, multiple measures have been taken.

## Unit and Fuzz Testing
The Maple protocol has extensive testing of all functionality, using [HEVM](http://dapp.tools/hevm/) to perform native Solidity unit and fuzz testing against a fork of Ethereum mainnet.

## External Smart Contract Audits
The Maple protocol will be undergoing a full scope protocol audit with external auditors [Dedaub](https://www.dedaub.com/) and [Peckshield](https://peckshield.com/en). The results of these audits will be posted in this wiki upon completion, and any necessary changes to the protocol will be made before mainnet launch.

## Bug Bounty Program
After audits are conducted and all necessary changes have been made to the smart contracts, the protocol will be deployed to the Kovan testnet, with a large amount of capital in the system, similar to what is expected to be present at launch. This deployed code will be sent to [Immunefi](https://immunefi.com/), and a bug bounty program will be started.

## Smart Contract Monitoring System
Once all smart contracts are deployed to mainnet, a smart contract monitoring system will be used to immediately identify any suspicious/malicious behaviour against the protocol. The team is still evaluating which product to use for this, but [Tenderly](https://tenderly.co/) will probably be used.

## Chainlink Oracle Wrapper
In the event of an oracle outage, all transactions requesting asset prices will be reverted. This behaviour will immediately be reported through the smart contract monitoring tool. To address the issue, the Security Multisig can temporarily provide a manual override on the oracle price for a given asset.

## Security Multisig
In the event of a protocol exploit, two multisigs are available to use. The first is the security multisig, which has the following capabilities (outside of oracles):
* Pause `Loan.fundLoan()` - prevents new capital from entering Loans (only if Borrower grants permission to the multisig in advance)
* Pause `Pool.setLiquidityCap()` - prevents new capital from entering Pools (only if Pool Delegate grants permission to the multisig in advance)
* Pause `StakeLocker.stake()` - prevents new capital from entering StakeLocker (only if Pool Delegate grants permission to the multisig in advance)

## Emergency Multisig
In the case of a more serious exploit where immediate emergency action must be taken to prevent further lost funds, the emergency multisig can be used. This multisig has the simple ability to call `setProtocolPause`, which sets `Globals.protocolPaused()` to `true`, which stops all external facing functions in the Maple protocol besides ERC-20 `transfer` and `transferFrom`. It is acknowledged that this is a highly powerful feature, so once the protocol is deemed to be in a stable and safe state, the `admin` of `Globals` will be set from the Emergency Multisig to `address(0)`, after which it cannot be added back.

