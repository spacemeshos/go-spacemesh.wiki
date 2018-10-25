
#### Package Sync

##### Description: 
sync  exposes a service that syncs the state of the known valid layers


Public API
* ###### Interface Service -
 
  An interface that represents the methods required for a sync service.

        type Service interface {
            Start()
            ForceSync() chan bool
            GetStatus() Status
            Close()
        }
  
* ###### Interface Layers -  
    an interface that represents the methods needed for interacting with the current layers we know 
        
        type Layers interface {
            AddLayer(layer []Block)
            GetLayerCount() int
        }


* ###### Interface BlockValidator  - (needs a better name )  
        type BlockValidator interface {
            CheckSyntacticValidty(block Block) bool
        }


## Structs

* ###### Struct Sync
            type Sync struct {   
                p2p         p2p.Service
                layers      Layers
                sv          BlockValidator
                config      Configuration
                forceSync   chan bool
                exit        chan bool
            }

  ###### Description -
   Sync implements the Service interface 


  ###### Public API 
  * func New(p2p p2p.Service, layers Layers, configuration Configuration) Service - creats a new Sync instance 

    All of Sync's methods.

      * Start() - this starts the service basically running a gorutine that runs the sync when needed (timer / force sync)   

      * Close() - closes all resources related to Sync 

      * ForceSync() chan bool - force a new sync

      * Status() Status - returns the sync status (RUNNING / IDLE) 

      * getBlockIdsByLayer(idx int) ([]string, error)  - gets block ids for a specific layer (sync stops if no ids)

      * getBlockById(id string) Block - gets a block by its id 

      * CheckSyntacticValidty(block Block) bool - validates block 

      * PeersLatestLayer() ![](https://drive.google.com/open?id=12UX9LNUxN_zM6Q5hAe9tcNcvyL551eSH)- get latest layer index known to peers 

![](https://drive.google.com/open?id=1CqhHX4d3ujNxyxCsLTboUNi-MGPyM3wY)
![](https://drive.google.com/open?id=12UX9LNUxN_zM6Q5hAe9tcNcvyL551eSH)