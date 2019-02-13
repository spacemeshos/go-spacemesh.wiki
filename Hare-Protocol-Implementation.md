# The Hare Protocol Implementation

## Description

### Audience
This page will describe the design and implementation details of the hare protocol.
It is mainly intended for programmers who want to use it as a reference implementation.
It is suggested to have a good understanding of [the hare protocol itself](https://github.com/spacemeshos/protocol/tree/master/hare).

### Background
The hare protocol is used to achieve consensus on a given set of values.
Most of the protocol logic is done in the ConsensusProcess.
This implementation supports having more than one consensus concurrently as you shall see later on when we describe the broker and the orchestrator.


## Design

### High-Level Block Diagram

![Hare Orchestrator](https://i.imgur.com/Chp2YZm.png)


![Consensus Process](https://i.imgur.com/6YfdDZ1.png)


## Implementation


### The Broker
Since there could be multiple consensus processes at a time, we are using a broker to dispatch the incoming messages of the protocol to the matching consensus process instance.
The broker supports registration and unregistration of identifiable instances.
On an incoming hare message, the broker will pick to see to which instance the message is intended to and write it to the registered channel.

### A Consensus Process
A consensus processes is the implementation of the logic of the hare protocol.
Since the moment the CP starts the protocol follows the rounds logic.
Since each round has different messages and logic, we delegate some of that logic to **trackers**. Each message type has its corresponding tracker that is in charge to keep track of the relevant state for the specific message type.

### The Orchestrator
The orchestrator keeps track of the collection of running consensus processes. It is also in charge of collecting the last X outputs of the consensus processes and can be queried later for the output matching a specific instance.

## Links
[The hare protocol itself](https://github.com/spacemeshos/protocol/tree/master/hare)

[The hare documentation documentation](https://godoc.org/github.com/spacemeshos/go-spacemesh/hare)