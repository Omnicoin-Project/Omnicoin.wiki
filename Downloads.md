Windows
=======
https://db.tt/Ctevc9xb

http://www.mediafire.com/download/skj1rlih3esf2ey/windows.zip

http://omnicoin.cc/Omnicoin_v2_QT_win.zip


Mac
===
https://www.dropbox.com/s/67b5a1d1tu5jfop/OmniCoin-Qt-Mac.dmg

Linux
=====
Download the source from the Omnicoin github repository, and compile:
[b]1) Install Git[/b] We'll be using Git to download the source code.
`sudo apt-get update && sudo apt-get update
sudo apt-get install build-essential libglib2.0-dev libglibmm-2.4-dev libboost-all-dev libdb++-dev autoconf automake ncurses-dev git ca-certificates libdb++-dev`


[b]2) Clone (aka download) OmniCoin[/b]
[code]
git clone https://github.com/omnicoinsource/Omnicoin.git omc
[/code]

[b]3) Enter the leveldb directory to perform a fix[/b]
[code]
cd omc/src/leveldb
chmod +x build_*
make
make libleveldb.a libmemenv.a
[/code]

[b]4) Possibly successfully build it[/b]
[code]
make -f makefile.unix USE_UPNP=-
strip ./OmniCoind
sudo cp ./OmniCoind /usr/bin/OmniCoind
[/code]