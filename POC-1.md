# Overview
Our main goal is to create a simple, minimalistic, functional crypto currency powered by the permissionless `Spacemesh protocol` and to demonstrate the platform's security, distribution, usability and scalability properties on a public open testnet. POC 1 will not support smart contracts yet. Smart contracts is the main focus of POC 2.

# Primary User Story
1. Build `Spacemesh Node` and `Spacemesh UI` apps from source code or download a packaged release
2. Create a new `Spacemesh HD Wallet` and a `Spacemesh user account`
3. Start a node and use its REPL to set a coin-base account and perform node POST commitment setup
4. Run node in a console session and participate in the consensus protocol as validator
5. Earn validators coin awards according to the protocol for honest participation
6. Get Spacemesh coins from the `Spacemesh Tap` (faucet)
7. Transfer Spacemesh coin to any account
8. View onchain account balances

# Secondary User Stories
## Testing Scenarios
1. Identify a security issue or another critical issue and get bounty awards based on issue severity and impact
2. Configure node to submit performance data to team Spacemesh so it identify critical issues and measure network latency

## Release Highlights
- Native `Spacemesh node` packaging for linux, windoz and os x
- Basic node config via CLI flags or a config file
- A barebones `Spacemesh UI App` with the `Spacemesh wallet app` and the `Spacemesh dashboard app`
- An implementation of the Spacemesh blockmesh consensus protocol
- POST setup phase with a GPU-optimized hashing algorithm
- Ship POET and NIPST supporting services
- User accounts and balances Merkle tree as the canonical state with native support for Spacemesh Coin (SMC) transactions=
- Genesis state support for network bootstrapping

## Supported Transactions
1. Create a new account (in wallet app)
2. Transfer coins between any two accounts (transactions signed in wallet app)
3. Validators coin compensation for honest participation in layers consensus (award by the protocol inside the node app)

## Supported API methods
1. Read account onchain meta-data and balance
2. View full transactions history and canonical distributed state

## Network testing highlights
- Setup a large-scale swarm on multiple regional cloud data centers
- Optimize protocol params for the most desirable tradeoffs
- Simulate various attack vectors
- Simulate large number of user transactions
- Validate resistance to double spending and ddos attacks

## Testnet
- Deployed foundation bootstrap nodes
- Deployed POET supporting web service
- Tap (faucet) request to receive Spacemesh coins to an account via a gitter chat channel
