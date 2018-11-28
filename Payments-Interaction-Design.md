# Payment interactions

## Step 1 - Specify Payee Info

User initiates the interaction by clicking the `Pay` button in the main wallet UI. The account displayed in the wallet (default to the HD wallet key-pair at index 0) will be used as the payer account. User needs to specify the payee (coins receiver) Spacemesh account id (public key). There are 4 main ways to specify this address:

1. Paste an address from clipboard
2. Scan an address QR code
3. Select an address from `Contacts` - user's Spacemesh address book
4. Type an address - JIC as a fallback method

<h1 align="center">
<img width="100%" src="https://raw.githubusercontent.com/spacemeshos/app/master/design/resources/mocks2.0/desktop_send_smc.jpg" />
</h1>

<h1 align="center">
<img width="700px" src="https://raw.githubusercontent.com/spacemeshos/app/master/design/resources/mocks2.0/mobile_send_smc_payee.jpg" />
</h1>

#### Design Notes
- On desktop step 1 is combined with step 2. On mobile step 1 and step 2 are separated to 2 screens.

#### Visual Elements
- Payee text field - address can be typed or pasted here. Address automatically filled-in when a QR code is scanned or when a contact payee is specified
- `Cancel` button - cancel flow and display main wallet UI (missing from the desktop mock)
- `Next` button - proceed to step 2
- `Contacts` button - access address book and specify an address of a contact
- `Scan` button - scan payee address QR code
- `Help` button - access help topics for this screen

## Step 2 - Transaction Details (mobile only)

User needs to specify the `Spacemesh Coins` amount to transfer to the payee as well as the transaction fees he's willing to pay for the transaction.

<h1 align="center">
<img width="700px" src="https://raw.githubusercontent.com/spacemeshos/app/master/design/resources/mocks2.0/mobile_send_smc_amt.jpg" />
</h1>

### Visual Elements
- Amount field - specify payment amount in `Spacemesh Coins`
- Fiat value estimate field - displays the estimated fiat value of the payment in a legacy currency, e.g. USD
- Fee field - specify fee in `Spacemesh Cents`
- Fee fiat value estimate field - displays the estimated fee fiat value in a legacy currency
- Help button - display help topics for this screen
- Back button - go back to step 1
- Next button - confirm the transaction (proceed to step 3)
---

## Optional step - Fee Options

<h1 align="center">
<img width="100%" src="https://raw.githubusercontent.com/spacemeshos/app/master/design/resources/mocks2.0/desktop_send_smc_custom_gas.jpg" />
</h1>

<h1 align="center">
<img width="700px" src="https://raw.githubusercontent.com/spacemeshos/app/master/design/resources/mocks2.0/mobile_tx_gas_options.jpg" />
</h1>

## Step 3 - User Confirmation

- User reviews the transaction data (payee address, amount and fee) and clicks on `Execute` to execute the transaction or `back` to go back to the previous screen (transaction details)

### Missing confirmation screen mock for both desktop and mobile

---

## Step 4 - Transaction Network Confirmation


<h1 align="center">
<img width="700px" src="https://raw.githubusercontent.com/spacemeshos/app/master/design/resources/mocks2.0/mobile_tx_sent_confirm.jpg" />
</h1>


- Missing confirmation screen for desktop

This screen displays the transaction status which can be one of:
1. Submitting transaction to the network...
2. Submitted to the network
3. Error - failed to submit transaction to the network (network error, node error or gateway error)

Once the transaction was submitted, the screen displays an URL to track the pending transaction status.

- Need mocks for these

### Available Commands
- A `Copy` button copies the tracking URL. User can get transaction info using the url on the Spacemesh network stats web site
- `Save to Contacts` - prompt to add payee to contacts if he's not already a contact. Clicking this button prompts user to enter the contact's name and adds the payee address to the wallet's address book
- `Done` button - end the interaction and go back to the main wallet screen
- Transaction should be automatically added to the wallet's `transactions log` and should be accessible at a later time to the user
- After a transaction is executed - the app should display the transactions log screen so user can track transaction progress in a non-modal blocking way.
