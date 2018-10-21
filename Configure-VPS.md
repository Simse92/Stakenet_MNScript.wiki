### VPS - System Configuration
***

**Prerequisite**
  - Ubuntu version 16.04 or 18.04 64bit

***

### 1. Connect to your server

```
ssh root@{server_ip_address}
```

<span style="color:darkgreen">**For example**</span>

```
ssh root@8.8.8.8
```

### 2. Create a new user with the following command

```
adduser {username}
```

<span style="color:darkgreen">**For example**</span>

```
adduser denon
```

Then enter a secure password. Skip entering name and phone information by pressing ENTER and confirm your information.

The console output should look like this..

```
root@server:~# adduser denon
Adding user `denon' ...
Adding new group `denon' (1001) ...
Adding new user `denon' (1001) with group `denon' ...
Creating home directory `/home/denon' ...
Copying files from `/etc/skel' ...
Enter new UNIX password: {secure password}
Retype new UNIX password: {secure password}
passwd: password updated successfully
Changing the user information for test
Enter the new value, or press ENTER for the default
	Full Name []:
	Room Number []:
	Work Phone []:
	Home Phone []:
	Other []:
Is the information correct? [Y/n] y
```

### 3. Add the user to group 'sudo' by entering

```
usermod -aG sudo {username}
```

<span style="color:darkgreen">**For example**</span>

```
usermod -aG sudo denon
```

### 4. Update the system from the Ubuntu package repository. Once you enter the command, Press Y and Enter to install the packages.

```
apt update
apt upgrade
```

### 5. Change user

Then sign out with the root user and log in with the new created user. The output should look like this

```
root@server:~# exit
logout
Connection to {server ip} closed.
user@machine:~$ ssh denon@{server ip}
denon@{server ip}'s password:
Welcome to Ubuntu 16.04.5 LTS (GNU/Linux 4.4.0-131-generic x86_64)
 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage
[...]
denon@server:~$
```
