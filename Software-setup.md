### Install the operating system
Install Ubuntu 14.04 for amd64. Set up the system without swap, to avoid potential performance issues.

It is highly recommended not to use any fancy things like lvm, raid, etc. since it will make recovering the data from the disk (if the need arises) easier. 

During the installation when asked for the username and password, use 'videomeg' for the user name. This should create a user 'videomeg' with home folder '/home/videomeg', UID 1000, and administrative privileges.

Check the 'Log in automatically' button so that the user won't need to type the password at every boot.

Make sure the computer is connected to the Internet. You should be able to browse the Internet and run a package manager (e.g. apt or synaptic).

**NOTE: The rest of the installation should be done from the 'videomeg' user account.**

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

This should create a folder 'VideoMEG' in the 'videomeg' user's home directory and copy all the VideoMEG files there.

### Set up the config file
The config file is the place where you specify different system parameters, such as video compression quality, audio sampling frequency, etc. Some of these parameters, like the JPEG compression quality, you can modify freely. Others, like the audio sampling rate, need to match you hardware, otherwise the software will not work.

To set up the config file, first create the directory ~/.config/Elekta:

`mkdir ~/.config/Elekta`

Then copy the default config file to ~/.config/Elekta:

`cp ~/VideoMEG/VideoRecStation/VideoRecStation.conf ~/.config/Elekta`

You might need to modify the parameters 'frames\_per\_period', 'num\_periods', and 'sampling_rate' to make the VideoMEG software work on your system. You can try to guess the correct values for these parameters by looking at the output of `openpcm`:

`~/VideoMEG/Third_Party/Alsa/openpcm`

### Set up the firewire drivers
For interfacing the video camera we use 'AVT Fire4Linux' package provided by the camera manufacturer (www.alliedvisiontec.com). The package can be either downloaded from the manufacturer's site (use the Ubuntu 64 bit version) or from the 'Third_Party' folder. Fire4Linux seems to contain slightly modified versions of standard Linux 'libdc1394-\*' packages + a test application called cc1394. You can try using standard 'libdc1394-\*' packages from Ubuntu repository instead, it will probably work equally well.

To install the drivers just install all the deb packages from the tar archive except the ones that have 'dbg' in the name (to reduce the chances of using the debug version instead of the release one by mistake). Note that you also need to install the package 'libraw1394-dev' from the standard Ubuntu repositories as some of the Fire4Linux packages depend on it.

You can install the drivers by running:

`sudo apt-get install libraw1394-dev`

`cd ~/VideoMEG/Third\_Party`

`tar -xf AVTFire4Linux3v0\_amd64-Ubuntu.deb.tar`

`cd AVTFire4Linux3v0\_amd64-Ubuntu\_deb`

`rm \*dbg\*`

`sudo dpkg -i \*.deb`

`cd ..`
 
`rm -rf AVTFire4Linux3v0_amd64-Ubuntu_deb`

After installing the drivers connect the camera to the firewire card and run cc1394. You should be able to start/stop the camera, see the video feed, etc. Note that by default gain and exposure time are set to minimal possible values, you need to adjust these to see anything.

