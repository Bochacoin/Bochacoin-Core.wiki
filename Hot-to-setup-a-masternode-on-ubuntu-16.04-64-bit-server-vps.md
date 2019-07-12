This guide is for a single masternode, on a Ubuntu 16.04 64bit server (VPS) running headless and will be controlled from the wallet on your local computer (Control wallet). The wallet on the the VPS will be referred to as the Remote wallet. You will need your server details for progressing through this guide.

First the basic requirements:
1. 10,000 BOCHA "Masternodes can be set up only from coins bought from Bochacoin team"
2. A main computer (Your everyday computer) – This will run the control wallet, hold your collateral 10,000 BOCHA and can be turned on and off without affecting the masternode.
3. Masternode Server (VPS – The computer that will be on 24/7)
4. A unique IP address for your VPS / Remote wallet
  

(For security reasons, you’re are going to need a different IP for each masternode you plan to host)
The basic reasoning for these requirements is that, you get to keep your BOCHA in your local wallet and host your masternode remotely, securely.
  
Configuration:
1. Using the control wallet, enter the debug console (Tools > Debug console) and type the following command: masternode genkey (This will be the masternode’s privkey. We’ll use this later…)
2. Using the control wallet still, enter the following command: getaccountaddress chooseAnyNameForYourMasternode
3. Now contact team "live on discord" or via mail to info@bochacoin.com ,and ask to send collateral to your address,will be generated  masternode outputs (This gets the proof of transaction of sending 10,000 BOCHA)
4. Still on the main computer, go into the Bochacoin data directory, by default in Windows it’ll be %Appdata%/bochacoin or Linux (Ubuntu) ~/.bochacoin
  
Find masternode.conf and add the following line to it:
  
<Name of Masternode(Use the name you entered earlier for simplicity)> :28001 <The result of Step 1> <Result of Step 4> <The number after the long line in Step 4>
  
Example: MN1 31.14.135.27:23500 892WPpkqbr7sr6Si4fdsfssjjapuFzAXwETCrpPJubnrmU6aKzh c8f4965ea57a68d0e6dd384324dfd28cfbe0c801015b973e7331db8ce018716999 1
  
Substitute it with your own values and without the “<>”s
  
**VPS Remote wallet install**
  
5. Log in to your VPS console as root or sudo user and copy paste lines:
  
cd ~ && sudo apt-get update && sudo apt-get install unzip nano build-essential libtool bsdmainutils autotools-dev autoconf pkg-config automake python3 libssl-dev libgmp-dev libzmq3-dev libevent-dev libboost-all-dev software-properties-common -y && sudo add-apt-repository ppa:bitcoin/bitcoin -y && sudo apt-get update && sudo apt-get install libdb4.8-dev libdb4.8++-dev libminiupnpc-dev libevent-2.0-5 libevent-pthreads-2.0-5 libevent-dev -y && wget https://github.com/Bochacoin/Bochacoin-Core/releases/download/1.0.0.0/Bochacoin.Ubuntu16.04.zip && unzip Bochacoin.Ubuntu16.04.zip && mkdir .bochacoin
  
Configuration Cont.
  
nano ~/.bochacoin/bochacoin.conf
  
Make the config look like this:
  
rpcuser=longrandomusername

rpcpassword=longerrandompassword  

rpcallowip=127.0.0.1  

server=1  

daemon=1  

logtimestamps=1  

maxconnections=256  

masternode=1  

masternodeprivkey=Result of Step 1  

  
Make sure to replace rpcuser and rpcpassword with your own.

6. to exit the editor press Ctrl+o, enter and Ctrl+x
  
**Start your bochanode:**
  
7. Now, you need to finally start these things in this order – Start the daemon client in the VPS:
  
cd ~ && ./bochacoin/./bochacoind -daemon
  
Now, restart Control wallet (local wallet), go to Bochanode tab, select patriotnode and press "Start alias"
  
The following should appear: “Alias: “ “Successfully started patriotnode”,
  
– Back in the VPS (remote wallet) and check bochanode status
  
./bochacoin/./bochacoin-cli bochanode status
  
You should see something like:
  
{
  

“txhash” : “334545645643534534324238908f36ff4456454dfffff51311”,
  

“outputidx” : 0,
  

“netaddr” : “45.11.111.111:15110”,
  

“addr” : “B6fujc45645645445645R7TiCwexx1LA1”,
  

“status” : 4,
  

“message” : “bochanode successfully started”
  

}
  
Congratulations! You have successfully created your bochanode!

  
