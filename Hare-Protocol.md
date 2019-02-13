# The Hare Protocol Implementation

## Description
To read about the hare protocol itself please refer to this [page](https://github.com/spacemeshos/protocol/tree/master/hare)

### Definitions
**Consensus Process** - the process of a consensus on a single set of values

**Broker** - in charge of dispatching the messages of the hare protocol to the matching consensus process instance for handling

**Hare Orchestrator** - orchestrates the collection of running consensus processes. The orchestrator is also in charge of collecting the outputs of the consensus processes

## Design

### High-Level Block Diagram

![Hare Orchestrator](https://i.imgur.com/Chp2YZm.png)


![Consensus Process](https://i.imgur.com/6YfdDZ1.png)


## Implementation

### The Broker

### A Consensus Process

#### Trackers

### The Hare Orchestrator
