**NOTE: This section is about some experimental work on applying motion magnification methods to video. At the current stage it's probably uselsess to anybody except for it's authors.**  

Motion magnification is provided in order to help identify small motion and possible artefact-sources from the video data. Magnification works best with small movement and can result in blurry outcomes if there is a lot of movement present.

Resulting video file will be written to a video.amp.dat file and original files are left __unaltered__.

### Requirement
Motion magnification additionally needs the following packages:
```
scipy
mne-python
matlab.engine
```

### Prerequisites for amplification
Calculations for the amplification are done in Matlab. In order for the Python-wrapper to work - Matlab engine for Python should be installed by user. [Installing Matlab engine for Python](Intalling-Matlab-engine-for-Python)

Original research on the used magnification method was done by MIT, and our code is mostly borrowed from them. Package ships with their code and can be found here: [Phase-Based Video Motion Processing](http://people.csail.mit.edu/nwadhwa/phase-video)<br>
Please note that their lisence grants use for **non-commercial research**.


To save computational time, we will only amplify events marked on .evl-file.

### Usage
#### Before running the script
For timing purposes - the user needs to add annotation to the start of MEG traces, with sting "REC START".<br>
If you happen to know solution to getting compress skip information from .fif-file, please contact us, or submit a Pull Request. 

#### Running the script
Motion magnification script call requires at least path to .fif -file, and in this case it will expect to find .evl & .video.dat file from same path with same prefix.

```
motion_magnification.py [path-to-fif]
```

Additional options and parameters for motion magnification are:
* "-e" | "--evl=", followed by a path to different .evl -file
* "-v" | "--video=", followed by a path to different .video.dat -file
* "-t" | "--timing=", changes timing channel on .fif -file [Default "STI 006"]
* "-l" | "--low=", changes the low cut-off frequency (Hz) for amplification. [Default 0.3]
* "-h" | "--high=", changes the high cur-off frequency (Hz) for amplification. [Default 1.3]
* "-d" | "--duration", changes the length of the timeframes to be amplified. [Default 4.0]
* "-a" changes the magnification multiplier. [Default 10.0]
* "-m" | "--merge", no additional parameter needed - changes the resulting video being merged side-by-side with original.
* "-p" | "--pyramid", change the precision of pyramid being used. Greater precision increases runtime greatly. Possible values: 'octave', 'halfOctave', 'quarterOctave' and 'smoothHalfOctave'. [Default 'octave']
* "--attenuate", will dampen movement outside provided frequency band. See --low and --high options.

   If **-m** option is not used, script will write amplified sequences in the place of the original.

With additional parameters the call would be:

```
motion_magnification.py [additional-parameters] [path-to-fif]
```

### Resulting video
Resulting video is written into [prefix].video.amp.dat -file, and is synced (If REC START event was present in the .evl -file and rightly placed) with the .fif -file given as argument. This file is the readable by Elekta Graph, and follows the same format as .video.dat.

Users should note that normal movement - like breathing - might be greatly exaggerated on the resulting video, and extra attention should be paid before making conclusions.

If resulting video is used with Elekta Graph - remember to change the video source to point to "video.amp.dat".

### Testing
Tested on Ubuntu 16.04 with Python 2.7 - should also work with Python 3.3 & 3.4.
File-paths are unix-styled, so probably won't work out of the box on windows.
Please report any problems encountered.