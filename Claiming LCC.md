# Overview

If you held a LTC balance in an address where you know the private key at the moment LCC forked from the LTC blockchain (at block 1371111 on 18/02/2018 at 19:33 UTC), then it is likely that you are due the equivalent amount of LCC, at a ratio of 1:10. There is literally no time limit to claim. This guide explains how you about it.    

# Contents

* [Caution \(read this first!\)](#caution-read-this-first)
* [Claiming Using a Software Wallet](#claiming-using-a-software-wallet)
* [Claiming Litecoin Cash Using a Trezor Hardware Wallet](#claiming-litecoin-cash-using-a-trezor-hardware-wallet)
* [Claiming Litecoin Cash Using a Ledger Nano S Hardware Wallet](#claiming-litecoin-cash-using-a-ledger-nano-s-hardware-wallet)
* [Claiming using the Coinomi Wallet](#claiming-using-the-coinomi-wallet)

# Caution (read this first!)

Always practice _responsible forking_; **NEVER** paste private keys for an address or wallet that hold any currency into any website or wallet in order to claim forked cryptocurrencies (including ours). Move all cryptocurrencies out of the address or wallet first.

# Claiming Using a Software Wallet

1. Download, install and run the LiteCoinCash (LCC) Core Wallet (referred to as simply the **LCC Wallet** in this guide). See the LCC Wallet [readme](readme) file for instructions, and the [troubleshooting](Troubleshooting) guide to ensure that the synchronisation process is working correctly. It's best to continue with the following steps once this step is complete.
2. Ensure that your "old" LTC address is **completely empty** first. In the LCC Wallet, click on the the menu item, `File > Import private key` and enter the private key for the LTC address.


# Claiming Litecoin Cash Using a Trezor Hardware Wallet

To prepare, and before you continue, you will need the following:
* Your [Trezor Hardware Wallet](https://trezor.io/)
* Your Trezor 24-word backup seed
* The [Litecoin Cash (LCC) Core Wallet](Downloads)
* The offline, standalone version of the [BIP39 Mnemonic Codes Converter](Downloads)

1. Download, install and run the LiteCoinCash (LCC) Core Wallet (referred to as simply the **LCC Wallet** in this guide). See the LCC Wallet [readme](readme) file for instructions, and the [troubleshooting](Troubleshooting) guide to ensure that the synchronisation process is working correctly. It's best to continue with the following steps once this step is complete.
2. Open the Trezor and withdraw all Litecoin (LTC) and other altcoins, ensuring that the device is **completely empty**.  Afterwards, **do not use it again to store any cryptocurrencies until it has been completely wiped and has a new seed**. See the [Trezor official website](https://doc.satoshilabs.com/trezor-user/advanced_settings.html) for instructions.
3. Open the BIP39 Tool (see link above) in your browser. For added security, take your computer offline (unplug it from the network, or disable the network interface) when using it. Paste your 24 word LTC private key seed phrase from the Trezor into the text box labelled, "BIP39 Mnemonic". Select 'BIP49' under the "Derivation Path" section.
4. Open the Trezor Wallet, switch to the LTC wallet, and copy any of the addresses that had an LTC balance at the time of the fork into a text file.
5. Find these addresses under "Derived Addresses" of the BIP39 Tool, and copy their private keys into the text file next to each address you copied from step 4.
6. Open your LCC Wallet, and go to the menu item, `Help > Debug Window > Console`. Enter each of the private keys from step 5 in the following format. Note that the double quotes are required (it passes an empty argument so that the command recognises the last argument is set to false, to disable rescan). If it asks you to rescan, choose `no` for every key.
```
importprivkey [PASTE PRIVATE KEY HERE] "" false
```
7. Quit the LCC Wallet, allowing it to close cleanly. Never force it! 
8. At the Command Prompt on Windows, or Terminal on OS X and Linux, `cd` to the location of the LCC Wallet executable and run the wallet by typing `LitecoinCash-Qt -rescan` (note the single hyphen). Wait for the rescan to complete, which can take from one to two hours.
9. In the LCC Wallet, go to the menu item, `File > Receiving Address`. An address for each key you entered in step 6 should be shown. Right-click on each key, select `Copy Address` from the context menu, and paste them into a text file.
10. Open the debug console, via `Help > Debug Window > Console`, and enter the receiving addresses using this format:
```
addwitnessaddress [PASTE RECEIVING ADDRESS HERE]
```
11. Close the LCC Wallet and, at the Command Prompt or Terminal, run `LitecoinCash-Qt -rescan` again.
12. When complete, your Litecoin Cash should now be in your wallet. Check the balance against what you were expecting. If there's a difference, contact our team, and we'll be glad to help you find it.
13. In the LCC Wallet, encrypt the wallet using the menu, `Setting > Encrypt Wallet`. Use at least eight random words and store them safely.
14. In the LCC Wallet, backup the wallet using the menu, `File > Backup Wallet`

# Claiming Litecoin Cash Using a Ledger Nano S Hardware Wallet

To prepare, and before you continue, you will need the following:
* Your [Ledger Nano S](https://www.ledgerwallet.com/)
* Your Trezor 24-word backup seed
* The [Litecoin Cash (LCC) Core Wallet](Downloads)
* The offline, standalone version of the [BIP39 Mnemonic Codes Converter Tool](Downloads)

1. Download, install and run the LiteCoinCash (LCC) Core Wallet (referred to as simply the **LCC Wallet** in this guide). See the LCC Wallet [readme](readme) file for instructions, and the [troubleshooting](Troubleshooting) guide to ensure that the synchronisation process is working correctly. It's best to continue with the following steps once this step is complete.
2. Open the Ledger Nano S and withdraw all Litecoin (LTC) and other altcoins, ensuring that the device is **completely empty**.  Afterwards, **do not use it to store any cryptocurrencies until it has been completely wiped and has a new seed**. See the [Ledger Nano S official website](https://support.ledgerwallet.com/hc/en-us/articles/360000613793-Ledger-Nano-S-configuration-guide), under _How to erase or reset your Ledger Nano S_ for instructions. 
3. Open the BIP39 Tool (see link above) in your browser. For added security, take your computer offline (unplug it from the network, or disable the network interface) when using it. Paste your 24 word LTC private key seed phrase from the Ledger Nano S into the text box labelled, "BIP39 Mnemonic". Select 'BIP49' under the "Derivation Path" section.
4. In the LCC Wallet, click on the the menu item, `File > Import private key`. Enter the private key associated with the LTC public key.
5. Wait for the LCC Wallet to complete its process; it usually takes about half an hour to an hour, depending on the amount of LCC due to you.
6. In the LCC Wallet, encrypt the wallet to set a passphrase using the menu, `Setting > Encrypt Wallet`. Use at least eight random words and store them safely.
7. In the LCC Wallet, backup the wallet using the menu, `File > Backup Wallet`.
8. Reset your Ledger Nano S with a new password and backup seed (refer to step 2).

# Claiming using the Coinomi Wallet

The Coinomi Wallet is available for Apple and Android mobile devices, and can be downloaded form the official [Apple App Store](https://play.google.com/store/apps/details?id=com.coinomi.wallet) or [Google Play](https://play.google.com/store/apps/details?id=com.coinomi.wallet). Instructions for claiming your free LCC using this wallet can be found on the [Coinomi support site](https://coinomi.freshdesk.com/support/solutions/articles/29000016813-collecting-your-forked-coins-from-coinomi).

