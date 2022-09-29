- [1. Logging In for On Campus and VPN](#1-logging-in-for-on-campus-and-vpn)
  - [1.1. Login to Open OnDemand for On Campus Users](#11-login-to-open-ondemand-for-on-campus-users)
  - [1.2. Login using Direct Secure Shell (`SSH`) for On Campus Users](#12-login-using-direct-secure-shell-ssh-for-on-campus-users)
  - [1.3. Login using Open OnDemand for VPN Users (UAF Only)](#13-login-using-open-ondemand-for-vpn-users-uaf-only)
  - [Login using Direct Secure Shell (`SSH`) for Off Campus Users via the ScienceDMZ](#login-using-direct-secure-shell-ssh-for-off-campus-users-via-the-sciencedmz)
- [2. Protect your password](#2-protect-your-password)


# 1. Logging In for On Campus and VPN
Access to the Arkansas Research Platform (ARP) is restricted and protected. 

After you have received notification that your account has been granted access to the Arkansas Research Platform, Grace and/or Pinnacle, you will be ready to login for the first time.


## 1.1. Login to Open OnDemand for On Campus Users
For users who are on campus, connecting to the ARP resource at their home institution is pretty simple. Simply, visit the link to the resource and login using your University credentials.

  * Grace http://portal.hpc.uams.edu/ 
  * Pinnacle https://hpc-portal.uark.edu/ or (https://hpc-portal2.hpc.uark.edu)

The web portal has an `ssh` text emulator 'in-browser' so no additional ssh client is required.


## 1.2. Login using Direct Secure Shell (`SSH`) for On Campus Users
`SSH` access requires that you have an `ssh` client installed on your computer. 

  * For Mac and Linux users, an `ssh` client is usually already installed.
  * For Windows users, an `ssh` client will need to be installed if you have not previously installed one. Refer to [QRG: SSH Clients for Windows Users](Quick%20Reference%20Guides.md#1-qrg-ssh-clients-for-windows-users)


## 1.3. Login using Open OnDemand for VPN Users (UAF Only)
For users who are off-campus, but are using the UAF Virtual Private Network [UAF VPN](https://its.uark.edu/network-access/vpn/index.php): 

1. You will first connect to the VPN using your UARK credentials; 
   
2. Next, go to https://hpc-portal.uark.edu and re-enter your credentials when prompted using just your username (without the @uark.edu) and password.


## Login using Direct Secure Shell (`SSH`) for Off Campus Users via the ScienceDMZ
For users who are off-campus, but are **not** using the UAF Virtual Private Network, access to Pinnacle can be granted through the ScienceDMZ.

This process registers the source IP address of the user's client machine, and then adds that IP to the list of IP addresses that are allowed to pass traffic to the Pinnacle login nodes.

**The registration is only valid for 12 hours.**

* If you are on the UAF or UAMS networkusing the VPN, you do not need to complete these steps.
*  For Windows users, an `ssh` client will need to be installed if you have not previously installed one. Refer to [QRG: SSH Clients for Windows Users](Quick%20Reference%20Guides.md#1-qrg-ssh-clients-for-windows-users)

1. `ssh` into port 2022 of hpc-portal.hpc.uark.edu.

`ssh username@hpc-portal2.hpc.uark -p 2022`

[[https://github.com/nsf-dart/arp-wiki/blob/68aa1918fe5adf0fe16aa66d0163283f9fdbaab1/images/science-dmz-register-ip-address.png]]

2. Once your IP address has been registered, the connection will close. If you receive the following message then you have successfully registered your IP address with the ScienceDMZ.

`Connection to hpc-portal2.hpc.uark.edu closed.`

3. Test the connection.
  
  `ssh username@hpc-portal2.hpc.uark.edu `

  [[https://github.com/nsf-dart/arp-wiki/blob/68aa1918fe5adf0fe16aa66d0163283f9fdbaab1/images/science-dmz-confirm-ip-address-is-registered.png]]

* If you see this `NOTE: pinnacle-l5 cannot route outside of UAF campus network. For git/wget/conda operations please use pinnacle-l[6,7,13,14]` this only means that . . . [ask pawel] 


# 2. Protect your password
The ARP administrators do not have the ability to reset, change, or otherwise modify your login credentials or password. If you have lost your password or need help gaining access to your account, please contact the IT department at your home institution.

ARP administrators can only determine if a password attempt shows as failed or accepted. 



