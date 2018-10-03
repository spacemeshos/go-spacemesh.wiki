## About Spacemesh API

The `Spacemesh API` should be the main way for clients to interact with the OS using various available end points. The API defines all platforms supported operations and services for clients regardless of their internal implementation details. The API is provided to clients by several `Spacemesh API Providers`.

#### Spacemesh Full Node
- The Spacemesh full node should implement the Spacemesh API
- This implementation is internal to the go-spacemesh full node software
- The implementation of this API communicates directly with internal OS Services via well-defined APIs to provide capabilities to clients
- The internal interface provides the API to the various API endpoints
- All API endpoints exposed by the Spacemesh full node should use the internal provided API to provide it to clients

The Spacemesh full node should provide the following Spacemesh API endpoints to external clients.

1. `http-json API`
Implemented by a Spacemesh p2p node to provide the API over a well known tcp/ip endpoint using http-json. The implementation forwards requests to the Spacemesh API.

2. `grpc API`
Implemented by a Spacemesh p2p node to provide the Spacemesh API to grpc clients. The implementation forwards requests to the internal Spacemesh API. As an  example, the `Spacemesh UI App` uses the grpc API to provide wallet and dashboard functionality to end users.

#### Spacemesh Gateway
The `Spacemesh Gateway` implements the `http-json API` and the  `grpc API` to allow light clients, dapps and wallets to connect to the platform and execute transactions over the Internet using https or the grpc protocols. It provides the Spacemesh API via these endpoints.

#### Spacemesh SDK
- The `Spacemesh SDK` provides the Spacemesh API to clients as a npm Javascript library and using the `Spacemesh Gateway` end point. The SDK enables Javascript apps to integrate Spacemesh functionality. In the future, additional sdks will be made available to enable Spacemesh integrate with non-javascript apps.

#### Spacemesh Browser Extension
- The `Spacemesh Browser Extension` provides the API to web clients via the Spacemesh SDK.
