# MS-1.0 - Expected date Fab 3rd, 2019
## Requirements
* P2P layer supporting DHT based on Kademlia, secured and authenticated sessions and proprietary Gossip protocol 
* Synchronise newcomers with latest mesh
* Minimal mining w/o PoST commitment - publishing block every epoch with real view and votes and transactions
* Minimal syntactic validation of new blocks - only structural, not validating eligibility  
* Contextual validation of new blocks - optimised Tortoise, no self healing
* Maintaining accounts state (balance, nonce) up until the point of consensus 
* Offchain BA on layer structure - complete Hare protocol support 

## How will it be tested? 
* Only honest miners
* Only valid transactions
* Malicious hare players (limited by half of the hare committee)

Test plan - TBD
Backlog - TBD