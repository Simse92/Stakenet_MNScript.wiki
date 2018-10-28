### Atomic Swaps & Lightning Setup
***

### 1. Download the latest Install Script

```
wget https://github.com/X9Developers/swap-resolver/releases/download/v1.0.0/stakenet_lninstaller.sh
```

### 2. Execute the Install Script. Sudo is used for the installation of dependencies and for creating a swap file.

```
sudo bash stakenet_lninstaller.sh
```

**While the dots at the end of a step (for example "Installing dependencies.." or "Waiting on wallet..") are blinking, a task is executed in the background. <span style="color:red">_This may take a while_</span> depending on how up-to-date Ubuntu is and the resources of the VPS. If something fails during the install it will be printed on the console.**


### 3. Enter your choice

To execute the full setup install, enter 1.

**Important:** 

_For a clean installation, all XSN or Litecoin Wallets and Lightning daemons are stopped and deleted. Make sure that there are no coins on the wallets._

---
To start the Lightning daemons, enter 2.

**Important:** 

_All Lightning daemons and simulation processes start in the background and persist beyond the ssh session.
All important information of the processes is written in debug files._

>During the installation, the blockchains will be synchronized. This may take some time. For a better overview, the current status is displayed live.

---
To view the current status of the wallets and Lightning network, enter 3.
