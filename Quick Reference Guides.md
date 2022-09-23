The following Quick Referece Guides (QRGs) are intended to assist users in completing various tasks related to ARP resources.

- [1. QRG: `SSH` Clients for Windows Users](#1-qrg-ssh-clients-for-windows-users)
  - [1.1. Windows Subsystem for Linux - WSL (Recommended)](#11-windows-subsystem-for-linux---wsl-recommended)
    - [1.1.1. Prerequisites for WSL](#111-prerequisites-for-wsl)
    - [1.1.2. Install WSL](#112-install-wsl)
  - [1.2. PuTTY](#12-putty)
    - [1.2.1. Download the installer](#121-download-the-installer)
    - [1.2.2. Install the application](#122-install-the-application)
  - [1.3. References](#13-references)


# 1. QRG: `SSH` Clients for Windows Users

`SSH` access requires that you have an `ssh` client installed on your computer. 

  * For Mac and Linux users, an `ssh` client is usually already installed. Mac and Linux users do not need to install a separate `ssh` client.

  * For Windows users, an `ssh` client will need to be installed if you have not previously installed one.

Below are three `ssh` client options for Windows users. You need only to complete the installation for one of these clients. 

---

## 1.1. Windows Subsystem for Linux - WSL (Recommended)
Windows Subsystem for Linux (WSL) lets developers run a GNU/Linux environment -- including most command-line tools, utilities, and applications -- directly on Windows, unmodified, without the overhead of a traditional virtual machine or dual-boot setup.

### 1.1.1. Prerequisites for WSL
You must be running Windows 10 version 2004 and higher (Build 19041 and higher) or Windows 11.

To check your Windows version and build number:
* Press the Windows logo key + R;
* Type `winver`, select OK. 

[[https://github.com/nsf-dart/arp-wiki/blob/fdab358270b91d38b723acfd1f87b8fbd3e3b212/images/qrg-wsl-check-version-1.png]]

* In this example, the OS is Windows 10 and the OS Build is 19044.1889 which complies with the prerequisites for installing WSL

[[https://github.com/nsf-dart/arp-wiki/blob/fdab358270b91d38b723acfd1f87b8fbd3e3b212/images/qrg-wsl-check-version-2.png | alt=In this example, the OS is Windows 10 and the OS Build is 19044.1889 which complies with the prerequisites for installing WSL]]

* If your version of windows is not compliant:
  * you may update to the latest Windows version by selecting Start > Settings > Windows Update > Check for updates; OR
  * you may select an alternative `ssh` client, such as MobaXterm or PuTTY.



### 1.1.2. Install WSL
These instructions will only work if this is the first time you are installing WSL. For additional instruction on installing a new distribution and/or uninstalling WSL, please refer to the Microsoft instructions: https://learn.microsoft.com/en-us/windows/wsl/install.

1. From the Windows Search bar, type in `PowerShell` or `Command Line`; when the search results come up, click on the option to **Run as Administrator**.

[[https://github.com/nsf-dart/arp-wiki/blob/a1979a5bbcb7e39a9780163680f2cf7cd0fe6f41/images/qrg-wsl-install-1b.png]]

2. When the `PowerShell` (or `Command Line`) window opens; verify that the window title specifies, **Administrator: Windows PowerShell**.

3. Type `wsl --install` after the prompt; press Enter.

[[https://github.com/nsf-dart/arp-wiki/blob/a1979a5bbcb7e39a9780163680f2cf7cd0fe6f41/images/qrg-wsl-install-2b.png]]

4. The installation will be completed once the following message is displayed, "The requested operation is successful. Changes will not be effective until the system is rebooted."

[[https://github.com/nsf-dart/arp-wiki/blob/b33878800bcdbfc007a8de33582da20480122413/images/qrg-wsl-install-3.png]]

5. Restart your computer. Prior to restarting your computer, make sure to save any work in progress in other programs.

6. After your computer has restarted you may see the following message, or a similar message.

[[https://github.com/nsf-dart/arp-wiki/blob/60a663e08456b51c575bece78f50c479dc8e1629/images/qrg-wsl-install-4a.png]]

7. The installation resumes; unless otherwise specified, WSL will install [Ubuntu](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwip7sri66v6AhUenWoFHV9VDwoQFnoECBcQAQ&url=https%3A%2F%2Fubuntu.com%2F&usg=AOvVaw2rCPswrQjG-wz9NMu3AIrK) - a Linux distribution based on Debian and composed mostly of free and open-source software.

[[https://github.com/nsf-dart/arp-wiki/blob/60a663e08456b51c575bece78f50c479dc8e1629/images/qrg-wsl-install-4b.png]]

8. Once you have installed WSL, you will need to create a user account and password for your newly installed Linux distribution.
  
* Before you begin, review the **[Best Practices for Setting up WSL](https://learn.microsoft.com/en-us/windows/wsl/setup/environment#set-up-your-linux-username-and-password)**

[[https://github.com/nsf-dart/arp-wiki/blob/60a663e08456b51c575bece78f50c479dc8e1629/images/qrg-wsl-install-5.png]]

* This User Name and Password is specific to each separate Linux distribution that you install and has no bearing on your Windows user name.

* Please note that whilst entering the Password, nothing will appear on screen. This is called blind typing. You won't see what you are typing, this is completely normal.

* Once you create a User Name and Password, the account will be your default user for the distribution and automatically sign-in on launch.

* This account will be considered the Linux administrator, with the ability to run sudo (Super User Do) administrative commands.

* Each Linux distribution running on WSL has its own Linux user accounts and passwords. You will have to configure a Linux user account every time you add a distribution, reinstall, or reset.

9. After you have successfully setup your username and password for your Linux distribution, then you will see a screen similar to the following:

[[https://github.com/nsf-dart/arp-wiki/blob/39bc71ccec0aae893be37ee73978edcb3c4b17de/images/qrg-wsl-install-6.png]]

10.  From the Windows Search bar, type in **wsl** and run to confirm that the installation was successful.

*Optional Step*: You may want to install Windows Terminal in addition to setting up WSL. Windows Terminal can run any application with a command line interface. Its main features include multiple tabs, panes, Unicode and UTF-8 character support, a GPU accelerated text rendering engine, and the ability to create your own themes and customize text, colors, backgrounds, and shortcuts. More on Windows Terminal here: https://learn.microsoft.com/en-us/windows/wsl/setup/environment#set-up-windows-terminal




---

## 1.2. PuTTY
PuTTY is an easy-to-use telnet and Secure Shell (SSH) program for Windows developed by Simon Tatham. PuTTY works on all versions of Windows. 

### 1.2.1. Download the installer
1. Visit the [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) download page.
2. Click on the appropriate `installer.msi` link to download the latest version of PuTTY. If you are unsure of which version to download, refer to the PuTTY FAQs or ask a trusted IT professional.

Most users will download the 64-bit x86 version of Putty.

[[https://github.com/nsf-dart/arp-wiki/blob/a97c24d02ef0e935e37bbfbff355fa1eb4bdcf02/images/qrg-putty-msi.png]]

### 1.2.2. Install the application
1. Run the `.msi` file that you downloaded. If the file was saved to your Downloads folder, navigate to that folder and double-click the .msi file to run it. 

2. On the installation window, select **Next** to begin the installation.
[[https://github.com/nsf-dart/arp-wiki/blob/a812145f2e9deed9c364a49f1657535683cb1e2e/images/qrg-putty-install-1.png]]

3. In most cases, it's best to install the application to the recommended default destination location.
[[https://github.com/nsf-dart/arp-wiki/blob/a812145f2e9deed9c364a49f1657535683cb1e2e/images/qrg-putty-install-2.png]]

4. You may change the option for "Add shortcut to PuTTY on the Desktop" by clicking on the dropdown to the left of the option, if desired.
[[https://github.com/nsf-dart/arp-wiki/blob/a812145f2e9deed9c364a49f1657535683cb1e2e/images/qrg-putty-install-3.png]]

5. Click the **Install** button to begin the installation. After the installation is complete; click **Finish**. 

6. From the Windows Search bar, type in **PuTTY** and launch the program to confirm that the installation was successful.


## 1.3. References
*WSL Instructions are adapted from: https://learn.microsoft.com/en-us/windows/wsl/*

*PuTTY Instructions are adapted from: https://faculty.cs.niu.edu/~mcmahon/CS241/Notes/PuTTY_installation.html*