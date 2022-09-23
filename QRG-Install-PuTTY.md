# 1. Quick Reference Guide: `SSH` Clients for Windows Users

`SSH` access requires that you have an `ssh` client installed on your computer. 

  * For Mac and Linux users, an `ssh` client is usually already installed. Mac and Linux users do not need to install a separate `ssh` client.

  * For Windows users, an `ssh` client will need to be installed if you have not previously installed one.

Below are three `ssh` client options for Windows users. You only need to complete the installation for one of these clients. 

## 1.1. Windows Subsystem for Linux (Recommended)
Windows Subsystem for Linux (WSL) lets developers run a GNU/Linux environment -- including most command-line tools, utilities, and applications -- directly on Windows, unmodified, without the overhead of a traditional virtual machine or dual-boot setup.

### Prerequisites 
You must be running Windows 10 version 2004 and higher (Build 19041 and higher) or Windows 11.

To check your Windows version and build number:
* Press the Windows logo key + R;
* Type `winver`, select OK. 
* If your version of windows is not compliant:
  * you may update to the latest Windows version by selecting Start > Settings > Windows Update > Check for updates; OR
  * you may select an alternative `ssh` client, such as PuTTY.

### Install WSL
These instructions will only work if this is the first time you are installing WSL. For additional instruction on installing a new distribution and/or uninstalling WSL, please refer to the Microsoft instructions: https://learn.microsoft.com/en-us/windows/wsl/install.

1. 





## 1.2. PuTTY
PuTTY is an easy-to-use telnet and Secure Shell (SSH) program for Windows developed by Simon Tatham. PuTTY works on all versions of Windows. 

### 1.2.1. Download the installer
1. Visit the [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) download page.
2. Click on the appropriate `installer.msi` link to download the latest version of PuTTY. If you are unsure of which version to download, refer to the PuTTY FAQs or ask a trusted IT professional.

[[https://github.com/nsf-dart/arp-wiki/blob/a97c24d02ef0e935e37bbfbff355fa1eb4bdcf02/images/qrg-putty-msi.png]]

### 1.2.2. Install the application
1. Run the `.msi` file that you downloaded. If the file was saved to your Downloads folder, navigate to that folder and double-click the .msi file to run it. 
2. In most cases, it's best to install the application to the recommended default destination location.



## 1.3. References
*WSL Instructions are adapted from: https://learn.microsoft.com/en-us/windows/wsl/*

*PuTTY Instructions are adapted from: https://faculty.cs.niu.edu/~mcmahon/CS241/Notes/PuTTY_installation.html*