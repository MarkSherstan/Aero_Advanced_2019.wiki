# Intro 

# Version and Firmware

Before first connection, connect with [QGroundControl](https://docs.qgroundcontrol.com/en/releases/daily_builds.html) (QGC) to ensure communication and help limit time out delays. The beta version or daily build must be used. Stable version will not work as of January 1, 2019.

The latest version of ArduPilot is required on the Pixhawk. Current PX4 software build does not support servo commands or channel overrides (January 2019) ArduPlane 3.9.4 confirmed to be working and must be installed with ChibiOS.


## Configuring Auxiliary (dropping) Servo
* Connect to Q Ground Control
* Navigate to parameters and search for SERVO\#\_FUNCTION where the ( ) is the number of the servo and change the parameter from disabled to RCIN ( )
* Value must be either 6, 7, or 8 as 1-4 are used for standard controls and 5 is for switching flight modes. Channels higher than 8 are not supported and these must not be mapped to the transmitter.

## PX4 Parameters that might be changed
AHRS_GPS_USE
ARMING_CHECK
SERVO_RC --> Write instructions
BRD_SAFETYENABLE --> make sure it is disabled as we have a shunt plug


## Telemtry Radios
Telemtry radios provide MAVLink communication between the ground station and the aircraft which allows for streaming of the altitude and releasing of servos.  

### Pairing the Radios
Use [Mission Planner](http://ardupilot.org/planner/docs/mission-planner-installation.html) and follow the guide [here](http://ardupilot.org/copter/docs/common-configuring-a-telemetry-radio-using-mission-planner.html) to pair the radios on a specific channel. The radios are currently configured on Net ID 17 (the deafult is 25)

### LEDs
* green LED blinking - searching for another radios
* green LED solid - link is established with another radios
* red LED flashing - transmitting data
* red LED solid - in firmware update mode

### Updating
DO NOT COMPLETE --> ALREADY UPDATED. Only do if major gltich
Ensure firmware is up to date on Telemetry Radios. Using QGroundControl go to, Vehicle set up --> Firmware --> and follow onscreen instructions.


, and fly by wire b (FBWB). 
