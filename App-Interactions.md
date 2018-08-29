## Overview
The App includes a view that enables the user to access all main app components. Currently wallet and dashboard.

## Desktop Design Concept

![](https://raw.githubusercontent.com/spacemeshos/app/master/design/resources/mocks2.0/desktop_account_first_view.jpg)

## Mobile Design Concept
![](https://github.com/spacemeshos/app/blob/master/design/resources/mocks2.0/mobile_menu.jpg)

----

## Visual Components
### Top Bar
The top bar (green in the mock) is consistent across all app screens. Click / tap on mobile displays the app's menu which provide access to all app features (wallet, dashboard, dapps, etc...). On desktop the menu is always visible on the left-side.


### Home Button
Provides easy access to the App Home (this screen) from any screen

### Network Identity & Status
- Includes display of the current network name. e.g. `Spacemesh Mainnet` or `Spacemesh TestNet 1`
- Includes display of the current network connection status (to a local Spacemesh Node or to a Spacemesh remote network gateway) - this is the green circle in the mock
- Clicking anywhere on this area should allow the user to switch between Spacemesh networks, e.g. mainent, testnet1, testnet2

### Help button
Clicking on it should display help for the currently displayed screen and the Top Bar commands

### Settings buttons
Clicking on it should display the app general settings screen

### Wallet Button
Clicking on it should display the `Spacemesh Wallet` main screen

### Dashboard Button
Clocking on it should access the `Spacemesh Dashboard` main screen

## Startup experience
- On first run, app should try to connect to a local Spacemesh Node. On failure, it should connect to the Spacemesh network using the remote https gateway.
- On future runs, app should attempt to connect to the same source it was connected to in the previous session
- On connection error, app should display the error and prompt the user to choose how to connect. e.g. to a local node or to a remote gateway
