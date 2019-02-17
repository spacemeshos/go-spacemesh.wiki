# The Hare Protocol Implementation

## Description

### Audience
This page will describe the design and implementation details of the hare protocol.
It is mainly intended for programmers who want to use it as a reference implementation.
It is suggested to have a good understanding of [the Hare protocol](https://github.com/spacemeshos/protocol/tree/master/hare).

### Background
The Hare protocol is used to achieve consensus on a given set of values.
Most of the protocol's logic is done in the ConsensusProcess.
This implementation supports having more than one consensus concurrently as you shall see later on when we describe the broker and the orchestrator.


## Design

### High-Level Block Diagram

![Hare Orchestrator](https://i.imgur.com/Chp2YZm.png)

![Consensus Process](https://i.imgur.com/ZMxf6zA.png)

## Implementation


### Broker
Since there could be multiple consensus processes at a time, we are using a broker to dispatch the incoming messages of the protocol to the matching consensus process instance.
The broker supports registration and un-registration of identifiable instances.
On an incoming Hare message, the broker will pick in the message to check the instance id to which the message is intended to and pass it to the registered instance (through the corresponding channel).

### Consensus Process
The consensus process is the implementation of the Hare protocol's logic.
Since the moment the CP starts the protocol follows the rounds logic.
Since each round has different messages and logic, we delegate some of that logic to **trackers**. Each message type has its corresponding tracker that is in charge to keep track of the relevant state for the specific message type.

### Orchestrator
The orchestrator keeps track of the collection of running consensus processes. It is also in charge of collecting the last X outputs of the consensus processes and can be queried later for the output matching a specific instance.

## Links
[The Hare protocol itself](https://github.com/spacemeshos/protocol/tree/master/hare)

[The Hare documentation](https://godoc.org/github.com/spacemeshos/go-spacemesh/hare)