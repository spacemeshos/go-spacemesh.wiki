# Overview / Goals
- A working implementation of the Spacemesh consensus protocol with public, permissionless participation by validators nodes.
- A working public blockmesh testnet with native support for Meshcoin (MSG), enabling creation of new user accounts, transfer of coin between users via blockchain transactions and validators awards.

# Node Features
- Native packaging for linux, windoz, os x
- Basic node config via CLI flags or config file
- Join the testnet and sync to the canonical state
- Robust p2p and gossip capabilities - authentication, security and performance, peer discovery, bootstrap.
- Spacemesh protocol 0.1
  - POST setup phase with a GPU-optimized hashing algo
  - POET and NIPST supporting services
  - Tortoise and Hare protocols implemented over blockmesh data structure - running on every node
- Canonical ledger from the blockmesh
- User accounts and balances Merkle Trie as the canonical blockchain state with native support for Meshcoins (MSH)
- Genesis state support

# Supported Transactions
1. Create a new account
2. Transfer coins between any two accounts 
3. Validators coin compensation for honest participation in layers consensus

# Supported API methods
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
- Deployed POET supproting service
- MSC faucet web service - ask to transfer coins and/or tokens to an account

# Primary Use Case
1. Build from source or download a packaged release
2. Start the node and use a REPL to create a new user account and perform node POST setup (Storage allocation for POST (250GB and up in 250GB increments) 
3. Run node in the background and participate in the consensus protocol as validator
5. Get validators coin awards according to the protocol for honest participation
6. Obtain coins from a public faucet / tap
7. Perform coin transactions with other users
8. View account balances
