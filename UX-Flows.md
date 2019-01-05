Bundle Distro Flow
1. User downloads and installs Spacemesh bundle (wallet + node) to desktop PC (Windoz, OS X or Linux)
2. Wallet app auto starts when install is done
3. User creates a new account
4. User is prompted to setup a new full node with his new account
5. Full node app opens with the new account public address provided as an awards address
6. User confirms the address (or can alternatively paste a different awards address) and continues the setup
6. Awards address is persisted in node config file and is used in future node sessions

Build from Source Flow
1. User builds Wallet and Full Node from a github release source
2. User starts the full node console app (although we asked to open the wallet first)
3. Full node prompts the user to paste an award account and recommends to create one in the Wallet app
4. User starts the wallet app, creates an address and copies it
5. User goes back to the full node, pastes the address and continues the node setup

Constraints / Ideas
- We'd like the full node app to remain a 100% console app without any fancy UI facade
- We'd like to enable auto-pasting of awards account only when a new node is being setupp to reduce the attack surface
- We can't prevent some users from opening the full node software before the wallet app. Therefore we need to present a message in this case (as part of the full node setup) prompting the user to paste an awards address or open the wallet to create one.
- We need to provide a local-only API in the full node to accept a new award account from a wallet app instance running on the same system while the node is in setup mode.