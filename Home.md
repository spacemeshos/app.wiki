Users interact with Spacemesh primary via `The Spacemesh APP`. The App include 2 main components:

1. [Wallet](https://github.com/spacemeshos/spacemesh-app/wiki/wallet)
2. [Dashboard](https://github.com/spacemeshos/spacemesh-app/wiki/dashboard)

- The App should be a universal web app that will have native packaging for iOS, Android, Web and Desktop (OS X, Windows, Linux). We'd like to achieve this by building on top of the [Cosmic Seed](https://github.com/spacemeshos/cosmic) project
- The main design concept is to share all app logic components and APIs between all platforms and use the same tech for data and action flows. e.g Redux. This is a similar to the Slack software architecture but using only `React Native` for implementing the UI
- The App should be primarily coded in Typescript for type safety and modern syntax
- The App should utilize the `Spacemesh API` via a Spacemesh gRPC server to connect to a local `Spacemesh Node` or to a remote node (or nodes pool) via a remote `Spacemesh https-json gateway`
- The App should be design with internationalization / localization in mind. The first release primary language will be English but we plan to add support to additional languages at a later phase
- The App main UI enables the user to switch between its main components (currently dashboard and wallet) while each component provides its own UI and UX. See [App Visual Design](https://github.com/spacemeshos/app/wiki/App-Home---Visual-Design)

Note that we work using open design methods - where all design work is done in the open, therefore things are a bit in flux and this project is under heavy active development. We will start with funded Gitcoin issues once the design matures. Contact us if you'd like to contribute to the visual design process.

## Visual Design Guides
- [Wallet](https://github.com/spacemeshos/app/wiki/wallet-visual-design)
- [Home Screen](https://github.com/spacemeshos/app/wiki/App-Home---Visual-Design)

## Related Projects
- [Cosmos UI](https://blog.cosmos.network/cosmos-ui-release-b841e3afc352)