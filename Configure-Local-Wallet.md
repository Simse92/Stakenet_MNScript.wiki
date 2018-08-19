### Local Wallet - Configuration

**Prerequisite**
* Installed and synchronized qt-wallet
* 15,000 XSN coins (per Masternode)

***
**Send Collateral**

### 1. The wallet must be <u>_completely_</u> synchronized!

### 2. Request for your 15,000 XSN
In your XSN QT wallet:
  - Go to the debug console within the wallet: "Tools" -> "Debug console"
  - Input the following command and create an address:
  - Create an address with the following command: "getnewaddress "name" legacy"

### 3. Send 15,000 XSN to the generated address

  - Note: The amount must be exactly 15,000 XSN per Masternode

***

**Configuration**

### 4. Create Masternode Private Key

```
In your XSN QT wallet:
  - Go to the debug console within the wallet: "Tools" -> "Debug console"
  - Input the following command: "masternode genkey"
```

<span style="color:red">**Note: The generated key will be used during the Masternode setup, so keep it handy (Keyword: Masternode GEN Key).**</span>

### 5. Get masternode outputs

```
In your XSN QT wallet:
  - Go to the debug console within the wallet: "Tools" -> "Debug console"
  - Input the following command: "masternode outputs"
```

<span style="color:red">**Note: The generated hash and index will be used in the next step.**</span>

### 6. Create masternode.conf file

  * Close the QT Wallet
  * Navigate to the wallet directory

  ```
  cd ~/.xsncore/
  ```
  * Make a backup of your masternode.conf file

  ```
  cp masternode.conf masternode.conf.bak
  ```
  * Edit the masternode.conf file

  ```
  nano masternode.conf
  ```
  * Add the generated info in the following pattern

  ```
  {masternode label} {vps address}:{port} {key from 4.} {hash from 5.} {index from 5.}

  ```
  <span style="color:darkgreen">**For example**</span>

  ```
  mn01 127.0.0.1:62583 93HaYBVUCYjEMeeH1Y4sBGLALQZE1Yc1K64xiqgX37tGBDQL8Xg 2bcd3c84c84f87eaa86e4e56834c92927a07f9e18718810b92e0d0324456a67c 0
  ```
### 7. Finally the wallet can be started again
