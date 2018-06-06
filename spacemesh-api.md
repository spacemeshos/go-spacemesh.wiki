## Spacemesh API
The Spacemesh API is the main way for clients to interact with the OS.
The API defines the platforms supported operations for clients. There are 3 main concrete implementation of the API:
1. Internal Spacemesh API.
This implementation is internal to the go-spacemesh node software. The implementation of this API communicate directly with internal OS Services via well-defined APIs to provide capabilities to clients.
2. http-json API
Provided by a Spacemesh p2p node to expose the API on a well known tcp/ip endpoint. The implementation forwards requests to the Spacemesh API.
3. grpc API
Provided by a Spacemesh p2p node to expose the Spacemesh API to grpc clients. The implementatoin forwards requests to the internal Spacemesh API. As an  example, the `Spacemesh UI App` uses the grpc API to provide wallet and dashboard functionality to end users.

The `Spacemesh HTTP gateway` also implements the http-json and grpc APIs to allow light clients to connect to the platform and execute transactions.

Design question: does it suffice to provide a grpc API - how mature are web grpc/http2 clients ?
