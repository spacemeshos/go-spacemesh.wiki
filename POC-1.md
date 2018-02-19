# Goals
A working public testnet with native support for SMC (Spacemesh Coin) and SMT (Spacemesh Token) allowing creation f new user accounts and transfer of coin and tokens between users using blockchain transactions. Working consensus protocol and a live blockmesh and total ordering on user submitted transactions.

# Node Features
- Native node package for all major platforms (linux, windoz, os x)
- Basic node config via CLI flags
- Join the Testnet swarm
- Gossip capabilities
- Consensus protocol 0.1
  - POST setup phase w GPU-optimized hashing
  - Use of POET
- User accounts and balances Merkle trie as the blockchain state w native support for SMCs and SMTs.
- Genesis state with minted Testnet Spacemesh coins and Spacemesh tokens.
# Supported blockmesh transactions
1. Create account
2. Move coins and or tokens from one account to another account
3. Validators compensation

# Network testing features
- Setup large-scale swarm on multiple regional data centers
- Optimize params for most desirable behavior
- Attack simulations
- Large number of transactions simulations

# Supported blockmesh methods
1. Read account data and balance
2. View layer ordered transactions

# Testnet
- Deployed bootstrap nodes
- Deployed POET service
- SMC and SMT faucet web service - ask to transfer coins and/or tokens to an account

# Primary Use Case
1. Build from source or download a release
2. Specify storage 
3. Create a node, a user account and perform POST setup
4. Run node and participate in consensus protocol
5. Get validators coin awards according to the protocol
6. Get coins from faucet
7. Perform coin transactions with other users
8. View account coin balance