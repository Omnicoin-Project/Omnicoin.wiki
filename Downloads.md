Windows
=======
[Dropbox Link](https://www.dropbox.com/s/jrmj7fnk5b6wswd/Omnicoin_v2_QT_win.zip?dl=1)

[Mediafire Link](https://www.mediafire.com/?ewny187ih73m8mh)


[Old dropbox link](https://db.tt/Ctevc9xb)

[Old Mediafire Link](http://www.mediafire.com/download/skj1rlih3esf2ey/windows.zip)

[Mirror 1](http://omnicoin.cc/Omnicoin_v2_QT_win.zip)


Mac
===
[Dropbox Link](https://www.dropbox.com/s/67b5a1d1tu5jfop/OmniCoin-Qt-Mac.dmg)

Linux
=====
_Instructions for compiling on Linux:_

1. **Install Git** We'll be using Git to download the source code.
  - `sudo apt-get update`
  - `sudo apt-get install build-essential libglib2.0-dev libglibmm-2.4-dev libboost-all-dev libdb++-dev autoconf automake ncurses-dev git ca-certificates libdb++-dev`

2. **Clone (aka download) OmniCoin**
  - `git clone https://github.com/Omnicoin-Project/Omnicoin.git`

3. **Enter the leveldb directory to perform a fix**
  - `cd Omnicoin/src/leveldb`
  - `chmod +x build_*`
  - `make`
  - `make libleveldb.a libmemenv.a`

4. **Possibly successfully build it**
  - `cd ./`
  - `make -f makefile.unix USE_UPNP=-`
  - `strip ./OmniCoind`
  - `sudo cp ./OmniCoind /usr/bin/OmniCoind`

_Thanks to [Xen0n](http://www.hackforums.net/member.php?action=profile&uid=1787706) and [Crypto Miner](http://www.hackforums.net/member.php?action=profile&uid=1302310)_

Alternate tutorial: http://www.hackforums.net/showthread.php?tid=4158709

Configuration File
==================
_This is the omnicoin.conf file, stored in your Omnicoin directory_

_**Note:** You do not need to have the rpcuser, rpcpassword, rpcport, server, or daemon lines. They are just there for example, and if you're just using it privately, it's strongly suggested that you remove them, leaving just the addnode lines._

```
rpcuser=OmnicoinUserNameChangeMePls
rpcpassword=PaSswordDON'tKEePThisAsThis
addnode=192.99.42.164
addnode=192.99.42.206
addnode=192.99.42.238
addnode=204.44.122.123
rpcport=4873
server=1
daemon=1
```

Wallet Locations
================
- **Windows:** %AppData%\Omnicoin (Expanded to C:\Users\Username\AppData\Roaming\Omnicoin Usually)
- **Mac:** ~/Library/Application Support/Omnicoin/
- **Linux:** ~/.omnicoin

_It is recommended that you backup your wallet regularly, and store it in a safe place_