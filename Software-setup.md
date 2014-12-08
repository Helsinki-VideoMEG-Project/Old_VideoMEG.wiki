#Operating system setup
Install Ubuntu 14.04 for amd64. Set up the system without swap, to avoid potential performance issues.

It is highly recommended not to use any fancy things like lvm, raid, etc. since it will make recovering the data from the disk (if the need arises) easier. 

During the installation when asked for the username and password, use 'videomeg' for the user name. This should create a user 'videomeg' with UID 1000 and administrative privileges.

Check the 'Log in automatically' button so that the user won't need to type the password at every boot.

Make sure the computer is connected to the Internet. You should be able to browse the Internet and run a package manager (e.g. apt or synaptic).

#Post-setup configuration
Disable the screensaver/monitor sleep.

Run the software update:
> sudo apt-get update
> sudo apt-get upgrade

Disable pulseaudio:
> sudo sh -c "echo 'manual' > /etc/init/pulseaudio.override"

#Copy the software to your computer

First, install git:
> sudo apt-get install git

Next, clone the videoMEG GitHub repository to your computer:
> cd ~
> git clone https://github.com/andreyzhd/VideoMEG.git

This should create a folder 'VideoMEG' in the 'videomeg' user's home directory and copy all the files there.




