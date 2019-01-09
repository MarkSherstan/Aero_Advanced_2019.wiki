# Intro 
 Pixhawk 4 is only used to activate servos and does not control the plane. Provides useful telemetry data.
# Usage
Change "connectionString" variable to serial port / USB Port in a format similar to:
* Linux - /dev/ttyUSB0
* OSX - dev/tty.usbserial
* Windows - com14

You can look up the value in Arduino IDE --> Tools --> Port. For example on my Mac the variable is set as:

```
connectionString = "/dev/tty.usbserial-DN04K54A"    #MacOS
connectionString = 'com8' 
```

The following are case sensative:
* r --> Toggle recording (will write file with current time stamp).
* 1 --> Release CDA.
* 2 --> Release habitat.
* 3 --> Release water.
* q --> Exit program, must be used to ensure recording is properly saved.