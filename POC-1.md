# Overview / Goals
Our main goal is to create the simplest, minimalistic, functional crypto currency powered by the Spacemesh protocol and to demonstrate the platform's security, distribution, usability and scalability properties on a public open testnet.

# Node Features
- Native packaging for linux, windoz and os x
- Basic node config via CLI flags or a config file
- Join the testnet and sync to the canonical state
- Robust p2p and gossip capabilities - authentication, security and performance, peer discovery, bootstrap.
- Spacemesh protocol 0.1
  - POST setup phase with a GPU-optimized hashing algorithm
  - POET and NIPST supporting services
  - Tortoise and Hare protocols implemented over our blockmesh data structure
- Canonical ledger from the blockmesh
- User accounts and balances Merkle Trie as the canonical state with native support for Spacemesh Coin (SMC)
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
- Setup large-scale swarm on multiple regional cloud data centers
- Optimize params for the most desirable tradeoffs
- Various attacks simulations
- Large number of transactions simulations
- Validate resistance to double spending attempts

# Testnet
- Deployed foundation bootstrap nodes
- Deployed POET supproting service
- Tap (faucet) web service - request to receive Spacemesh coins to an account.

# Primary Use Case
1. Build from source or download a packaged release
2. Start the node and use a REPL to create a new user account and perform node POST setup (Storage allocation for POST (250GB and up in 250GB increments) 
3. Run node in the background and participate in the consensus protocol as validator
5. Get validators coin awards according to the protocol for honest participation
6. Get coins from a public faucet / tap
7. Perform coin transactions with other users
8. View account balances

# Secondary Use Cases
## Testing
1. Find a security issue or another unexpected behavior and get bounty awards based on issue severity and impact.
2. Participate in one of our published security bug bounties. e.g. break consensus protocol liveness or perform a successful Spacemesh coin double spend.
