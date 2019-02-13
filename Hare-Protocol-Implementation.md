# The Hare Protocol Implementation

## Description

### Audience
This page will describe the design and implementation details of the hare protocol.
It is mainly intended for programmers who want to use it as a reference implementation.
It is suggested to have a good understanding of [the hare protocol itself] (https://github.com/spacemeshos/protocol/tree/master/hare)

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
The broker is in charge of dispatching the messages of the hare protocol to the matching consensus process instance for handling

### A Consensus Process
A process of a consensus on a single set of values

#### Trackers

### The Hare Orchestrator
Orchestrates the collection of running consensus processes. The orchestrator is also in charge of collecting the outputs of the consensus processes

## Links
[The hare protocol itself] (https://github.com/spacemeshos/protocol/tree/master/hare)

[The hare documentation documentation] (https://godoc.org/github.com/spacemeshos/go-spacemesh/hare)