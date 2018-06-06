## Spacemesh Wallet

The wallet apps runs in the `Spacemesh UI` in a web browser or in the Spacemesh UI Electron native app. The wallet should be implemented as an HTML5 app.

Wallet main use cases:
1. Create a new HD Wallet - provide passphrase, write down randomly generated 12 words mnemonic. Save HW Wallet file.

- Get new Spacemesh user ID from HW Wallet. This should be the first address generated under the Spacemesh Coin HD Wallet namespace. User needs it to set a coin-base account for his node.

- Connect to a Spacemesh Node - this node can be a locally running Spacemesh Node with a functional grpc or http-json api endpoint or a remote `Spacemesh https gateway`.

- Sign transactions.
  - User needs to unlock his HD wallet using his passphrase to sign transactions.
  - See list of supported transactions for the `POC 1` milestone in the `POC 1` spec.
  - Transactions are broadcasted to the connected node API endpoint.
  - For the POC 1 milestone, account can always be the first Spacemesh account in the wallet.

- Restore HD Wallet from paper wallet backup.

- Get an account Spacemesh Coins balance.

Design notes:
- We need to obtain a coin ID for Spacemesh Coin.
