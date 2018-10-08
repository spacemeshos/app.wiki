Users interact with Spacemesh primary via `The Spacemesh APP`. The App include 2 main components:

1. [Wallet](https://github.com/spacemeshos/spacemesh-app/wiki/wallet)
2. [Dashboard](https://github.com/spacemeshos/spacemesh-app/wiki/dashboard)

- The App should be a universal web app that will have native packaging for iOS, Android, Web and Desktop (OS X, Windows, Linux). We'd like to achieve this by building on top of the [Cosmic Seed](https://github.com/spacemeshos/cosmic) project
- The main design concept is to share all app logic components and APIs between all platforms and use the same tech for data and action flows. e.g Redux. This is a similar to the Slack software architecture but using only `React Native` for implementing the UI
- The App should be primarily coded in Typescript for type safety and modern syntax
- The App should utilize the `Spacemesh API` via a Spacemesh gRPC server to connect to a local `Spacemesh Node` or to a remote node (or nodes pool) via a remote `Spacemesh https-json gateway`
- The App should be design with internationalization / localization in mind. The first release primary language will be English but we plan to add support to additional languages at a later phase
- The App main UI enables the user to switch between its main components (currently Dashboard and Wallet) while each component provides its own UI and UX. See [App Visual Design](https://github.com/spacemeshos/app/wiki/App-Home---Visual-Design)

Note that we work using open design methods - where all design work is done in the open, therefore things are a bit in flux and this project is under heavy active development. We will start with funded Gitcoin issues once the design matures. Contact us if you'd like to contribute to the visual design process.

## App Architecture and Supported Platforms
- The app is built on top of the [cosmic app seed](https://gitter.im/spacemesh-os/cosmic) so most of the UI code and all the app logic code and support services can be shared between all runtime platforms.
- We'd like to add platform specific customizations such as FaceID support for iPhoneX devices on a per-platform basis. Generally, the app should have 2 main UI modes - mobile for mobile class screens and desktop for tablets, desktop app display and desktop web display.
- On mobile, only the native apps will be supported as mobile web browsers are still clunky and provide a sub-par experience compared to mobile native apps. The web version can be desktop screen sizes only.
- App functionality which is not specific to the Spacemesh features should go into the Cosmic seed project.

### Desktop Class Screens
- Web app
- Electron natively packaged app for Windows, Linux and OS X platforms.

### Mobile Class Screens
- Native iOS and Android Apps

## Interaction Design Guides

### Draft mode:
- [App Interactions](https://github.com/spacemeshos/app/wiki/App-Interactions)
- [Wallet Interactions](https://github.com/spacemeshos/app/wiki/wallet-interactions-design)
- [Wallet Backup Interactions](https://github.com/spacemeshos/app/wiki/Wallet-Paper-Backup-Design)
- [Wallet Restore Interactions](https://github.com/spacemeshos/app/wiki/Wallet-Restore-Design)
- [Wallet file format](https://github.com/spacemeshos/app/wiki/Wallet-Data-File-Format)

### Deep active dev mode - ignore for now:
- [Payments ](https://github.com/spacemeshos/app/wiki/payments-interaction-desgin)
- [Wallet Paper Backup](https://github.com/spacemeshos/app/wiki/Wallet-paper-backup.md)

## Related Projects
- [Cosmic App Seed](https://blog.cosmos.network/cosmos-ui-release-b841e3afc352)
