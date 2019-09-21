## Node, Accounts, Keys and Ids

### Node
- An Internet-connected computer running the `Spacemesh Node` software
- Each node is identified by a public `Node Id`
- The `Node Id` is the public key in a key-pair generated on node first run and persisted in node's settings file
- `Node Id` string is a base58 encoding of the binary Node Id

### Peer
- A peer is a Spacemesh node which is connected to another node over the Internet and has established a secure and authenticated session with that node
- Every `p2p message` is originating from a source peer but may be authored by another node on the network
- Our p2p infra supports full authentication of the message's sender and the message's author

### Node IDs and Keys

#### Keys
- Node public and private keys are `Secp256k1` keys
- A key `binary representation` is the key raw binary value. For public keys, this is the 33 bytes compressed format
- A key `string representation` is a `base58` encoding of the key `binary representation`
- Private keys are 32 bytes long
- Public key may be created from a 65 bytes uncompressed format of from 33 compressed format
- A public key is used for accounts and nodes ids. There is no separate id derived from the public key
- A Public key may be derived from a private key

### Accounts

#### Users Accounts
- A `user account` belongs to a real user who has access to the account's private. In some sense a user is a  `Secp256k1` key-pair
- User accounts are created and managed in the Spacemesh Wallet App
- The canonical Spacemesh identity is the base58 encoding of the account's public key
- The Spacemesh computer maintains data about user accounts such as the account's Spacemesh Coins balance and a nonce
- User accounts are added to the computer state only by a transaction that transfers Spacemesh coins to that user by another user or smart contract account
- Nonce - incremented when a user's transaction updates the computer state. Used to avoid adding more than one copy of a user's transaction
- Smart contracts template state. The user's state fir a templated smart contract (see below).
