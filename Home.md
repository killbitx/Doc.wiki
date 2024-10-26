# Software Required
* Ubuntu Server - [Download](https://ubuntu.com/download/server)
* Rufus - [Download](https://rufus.ie/en/)
* Putty - [Download](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
* WinSCP - [Download](https://winscp.net/eng/index.php)

***
# 1. Setup
## 1.1 Create Ubuntu Bootable UBS Key
1. On your windows machine run the application "Rufus" (From Software Required Section)
2. Burn the Ubuntu ISO (From Software Required Section) to a USB Key

## 1.2 Install Ubuntu on Hardware
1. On the hardware you want to install Ubuntu. Ensure it is powered off. Insert the USB key you have just created
2. Power on the hardware and keep pressing "F12" THis should take you into boot option
3. Select the USB with Ubuntu on and hit enter
4. Allow Ubuntu to run. You may need to select "Install Ubuntu Server" from the menu option
5. Continue through the installation screens selection all default options until you you hit the page `Guided storage configuration`
6. Unselect `Set up this disk as an LVM group`
7. Hit all default on next page and `Continue` on `Confirm destructive action`
8. Add you `Name`, `Username`, `Server name` and `Password` and continue
9. On the `SSH Configuration` Screen Install OPENSSH Server
10 On the Packages screen **DO NOT** Install an further packages. Not this screen says docker. Do not install docker from here. 
11. Continue any further screen hitting defaults
12. Wait for installation to finish



