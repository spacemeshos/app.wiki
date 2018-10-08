## Wallet Product Notes
### Terminology, Use Cases and Requirements

### Overview
- We separate the product specs into use cases / requirements guides and visual design / interaction design guides. The use cases describe `what` flows should be supported by the wallet. The interaction design guides describe `how` the features that implement the use cases should look and feel on desktop and mobile screen classes.
- The wallet app runs in the context of the `Spacemesh App` in a web browser, natively on a mobile device (iOS or Android), or in the Spacemesh App native cross-platform desktop app (on OS X, Windows or Linux). The app and the wallet are implemented in Javascript and can use npm modules, including modules that contain wasm code.

### Terminology
- `Wallet App` or `Wallet`- the Spacemesh Wallet app. It includes the wallet, dashboard and additional features.

- `Network` - mainnet, testnet1, testnet2, etc… identified by an id.

- `Spacemesh Wallet` (`Wallet`)
    - Passphrase / pin (or bio-auth on supported platforms) protected with optional paper backup phrases
    - Contains one or more accounts. One default account and optional additional accounts
    - Has a friendly display name with a reasonable default. e.g. 'Main Wallet'
    - Has a backup-able data file which contains passphrase encrypted wallet and account data
    - Implemented using the `BIP44 HD Wallet` spec and additional related BIPs
    - Associated with only one network id.    


- `Account`
    - Has one BLS signature key-pair (private and public key)
    - Has an account public address which is its public key
    - Has a friendly display name with a reasonable default. e.g. 'Main Account'
    - Always belongs to a specific wallet
    - An account private key should be only accessible by account owner (by unlocking the account’s wallet)
    - Associated with only one specific network id

    ```
    Network Id -> Wallet (random seed) -> Default Account + Optional additional accounts.
    ```

- `Signatures Scheme`
    - Accounts should use BLS signatures
    - We need to implement support for deriving BLS signatures from one master random seed by extending [BIP32](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki) key derivation, which  only supports `secp256k1` signatures


- `Default Account` - a key pair at index 0 of a Spacemesh Wallet (`BIP32 account` is constant 0 in the wallet). Additional accounts may be created following the BIP32 addresses scheme (extended to support BLS)

### Primary Use Cases

#### Use Case 1. Create a new wallet

1. User creates a new `wallet`

    - a new `BIP44 HD Wallet` with BLS support is created for each new wallet
    - Each new wallet has a `default account` which is created from the wallet's first address key-pair (at BIP44 account 0)
    - User may create additional accounts in the wallet for the wallet's network id
    - User may create additional wallets - each wallet is secured with a different passphrase and optionally with a 12 words mnemonic for paper backups
    - Each wallet is associated with a specific network id. e.g. mainnet, testnet1, etc... To work with multiple networks, user is expected to switch between wallets
    - Note that it is highly-likely that the vast majority of users will only need one wallet with one account and will never need to create additional accounts or wallets or to switch from the mainnet to a testnet
    - We are likely to automate the implementation of this use case for the first time user experience. So, when a new user opens the app for the first time, a new wallet on mainent is automatically created and the interaction starts from the next step


2. User provides and confirms a passphrase / PIN for securing access to the wallet on his or her device

    - User is strongly encouraged to store the passphrase in a password manager such as 1Password
    - The wallet is persisted to local storage with a private key derived from the passphrase using a key derivation algorithm (to mitigate brute force attacks against wallet files)
    - Each wallet should be saved to a stand-alone wallet data file so the user can easily backup each wallet individually and identify files by his friendly wallet names.
    - Technically, an `BIP44 HD Wallet` is created from a random generated BIP32 specified seed and the user provided passphrase
    - Alternatively, user can use a biometric authentication method instead of a passphrase. e.g. FaceId on iPHone X or newer, and TouchID on new MacBook Pro devices. This should only be supported when the wallet runs on a device that supports such auth method

3. Continue to the optional backup wallet use case from here


#### Use Case 2 - Backup a wallet

1. User tells the app he'd like to backup his wallet or the app determines that it needs to prompt the user to backup his wallet

2. App displays the wallet's randomly generated `12 words mnemonic` and instruct user to write them on paper and store in a safe place. User may chose to backup at a later time

3. App asks the user to confirm his written down 12 words mnemonic by challenging him to provide some of them (see UX)


Note: we may force user user to perform and verify a backup once he or she has a minimum `Spacemesh Coin` balance in the wallet, or maybe even on the start of the app's second user session before allowing him or her to transact with `Spacemesh Coins`

#### User Case 3 - Specify Spacemesh Node Coinbase account
User needs to provide a coinbase account for his 'Spacemesh full p2p node'.

1. User unlocks a wallet using the passphrase (or bio auth on supported platforms) or has just created a new wallet (first app user session)

2. The default user account is presented (account at index 0 for the wallet) as well as means to copy it (copy address icon)

3. User copies the account public address and sets it as the `coinbase account` for a `Spacemesh Node`

Note: think about automated setup using the node's https-json API that is secure. e.g. user needs to confirm the account in the node REPL to avoid attacks which set a rough coinbase account for a node.


#### Use Case 4: Connecting to the Spacemesh Network

Background
There are 2 main options to connect to the Spacemesh network, which technically means connect to a Spacemesh json-http API endpoint. On desktop, connect to a locally running Spacemesh mode, or to the Spacemesh gateway api endpoint. On mobile connection is always through the Spacemesh gateway api endpoint. Note that an API end point always provides the API for a specific network id.

The app has a notion of a `default network`. For the testnet release, before the mainnet is released, this should be setup to the Spacemesh testnet1. When the mainent is released, the default network should be the Spacemesh mainent and developer will be able to switch to the testnet for testing purposes.

The app will be pre-configured with gateway endpoints for all supported networks, e.g. testnet1, testnet2, mainnet.

On app startup, the app should try to connect to an API using the following rules:

First App Run - new user wallet
1. Attempt to connect to the default network via a local node api endpoint by using a well-known default port.
2. If connection fails, attempt to connect to the default network via a preconfigured gateway endpoint.
3. If connection fails, show error and show offline connection state.
4. Once connected or if connection failed create a new wallet for the user in the default network

Second Run - existing user wallet
1. Load the default wallet data and get the network ID from the user's wallet
2. Attempt to connect to a locally running node api endpoint
3. If connected to the local api, and the api is not running the same network id as the wallet's network id then disconnect
4. If disconnected or fail to connect then connect via the gateway providing the network id of the wallet
5. If connection fails then warns user that he's offline, otherwise show the connection state

- The current networkID as well as the connection state (disconnected / connecting / connected) should always be visible in the UI

- When switching between wallets with different network id. The app should connect to the newly opened wallet network id as specified above


#### Use Case 5: Transfer Spacemesh Coin to another account

1. User inputs the payee account address (public key), amount to transfer and the transaction fee (auto computed using default gas price and only an issue once the network is at full transactional capacity. While the network growth, fee will be set to a very low amount just to mitigate spam attacks and users won't need to modify a gas price)
2. User confirms the transaction
3. The transaction is generated, signed and broadcasted to the Spacemesh network via the connected Spacemesh API endpoint (gateway, localhost, etc...)
4. The transaction and its receipt is recorded in the wallet's `transaction log` so the user can access it at a later time, check transaction status and resubmit failed transactions
5. User is notified when the transaction is confirmed by the network (most likely using the wallet's runtime platform notification capabilities)


### Use Case 6: Restore a wallet from paper backup

1. App prompts the user to input the wallet's seed 12 words mnemonic
2. User inputs the 12 words mnemonic phrases
2. User inputs a new pin code / passphrase or uses a biometric auth method to secure the new wallet data file in local storage
3. The wallet is recreated and saved to local storage, protected by the passphrase or the bio auth method
4. The wallet app starts pulling confirmed transactions for this wallet from the network and displayes them in the UI

### Use Case 7: Get an account Spacemesh Coins balance

The Spacemesh API provides this functionality so the wallet can display any account current Spacemesh Coins balance. So, when an account is displayed in the UI, the app should use the API endpoint to get async the current balance and display it when data was returned from the API. The API should also provide a fiat currencies conversion rate oracle so the wallet can display amounts in USD or another user specified supported fiat currency such as EURO.

### Backup wallet data file
1. User selects to backup a wallet data file for his wallet
2. If the file is not protected by a passphrase, e.g. with a bio auth method that user is asked to provide a pin / passprhase to protected the file data and the file data is encrypted with a key derived from the user's passphrase.
3. On desktop, the app opens the OS file explorer (Finder, Explorer, etc...) in the file's directory and ideally selects the file
4. On mobile, the app opens the save to file option as the file is in the encrypted native app local store. User can save his file to a cloud file storage or to the local file system

### Use Case 8: Restore wallet from a data file
1. User locates the data file path on his device local storage
2. User is prompted to provide the wallet's pin code / passphrase
3. The app imports the wallet to its local storage and adds a new wallet to its model
4. User is prompt to protect the imported wallet with pin / passphrase or with a bio auth method (faceId, touchId, etc...)

### Use Case 9: Create a new wallet
1. User is prompted to name the wallet (wallet friendly name)
2. User names the new wallet
3. User is prompted to protect the wallet with pin code / passphrase / bio auth method
4. The wallet is created and protected according to the user's actions in step 3
5. The app displays the wallet's default account

### Use Case 10: Access a specific wallet
1. User selects to open a specific wallet
2. App presents a list of available wallets (previously accessed by it on that device)
3. User unlocks the wallet using pin code / passphrase / bio auth
4. The app display's the open wallets default account

### Use Case 11: Name or rename a wallet
1. User selects to name a wallet and enters new name
2. Wallet name is updated in the app and in the wallet's data file

Note that each wallet has a unique default name. e.g. 'My Main Wallet' for the first wallet and 'New Wallet' for advanced users who create a new wallet.

### Use Case 12: Create additional accounts in a wallet
1. User accesses the wallet
2. User specify to add a new account in an open wallet
3. User is prompted to name the new account
4. The new account is added to the wallet (data file and app ui)

### Use Case 13: Name or rename an account
1. User accesses an account
2. User specify to name the account and inputs the new unique account name
3. Account is renamed in the wallet's data file

Note that each wallet has a default account named `My Main Account`.

----

## Receive Spacemesh Coins Use Cases

### Use Case 14: Receive coins from a testnet tap (foucet)
### Use Case 15: Buy Spacemesh Coin on an exchange
### Use Case 16: Display QR code and allow user to copy & share it with payer

----

## Research Tasks
1. Extend BIP32 signature derivation function to support BLS signatures. e.g. Generate a valid random BLS key pair based on a master random seed
2. Determine which BLS signatures Javascript library to use or recommend to build our own
3. Determine the `key derivation function` to be used for encrypting user pin numbers on storage to circumvent brute force attacks on wallet data files. e.g. an implementation of [PKDF2](https://en.wikipedia.org/wiki/PBKDF2)


## Tech Notes
- Wallet should follow the following specs:
    - BIP23 HD Wallet
    - BIP39 (Paper wallet)
    - BIP39 (Mnemonic backups)
    - BIP44 (Multi-purpose passphrase protected HD wallet)


- See account file format spec in [Accounts](https://github.com/spacemeshos/go-spacemesh/wiki/node)

- We need to register coin ID for Spacemesh Coin (SMC) and for each testnet Spacemesh Coin (SMCT1, SMCT2, etc...) See [BIP44](https://github.com/bitcoin/bips/blob/master/bip-0044.mediawiki) and [BIP44 LIST](https://github.com/satoshilabs/slips/blob/master/slip-0044.md)

```
Wallet App -> Wallet -> {NetworkId, Accounts} -> Default Account (key pair at index 0)
```
#### Passphrases and Paper Backups

- We use [BIP39](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki) for 12 words mnemonic from a random seed generation for purposes of paper backups

- We use a user-provided passphrase to create a derived key that is harder to brute-force regardless of user's passphrase strength. See 'From Mnemonic to Seed' in BIP39

- An HD Wallet data file stores the seed encrypted with the derived key. To access the private seed (and the wallet addresses and 12 words mnemonic code) user must provide his passphrase and have access to the wallet's data file

- User can recreate the data file in case he or she lost the passphrase using the 12 words mnemonic from a paper backup

```
Random Seed (512 bits) -> 12 words Mnemonic -> BIP32 Root Key -> BIP44 HD Wallet
```

```
User passphrase -> KDF -> Decrypt Random Seed (512 bits) from wallet file -> Access BIP44 HD Wallet or 12 words mnemonic
```

#### BIP32 Considerations

A Spacemesh wallet is a `BIP44 HD Wallet` with the following path rules:

`m / 44 / NetId / account / change / address[i]`

- `m` and `44` - BIP32 constants
- `NetId` - one of the Spacemesh networks, e.g. MainNet, TestNet1, TestNet2, etc...
- `change` - 0 constant (not applicable to Spacemesh Coins)
- `account` - 0 constant - for now. May change in the future.
- `address[i] - addresses key pairs array.

Note that Spacemesh accounts are technically BIP32 address pairs and the default wallet account is address[0] and the we don't use the BIP32 accounts feature. Accounts is always constant 0 in a Spacemesh wallet. This may change in the future to support more advanced use cases (mainly multiple sub-wallets, each with its own accounts, in one wallet).

So, we use BIP44 with only account 0 and what we communicate to users as accounts are actually BIP44 addresses.

Examples:
`m/44/665/0/0/address[0]` - the default account for Spacemesh mainnet (netId 665).
`m/44/666/0/0/address[0]` - the default account for Spacemesh testnet1 (netId 666).
`m/44/666/0/0/address[1]` - Second account for Spacemesh testnet1 (netId 666).

### Additional Info
- BIP39 Mnemonic code for generating deterministic keys and BIP38 paper wallets. Read more at the official BIP38 BIP39 specs
- BIP32 Hierarchical Deterministic (HD) Wallets. Read more at the official BIP32 spec
- See the demo at bip32.org
- BIP44 Multi-Account Hierarchy for Deterministic Wallets. Read more at the official BIP44 spec
- Keys are never stored in the cloud - only locally on the device, and store is encrypted with a key derived from user provided passphrase (or bio auth measure)

## QR Codes Support
- TODO: Research libs to generate QR code for a Spacemesh public key.

## Visual design
- [Here](https://github.com/spacemeshos/app/wiki/wallet-interactions-design)
