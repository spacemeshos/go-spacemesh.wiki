## Spacemesh Wallet

The wallet apps runs in the `Spacemesh UI` in a web browser or in the Spacemesh UI Electron native app. The wallet should be implemented as an HTML5 app.

Wallet main use cases:
1. Create a new HD Wallet - provide passphrase, write down randomly generated 12 words mnemonic. Save HW Wallet file (see design notes below).

2. Get new Spacemesh user public address from HW Wallet. This should be the first address generated under the Spacemesh Coin HD Wallet namespace. User needs it to set a coin-base account for his node.

3. Connect to a Spacemesh Node - this node can be a locally running Spacemesh Node with a functional grpc or http-json api endpoint or a remote `Spacemesh https gateway`.

4. Sign transactions.
  - User needs to unlock his HD wallet using his passphrase to sign transactions.
  - See list of supported transactions for the `POC 1` milestone in the `POC 1` spec.
  - Transactions are broadcasted to the connected node API endpoint.
  - For the POC 1 milestone, account can always be the first Spacemesh account in the wallet.

5. Restore HD Wallet from paper wallet backup.

6. Get an account Spacemesh Coins balance.

Design notes:
- Wallet needs to implement BIP32, BIP39 and BIP44 - Multi-purpose passphrase protected HD wallet.
- See account file format spec in [Accounts](https://github.com/spacemeshos/go-spacemesh/wiki/node)

- We need to register a coin ID for Spacemesh Coin. See [BIP44](https://github.com/bitcoin/bips/blob/master/bip-0044.mediawiki) and [BIP44 LIST](https://github.com/satoshilabs/slips/blob/master/slip-0044.md)

- TODO: Specify Wallet Web UI and interactive users flow.
