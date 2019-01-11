## Intro 
The following guide aids in the setup of the Pixhawk 4 flight controller. 

# Pixhawk 4
## Version and Firmware
The Pixhawk 4 can run both PX4 and ArduPilot software. The latest version of ArduPilot is required on the Pixhawk as the current PX4 software build does not support servo commands or channel overrides (January 2019). ArduPlane 3.9.4 is confirmed to be working and must be installed with ChibiOS.

**ONLY UPDATE THE FIRMWARE IF THERE IS A NEED TO DO SO**

To update the firmware connect with [QGroundControl (QGC)](https://docs.qgroundcontrol.com/en/releases/daily_builds.html) and follow the instructions in the firmware tab. Note as of January 2019 only the beta version of QGC will allow for the installation of ArduPlane on the Pixhawk 4 due to the new FMU-V5 architecture. 

## LEDs
* Flashing red and blue: Initializing gyroscopes. Hold the vehicle still and level while it initializes the sensors.
* Flashing blue: Disarmed, no GPS lock found. Autopilot, loiter and return-to-launch modes require GPS lock.
* Solid blue: Armed with no GPS lock
* Flashing green: Disarmed (ready to arm), GPS lock acquired. Quick double tone when disarming from the armed state.
* Fast Flashing green: Same as above but GPS is using SBAS (so should have better position estimate).
* Solid green - with single long tone at time of arming: Armed, GPS lock acquired. Ready to fly!
* Double flashing yellow: Failing pre-arm checks (system refuses to arm).
* Single Flashing yellow: Radio failsafe activated
* Flashing yellow - with quick beeping tone: Battery failsafe activated
* Flashing yellow and blue - with high-high-high-low tone sequence (dah-dah-dah-doh): GPS glitch or GPS failsafe activated
* Flashing red and yellow - with rising tone: EKF or Inertial Nav failure
* Flashing purple and yellow: Barometer glitch
* Solid Red: Error
* Solid Red with SOS tone sequence: SD Card missing (or other SD error like bad format etc.)

## Calibration 
To calibrate the different sensors plug in the Pixhawk 4 via USB to QGC and navigate to the sensor tab. Follow the built in instructions based on the calibration being performed. If using the GPS ensure that compass 2 (secondary internal) is disabled and perform the calibration moving both the Pixhawk and GPS at the same time and in the same directions. 

Navigating to the radio tab the upper and lower limits of the radio can be calibrated. Again, follow the built in instructions. Once calibrated set the flight mode to the switch/knob on channel 5. A full list of flight modes can be found [here](http://ardupilot.org/plane/docs/flight-modes.html) but I would recommend to only set the following three:
* MANUAL
* STABILIZE
* FBWB

## Configuring Auxiliary (Dropping) Servos - Very Important
With the Pixhawk 4 still plugged into QGC navigate to parameters and search for SERVO\#\_FUNCTION where the \# is 6, 7, or 8 and change the parameter from disabled to RCIN\# where \# is either 6, 7, or 8. Perform three times for 6, 7, and 8. 

Note: Value must be either 6, 7, or 8 as 1-4 are used for standard controls and 5 is for switching flight modes. Channels higher than 8 are not supported and these must not be mapped to the transmitter.

**This parameter section provides many options and settings for changing different functions of the aircraft. Make sure to read and understand the description before changing any parameter.**

# Telemtry Radios
Telemtry radios provide MAVLink communication between the ground station and the aircraft which allows for streaming of the altitude and activing servos.  

## Pairing the Radios
**ONLY CHANGE THE NET ID IF THERE IS A NEED TO DO SO**
Use [Mission Planner](http://ardupilot.org/planner/docs/mission-planner-installation.html) and follow the guide [here](http://ardupilot.org/copter/docs/common-configuring-a-telemetry-radio-using-mission-planner.html) to pair the radios on a specific channel. The radios are currently configured on Net ID 17 (the default is 25).

## LEDs
* green LED blinking - searching for another radios
* green LED solid - link is established with another radios
* red LED flashing - transmitting data
* red LED solid - in firmware update mode

## Updating
**ONLY UPDATE THE FIRMWARE IF THERE IS A NEED TO DO SO**

Using QGroundControl go to, Vehicle set up --> Firmware --> and follow onscreen instructions.