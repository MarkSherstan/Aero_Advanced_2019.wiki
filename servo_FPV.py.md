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


# Wiring and Hardware
## Aircraft
![Aircraft Wiring]()

## Ground Station
![Ground Station Wiring]()