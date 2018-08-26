## First Time User Experience
When the wallet is accessed by a user for the first time on a platform, the app should create a new `HD Wallet` for the user based on user-provided passphrase.

### First Time UX Screen Mock

<h1 align="center">
<img width="1000px" src="https://raw.githubusercontent.com/spacemeshos/app/master/design/resources/mocks2.0/desktop_first_time_pin.jpg" />
<img width="700px" src="https://raw.githubusercontent.com/spacemeshos/app/master/design/resources/mocks2.0/mobile_unlock_new_wallet.jpg" />
</h1>

#### Interaction Design
- The app creates a new wallet and a new default account for the user automatically
- The user is prompted to protect his wallet with a passphrase or using bio auth (Face ID, Touch ID, etc...)
- User can click on help to get support text about the interactions in each screen
- Providing a passphrase moves the user to the confirm passphrase step (see below)
- Using a bio auth method such as Face ID or Touch ID bypasses the confirm passphrase step
---

#### Passphrase Confirmation Screen Mock

<h1 align="center">
<img width="700px" src="https://raw.githubusercontent.com/spacemeshos/app/master/design/resources/mocks2.0/mobile_confirm_pin.jpg" />
</h1>

#### Interaction Design
- The App prompts the user to verify his passphrase and recommends the user to store his / her passphrase in a password manager
- User can `start over` in case he or she didn't memorize his passphrase
- Confirming the passphrase takes the user to the default main account view in the new wallet

---

#### Default Account View

<h1 align="center">
<img width="1000px" src="https://raw.githubusercontent.com/spacemeshos/app/master/design/resources/mocks2.0/desktop_account_first_view.jpg" />
<img width="700px" src="https://raw.githubusercontent.com/spacemeshos/app/master/design/resources/mocks2.0/mobile_account_first_time.jpg" />
</h1>

#### Visual Elements and Interaction Design
- `Wallet name` - Displays a user-friendly wallet name. With a reasonable default unique name. Clicking on the name should allow user to rename the wallet
- `Wallet address` - Displays the public key of the first address for this HD Wallet (default address). Clicking on the address should display the full address and copy it to memory
- `Copy address button` - Enables user to copy public address to clipboard. Clicking on it should copy the current displayed address to clipboard
- `QR Code button` - Enables user to display the displayed address QR code. Clicking on it should display a large QR code image designed to be scanned by a mobile Spacemesh wallet or to be copied and shared.
- `Help button` - Enables user to access screen support / help topics. Clicking on this button should display help topic for each screen visual element and interactive feature
- `Settings button` - Enables user to access the wallet's settings. All wallet options should be accessible via the settings screen
- `Spacemesh Coins balance` - Displays the `Spacemesh Coin` balance of the displayed address and the estimated Fiat value based on a fiat value oracle
- `Warning area` - Displays warning based on wallet's state such as the case where the user didn't create a `paper backup` for the wallet
- `Pay button` - Enables user to transfer `Spacemesh Coins` to another account. Clicking on this button should trigger the `Payment use case` interaction
- `Get coins button` - Access testnet faucet (tap) when connected to a testnet, and instructions on how to get paid in `Spacemesh Coins` when connected to a mainnet. On mobile native this should include a method to scan a Spacemesh address QR codes using the mobile phone's camera
- `Applets button` - Access `Spacemesh Apps` (smart contracts) and `Spacemesh Tokens` features. Clicking on it should enable the user to interact with smart contracts and tokens

---
