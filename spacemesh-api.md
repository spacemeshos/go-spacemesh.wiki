## About Spacemesh API

The `Spacemesh API` should be the main way for clients to interact with the OS using various available end points. The API defines all platforms supported operations and services for clients regardless of their internal implementation details.

The `Spacemesh API` is going to be well-defined and versioned.

#### Spacemesh Full Node
- The Spacemesh full node should implement the Spacemesh API.
- This implementation is internal to the go-spacemesh full node software.
- The implementation of this API communicates directly with internal OS Services via well-defined APIs to provide capabilities to clients.
- All API endpoints exposed by the Spacemesh full node should use the internal API implementation.

The Spacemesh full node should provide the following Spacemesh API endpoints to external clients.

1. `http-json API`
Provided by a Spacemesh p2p node to expose the API on a well known tcp/ip endpoint. The implementation forwards requests to the Spacemesh API

2. `grpc API`
Provided by a Spacemesh p2p node to expose the Spacemesh API to grpc clients. The implementation forwards requests to the internal Spacemesh API. As an  example, the `Spacemesh UI App` uses the grpc API to provide wallet and dashboard functionality to end users

#### Spacemesh Gateway
The `Spacemesh Gateway` implements the `http-json API` and the  `grpc API` to allow light clients, dapps and wallets to connect to the platform and execute transactions over the Internet using https or the grpc protocols.

#### Spacemesh SDK
- The `Spacemesh SDK` provides the Spacemesh API to clients as a npm Javascript library and will use the `Spacemesh Gateway` end point to provide the API functionality.

#### Spacemesh Browser Extension
- The `Spacemesh Browser Extension` will provide the API to web clients.
