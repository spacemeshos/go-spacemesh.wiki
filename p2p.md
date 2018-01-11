**Warning - this file is outdated - skip it for now**

## p2p Routing
- Each node has hard-coded list of at least one but most likely up to 5 bootstrap nodes. One bootstrap node must be available for new nodes to join the network.
- When a node starts up, it should use khd routing protocol to add itself to the bootstrap node. 
- This will return a list of nodes that are 'close' (under `xor arithmetic`) to the node.
These are effectively random nodes as node ids are random.
- A node should most likely only keep up to n=5 online neighbors from the close peers list at any time and have additional peers on stand-by in case it fails to connect to one of the neighbors.
- Similar ideas are found in libp2p and eth peer routing algorithms.
- As the bootstrap node will add the new node to its routing table, other nodes will try to connect to the new node as it will be close to them at random.
- So joining the network requires only 1 call searchPeer(self) and 1 online bootstrap node.


## p2p Networking requirements

- Node Identity - Node id is its public key. There is really no need to derive a token/id from a public key in a way that requires another at least one network roundtrip to find the node's public key. The public key is already unique and public and so is perfectly suited to be used as the id.
- Encryption - end-to-end with forward-security (sym enc keys negotiated per session between nodes)
- Authentication - Receiver node should be able to auth sender node id
- Node Discovery - DHT: random discovery of neighbors for gossip protocol. Node should be able to dial any online node and connect to it.
- Bootstrapping - hard-coded nodes-set - start neighbors walk from this list.
- Base Protocol and multi-protocols - Support app-level protocols framed w base protocol.
- Protocols Multiplexing - Support multi-protocol messages over the same virtual connection.
- Protocols versioning - Support negotiation of protocol version between nodes.
- Gossip Protocol - Allow nodes to gossip over the base protocol

### Wire protocol (serialization)
We are going with `protobufs` as wire format for all data instead of having to write our own wire format (such as eth hand-rolled RLP format). There's great Go support for this format.

### Working with User Accounts
- Basic stuff for working with accounts (create, review, unlock)
- Unlock account method - caller must provide account pass-phrase to an account that is in the node's local keystore file. Session will unlock local account for signing purposes. All methods that require account signature can sign on behalf of that account.
- Methods that require account signature will have a version that supports accepting an account signature on the data. This allows nodes to execute such methods without access to the account private key.

## p2p protocol support - design
- We have built our own p2p stack above golang tcp/ip stack.



