The MPL token is the governance and revenue-sharing token of the Maple protocol. It is located in a separate repository from maple-core, located [here](https://github.com/maple-labs/maple-token). The MPL token is an FDT token following the ERC-2222 standard, a concept which is covered in further depth on this [page](https://github.com/maple-labs/maple-core/wiki/FundsDistributionToken-(FDT)). 

The MPL token is used in the 50-50 MPL-USDC Balancer pool created during the protocol deployment, and will be used in all other Balancer pools  which will have BPTs used in StakeLockers. MPL must be present in any BPT that is used in any StakeLocker in the Maple protocol, so it is necessary for users to interact with it in order to stake.

The MPL token collects revenues periodically from the Treasury, at the discretion of the Governor. Funds are gathered in the MapleTreasury, converted to the fundsToken of the MPL token FDT, and sent to the MPL token contract. This is covered in more detail on this [page](https://github.com/maple-labs/maple-core/wiki/MapleTreasury).

When MPL tokens are added as liquidity to the Balancer 