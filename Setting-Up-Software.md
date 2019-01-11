
## Custom Software
The software was built and tested using Python 2.7.15. It will **NOT** work with Python 3. Download and install Python 2.7 from [here](https://www.python.org/downloads/release/python-2715/). Assuming a clean install the following packages / modules are required:

C:\Python27\Scripts


Install pip first (https://pip.pypa.io/en/stable/installing/). Must have command line path installed first.
Download this file:https://bootstrap.pypa.io/get-pip.py
Then run python get-pip.py
Must add scripts to path as well then execute the following:

```
pip install opencv-python
pip install dronekit
pip install pyserial
```

All required dependencies should be installed with the three above packages (e.g. - numpy), otherwise read any given errors and install the missing requirements (also post an issue so I can update the guide to help others avoid the same issue).

### Pip not found
Follow the installation guide [here](https://pip.pypa.io/en/stable/installing/).

### Adding Python to Path 
If using the command line to run the program(s) make sure Python is added to the environmental path. A guide can be found [here](https://stackoverflow.com/questions/21372637/installing-python-2-7-on-windows-8).


## Additional Applications
* [QGroundControl](https://docs.qgroundcontrol.com/en/releases/daily_builds.html) - Must use beta version. Stable release does not work as of January 2019 due to FMU-V5
* [APM Planner 2](http://ardupilot.org/planner2/) - Alternative to QGroundControl. All guides will refernce QGC. 
* [Mission Planner](http://ardupilot.org/planner/docs/mission-planner-installation.html) - Gives more options but doesent run as smooth from my experience. 
* [Arduino IDE](https://www.arduino.cc/en/main/software) - Used for verifying telemetry connection and installs some drivers that may be required on older machines. 