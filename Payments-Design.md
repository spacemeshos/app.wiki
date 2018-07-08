## Step 1 - Payee Address

User initiates the interaction by clicking the `Pay` button in the main wallet UI. The account displayed in the wallet (default to the HD wallet key-pair at index 0) will be used as the payer account. User needs to specify the payee (coins receiver) Spacemesh account id (public key). There are 4 main ways to specify this address:

1. Paste address from clipboard
2. Scan an address QR code
3. Specify an address from `Contacts` - user's Spacemesh address book
4. Type an address - JIC as a fallback method

### Rough Mock
![](https://raw.githubusercontent.com/spacemeshos/app/master/design/resources/wallet_pay_1.png)

#### Visual Elements
- Payee text field - address can be typed or pasted here. Address automatically filled-in when a QR code is scanned or when a contact payee is specified
- `Cancel` button - cancel flow and display main wallet UI
- `Next` button - proceed to step 2
- `Contacts` button - access address book and specify an address of a contact
- `Scan` button - scan payee address QR code
- `Help` button - access help topics for this screen

## Step 2 - Transaction Details

User needs to specify the `Spacemesh Coins` amount to transfer to the payee as well as the transaction fees he's willing to pay for the transaction.

### Rough Mock

![](https://raw.githubusercontent.com/spacemeshos/app/master/design/resources/wallet_pay_2.png)

### Visual Elements

---


## Step 3 - Transaction User Confirmation

![](https://raw.githubusercontent.com/spacemeshos/app/master/design/resources/wallet_pay_3.png)

---

## Step 4- Transaction Network Confirmation

![](https://raw.githubusercontent.com/spacemeshos/app/master/design/resources/wallet_pay_4.png)
