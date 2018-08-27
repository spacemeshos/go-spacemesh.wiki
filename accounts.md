## User Accounts

**This spec is outdated an no longer valid - please ignore**

A Spacemesh user account is a `secp256k1` key pair. The account id and address is its base58-encoded public key. It is the user's responsibility to secure his or her private account key.

Users work with accounts in the `wallet app` which is part of the `Spacemesh UI App`.

The wallet app enables users to create and use standard crypto `HD Wallets`.

The go-spacemesh node itself does not have access to user account private keys.

Supporting `HD Wallet` standards such as [BIP32](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki) and [BIP39](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki) will allow hardware key providers to easily add support to Spacemesh Coins.

Technically, users don't create an account, they create an HD Wallet which includes several user accounts and a convention determines the identity of the default user account in the wallet.

More advanced users may use additional accounts from the same HW Wallet.

## Account creation notes
- Users create an HD wallet that can hold many Spacemesh user accounts and we use the first public key pair under the BIP23 account as the default wallet account
- We follow the BIP39 Mnemonic seed creation pattern for restoring a BIP32 HD wallet from paper wallet backup
- A locally generated random seed creates a random 12 words seed that the user needs to print and backup as a paper wallet
- We can support multiple languages in the future but we'll start with English seed words
- We'd like to follow [BIP38](https://github.com/bitcoin/bips/blob/master/bip-0038.mediawiki) for passphrase-protecting the seed using scrypt
- The seed generates an HD wallet with several Spacemesh coin accounts
- The default account is the first key pair in the generated HD wallet
- The wallet canonical name is the public key of the default account
- User is responsible for saving his passphrase in a password manager, to backup his wallet seed in a safe storage space. User is able to restore his HD wallet and associated Spacemesh user accounts with the seed.

## Spacemesh Validation Awards
- The go-spacemesh p2p node has no access to user accounts private keys.
- Users configure their node software `coin-base account` by providing a user account public key via the node config file or runtime cli flags.
- Node validation awards are assigned to the `coin-base account` by the Spacemesh protocol.

## Signing Transactions
- To sign transactions (and to execute smart contract methods) users use the wallet app.
- The wallet app communicates with the node using the node's `Spacemesh API` endpoints (grpc or http-json servers)
- Alternatively, a wallet app may be configured to work with a remote `Spacemesh http gateway` which also implements the `Spacemesh API`
- The `Spacemesh API` include methods to submit signed user transactions.


## HD Wallet Data File Spec

##### Wallet File (stored at rest)
- User wallet mnemonic seed should be stored encrypted with the user provided passphrase and salted on disk. This provides some security against attackers which gain access to the wallet data file
- The passphrase should only be stored in the user's password wallet (ideally both on his PC and at least one mobile device)
- Wallet file name is `{friendly-user-provided-wallet-name}.json`
- Friendly wallet name is set by user to allow easy identification and backups. It must be unique across wallets on the same Spacemesh UI installation as all wallet files will be saved in the same local file system directory

##### Wallet file format
- `Scrypt` is used to derive a strong key from user provided passphrase which may be weak passwords
- Json is used as the file format instead of a binary opaque format to make the account data semi-human-readable and to allow users to view backed-up account files
- The encrypted string is the mnemonic HD wallet seed
- The defaultUserAccountId is the public key of the default user account for the wallet. In BIP44 terms this is by default `account[0].keypair[0].publicKey()`. Advanced users may change this to any other public key pair in the wallet
- `defaultUserAccountPath` - is the HD Wallet path to the default user account for this wallet. By default it is `/0/0/0`. Advanced users may change it to point to any keypair in the HD Wallet

```json
{
  "defaultUserAccountId": "GZsJqUXaEPs35S1HRZehp45eiKRJ3YJfdAH63wkiZYiYyhLanf",
  "defaultUserAccountPath": "/[acct-id]/0/[key-pair-id]"
  "walletName" "User provided friendly wallet name",
  "crypto": {
    "cipher": "AES-128-CTR",
    "cipherText": "8662bcdb82f8a38f2d4c3a1b6d848fbb19f03d02388aca9442d5e4cc7b5c70aff02c452b",
    "cipherIv": "106c11fa110e99fdcbc5b4a29ddbff7d",
    "mac": "7c5df1ef3bde5e2642931298a9b00fe4375e8722f32e879a155e0d031dd39cf1"
  },
  "kd": {
    "n": 262144,
    "r": 8,
    "p": 1,
    "saltLen": 16,
    "dkLen": 32,
    "salt": "48464c24034c1e706c82336172b67156"
  }
}
```

###### Strings encoding
- We use base58 for account public key as the canonical encoding but other data is hex encoded.
- defaultUserAccountId - base58 - also the account id
- cipherText - hex
- cipherV - hex
- mac - hex
- salt: hex

Refs
- https://www.tarsnap.com/scrypt/scrypt.pdf
- https://github.com/ethereum/go-ethereum/wiki/Passphrase-protected-key-store-spec
- https://github.com/Gustav-Simonsson/go-ethereum/blob/improve_key_store_crypto/crypto/key_store_passphrase.go#L29

- Technically, a `secp256k1` public key can be derived from its paired private key, but it is useful to store the default account public key in the wallet file.
- The descriptive file name also aids users in doing backups
- To restore an HD wallet from a key file, user must retain his or her provided passphrase
- Users that lose access to the passphrase may restore their HD wallets from the paper seed backup

##### Wallet passphrase
- User provided
- Not persisted in the wallet file
- Users are recommend to generate these using a strong random password generator such as 1-password
- To access an account private key, user must provide: (passphrase, salt, kdfparams params, cypher init vector). Passphrase is something user has to remember/know, the other params are something user has to have - a key file
