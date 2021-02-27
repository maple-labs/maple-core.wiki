Security is of the utmost importance in the Maple protocol. In order to ensure the safety of the capital held within the system, multiple measures have been taken.

## Unit and Fuzz Testing
The Maple protocol has extensive testing of all functionality, using [HEVM](http://dapp.tools/hevm/) to perform native Solidity unit and fuzz testing against a fork of Ethereum mainnet.

## External Smart Contract Audits
The Maple protocol will be undergoing a full scope protocol audit with external auditors [Dedaub](https://www.dedaub.com/) and [Peckshield](https://peckshield.com/en). The results of these audits will be posted in this wiki upon completion, and any necessary changes to the protocol will be made before mainnet launch.

## Bug Bounty Program
After audits are conducted and all necessary changes have been made to the smart contracts, the protocol will be deployed to the Kovan testnet, with a large amount of capital in the system, similar to what is expected to be present at launch. This deployed code will be sent to [Immunefi](https://immunefi.com/), and a bug bounty program will be started.

## Smart Contract Monitoring System
Once all smart contracts are deployed to mainnet, a smart contract monitoring system will be used to immediately identify any suspicious/malicious behaviour against the protocol. The team is still evaluating which product to use for this, but [Tenderly](https://tenderly.co/) will probably be used.

## Security Multisig

## Emergency Multisig
## Chainlink Oracle Wrapper
