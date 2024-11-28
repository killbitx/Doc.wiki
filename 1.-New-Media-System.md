# Software Required
* Ubuntu Server - [Download](https://ubuntu.com/download/server)
* Rufus - [Download](https://rufus.ie/en/)
* Putty - [Download](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
* WinSCP - [Download](https://winscp.net/eng/index.php)

***
# 1. Setup
## 1.1 Create Ubuntu Bootable UBS Key
1. On your windows machine install and run the Rufus
2. Burn the Ubuntu ISO to a USB Key using Rufus
3. Install Putty on your windows machine
4. Install WinSCP on your windows machine

## 1.2 Installing Ubuntu on your Hardware
1. On the hardware you want to install Ubuntu. Ensure it is powered off. Insert the USB key you have just created
2. Power on the hardware and keep pressing `F12` This should take you into boot option
3. Select the USB with Ubuntu on and hit enter
4. Allow Ubuntu to run. You may need to select "Install Ubuntu Server" from the menu option
5. Continue through the installation screens selection all default options until you you hit the page `Guided storage configuration`
6. Unselect `Set up this disk as an LVM group`
7. Hit all default on next page and `Continue` on `Confirm destructive action`
8. Add you `Name`, `Username`, `Server name` and `Password` and continue
9. On the `SSH Configuration` Screen Install OPENSSH Server
10. On the Packages screen **DO NOT** Install an further packages. Not this screen says docker. Do not install docker from here. 
11. Continue all further screens selecting defaults
12. Wait for installation to finish
13. **OPTIONAL** - Only do this on fresh hardware. Not required on a VM / Virtual machine] Reboot the machine and login. Lets update the firmware
    >     sudo apt install fwupd

    >     sudo fwupdmgr get-devices

    >     sudo fwupdmgr refresh

    >     sudo fwupdmgr get-updates

    >     sudo fwupdmgr update

14. If the machine doesn't reboot, enter the following command. You need this as it will update the bios. 

    >     sudo reboot now

15. Once the bios has updated and back at the login screen. Login one more time just to confirm everything is ok.

**You are all done with direct access with the SERVER. feel free to stick the server away you no longer need direct access to the device. no monitor or keyboard access is required.**

**`MAKE SURE THAT YOU HAVE ENABLED THE BOOT UP ON POWER LOSS IN THE BIOS SETTINGS`**

## 1.3 Installing Docker
On your windows Machine

1. Run the application `Putty` enter the server IP address into the `Host Name` field, Enter a Name in the `Saved Sessions` Field and click Save
2. Click `Open`
3. You should be prompted with a black screen and a prompt asking for a `user name`. Enter the username you used when setting up the server and hit enter.
4. You will now be asked for a `password`. Enter your password and hit enter.
5. If all goes well you will now be logged in to you new server.
6. To install docker and docker compose follow these  [instructions](https://docs.docker.com/engine/install/ubuntu/ ) 
**STOP Once you have completed STEP 3, Running the hello-world container**
7. Follow post installation [here](https://docs.docker.com/engine/install/linux-postinstall/)

## 1.4 Setup your NAS for NFS - (SYNOLOGY)
1. Login to your synology NAS via the web interface
2. Control Panel -> File Services -> NFS
3. Enable NFS service
4. Max NFS Protocol NFSv4
5. Click "Apply"
6. Create your Plex media folder (i.e. PlexMedia) if you already don't have one.
7. If you already have media folder. Then you may need to create a NFS share
8. Control Panel -> Shared Folder -> (Select Media Folder) -> Edit -> NFS Permission
9. Click "Create", Add server ip address or dns name, "Squash = "Map all users to admin", tick all 3 tick boxes

## 1.5 Connect your server to your NAS
1. Back on your putty session copy the following commands and run them. This will update all the packages, install NFS, create a directory which will be used to map to your NAS.


    >     sudo apt-get update -y
    >     sudo apt-get upgrade -y
    >     sudo apt-get install nfs-common acl -y
    >     sudo mkdir /media/NASPlexMediaNFS


2. The command below will be used to map to your NAS. Change `XXX.XXX.XXX.XXXX:/volume1/PlexMedia` below for the IP address and share of your Synology

    >     sudo su -c "echo 'XXX.XXX.XXX.XXXX:/volume1/PlexMedia /media/NASPlexMediaNFS nfs4 rw,timeo=11,async,bg,rsize=8192,wsize=8192,intr 0 0' >> /etc/fstab"
    >     sudo mount -a

3. If everything has worked correctly if you run the following command you will see a green directory `NASPlexMediaNFS`
    >     ls /media

4. Lets make a folder on your NAS for backing stuff up to in the future. Only do this if you saw the green directory as mentioned in the last step.

    >     sudo mkdir /media/NASPlexMediaNFS/BackupPlex

## 1.6 Making the Magic Happen
1. Creating the directory where everything will be stored
    >     mkdir ~/docker
    >     cd docker
2. Create the docker file
    >     nano docker-compose.yml
3. Paste the following into the file that just opened and save (Ctrl + X) 
    >     services:
    >     #===PORTAINER================
    >       portainer:
    >         image: portainer/portainer-ce:latest
    >         container_name: portainer
    >         restart: always
    >         command: -H unix:///var/run/docker.sock
    >         ports:
    >           - "9000:9000"
    >         volumes:
    >           - /var/run/docker.sock:/var/run/docker.sock
    >           - ${USERDIR}/docker/portainer/data:/data
    >           - ${USERDIR}/docker/shared:/shared
    >         environment:
    >           - TZ=${TZ}
    >     
    >     #===Watchtower================
    >       watchtower:
    >         container_name: watchtower
    >         restart: always
    >         image: containrrr/watchtower
    >         volumes:
    >           - /var/run/docker.sock:/var/run/docker.sock
    >         command: --schedule "0 0 4 * * *" --cleanup
    >     
    >     #===NZBGET====================
    >     #  nzbget:
    >     #    image: "linuxserver/nzbget"
    >     #    container_name: "nzbget"
    >     #    volumes:
    >     #      - ${USERDIR}/docker/nzbget:/config
    >     #      - ${USERDIR}/Downloads:/downloads
    >     #      - ${USERDIR}/Downloads/incomplete:/incomplete-downloads
    >     #      - ${USERDIR}/docker/shared:/shared
    >     #      - ${USERDIR}/docker/media:/Media
    >     #    ports:
    >     #      - "8082:6789"
    >     #    restart: always
    >     #    environment:
    >     #      - PUID=${PUID}
    >     #      - PGID=${PGID}
    >     #      - TZ=${TZ}
    >     
    >     #===SABNZDB====================
    >       sabnzdb:
    >         image: lscr.io/linuxserver/sabnzbd:latest
    >         container_name: "sabnzdb"
    >         volumes:
    >           - ${USERDIR}/docker/sabnzdb:/config
    >           - ${USERDIR}/Downloads:/downloads
    >           - ${USERDIR}/Downloads/incomplete:/incomplete-downloads
    >           - ${USERDIR}/docker/shared:/shared
    >           - ${USERDIR}/docker/media:/Media
    >           - ${USERDIR}/Downloads/completed/tv:/downloads/completed/tv
    >           - ${USERDIR}/Downloads/completed/movies:/downloads/completed/movies
    >         ports:
    >           - "8181:8080"
    >         restart: always
    >         environment:
    >           - PUID=${PUID}
    >           - PGID=${PGID}
    >           - TZ=${TZ}
    >     #      - DOCKER_MODS=linuxserver/mods@sabnzdb-par2cmdline-turbo
    >     
    >     #==RADARR======================
    >       radarr:
    >         image: lscr.io/linuxserver/radarr:latest
    >         container_name: "radarr"
    >         volumes:
    >           - ${USERDIR}/docker/radarr:/config
    >           - ${USERDIR}/Downloads:/downloads
    >           - /media/NASPlexMediaNFS:/movies
    >           - "/etc/localtime:/etc/localtime:ro"
    >           - ${USERDIR}/docker/shared:/shared
    >           - /media/NASPlexMediaNFS:/Media
    >           - ${USERDIR}/Downloads/completed/tv:/downloads/completed/tv
    >           - ${USERDIR}/Downloads/completed/movies:/downloads/completed/movies
    >         ports:
    >           - "7878:7878"
    >         restart: always
    >         environment:
    >           - PUID=${PUID}
    >           - PGID=${PGID}
    >           - TZ=${TZ}
    >     
    >     #==PLEX=================
    >     #  plexms:
    >     #    container_name: plexms
    >     #    restart: always
    >     #    image: plexinc/pms-docker
    >     #    network_mode: host
    >     #    volumes:
    >     #      - ${USERDIR}/docker/plexms:/config
    >     #      - ${USERDIR}/Downloads/plex_tmp:/transcode
    >     #      - /media/NASPlexMediaNFS:/Media
    >     #      - ${USERDIR}/docker/shared:/shared
    >     #    devices:
    >     #      - /dev/dri:/dev/dri
    >     #    environment:
    >     #      - TZ=${TZ}
    >     #      - HOSTNAME="XXXXXXXXX"
    >     #      - PLEX_CLAIM="XXXXXXXXXXXX"
    >     #      - PLEX_UID=${PUID}
    >     #      - PLEX_GID=${PGID}
    >     #      - ADVERTISE_IP="XXXXXXXXXXX"
    >     
    >     #==SONARR v4======================
    >       sonarrv4:
    >         image: "linuxserver/sonarr:develop"
    >         container_name: "sonarrv4BETA"
    >         volumes:
    >           - ${USERDIR}/docker/sonarr4:/config
    >           - ${USERDIR}/Downloads:/downloads
    >           - /media/NASPlexMediaNFS:/tv
    >           - "/etc/localtime:/etc/localtime:ro"
    >           - ${USERDIR}/docker/shared:/shared
    >           - /media/NASPlexMediaNFS:/Media
    >           - ${USERDIR}/Downloads/completed/tv:/downloads/completed/tv
    >           - ${USERDIR}/Downloads/completed/movies:/downloads/completed/movies
    >         ports:
    >             - "8081:8989"
    >         restart: always
    >         environment:
    >           - PUID=${PUID}
    >           - PGID=${PGID}
    >           - TZ=${TZ}

4. Update the environment file
    >     sudo nano /etc/environment

5. Delete all the contence of the file (Ctrl + K) 

6. Paste the following and save updating the XXXXXXXX in the path to the home directory (CTRL + X)

    >     PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/>
    >     PUID=1000
    >     PGID=998
    >     TZ="America/Los_Angeles"
    >     USERDIR="/home/xxxxxxxx"

7. **IMPORTANT** Close you session of putty / Exit the putty app

8. Open Putty again and Login to the server

9. Go into the docker directory

    >     cd docker

10. MAGIC TIME. If you have done everything above correctly now is the moment of truth. Run the following command

    >     docker compose up -d

11.  After a minute you should see a list of the containers with a status - `Running`. If not, my instructions have messed up. It's probably a cut and pasted issue with the `docker-compose.yml` file

# EVERYTHING IS GREEN

1. If you got the Green running list you need to open a browser and go to the following url and supply a username and password. Don't worry to much if you have no idea what Portainer is for the moment. You need to do this within the first few minutes or it's a PITA to fix. The TLDR of Portainer, its like Windows Task Manager but for docker.

`http://<server ip address>:9000`

## Accessing your services

You can access your services under the following urls and ports



* portainer  : `http://<server ip address>:9000`    (GUI to manage stop, starting, delete of containers)
* watchtower : na      (Will auto update all your containers)
* sabnzb     : `http://<server ip address>:8181`
* radarr     : `http://<server ip address>:7878`
* sonarr     : `http://<server ip address>:8081`

# Where is PLEX
We haven't set Plex up yet. I wanted to make sure we got all the other services up and running first before getting Plex.

1. Run Putty and login to the server
2. Run the following commend

    >     cd docker
    >     nano docker-compose.yml

3. Find the section of the file that starts `#==PLEX=================`
4. The line below `#==PLEX=================` remove all lines that begin with `#` for that section
5. Update the line `- HOSTNAME="XXXXXXXXX"` and replace `"XXXXXXXXX"` with the name you want to give your Plex server
6. Update the line `- PLEX_CLAIM="XXXXXXXXXXXX"` and replace `"XXXXXXXXX"` with [https://plex.tv/claim](https://plex.tv/claim)
7. Update the line ` - ADVERTISE_IP="http://XXX.XXX.XXX.XXX:32400/"` and replace `"XXX.XXX.XXX.XXX"`
8. `CTRL+X` to save
9. Run the following commend

    >     docker compose up -d

10. If everything went correct you would have got a bunch of containers stating they are running.
11. Open a browser and navigate to `http://XXX.XXX.XXX.XXX:32400/web`, you should now be able to walk through the Plex setup. 

# Maintenance

## Weekly
Run the following commands once a week, via putty.  One of the biggest issues is that the hard disk may fillup with incomplete downloads. removing them from time to time is a good practice.

1. Login to server using Putty and run the following commands. These sets of commands will update your OS, update all the containers to the latest versions and do a complete backup of all your setups to your NAS. This may take some time. Do not Logout of the Putty session until it is finished

    >     sudo apt update
    >     sudo apt upgrade
    >     cd docker
    >     docker compose up -d

2. Back up your docker setup to your NAS. Only do this if you have not setup the optional daily back up job

    >     sudo rsync -avW ~/docker/.  /media/NASPlexMediaNFS/BackupPlex/

3. Sometime the downloads don't get deleted for some strange reason and you need to delete them. It's recommended you delete them often. If you don't you will get errors. 

    >     sudo rm -R ~/Downloads/incomplete/

    >     sudo rm -R ~/Downloads/completed/movies/
    >     sudo rm -R ~/Downloads/completed/tv/


## Daily Backup (Optional)
This is a once only operation. Once you have done this you never have to do this again.

1. On the server via putty, edit the crontab file by running the command below. If it asks you to select an editor. Select nano.

    >     sudo crontab -e

2. Past the below text at the end of the file, however you will need to edit the `xxxxxxxx` to point to where your home directory is. The job will run at 3pm local time each day. It will backup all the contents of the docker folder and place it onto your NAS.

    >     0 03 * * * rsync -avW /home/xxxxxxxx/docker/. /media/NASPlexMediaNFS/BackupPlex/

# Commands You will need to know or use

The following are commands you will use at some point. Bing or google is your friend. The list below is just a highlight and not a detail explanation on how to use them. These are pretty much the vast majority of commands that you will need.

* **cd** - This will navigate around the directory system just like MSDOS. (e.g cd ~ will go to the user directory)
* **ls** - This is **dir** in MSDOS
* **nano** - This is the text editor
* **sudo** - This will run other commands as elevated permissions (i.e sudo nano readme.txt)
* **chown** - This sets the permissions on a file or directory. 99.9% of the time its a permissions issue. mainly used with sudo (i.e sudo chown ...)
* **chmod** - This changes the file type (e.g sudo chmod +x will make a file executable)
* **cat** - This is useful to quickly view files or logs without editing them
* **passwd** - Change your password
* **sudo reboot now** - Reboots the system now
* **sudo crontab -e** - edit the scheduler. used to setup regular jobs run by the admin. 
* **docker compose up -d** - Rebuild all the containers. **Must be run in the docker folder**
* **docker compose down --rmi all** - Stop and Delete all the containers . This will **NOT** delete your configurations. You will then need to issue the docker compose up -d command to force a rebuild. This is great to force all apps onto the latest builds.

# Things to Note

* Deleting the containers will **NOT** delete your configurations. Deleting the container via portainer or the command prompt will not delete any of your configurations. The configurations for the applications are held in the docker/<application> folder. If you delete that folder, all config is lost.

