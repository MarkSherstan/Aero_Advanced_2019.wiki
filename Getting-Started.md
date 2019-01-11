# Intro


## Hardware

* AKK FX3 5.8 GHz FPV transmitter
* Duo5800v4.1 FPV receiver
* FatShark 700TVL FPV Camera
* VC500 image capture device
* Pixhawk 4 Flight Controller
* 915 MHz SiK Telemetry Radio
* PPM Encoder
* Transmitter / Receiver
* 3s LiPo Batteries
* Assorted wires, connectors, etc...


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

## Additional Applications
* [QGroundControl](https://docs.qgroundcontrol.com/en/releases/daily_builds.html) - Must use beta version. Stable release does not work as of January 2019 due to FMU-V5
* [APM Planner 2](http://ardupilot.org/planner2/) - Alternative to QGroundControl. All guides will refernce QGC. 
* [Mission Planner](http://ardupilot.org/planner/docs/mission-planner-installation.html) - Gives more options but doesent run as smooth from my experience. 
* [Arduino IDE](https://www.arduino.cc/en/main/software) - Used for verifying telemetry connection and installs some drivers that may be required on older machines. 

## Transmitter Setup
The following values are the way I configured my transmitter / receiver. Other solutions are possible. **DO NOT MAP THE TRANSMITTER TO CHANNELS 6, 7, or 8.**

### Transmitter Channels 
* Channel 1 - Throttle
* Channel 2 - Aileron
* Channel 3 - Elevator
* Channel 4 - Rudder
* Channel 5 - Mode - Program to a switch

### Receiver to PPM Encoder 
* Receiver = 1  -  PPM Encoder = 3
* Receiver = 2  -  PPM Encoder = 1
* Receiver = 3  -  PPM Encoder = 2
* Receiver = 4  -  PPM Encoder = 4
* Receiver = 5  -  PPM Encoder = 5   -->   SC Switch

### I/O PWM Out
* Channel 1 --> Pin 1 --> Roll
* Channel 2 --> Pin 2 --> Pitch
* Channel 3 --> Pin 3 --> Throttle (must be armed)
* Channel 4 --> Pin 4 --> Yaw
* Channel 5 --> Pin 5 --> Do not connecting anything




## Setting Up Pixhawk 4
* Refer to the page [here](https://github.com/MarkSherstan/Aero_Advanced_2019/wiki/Setting-Up-Pixhawk-4)

## Setting Up FPV
* Refer to the page [here](https://github.com/MarkSherstan/Aero_Advanced_2019/wiki/Setting-Up-FPV)


## ARMING
Down to the right on throttle otherwise servo 3 (throttle) wont do anything
Compass must be calibrated with flight controller and not sperate. Disable compass 2 (secondary internal) due to interference from electronics in the area.

Go to safety to see arming checks and disable as required.

How to disable GPS? --> need to test more

ARMING_RUDDER --> No disable option but can change it here

SET UP GPS FIRST. TAKES SOME TIME TO ACQUIRE SATS

Need to figure out how to keep servos closed?? Fail all the way closed or something?

Need connections --> Get from clubs room 
