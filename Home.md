Users interact with Spacemesh primary via `The Spacemesh APP`. The App include 2 main components:

1. [Wallet](https://github.com/spacemeshos/spacemesh-app/wiki/wallet)
2. [Dashboard](https://github.com/spacemeshos/spacemesh-app/wiki/dashboard)

- The App should be a universal web app that will have native packaging for iOS, Android, Web and Desktop (OS X, Windows, Linux). We'd like to achieve this by using node.js ReactJS, Flux, React-native and Electron 
- The main design concept is to share all app logic components and APIs between all platforms (e.g. Jscript modules + Flux). This is a similar to the Slack software architecture
- The App should be primarily coded in Typescript for type safety and modern syntax 
- The App should utilize the `Spacemesh API` via a Spacemesh gRPC server to connect to a local `Spacemesh Node` or to a remote node (or nodes pool) via a remote `Spacemesh https-json gateway`
- We'd like to use [Semantic UI](https://semantic-ui.com/) (we need to figure out if that project is well maintained and viable) or Bootstrap (a safer choice) for the user interface components and layout
- The App should be design with internationalization / localization in mind. The first release main language will be English
- The App main UI enables the user to switch between its main components (currently dashboard and wallet) while each component provides its own UI and UX

Note that we work in an open design methods - therefore things are a bit in flux and this project is under heavy active development. We will start with funded gitcoin issues once the design settles a bit.
