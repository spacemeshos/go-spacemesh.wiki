## Spacemesh Wallet

- The wallet apps runs in the context of the `Spacemesh UI` in a web browser or in the Spacemesh UI Electron native app.
- The wallet should be implemented as a node.js app with react-redux-smantic-ui for the front end.

### Primary Use Cases
1. Create a new user `account` (technically this creates a new HD Wallet and the account is created from one of of the wallet's key pairs). Provide passphrase, write down randomly generated 12 words mnemonic. Save HW Wallet file to store (see design notes below)

2. Obtain a Spacemesh user public address from HW Wallet. This should be the first address generated for th first account (account 0) in the Spacemesh Coin HD Wallet namespace. User needs it to provide a coin-base account for its node

3. Connect to a Spacemesh Node - this node can be a locally running Spacemesh Node with a functional grpc or http-json api endpoint or a remote `Spacemesh https gateway`

4. Sign transactions
  - User needs to unlock his HD wallet using his passphrase to sign transactions
  - See list of supported transactions for the `POC 1` milestone in the `POC 1` spec
  - Transactions are broadcasted to a connected node API endpoint
  - For the `POC 1 milestone`, account can always be the first Spacemesh account in the HD wallet.

5. Restore HD Wallet from paper wallet backup

6. Get an account Spacemesh Coins balance

7. Backup HD Wallet data file

Design notes:
- Wallet needs to implement BIP32, BIP39 and BIP44 - Multi-purpose passphrase protected HD wallet.
- See account file format spec in [Accounts](https://github.com/spacemeshos/go-spacemesh/wiki/node)
- We need to register a coin ID for Spacemesh Coin. See [BIP44](https://github.com/bitcoin/bips/blob/master/bip-0044.mediawiki) and [BIP44 LIST](https://github.com/satoshilabs/slips/blob/master/slip-0044.md)
- TODO: Specify Wallet Web UI and interactive users flow.

- Wallet need to manage multiple HD wallets instances so user can switch between different wallets (mainent milestone only).

### First time user experience flow
1. On startup, start new HD wallet flow...
2. Prompt user for a passphrase he needs to store in password locker. Text input + Config.
3. Generate a mnemonic seed from secure local RNG and display to user (English only or support multiple languages)
4. Prompt user to write down the seed and consider prompting for confirmation. e.g. user needs to type 'I wrote it down'.
5. Display HD Wallet main Spacemesh account to user and instruct him to use it as coinbase in his node.
6. Save key-pair index to storage as default wallet user account (allows user to switch accounts by picking new pairs from the HD Wallet)

Notes
- Optional - Name Wallet (My Spacemesh Wallet)
- Optional - Name Account (My Spacemesh User Account)

### On-going use - startup flow
Condition: HD wallet and default user account loaded from local wallet store. Otherwise, start the first time user experience flow.
1. Connect to a node on startup (automatically to a local node)
2. Allow user to connect to a different node or gateway accessible on the network
3. Display connection state and Spacemesh network id. e.g. Testnet, Mainnet
4. Display default user account id (string + barcode)
5. Display transfer token command to trigger coin transfer feature
6. Display request Spacemesh Coins command (testnet only)
7. Display command to create a new HD wallet (advanced)

### Transfer Coins flow
1. User clicks on the transfer coins command
2. Prompt the user for his HD wallet passphrase
3. Unlock the HD wallet using the passphrase and can access the user account's private key
4. Prompt user for amount to transfer and destination account address
5. Pack params into `transaction binary format` and sign the payload with the user's private key
6. Send the transaction to the Spacemesh API via the connected server
7. Show transaction status (pending / confirmed)

### Misc Features
- Show a list of all transactions performed by a user
- Provide button for copying public account address to the clipboard

### Terminology
- `Wallet App` - the Spacemesh Wallet app
- `Spacemesh Wallet` - A BIP32 HW Wallet. The `Wallet App` manages access to one ore more wallets. Typical users will only need to use one wallet. Advanced users may require access to additional HW wallets. Each HW Wallet is protected by a passphrase and is recoverable from a Mnemonic passphrase.
- `Spacemesh Account` - specified by a unique indexed key pair in BIP44 account id, and not identical to `BIP32 accounts`. Each `BIP32 account` contains one ore more `Spacemesh Accounts`.

### BIP44 conventions

```
m / 44 / `SM_COIN_TYPE` / account_id / 0 / address_index
```

- m / 44 are hard-coded constants per BIP 44
- change entry (one before last) is constant 0
- SM_COIN_TYPE - registered Spacemesh coin type - note that this includes the notion of the network id. e.g. SMC for mainnet, SMCT1 for testnet 1, SMCT2 for testnet 2, etc...
- default value for account id is 0. Non-0 account ids is an advanced feature.
- The default address for a new account is the address in index 0

#### Examples
- m/4/SMC/0/0/0 - address 0 of Spacemesh mainnet account 0
- m/4/SMC/0/0/1 - address 1 of Spacemesh mainnet account 0
- m/4/SMCT1/1/0/2 - address 2 of Spacemest testnet1 account 1

### More Info
- BIP39 Mnemonic code for generating deterministic keys. Read more at the official BIP39 spec
- BIP32 Hierarchical Deterministic Wallets. Read more at the official BIP32 spec
- See the demo at bip32.org
- BIP44 Multi-Account Hierarchy for Deterministic Wallets. Read more at the official BIP44 spec

## QR Codes Support
- Research libs to generate QR code for a Spacemesh public key.
