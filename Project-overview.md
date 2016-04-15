To add video/audio recordings of the subject to your MEG experiment, you need two things:  
 1. Tools for recording video and audio of the subject in a way that is synchronized to the MEG data, and  
 2. Tools for analyzing these recordings.  

The Helsinki VideoMEG Project's goal is to provide the both sets of tools to you (or more stricly speaking, to teach you how to get these tools, since, for obvious reasons, you will have to obtain and assemble the hardware yourself). The project aims at being MEG vendor- and device-neutral (although, for practical reasons, it currently provides better support for Elekta Vectorview and Triux systems).  

## Recording video and audio together with MEG
### Assembling the hardware
To get the video recording running, first you need to assemble a video-recording computer, also called AV (for Audio-Visual) computer. AV computer is basically a normal PC with a microphone and one or more FireWire cameras connected to it. It is completely separate from your MEG device; the only link between the two is the cable that connects the parallel port output of the AV computer to the trigger input of the MEG for the synchronization purposes. All the necessary hardware (computer, cameras, cables, etc.) are relatively inexpensive off-the-shelf products, and the assembly is pretty straightforward. You can find more details [here](Assembling-the-video-recording-hardware).  

### Installing the software
Once you assembled the AV computer, you need to install Ubuntu Linux operating system and video recording software You can find the installation instructions [here](Installing-the-video-recording-software).  

### Performing the recording
Once the AV computer is set up and connected to your MEG device, you can record the audio and video of your subject during the MEG measurement. You control the video recording (i.e. start and stop the recording, adjust the cameras' shutter/gain/other parameters, etc.) from the AV computer independently of the MEG acquisition. That is, if you want the video of the subject recorded during a certain MEG session, you have to start the recording at the beginning of the session and stop it at the end of the session manually. The AV computer records the video and audio in on it's local hard drive in [it's own file format](File-format-description).

## Analyzing video and audio together with MEG
Although audiovisual and MEG data is recorded separately, it contains the timing information that allows aligning the all data to the common timeline.


