# Intro
Pixhawk 4 is only used to activate servos and does not control the plane. A FPV feed is used and overplayed with useful telemetry data and a crosshair provides targeting assistance for successful payload releases. 

# Setup
As the Pixhawk is not used as a flight controller there is no need for arming and there should still be full control of the dropping servos. If running into issues consider setting `ARMING_CHECK` to 0 in parameters on QGroundControl. 

# Usage
Change the `connectionString` variable to match the correct port on your operating system. You can look up the value in [Arduino IDE](https://www.arduino.cc/en/main/software) by plugging in a telemetry radio via USB and going to --> Tools --> Port. For example on my Mac or PC (linux not tested) the variables are either:

```
connectionString = "/dev/tty.usbserial-DN04K54A"    #MacOS
connectionString = 'com8'                           #Windows
```

To run the program enter the following on the command line:

```
python servo_FPV.py
```

To control the aircraft and/or program enter any of the following when in the **Aero HLG DAS - Servo_FPV.py** window:

* r --> Toggle recording (will write file with current time stamp).
* 1 --> Release CDA.
* 2 --> Release habitat.
* 3 --> Release water.
* q --> Exit program, must be used to ensure recording is properly saved.

The index of `cap = cv2.VideoCapture(#)` may need to be adjusted to properly read in a frame from the FPV. The # refers to a device (internal webcam, external webcam, USB capture device, etc...). Therefore if the computer has no capture device the index should be `0` otherwise try using `-1` which will return the last device (typically a device plugged into a USB port).

# Wiring and Hardware
## Aircraft
![Aircraft Wiring](https://github.com/MarkSherstan/Aero_Advanced_2019/blob/master/Resources/wiringDiagrams/servo_FPV_Air_1.png)
![Aircraft Wiring](https://github.com/MarkSherstan/Aero_Advanced_2019/blob/master/Resources/wiringDiagrams/servo_FPV_Air_2.png)

## Ground Station
![Ground Station Wiring](https://github.com/MarkSherstan/Aero_Advanced_2019/blob/master/Resources/wiringDiagrams/servo_FPV_Ground.png)