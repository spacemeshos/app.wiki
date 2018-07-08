## Spacemesh Wallet Use Cases and Requirements

- The wallet apps runs in the context of the `Spacemesh App` in a web browser, natively on a mobile device (iOS or Android), or in the Spacemesh App native cross-platform (OS X, Windows or Linux) desktop app.

### Primary Use Cases

#### Create a new Wallet

1. User creates a new user `wallet` (technically this creates a new `HD Wallet`. Each new wallet has a `default user account` which is created from the wallet's first address key-pair. User may access additional addresses from the wallet. User may create more than one wallet - each wallet is secured with a different passphrase and a 12 words mnemonic.

2. User provides and confirms a passphrase for securing access to the wallet on the device. User is instructed to store the passphrase in a password manager such as 1Password. The wallet is saved to store with a private key derived from the passphrase. Each wallet should be saved to a stand-alone wallet data file. Technically, an `HD Wallet` is created from random seed and the user provided passphrase.

3. Backup wallet (optional) - Display the wallet's randomly generated 12 words mnemonic and instruct user to write them on paper and store in a safe place. User may chose to backup at a later time. We may force user to backup once he has a positive Spacemesh Coin balance in the wallet or even on second app run.

#### Specify a Spacemesh Node coin-base account

1. User unlocks a wallet using the passphrase or has just created a new wallet.

2. The default user account is presented to the user. The account public key is displayed as well as means to copy it. This is used by the user to set a `coinbase account` for a `Spacemesh Node` from `HD Wallet`. User needs it to provide a coin-base account for its node

#### Connect to the Spacemesh Networks

1. Connect to a Spacemesh Node - this node can be a locally running Spacemesh Node with a functional grpc or http-json api endpoint or a remote `Spacemesh https gateway`

#### Transfer Spacemesh Coin to another account
1. User inputs the payee account public key, amount to transfer and transaction fee
2. User confirms the transaction
3. The transaction is generated, signed and broadcasted to the Spacemesh network via the `Spacemesh API`
4. The transaction and its receipt is recorded in transaction history so user can access it at a later time
5. User is notified when the transaction is confirmed by the network

#### Sign Spacemesh Coin Transactions

- To sign transaction, the user needs to unlock an HD wallet using his passphrase
- See list of supported transactions for the `MVP1` milestone in the `MVP1` spec
- Transactions are broadcasted to a connected node or remote gateway `Spacemesh API` endpoint
- The default wallet address key-pair is used as the default wallet account, but advanced users may use additional key-pairs


### Restore an HD Wallet from paper backup

### Get an account Spacemesh Coin balance

### Backup HD Wallet data file

### Restore an HD Wallet from a data fil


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
- `Spacemesh Wallet` - `A BIP32 HD Wallet`. The `Wallet App` manages access to one ore more wallets. Typical users will only need to use one wallet. Advanced users may require access to additional HD wallets. Each HD Wallet is protected by a passphrase and is recoverable from a Mnemonic passphrase
- `Spacemesh Account` - specified by a unique indexed key pair in BIP44 account id, and not identical to `BIP32 accounts`. Each `BIP32 account` contains one ore more `Spacemesh Accounts`.
- `Default Spacemesh Account` - the key pair at index 0 of a Spacemesh Wallet.

```
Wallet App -> Wallet -> Accounts -> Default Account (index 0)
```

### Tech notes
- We use [BIP39](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki) to generate a 12 words mnemonic from a random seed
- We use a user-provided passphrase which is used to create a derived key that is harder to brute-force regardless of user's passphrase strength. See 'From Mnemonic to Seed' in BIP39.
- An HD Wallet data file stores the seed encrypted with the derived key. To access the private seed (and the wallet addresses and 12 words mnemonic code) user must provide his passphrase and have access to the wallet's data file
- User can recreate the data file in case he / she lost hte passphrase using the 12 words mnemonic from a paper backup

```
Random Seed (32 bits) -> 12 words Mnemonic -> BIP32 Root Key -> BIP44 HD Wallet
```

```
User passphrase -> KDF -> Decrypt Random Seed (32 bits) from wallet file -> Access BIP44 HD Wallet or 12 words mnemonic
```

### BIP44 conventions

```
m / 44 / `SM_COIN_TYPE` / account_id / 0 / address_index
```

- m / 44 are hard-coded constants per BIP 44
- change entry (one before last) is constant 0
- SM_COIN_TYPE - registered Spacemesh coin type - note that this includes the notion of the network id. e.g. SMC for mainnet, SMCT1 for testnet 1, SMCT2 for testnet 2, etc...
- default value for account id is 0. Non-0 account ids is an advanced feature.
- The default address for a new account is the address in index 0

#### Examples
- m/44/SMC/0/0/0 - address 0 of Spacemesh mainnet account 0
- m/44/SMC/0/0/1 - address 1 of Spacemesh mainnet account 0
- m/44/SMCT1/1/0/2 - address 2 of Spacemesh testnet1 account 1

### Additional Info
- BIP39 Mnemonic code for generating deterministic keys and BIP38 paper wallets. Read more at the official BIP38 BIP39 specs
- BIP32 Hierarchical Deterministic (HD) Wallets. Read more at the official BIP32 spec
- See the demo at bip32.org
- BIP44 Multi-Account Hierarchy for Deterministic Wallets. Read more at the official BIP44 spec
- Keys are never stored in the cloud - only locally on the device, and store is encrypted with a key derived from user provided passphrase


## QR Codes Support
- Research libs to generate QR code for a Spacemesh public key.

## Visual design
- [Here](https://github.com/spacemeshos/app/wiki/wallet-visual-design)
