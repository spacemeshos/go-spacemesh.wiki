# Dolev Strong Consensus algorithm
Dolev strong is a consensus algorithm we chose to use in the spacemesh protocol, this algorithm allows to safely coordinate a message between spacemesh nodes even when there are adversary or faulty nodes in the current layer.
This is the fast algorithm for reaching consensus on which new blocks should be added into the block-mesh at this point

## Algorithm description
The consensus algorithm consists of one sender and multiple receivers. In our case each sender is a node and the message is the blocks which the node thinks should be added to the block- mesh. This protocol guarantees a message to be passed to all nodes at the end of t round - each round is a timeslot where nodes can send messages to each other. At the end of t rounds, given that there are less than t faulty adversary nodes, a correct message is passed along between all nodes in the current layer. A faulty sender may try to cause the entire protocol to fail by sending one message to one sub group of nodes and another message to another sub group. This can be used to perform double spend. This consensus algorithm detects such attempts and it is guaranteed that all honest receivers will agree that the output should be NULL and discard the messages received from the malicious sender and preventing it to affect the protocol.
This algorithm achieves consensus between nodes in O(n^2) where the n is number of nodes. One node starts the consensus by sending a message `m` which holds a value and the nodes signature. since the first message, for each time period (round) named p, each receiving node should do the following:

- validate the message - check that the nodes signature is valid - do so for each signature received, also check that the sender nodes has signed the message
- validate number of signatures - for round k, k different valid signatures must be present in the message
- repeat the message to all nodes that haven't signed the message yet

## Package design
The main module created will be DSC (Dolev Strong Consensus), this module will utilize the p2p network to pass down messages to other peers and use ntp module to sync time between all nodes.

### DolevStrongInstance struct
The `DolevStrongInstance` module will run one sender instance to convey it’s nodes message and will run another n receiver instances which will receive messages from other nodes.

This module assumes that all nodes are synched with the same clock. A DS consensus algorithm must start at an exact time on all nodes at once. after algorithm starts each node needs to send data according the algorithm in certain time frames called phases.

Our algorithm implements both sender and receiver at the same time, meaning that each node will both try to reach consensus on it’s own message while listening to other messages received from other sender nodes in the network

#### API
The Consensus algorithm used in our protocol must follow the following API:
- `StartInstance(msg OpaqueMessage) []byte` : Starts an instance of the consensus algorithm, tries to reach consensus on message `msg`, returns bytes of the agreed message as output. this method blocks until consensus is reached between nodes
- `GetOtherInstancesOutput() map[string][]byte` : this method should be called after StartInstance has finished, since all instances run at once and should start at the same time, after this instance is finished, this method returns output of other instances that tried to reach consensus at the same time period, the key is the sender’s public key as ID, value is the message this instance has delivered - if the instance is of a malicious or faulty sender, i.e wrong signatures were found or different messages received from each sender, the instances output will be nil
- `Abort()` - aborts the consensus algorithm

#### Implementation
The Dolev Strong implementation contains these main methods:
- `StartListening` : listents to new dolev strong consunsus attempts from different nodes. For each sender instance a receiver instance of type `DolevStrongInstance` is created. The receiver listens to all incoming messages in a layer from a specific initiating sender. after receiving a message it is validated and sent to proper nodes according to the algorithm. each output received from such instance is stored in a map by source node ID.
- `SendMessage` : sends a new message to the consensus network. this function waits for t+1  phases, after which, the algorithm assumes nodes has reached consensus about the message
- `ReceiveMessage(message *pb.ConsensusMessage) error` : receives a message from a specific sender, performs validation and sends the message to other receivers if needed. Returns error if message is invalid according to the algorithm.


#### additional data structures and structs
- `DolevStrongInstance` : an instance which aggregates all values received from dolev strong rounds until current phase, this instance is created for each sender node in the layer, and it is responsible for receiving the messages, validating them, and passing them along to other nodes in the layer in the correct round.
- `map[nodeId]DSCInstance` : a map between nodeId and the aggregated values received from their DS consensus instance

#### DS message breakdown
`message consensusMessage:`
`messageData msg` : the message object
`validator validators` : list of validators
 
`message messageData:`
`data` : actual opaque data for agreement
`authPubKey` : sender's public key

`message validator `
`authPubKey` : Authoring node Secp256k1 public key (32bytes) - may not be sender
`authorSign` : Signature of message data by author + method specific data by message creator node. format: hexEncode([]bytes)


#### configuration of the DSC module:
- `timePerRound double` : time of the entire round (?needed here?)
- `adversaryNodeNum int`: number of adversary nodes this algorithm will handle (this will also set the time needed for the algorithm to finish it's run and reach consensus over the network)
- `networkProppogationTime float`: network delay to allow packets to receive.
- `nodesPerLayes int` : how many nodes participate in a new layer
- `layerInterval Time.time` : a config that allows us to know when an DSC instance can start it's run, since all nodes in layer must be synched to properly calculate the phase number

#### module dependencies:
- `timesync` : The module will be used to sync the time across all nodes
- `crypto` : This module will allow signature validation
- `p2p` : Will provide way to communicate with other nodes in the network using p2p


### DSC Testing
TBD

## Dolev String Test Plan

|   |  |  |
|  ------ | ------ | ------ |
|  **Test Desc** | **Result** |  |
|  **Sanity** |  |  |
|  One honest sender | output received all nodes in layer | v |
|  Multiple honest synchronous senders | all outputs are received | v |
|  Sender joins layer with new message | all outputs are received | v |
|  **Malicious Sender** |  |  |
|  Invalid signature | protocol instance will fail |  |
|  Sender sends 2 messages at start | protocol instance will fail | v |
|  Sender sends message A to 50% and message B to 50% | protocol instance will fail | v |
|  Sender sends message with delay of k rounds | protocol instance will fail | v |
|  Sender sends 1 message at start and 1 message with delay of k rounds | protocol instance will fail | v |
|  Sender signs message multiple times | All outputs received? | v |
|  **Malicious Receiver** |  |  |
|  Receiver sends different value after some other receivers signed it | protocol instance will fail - perhaps | v |
|  Mafia: multiple malicious senders k send message with k signatures in round k | protocol instance will fail |  |
|  Receiver withholding messages for k rounds | protocol instance will fail | v |
|  Receiver re sends message in round k | ?? |  |
|  T+2 malicious senders | ?? |  |
|  Receiver sends output only to remaining_nodes / 2 | ?? |  |
|  **Network** |  |  |
|  Run happy flow with delays of up to 1 round time | output received all nodes in layer |  |
|  K receivers do not send messages at all | output received all nodes in layer |  |
|  **Benchmarking** |  |  |
|  Send 8mb message | Check timing issues |  |

