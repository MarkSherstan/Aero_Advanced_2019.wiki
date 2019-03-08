# Intro
The following information provides solutions to issues found during development. Post an [issue](https://github.com/MarkSherstan/Aero_Advanced_2019/issues) on GitHub if additional issues are found so this page can be updated (also include the solution if one was found). 

### ImportError: No module named serial
Enter in command line (also try restarting computer):
```
pip install pySerial
```

### servo.py and servo_FPV.py not moving servo
As the Pixhawk is not used as a flight controller there is no need for arming and there should still be full control of the dropping servos. If running into issues consider setting `ARMING_CHECK` to 0 in parameters on QGroundControl. 

### Trouble arming the plane 
To bypass arming look at the `ARMING_RUDDER` parameter in QGC. Additionally, the pre flight safety checks can be toggled under the safety tab in GQC. Also ensure that `BRD_SAFETYENABLE` is disabled as a shunt plug is being used. 

### FPV Black Screen in EzGrabber
Try [this](https://www.youtube.com/watch?v=0F2FuWTExoY) helpful YouTube video.

### FPV Defaulting to Built in Webcam
Disable the webcam driver and restart your computer. Make sure index is zero in: `cam = cv2.VideoCapture(0)` 