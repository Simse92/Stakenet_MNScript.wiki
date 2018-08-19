### Masternode Setup
***

### 1. Download the latest Masternode Install Script

```
wget https://raw.githubusercontent.com/Simse92/Stakenet_MNScript/master/stakenet_mninstaller.sh
```

### 2. Execute the Masternode Install Script. Sudo is used for the installation of dependencies, firewall configuration and for creating a swap file.

```
sudo bash stakenet_mninstaller.sh
```

#### 3. Enter your choice.

To execute the full Masternode install, enter 1.

**While the dots at the end of a step (for example "Installing dependencies.." or "Waiting on wallet..") are blinking, a task is executed in the background. <span style="color:red">_This may take a while_</span> depending on how up-to-date Ubuntu is and the resources of the VPS. If something fails during the install it will be printed on the console.**


During the setup the console will ask you for your Masternode GEN Key. To obtain this key go to refer to step 2. of <a href="https://github.com/Simse92/Stakenet_MNScript/wiki/Configure-Local-Wallet">**_this_**</a> guide.

*If your VPS has more than one IPv4 address you have to select the one to be used. Select the one used to connect via SSH.*

>During the installation of your Masternode, the blockchain will be synchronized. This may take some time. For a better overview, the current status is displayed live.

>After a successful synchronization you will be asked to start your Masternode via your local wallet.

***
To update your Masternode, enter 2.

Updates your Masternode to the latest XSN wallet version. Only necessary when a new wallet/script is available and a previous version is installed.

*If bootstrap is not already installed, it will be added during the update as well.*

>During the update of your Masternode, the blockchain will be synchronized. This may take some time. For a better overview, the current status is displayed live.

>After a successful synchronization you will be asked to start your Masternode via your local wallet.

***
To check your Masternode status, enter 3.

Lists the most important commands to determine the current status of your wallet.
For execution, the respective number must be entered.
Prerequisite is a running XSN daemon.


**Local Wallet:**

Start your Masternode from your local QT Wallet by going to the Masternode Tab and click on the **Start Missing** button.
