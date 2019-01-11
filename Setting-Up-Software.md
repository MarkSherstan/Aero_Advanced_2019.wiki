## Intro
The following page outlines how and which software to install. Ensure to download or clone the most recent [master](https://github.com/MarkSherstan/Aero_Advanced_2019) or official [release](https://github.com/MarkSherstan/Aero_Advanced_2019/releases) from GitHub.

## Install Python
The software was built and tested using Python 2.7.15. It will **NOT** work with Python 3. Download and install Python 2.7 from [here](https://www.python.org/downloads/release/python-2715/). Mac users, Python 2 comes pre installed with MacOS. To see if an update is required navigate to terminal and run: 
```
python --version
```
Assuming a clean install of Python, pip (a useful package manger) will need to be installed. Follow the directions based on your operating system. 

### Windows 
1. First add python to path as described [here](https://stackoverflow.com/questions/21372637/installing-python-2-7-on-windows-8)
2. Download (or copy and paste) this [file](https://bootstrap.pypa.io/get-pip.py) with a file name of `get-pip.py`
3. Navigate to the directory (using command line) where `get-pip.py` was saved in and run (make sure step 1 was completed): 
```
python get-pip.py
```
4. As outlined in step 1 also add `C:\Python27\Scripts;` to path
5. If running into trouble there is more information [here](https://pip.pypa.io/en/stable/installing/)

### MacOS
Simply just enter the following in the terminal command line:
```
sudo easy_install pip
```

## Install Required Python Packages
Assuming pip was installed properly install the following in order using the pip command:
```
pip install opencv-python
pip install dronekit
pip install pyserial
```

All required dependencies should be installed with the three above packages (e.g. - numpy), otherwise read any given errors and install the missing requirements (also post an issue so I can update the guide to help others avoid the same issue).

## Additional Applications
The following applications will be used in addition to Python:
* [QGroundControl (QGC)](https://docs.qgroundcontrol.com/en/releases/daily_builds.html) - Must use beta version. Stable release does not work as of January 2019 due to FMU-V5.
* [APM Planner 2](http://ardupilot.org/planner2/) - Alternative to QGroundControl. All guides will reference QGC. 
* [Mission Planner](http://ardupilot.org/planner/docs/mission-planner-installation.html) - Gives more options than APM Planner 2 but does not run as smooth from my experience. 
* [Arduino IDE](https://www.arduino.cc/en/main/software) - Used for verifying telemetry connection and installs some drivers that may be missing on older computers. 
* [EzGrabber](https://www.diamondmm.com/product/diamond-vc500-one-touch-video-capture-edit-stream/) - Used for displaying FPV video feed, see more at [Setting up FPV](https://github.com/MarkSherstan/Aero_Advanced_2019/wiki/Setting-Up-FPV).