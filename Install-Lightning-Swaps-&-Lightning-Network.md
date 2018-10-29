### Lightning Swaps & Lightning Setup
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

##### 3.1 To execute the full setup install, enter 1.

**Important:** 

>For a clean installation, all XSN or Litecoin Wallets and Lightning daemons are stopped and deleted. Make sure that there are no coins on the wallets.

---
##### 3.2 To start the Lightning daemons for self swap, enter 2.


**Important:** 
>All Lightning daemons and simulation processes start in the background and persist beyond the ssh session.
All important information of the processes is written in debug files.

---

##### 3.3 To start the Lightning daemons for swap with a partner, enter 3.
**Important:** 
>All Lightning daemons and simulation processes start in the background and persist beyond the ssh session.
All important information of the processes is written in debug files.
---
##### 3.4  To view the current status of the wallets and Lightning network, enter 4.

##### 3.5  To stop all Lightning daemon processes, enter 5.
