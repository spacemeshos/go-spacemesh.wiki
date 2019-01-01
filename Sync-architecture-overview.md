
#### Package Sync

##### Description: 
sync  exposes a service that syncs the state of the known valid layers

### sync sequence diagram 


![](https://github.com/almogdepaz/pics/blob/master/Sync%20Protocol.png)



### Messages
		message FetchBlockReq {
      		uint32 Id = 1;
		}

		message FetchBlockResp {
			uint32 Id = 1;
			Block block = 3;
		}

		message LayerHashReq {
			  uint32 layer = 1;
		}

		message LayerHashResp {
			bytes hash = 1;
		}

		message LayerIdsReq {
			  uint32 layer = 1;
		}

		message LayerIdsResp {
		repeated  uint32 ids = 1;
		}

		message Block {
			 uint32 Id = 1;
			uint32 layer = 2;
			repeated uint32 VisibleMesh = 3;
		}




Public API
* ###### Interface Service -
 
  An interface that represents the methods required for a sync service.

        type Service interface {
            Start()
            ForceSync() chan bool
            Status() Status
            Close()
        }
  
* ###### Interface Layers -  
    an interface that represents the methods needed for interacting with the current layers we know 
        
        type Layers interface {
            AddLayer(layer []Block)
            LayerCount() int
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
                bv          BlockValidator
                config      Configuration
                forceSync   chan bool
                exit        chan bool
            }

  ###### Description -
   Sync implements the Service interface 


  ###### Public API 
  * func NewSync(srv server.Service, layers mesh.Mesh, bv BlockValidator, conf Configuration, log logging.Logger) *Syncer 
    All of Sync's methods.

      * Start() - this starts the service basically running a gorutine that runs the sync when needed (timer / force sync)   
`
      * Close() - closes all resources related to Sync 

      * ForceSync() chan bool - force a new sync
      
      * getLayerHashes(index mesh.LayerID) (map[string]Peer, error) - gets hash of layer block ids from each peer

      * getIdsForHash(m map[string]Peer, index mesh.LayerID) (chan mesh.BlockID, error) -gets block ids for each layer hash

      * getBlockById(id string) Block - gets a block by its id 

      * CheckSyntacticValidty(block Block) bool - validates block 




