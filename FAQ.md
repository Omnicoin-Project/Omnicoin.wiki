Frequently Asked Questions
==========================

##My wallet isn't syncing! Help!

_There are a couple possible fixes for this._

- **Fix 1:** Run Omnicoin for the first time so that the Omnicoin data directory is created. After that, create the configuration file for OMC using the code found on the [Downloads page](https://github.com/Omnicoin-Project/Omnicoin/wiki/Downloads#configuration-file)

- **Fix 2:** If you've already created the Omnicoin configuration file, there may be a problem with the synced blocks. Be sure to back up your wallet by copying the wallet.dat file to a secure location and/or use the "dumpprivkey <omnicoin address>" command from Help -> Debug Window -> Console, and saving the private keys somewhere safe. I personally recommend doing both. After that's done, delete the data directory where the omnicoin.conf file is located, and re-run the Omnicoin application to regenerate the data directory. Close it again, and drop the configuration file back in, along with your wallet.dat file (or import them via the console's "importprivkey <private key>" command) If it's still not syncing on the next run:

- **Fix 3:** If it's only out of sync by less than 24 hours, it may be a system time issue. You will have to resynchronize your time server, and/or make sure you choose the right timezone. For Windows, this can be done by running 'w32tm /RESYNC'. If you get a connection error, try running the following snippet:
```
w32tm /UNREGISTER
w32tm /UNREGISTER
w32tm /REGISTER
```

_Yes, two /UNREGISTER commands is indeed correct. (Thanks Cryptic™ for the tip)_

- **Fix 4:** You may have the wrong version of Omnicoin. Aurora's version was a nice start, but we've since nuked everything, so all old Omnicoins, and the entire blockchain is incompatible with the new version (Basically, if you downloaded it before April 5th, 2014, it's the wrong version). Either redownload it from this thread, or from the Omnicoin Website, and repeat the data directory nuking from the previous fix, run the new binary, and go from there. That should fix it all up. 


##What's an Omnicoin worth?

Head on over to AllCrypt's OMC Market, and check it out. You can find the latest exchange rate between OMC and BTC there, and then you can convert the bitcoin value to USD if you wish.

Omnicha.in also has the Omnicoin value on the [stats page](https://omnicha.in/stats), and an [exchange rate chart](https://omnicha.in/charts/#price)


##My wallet's constantly out of sync. What do I do?

Chances are, if it's constantly out of sync, you either aren't connected to functional nodes, in which case, see the first FAQ. However, this may also be due to a corrupted blockfile. In which case, you should back up your wallet.dat file from the data directory, and then delete the data directory entirely. After that's done, restart the Omnicoin-qt client, and it should start synchronizing. If it doesn't, close it down, and drop in the omnicoin.conf file to the recreated data directory along with your wallet.dat file. If it does work, still close it down, and drop your wallet.dat file back in, overwriting the one created by the program. 