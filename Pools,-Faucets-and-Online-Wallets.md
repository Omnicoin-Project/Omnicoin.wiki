Pools, Faucets and Online Wallets
=================================

##Pools
* [Blue's Official Pool](http://pool.omnicoin.cc) - Doctor Blue's mining pool.
* [MineOmni.pw](http://www.mineomni.pw/) - Krew & Matt's Omnicoin Pool
* [OMCPool.net](http://omcpool.net/) - A pool made by King
* [Envy OMC](http://www.envy-omc.tk/) - Pool by Gunner.

##Faucets
* [Free Omnicoin](http://www.freeomnicoin.com/) - A faucet site like FreeBitcoin without the gambling.
* [OmniFaucet](http://omnifaucet.net/) - More free Omnicoins!
* [GPT Now](http://gptnow.com/) - Site with ways to earn, and an option to cash out in OMC.
* [Omnipool.me](https://omnipool.me) - Formerly a pool, now a faucet. 

##Wallets and Merchant Tools
* [OMC Ticker](http://omc.ub3r.org/) - A price page similar in function to Preev's. 
* [OMC-Rates](http://omc-rates.com/) - OMC Rate Ticker.
* [Xerotic's Escrow Service](http://www.hackforums.net/showthread.php?tid=4209333) - An escrow service for the "big 3" cryptocurrencies. (BTC, LTC & OMC)

##Quick pool mining tutorial
1. **Choose a pool and create an account**
2. **Create a new worker on your account** - Use a simple name and password. The password will be stored in plaintext on the miner so do not use the same password as any other accounts
3. **Download a mining script**:
  - CGMiner 3.7.2 - [Download](url=http://johnsesl.com/software/cgminer-3.7.2-windows.zip).
  _It is important that you use version 3.7.2, as newer versions don't support GPU mining nor scrypt mining and those are the things you need. CGMiner is one of the best miners available for AMD GPU's, and AMD's hardware is generally better than NVIDIA when it comes to mining, so pick CGMiner if you use an ATI/AMD graphics card._
  - CUDAMiner - [Download](url=https://mega.co.nz/#!UIBwiATb!6pCkYdYkLYQfMw5nZIQRVCjIi8teFj1_vtLaGNv74gY).
  _CUDAMiner is a fork of CGMiner which specializes in mining with CUDA cores. A CUDA core is the same as a stream processor or ALU, only NVIDIA has made it 'smarter' and capable of more complex things. This means there are fewer of them on each graphics card as they're naturally more expensive to produce and physically larger to fit on the die. This is one of the major reasons why AMD outperforms NVIDIA. Get CUDAMiner if you are using NVIDIA graphics._
  - Pooler's CPUMiner - [Download](url=https://bitcointalk.org/index.php?topic=55038.0).
  _If you don't have a graphics card (using onboard or integrated graphics instead) your only option is to mine with your CPU. It doesn't come close to the performance of the GPU miners listed above, but you can still participate and earn some omnicoins to play around with._
4. **Extract you chosen miner**
5. **Create a batch file to run the miner** - create a batch file named run.bat inside the miner directory. Inside the file, choose the appropriate code for your miner, just replace username, workername and password with the values in step 2:
  - 'cgminer.exe --scrypt -o stratum+tcp://192.99.42.54:3333 -O username.workername:password'
  - 'cudaminer.exe -o stratum+tcp://192.99.42.54:3333 -O username.workername:password'
  - 'minerd.exe --url=stratum+tcp://192.99.42.54:3333 --userpass=username.workername:password'
6. **Find your GPU/CPU [here](https://litecoin.info/Mining_hardware_comparison)** - If you find your CPU/GPU then copy the parameters given to the end of the line in step 5
7. **Run run.bat**

_Thanks to ['Snorlax](http://www.hackforums.net/member.php?action=profile&uid=44755) for the mining tutorial_
