This guide is for a single masternode, on a Ubuntu 16.04 64bit server (VPS) running headless and will be controlled from the wallet on your local computer (Control wallet). The wallet on the the VPS will be referred to as the Remote wallet. You will need your server details for progressing through this guide.

First the basic requirements:
1. 10,000 BOCHA "Masternodes can be set up only from coins bought from Bochacoin team"
2. A main computer (Your everyday computer) – This will run the control wallet, hold your collateral 10,000 BOCHA and can be turned on and off without affecting the masternode.
3. Masternode Server (VPS – The computer that will be on 24/7)
4. A unique IP address for your VPS / Remote wallet
  

(For security reasons, you’re are going to need a different IP for each masternode you plan to host)
The basic reasoning for these requirements is that, you get to keep your GLB in your local wallet and host your masternode remotely, securely.
  
Configuration:
1. Using the control wallet, enter the debug console (Tools > Debug console) and type the following command: masternode genkey (This will be the masternode’s privkey. We’ll use this later…)
2. Using the control wallet still, enter the following command: getaccountaddress chooseAnyNameForYourMasternode