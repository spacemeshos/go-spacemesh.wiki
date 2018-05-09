# Overview / Goals
- A working implementation of the Spacemesh consensus protocol with public, permissionless participation by validators nodes.
- A working public blockmesh testnet with native support for Meshcoin (MSG), enabling creation of new user accounts, transfer of coin between users via blockchain transactions and validators awards.

# Node Features
- Native packaging for linux, windoz, os x
- Basic node config via CLI flags or config file
- Join the Testnet and sync to the canonical state
- Robust p2p and gossip capabilities - authentication, security and performance. 
- Spacemesh protocol 0.1
  - POST setup phase w GPU-optimized hashing algo
  - POET supporting service
  - Tortoise and Hare protocols implemented over blockmesh data structure - running on every node
- User accounts and balances Merkle Trie as the canonical blockchain state with native support for SMC
- Genesis state with minted Testnet Spacemesh coins

# Implemented transactions
1. Create a new account
2. Transfer coins between any two accounts 
3. Validators coin compensation for honest participation in consensus

# Implemented API methods
1. Create a new local account or unlock an existing account
2. Read account data and balance
2. View full transactions history and canonical state

# Network testing features
- Setup large-scale swarm on multiple regional data centers
- Optimize params for the most desirable tradeoffs
- Various attacks simulations
- Large number of transactions simulations
- Validate resistance to double spending attempts

# Testnet
- Deployed foundation bootstrap nodes
- Deployed POET service
- SMC and SMT faucet web service - ask to transfer coins and/or tokens to an account

# Primary Use Case
1. Build from source or download a release
2. Start the node and use the console to create a node, a new user account and perform POST setup (Storage allocation for POST (250GB - 1 TB in 250GB increments) 
3. Run node in the background and participate in the consensus protocol
5. Get validators coin awards according to the protocol for honest participation
6. Get coins from a public faucet
7. Perform coin transactions with other users
8. View account coin balance
