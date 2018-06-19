## Spacemesh UI App

Users interact with Spacemesh primary via `The Spacemesh UI APP`. The App include 2 main components:

1. [Wallet](https://github.com/spacemeshos/go-spacemesh/wiki/wallet)
2. [Dashboard](https://github.com/spacemeshos/go-spacemesh/wiki/dashboard)

- The UI App should be html-5 (json/react-redux) app that may be executed in a web browser or in a native Electron app.
- The App should use the `Spacemesh API` via a Spacemesh grpc server to connect to a local p2p node or to the platform via a remote `Spacemesh https gateway`.
- Our initial priority is a desktop app and not mobile apps. The mobile native apps will most likely be react-native apps.
- We'd like to use [Semantic UI](https://semantic-ui.com/) for the user interface
- We'd like to use Typescript over Jscript as the main dev language