
## Initiating a Paper Backup

The wallet will nag the user to create a paper backup for each HD wallet until the user has completed the create paper backup flow. Note the warning to create a backup:


<h1 align="center">
<img src="https://raw.githubusercontent.com/spacemeshos/app/master/design/resources/mocks2.0/desktop_account_first_view.jpg" />

<img width="300px" src="https://raw.githubusercontent.com/spacemeshos/app/master/design/resources/mocks2.0/mobile_account%20first_run.jpg" />
</h1>

- We like to nag as creating a paper backup reduces the probability of lost users funds due to loss of passphrase
- User will be able to restore a Spacemesh wallet (an HD wallet) from the 12 words mnemonic paper backup in the case he lost or forgot his / her wallet passphrase or in case the wallet data file is no longer accessible to the wallet app
- In addition, user may initiate a paper backup at any time, by clicking on a `Create paper backup` command from its wallet settings.

---

## Step 1: Paper Backup
- The wallet presents to the user its standard HD Wallet `12 words mnemonic`
- User is instructed to write the words down in the same order and click a button to continue

### Step 1 Mock
<h1 align="center">
<img src="https://raw.githubusercontent.com/spacemeshos/app/master/design/resources/mocks2.0/desktop_paper_backup_start.jpg" />

<img width="300px" src="https://raw.githubusercontent.com/spacemeshos/app/master/design/resources/mocks2.0/mobile_backup0.jpg" />
</h1>

---

## Step 2: Paper Backup Verification

<h1 align="center">
<img src="https://raw.githubusercontent.com/spacemeshos/app/master/design/resources/mocks2.0/desktop_paper_backup0.jpg" />

<img src="https://raw.githubusercontent.com/spacemeshos/app/master/design/resources/mocks2.0/desktop_paper_backup1.jpg" />

<img width="300px" src="https://raw.githubusercontent.com/spacemeshos/app/master/design/resources/mocks2.0/mobile_backup1.jpg" />

<img width="300px" src="https://raw.githubusercontent.com/spacemeshos/app/master/design/resources/mocks2.0/mobile_backup2.jpg" />
</h1>

- The goal of this step is to ensure that the user actually wrote down the words and didn't just click-through the interaction...
- User is presented with 8 words and is instructed to drag the first 4 words that he or she wrote down in step 1 into a box
- Only 4 words from the user 12 words mnemonic phrase are displayed in the words list together with 4 other random words
- User is prompted to click `done` button after dragging the 4 words to the box
- The app should communicate to the user if the code was confirmed in case he dragged the first 4 words and in the write order into the box, or that it wasn't confirmed otherwise
- The app should persist whether the HD wallet 12 words mnemonic was confirmed or not for each HD wallet. In case the 12 words mnemonic wasn't confirmed - the wallet will keep nagging the user to create a paper backup

## Step 3: Confirmation

TODO: missing desktop mock here

<h1 align="center">
<img width="500px" src="https://raw.githubusercontent.com/spacemeshos/app/master/design/resources/mocks2.0/mobile_backuo_done.jpg" />
</h1>
