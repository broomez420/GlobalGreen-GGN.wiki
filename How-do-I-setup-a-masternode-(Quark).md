Use the following instructions to setup a masternode for a quark based coin on Ubuntu Server 18.04.

## Make sure that you have the following requirements.

- Required amount of coins to setup the masternode. 
- A wallet to store your coins. 
- A server or VPS.

The instructions are split in three sections.


# Setup the control wallet (1/2)
Open your wallet and wait until the wallet has downloaded the complete blockchain.

Go to “**Tools**”. 
Click “**Debug console**”. 
This is the console where you will execute all commands.

**Create a masternode private key.**

masternode genkey

_Example output_

75eqvNfaEfkd3YTwQ3hMwyxL2BgNSrqHDgWc6jbUh4Gdtnro2Wo

**Show your collateral address.**

getaccountaddress "MN1"

_Example output_

Nad4xtgdwf7c5y45ruy5MWtVY43zYMCvva

**Keep note of the masternode private key and the collateral address.**


Setup the VPS
Install Ubuntu Server 18.04 on a VPS.

**Update your Ubuntu machine.**

sudo apt-get update
sudo apt-get upgrade

**Install the required dependencies.**

sudo apt-get install build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils python3 libboost-system-dev libboost-filesystem-dev libboost-chrono-dev libboost-test-dev libboost-thread-dev libboost-all-dev libboost-program-options-dev
sudo apt-get install libminiupnpc-dev libzmq3-dev libprotobuf-dev protobuf-compiler unzip software-properties-common

**Install Berkeley DB.**

sudo add-apt-repository ppa:bitcoin/bitcoin
sudo apt-get update
sudo apt-get install libdb4.8-dev libdb4.8++-dev

**Download the daemon and tools from**
