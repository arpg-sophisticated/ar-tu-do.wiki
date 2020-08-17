To create nice videos for analysis or presentation, we added a module to ```toad.sh``` and a capture interface for RViz to support this. All recorded videos will be saved in the ```data``` directory. Additionally you can show the video streams in RViz (video and depth) by enabling the corresponding RViz elements. 

***Please note:***
- In Gazebo the camera is enabled by default.
- In real driving mode the camera is disabled by default as it needs a lot of ypu time and energy. Enable the camera only if you need it.

For more information about the commands and arguments, please refer to [[ Manual toad.sh ]].

# Capturing

## Onboard cameras

You can record the videos in SD by adding the ```record``` argument to ```toad.sh```. To enable recording of HD (720p) Video, please add ```videohd``` to the argument list. 

**Please note:**
- Recording of depth data is not possible.
- Recording and live conversion needs a lot of cpu time and energy. Enable the camera only if you need it.
- When recording videos on the car, please check available disk space during recording.

## RViz

Capturing of the RViz display can be activated via the ```Capture``` element.

**Please note:**
- The size of the video will be a few hundred MB per minute.
- Adjust aspect ratio and size to your needs
- If you plan to stich the videos together (see below) try to start the capture as soon as possible to get nearly the same length of cam and RViz recordings.

# Conversion

The ```toad.sh``` script provides some modes to do video conversion:
- Mode: ```cam``` - This creates various version of videos recorded from the cameras
- Mode: ```rviz``` - This creates various version of videos recorded from RViz
- Mode: ```stitch``` - This stiches the videos together (horizontal and vertical)

Additionally the script creates two versions: One with and one without watermark. Please have look at ```toad.settings``` for more tuning of the output.