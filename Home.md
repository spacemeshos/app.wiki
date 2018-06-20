Users interact with Spacemesh primary via `The Spacemesh APP`. The App include 2 main components:

1. [Wallet](https://github.com/spacemeshos/spacemesh-app/wiki/wallet)
2. [Dashboard](https://github.com/spacemeshos/spacemesh-app/wiki/dashboard)


- The App should be a universal web app that will have native packaging for iOS, Android, Web and Desktop (OS X, Windows, Linux). We'd like to achieve this by using ReactJS, flow, react-native and Electron 
- The main design concept is to share all app logic components and APIs between all platforms (e.g. Jscript modules + Flux). This is a similar architecture to Slack
- We'd like the App to be primarily coded in Typescript for type safety 
- The App should utilize the `Spacemesh API` via a Spacemesh gRPC server to connect to a local `Spacemesh Node` or to the platform via a remote `Spacemesh https-json gateway`
- We'd like to use [Semantic UI](https://semantic-ui.com/) for the user interface components and layout
- The App should be design with internationalization / localization in mind. The first release main language will be English.
