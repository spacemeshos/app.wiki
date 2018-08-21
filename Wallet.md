## Spacemesh Wallet Terminology, Use Cases and Requirements

- The wallet app runs in the context of the `Spacemesh App` in a web browser, natively on a mobile device (iOS or Android), or in the Spacemesh App native cross-platform (OS X, Windows or Linux) desktop app.

### Terminology

- `Wallet` - passphrase/pin protected with optional paper backup phrazes. Contains one or more accounts. Has a friendly display name. Has a backup-able individual data file.
- `Network` - mainnet, testnet1, testnet2, etc… identified by an id.
- `Account` - A crypto key-pair.  Account address is its public key. Private key is only accessible to account owner (after unlocking the account’s wallet). Each account is associated with one specific network only. Has a friendly display name. Each account belongs to a specific wallet.
- Conceptual hierarchy: Wallet -> NetworkId -> AccountId

### Primary Use Cases

#### Create a new Wallet

1. User creates a new user `wallet`.

    - Technically a new `BIP44 HD Wallet` is created for each new wallet
    - Each new wallet has a `default user account` which is created from the wallet's first address key-pair (at BIP44 account 0)
    - User may create additional accounts in the wallet for the wallet's network id
    - User may create more than one wallet - each wallet is secured with a different passphrase and optionally with a 12 words mnemonic for paper backups
    - Each wallet is associated with a specific network id. e.g. mainnet, testnet1, etc... To work with multiple networks, user is expected to switch between wallets
    - Note that it is likely that the vast majority of users will only need 1 wallet with 1 account and will never need to create additional accounts or wallets or to switch from the mainnet
    - We are likely to automate this step in the UX for the first time user experience. So when a new user opens the app for the first time, a new wallet on mainent is automatically created and the interaction starts from the next step

2. User provides and confirms a passphrase for securing access to the wallet on his or her device.

    - User is strongly encouraged to store the passphrase in a password manager such as 1Password
    - The wallet is saved to local storage with a private key derived from the passphrase using a key derivation algorithm (to mitigate brute force attacks against wallet files)
    - Each wallet should be saved to a stand-alone wallet data file so the user can backup each wallet individually
    - Technically, an `HD Wallet` is created from a random generated BIP32 specified seed and the user provided passphrase
    - Alternatively, user can use a biometric authentication method instead of a passphrase. e.g. FaceId on iPHone X or newer, and TouchID on new Macbook Pro devices

3. Backup wallet (optional)
    - Display the wallet's randomly generated 12 words mnemonic and instruct user to write them on paper and store in a safe place. User may chose to backup at a later time
    - We may force user user to backup once he or she has a minimum Spacemesh Coin balance in the wallet or even on the second app run before allowing him or her to transact

#### Specify a Spacemesh Node coinbase account

1. User unlocks a wallet using the passphrase (or bio auth) or has just created a new wallet (first app run)

2. The default user account is presented (account at index 0 for the wallet)

    - User needs it to provide a coinbase account for its Spacemesh full p2p node as part of the node setup
    - The account public key is displayed as well as means to copy it
    - This is used by the user to set a `coinbase account` for a `Spacemesh Node`

#### Connect to the Spacemesh Network

1. Connect to a Spacemesh Node - this node can be a locally running Spacemesh Node with a functional grpc or http-json api endpoint or to a remote `Spacemesh https gateway`

    - there are 2 params: the network gateway and the network id. e.g. User may connect to testnet1 via a publicly available gateway or via a local node configured to run on testnet1
    - Each wallet release will have a default hard-coded network id. e.g. for the testnet milestone, wallet will be configured to connect to the testnet. For the mainnet launch, wallet will be configured to connect to the mainent by default and developers will be able to switch to a testnet for testing purposes
    - By default, the wallet attempts to connect to a locally running Spacemesh Node
    - If this fails, the wallet attempts to connect via the gateway to the network
    - If this fails then wallet prompts the user for the gateway (or node) api network address
    - User can change between networks and endpoints
    - Each endpoints provide the network id it supports. e.g. a local node may be on testnet1 or mainnet. A gateway may be serving the api for the mainnet

    - This is an advanced feature as regular users will only ever need to connect to mainnet
    - Validators will likely want to connect to their locally running full node
    - Users who don't run full nodes will want to connect to the gateway

#### Transfer Spacemesh Coin to another account
1. User inputs the payee account address (public key), amount to transfer and the transaction fee (auto computed using default gas price and only an issue once the network is at full transactional capacity. While the network growth, fee will be set to a very low amount just to mitigate spam attacks and users won't need to modify a gas price)
2. User confirms the transaction
3. The transaction is generated, signed and broadcasted to the Spacemesh network via the connected Spacemesh API endpoint (gateway, localhost, etc...)
4. The transaction and its receipt is recorded in the wallet's `transaction log` so the user can access it at a later time, check transaction status and resubmit failed transactions
5. User is notified when the transaction is confirmed by the network (most likely using the wallet's runtime platform notification capabiliteis)

#### Sign Spacemesh Coin Transactions

- To sign transaction, the user needs to unlock an HD wallet using his passphrase
- See list of supported transactions for the `MVP1` milestone in the `MVP1` spec
- Transactions are broadcasted to a connected node or remote gateway `Spacemesh API` endpoint
- The default wallet address key-pair is used as the default wallet account, but advanced users may use additional key-pairs


### Restore an HD Wallet from paper backup

### Get an account Spacemesh Coin balance

### Backup HD Wallet data file

### Restore an HD Wallet from a data file


Design notes:
- Wallet should implement BIP32 (HD Wallet), BIP39 (Paper wallet), BIP39 (Mnemonic backups) and BIP44 (Multi-purpose passphrase protected HD wallet).
- See account file format spec in [Accounts](https://github.com/spacemeshos/go-spacemesh/wiki/node)
- We need to register coin ID for Spacemesh Coin (SMC) and for each testnet Spacemesh Coin (SMCT1, SMCT2, etc...) See [BIP44](https://github.com/bitcoin/bips/blob/master/bip-0044.mediawiki) and [BIP44 LIST](https://github.com/satoshilabs/slips/blob/master/slip-0044.md)
- TODO: Specify Wallet Web UI and interactive users flow.

- Wallet need to manage multiple HD wallets instances so user can switch between different wallets (mainent milestone only).

----

### First time user experience
1. On startup, start new HD wallet flow...
2. Prompt user for a passphrase he needs to store in password locker. Text input + Config.
3. Generate a mnemonic seed from secure local RNG and display to user (English only or support multiple languages)
4. Prompt user to write down the seed and consider prompting for confirmation. e.g. user needs to type 'I wrote it down'.
5. Display HD Wallet main Spacemesh account to user and instruct him to use it as coinbase in his `Spacemesh Node`.
6. Save key-pair index to storage as default wallet user account (allows user to switch accounts by picking new pairs from the HD Wallet)

Notes
- Optional - Name Wallet (`My Spacemesh Wallet`)
- Optional - Skin Wallet (`default skin`)
- Optional - Name Account (`My User Account`)

### On-going use - startup flow
Condition: HD wallet and default user account loaded from local wallet store. Otherwise, start the first time user experience flow.
1. Connect to a node on startup (automatically to a local node)
2. Allow user to connect to a different node or gateway accessible on the network
3. Display connection state and Spacemesh network id. e.g. testnet, mainnet
4. Display default user account id (string + barcode)
5. Display transfer token command to trigger coin transfer feature
6. Display request Spacemesh Coins command (testnet only)
7. Display command to create a new HD wallet (advanced)

### Transfer coins flow
1. User clicks on the transfer coins command
2. Prompt the user for his HD wallet passphrase
3. Unlock the HD wallet using the passphrase and can access the user account's private key
4. Prompt user for amount to transfer and destination account address (or to scan a QR code from another Spacemesh wallet running on another device)
5. Pack params into `transaction binary format` and sign the payload with the user's private key
6. Send the transaction to the Spacemesh API via the connected server
7. Show transaction status (pending / confirmed)

### Misc Features
- Show a list of all transactions performed by a user
- Provide button for copying public account address to the clipboard
- User named and colored wallets
- Multi languages support
- Easily display account QR code

### Terminology
- `Wallet App` - the Spacemesh Wallet app
- `Spacemesh Wallet` - `A BIP44 HD Wallet`. The `Wallet App` manages access to one ore more wallets. Typical users will only need to use one wallet. Advanced users may require access to additional HD wallets. Each HD Wallet is protected by a passphrase and is recoverable from a Mnemonic passphrase
- `Spacemesh Account` - specified by a unique indexed key pair in BIP44 account id 0, and not identical to `BIP44 accounts`. Each `BIP44 account` contains one ore more `Spacemesh Accounts`. So, for a Spacemesh Wallet, the BIP44 account id is always 0 and BIP addresses are referred to as accounts.
- `Default Spacemesh Account` - the key pair at index 0 of a Spacemesh Wallet.

```
Wallet App -> Wallet -> Accounts -> Default Account (key pair at index 0)
```

### Tech notes

#### Pass-phrases and Paper Backups

- We use [BIP39](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki) for 12 words mnemonic from a random seed generation for purposes of paper backups

- We use a user-provided passphrase to create a derived key that is harder to brute-force regardless of user's passphrase strength. See 'From Mnemonic to Seed' in BIP39

- An HD Wallet data file stores the seed encrypted with the derived key. To access the private seed (and the wallet addresses and 12 words mnemonic code) user must provide his passphrase and have access to the wallet's data file

- User can recreate the data file in case he or she lost the passphrase using the 12 words mnemonic from a paper backup

```
Random Seed (32 bits) -> 12 words Mnemonic -> BIP32 Root Key -> BIP44 HD Wallet
```

```
User passphrase -> KDF -> Decrypt Random Seed (32 bits) from wallet file -> Access BIP44 HD Wallet or 12 words mnemonic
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
- Research libs to generate QR code for a Spacemesh public key.

## Visual design
- [Here](https://github.com/spacemeshos/app/wiki/wallet-visual-design)
