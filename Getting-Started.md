# Intro
The following guide outlines the necessary steps for setting up a functioning system. The links below provide information pertaining to a specific sub system while the remainder of this page provides general useful data. 
* [Setting up Software](https://github.com/MarkSherstan/Aero_Advanced_2019/wiki/Setting-Up-Software)
* [Setting Up Pixhawk 4](https://github.com/MarkSherstan/Aero_Advanced_2019/wiki/Setting-Up-Pixhawk-4)
* [Setting Up FPV](https://github.com/MarkSherstan/Aero_Advanced_2019/wiki/Setting-Up-FPV)

## Hardware
The following hardware is used:
* AKK FX3 5.8 GHz FPV transmitter
* Duo5800v4.1 FPV receiver
* FatShark 700TVL FPV Camera
* VC500 image capture device
* Pixhawk 4 Flight Controller
* 915 MHz SiK Telemetry Radios
* Voltage Regulators
* PPM Encoder
* GPS Module
* Transmitter / Receiver
* 3s LiPo Batteries
* Assorted wires, connectors, servos, etc...

## Transmitter Setup
The following values is the way I configured my transmitter / receiver. Other solutions are possible as long as **THE TRANSMITTER IS NOT MAPPED TO CHANNELS 6, 7, or 8**. Wiring diagrams are included in the function descriptions (e.g. - [servo_FC_FPV](https://github.com/MarkSherstan/Aero_Advanced_2019/wiki/servo_FC_FPV.py)) if further clarification is required. 

### Transmitter Channels 
* Channel 1 - Throttle
* Channel 2 - Aileron
* Channel 3 - Elevator
* Channel 4 - Rudder
* Channel 5 - Mode --> Program to a switch or dial

### Receiver to PPM Encoder 
* Receiver 1  =  PPM Encoder 3
* Receiver 2  =  PPM Encoder 1
* Receiver 3  =  PPM Encoder 2
* Receiver 4  =  PPM Encoder 4
* Receiver 5  =  PPM Encoder 5 --> Switch/dial

### I/O PWM Out
* Channel 1 --> Pin 1 --> Roll
* Channel 2 --> Pin 2 --> Pitch
* Channel 3 --> Pin 3 --> Throttle (must be armed)
* Channel 4 --> Pin 4 --> Yaw
* Channel 5 --> Pin 5 --> Do not connecting anything

## ARMING
To arm the aircraft all pre flight checks must pass when the left joystick on a mode 2 radio (throttle and rudder) is held down and to the right for at least three seconds. An error code will be given if a pre flight check fails. A good guide can be found [here](http://ardupilot.org/plane/docs/arming-your-plane.html) with more information. Entering into the safety tab on QGroundControl provides options for disabling specific pre flight checks (default is all). 

**Note:** The most common pre flight check fail is GPS related. It can take some time for the GPS to acquire enough satellites for accurate readings, therefore, give the system some time to connect. Once connected the aircraft can be restarted and will reacquire the satellite very quickly. 
