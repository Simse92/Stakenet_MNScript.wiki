### Atomic Swaps & Lightning Setup
***

### 1. Download the latest Install Script

```
wget https://raw.githubusercontent.com/Simse92/Stakenet_MNScript/master/stakenet_lninstaller.sh
```

### 2. Execute the Install Script. Sudo is used for the installation of dependencies and for creating a swap file.

```
sudo bash stakenet_lninstaller.sh
```

### 3. Enter your choice

To execute the full setup install, enter 1.

**While the dots at the end of a step (for example "Installing dependencies.." or "Waiting on wallet..") are blinking, a task is executed in the background. <span style="color:red">_This may take a while_</span> depending on how up-to-date Ubuntu is and the resources of the VPS. If something fails during the install it will be printed on the console.**

***
To start the Lightning daemons, enter 2.



>During the update of your Masternode, the blockchain will be synchronized. This may take some time. For a better overview, the current status is displayed live.

>After a successful synchronization you will be asked to start your Masternode via your local wallet.

***
To check your Masternode status, enter 3.

Lists the most important commands to determine the current status of your wallet.
For execution, the respective number must be entered.
Prerequisite is a running XSN daemon.

