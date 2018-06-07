# Overview
Our main goal is to create a simple, minimalistic, functional crypto currency powered by the permissionless Spacemesh protocol and to demonstrate the platform's security, distribution, usability and scalability properties on a public open testnet. POC 1 will not support smart contracts yet. Smart contracts is the main focus of POC 2.

## Node Features
- Native node packaging for linux, windoz and os x
- Basic node config via CLI flags or a config file
- Distribution will include the Basic `Spacemesh UI App` with a `Spacemesh wallet` and `dashboard` apps
- Startup experience: Create a Spacemesh user account using the wallet, perform the POST setup phase, join the testnet, sync to the canonical state and become a validator.
- An implementation of the Spacemesh blockmesh protocol
- POST setup phase with a GPU-optimized hashing algorithm
- Ship POET and NIPST supporting services
- User accounts and balances Merkle tree as the canonical state with native support for Spacemesh Coin (SMC) transactions
- Genesis state support

## Supported Transactions
1. Create a new account (in wallet app)
2. Transfer coins between any two accounts (transactions signed in wallet app)
3. Validators coin compensation for honest participation in layers consensus (award by the protocol inside the node app)

## Supported API methods
1. Read account data and balance
2. View full transactions history and canonical distributed state

## Network testing features
- Setup large-scale swarm on multiple regional cloud data centers
- Optimize protocol params for the most desirable tradeoffs
- Simulate various attack vectors
- Simulate large number of user transactions
- Validate resistance to double spending and ddos attacks

## Testnet
- Deployed foundation bootstrap nodes
- Deployed POET supporting web service
- Tap (faucet) request to receive Spacemesh coins to an account via a gitter chat channel

# Primary User Story
1. Build from source or download a packaged release
2. Create a new HD Wallet and a Spacemesh user account in the wallet app
3. Start the node and use its REPL to set coin-base account and perform node POST setup - storage allocation for POST, 250GB and up in 250GB increments
4. Run node in the background and participate in the consensus protocol as validator
5.   validators coin awards according to the protocol for honest participation
6. Get Spacemesh coins from a public faucet / tap
7. Perform coin transactions with other users
8. View account balances

# Secondary User Stories
## Testing
1. Find a security issue or another unexpected behavior and get bounty awards based on issue severity and impact
2. Participate in one of our published security bug bounties. e.g. break consensus protocol liveness or perform a successful Spacemesh coin double spend
3. Submit node performance data to the Spacemesh Cloud to help identify issues and measure node latency
