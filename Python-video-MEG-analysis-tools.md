Probably the most practical way to analyze your video-MEG data is to use the
python video-MEG analysis tools. The tools comprise:  
  
1. the `pyvideomeg` package that provides a python API for accessing the audio and video data and synchronizing it to the MEG traces  
2. some utilities (e.g. for exporting the video/audio data to common file formats (avi/wav), fixing corrupted files, etc.)  
3. some code examples that demosnstrate the typical usage of the pyvideomeg package  

## Installing the Python video-MEG analysis tools on Linux with Anaconda  
Below are the instructions for installing the python Video-MEG tools on Linux
using [Ananconda](https://www.anaconda.com/). These instructions were tested on
Ubuntu 22.04.  
  
Install mencoder (you need it, for example, for exporting videos to the standard
avi format with pvm_export.py). On Ubuntu you can do it with:  
`sudo apt install mencoder`
  
Clone the repository:  
`cd ~`  
`git clone https://github.com/andreyzhd/VideoMEG.git`  
  
Create an anaconda environment from the `environment.yml` file:  
`cd ~/VideoMEG/PyVideoMEG`  
`conda env create`  
  
The new environment is called videomeg. Activate the new environment:  
`conda activate videomeg`  
  
Install the python video-MEG tools into the environment. If you only want to
use the tools, and are not interested in modifying their code, run  
`pip install .`  
In this case the setup will copy all the necessary files to your anaconda
environment, so you can delete the `~/VideoMEG` folder immediately afterwards.
Note, however, that setup does not copy the python example files that reside in
`~/VideoMEG/examples`.  
  
Alternatively, if you want to set up an environment for developing the tools,
run  
`pip install -e .`  
In that case, any changes you make to the source code in the `~/VideoMEG/PyVideoMEG`
folder will be immediately reflected when you use the python video-MEG tools from
within the videomeg environment.  

## Using the utilities  
Once you have installed the python video-MEG tools, you should be able to use the
utilities from within the videomeg anaconda environment. You can test it by running  
`pvm_show_info.py /path/to/your/videofile.vid`  
The command should print some info about the video file, like the total number of
frames, frame rate, etc. You can run `pvm_show_info.py` on audio files too.  
  
The command  
`pvm_export.py /path/to/your/videofile.vid /path/to/your/audiofile.aud /path/to/output/file.avi`  
will convert a pair of matching video and audio files to an avi file that you can view with
pretty much any video player. You can omit the audio file if you don't want the audio.  

If you want to export only the audio, you can use  
`pvm_export_audio.py /path/to/your/audiofile.aud`  
This will create a wav file named `/path/to/your/audiofile.wav` containing the audio.
  
If you have a video or audio file that is corrupted somewhere in the middle,
you can try to recover the beginning of the file with something like:  
`pvm_repair.py /path/to/corrupted/videofile.vid /path/to/recovered/videofile.vid`  
  
If you have video files recorded simultaneously from two cameras, you can merge them
into a single avi file showing them side-by-side (albeit without audio) by running  
`pvm_merge.py /path/to/first/videofile.vid /path/to/second/videofile.vid /path/to/output/file.avi`  

## Running the examples  
You can some python examples in the `~VideoMEG/examples` folder. To run them you will need to install matplotlib and mne:  
`conda install matplotlib mne -c conda-forge`  


