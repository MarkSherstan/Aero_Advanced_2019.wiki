# Intro
Displays FPV video feed from aircraft using OpenCV. The image capture device only works with Windows computers and must be set up properly. Refer to the trouble shooting guide and getting started for more information. 

# Usage
Enter the following on the command line:
```
python FPV.py
```
Press "q" when in the **Aero HLG DAS - FPV.py** window to exit the program.

The index of `cap = cv2.VideoCapture(#)` may need to be adjusted to properly read in a frame from the FPV. The # refers to a device (internal webcam, external webcam, USB capture device, etc...). Therefore if the computer has no capture device the index should be `0` otherwise try using `-1` which will return the last device (typically a device plugged into a USB port).

# Wiring and Hardware
## Aircraft
![Aircraft Wiring](https://github.com/MarkSherstan/Aero_Advanced_2019/blob/master/Resources/wiringDiagrams/FPV_Air.png)

## Ground Station
![Ground Station Wiring](https://github.com/MarkSherstan/Aero_Advanced_2019/blob/master/Resources/wiringDiagrams/FPV_Ground.png)