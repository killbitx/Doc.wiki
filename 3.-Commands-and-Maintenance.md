# Maintenance

Below are a bunch of maintenance tasks that you can run to keep the OS and containers updated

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

