Our Current Wallet Version is V2.5.0.0 

Kindly check your wallet version if you are on older blockchain first of all upgrade the wallet with following steps:

# Erase most HTMLCOIN files

* Go to Run (Windows+R), or just press the windows 
* Type `%appdata%` in the searchbar and press enter
* Inside the HTMLCOIN folder, take a backup of `wallet.dat` and `htmlcoin.conf` to your desktop. Also, keep a copy off your PC
* Delete everything inside HTMLCOIN folder except for `wallet.dat` and `htmlcoin.conf` 

# Install new wallet

* Go to [HTMLCOIN wallets](https://htmlcoin.com/wallets/)
* Install the appropriate version 
* Start the wallet.

***

## Troubleshooting:

### My wallet has transactions with questions marks in the left column.

These are usually mined rewards either from proof of work mining or a proof of stake reward. These were earned on a fork or side-chain and are not part of the main chain. They are not valid nor recognized.

To solve this, you can quit the HTMLCOIN wallet. Go to %appdata%\HTMLCOIN and edit htmlcoin.conf with Notepad

add `zapwallettxes=1` to your htmlcoin.conf. This command will rescan your wallet transactions against the local database and remove any invalid ones (e.g. the ones with the ? in the left column). 

Save `htmlcoin.conf` and keep the file open.

Start the HTMLCOIN wallet. Once the wallet is scanning, you can remove the `zapwallettxes=1` line and re-save the `htmlcoin.conf`

You can also use `zapwallettxes=2` but this is more destructive and you will lose the local time stamp of the transaction. Sometimes this is necessary for a wallet rebuild, but discouraged as a first option.

### Wallet headers don't sync

[Wallet headers dont sync and when they sync i loose my wallet coins #83](https://github.com/HTMLCOIN/HTMLCOIN/issues/83)

### Seems like my wallet is stuck at 98.7%

* In the QT Wallet, go to Windows, Info, click on debug.log file. The last few lines might tell you why you're stuck at 98.7%