### Install the operating system
Install Ubuntu 14.04 for amd64. Set up the system without swap, to avoid potential performance issues.

It is highly recommended not to use any fancy things like lvm, raid, etc. since it will make recovering the data from the disk (if the need arises) easier. 

During the installation when asked for the username and password, use 'videomeg' for the user name. This should create a user 'videomeg' with home folder '/home/videomeg', UID 1000, and administrative privileges.

Check the 'Log in automatically' button so that the user won't need to type the password at every boot.

Make sure the computer is connected to the Internet. You should be able to browse the Internet and run a package manager (e.g. apt or synaptic).

**Note: The rest of the installation should be done from the 'videomeg' user account.**

### Do some post-setup configuration
Disable the screensaver/monitor sleep.

Run the software update:

`sudo apt-get update`

`sudo apt-get upgrade`

Disable pulseaudio:

`sudo sh -c "echo 'manual' > /etc/init/pulseaudio.override"`

### Copy the software to your computer
First, install git:

`sudo apt-get install git`

Next, clone the videoMEG GitHub repository to your computer:

`cd ~`

`git clone https://github.com/andreyzhd/VideoMEG.git`

This should create a folder 'VideoMEG' in the 'videomeg' user's home directory and copy all the video-MEG files there.

### Set up the config files
Create the directory ~/.config/Elekta:

`mkdir ~/.config/Elekta`

Copy the config file VideoRecStation.conf to ~/.config/Elekta:

`cp ~/VideoMEG/VideoRecStation/VideoRecStation.conf ~/.config/Elekta`


