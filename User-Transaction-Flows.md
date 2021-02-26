This page outlines the full transaction flows that different actors in the system will typically go through, as well as all the prerequisite set up required in the system before these transactions are possible.

## Pool Delegate - Creating a Pool
Creating a Pool in Maple is a multi-step process, which requires the following prerequisite transactions (assuming that the Maple protocol is in a fresh, newly deployed state)

Governor transactions
1. Deploy PoolFactory
2. Deploy LiquidityLockerFactory
3. Deploy StakeLockerFactory
4. `globals.setValidPoolFactory(address(poolFactory), true);` - Validate PoolFactory
4. `globals.setValidPoolFactory(address(poolFactory), true);` - Validate PoolFactory

