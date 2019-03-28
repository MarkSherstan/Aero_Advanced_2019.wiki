## Overview
servo.py and servo_FPV.py have been modified to be easier to follow in terms of both hardware and software. Only significant changes are noted. Otherwise follow the original setup guide or ask for clarification.

## Software changes
To change the direction of a servo find the channel and change its value from 1000 to 2000 or vice versa based on wether the servo is dropping or holding a payload. **Make sure to change the servo directions in all occurrences, there will be THREE!**

The initial close positions for all the servos are found at the start of the script as such:

```
# Set all servos to closed
vehicle.channels.overrides['1'] = 1000
vehicle.channels.overrides['2'] = 2000
vehicle.channels.overrides['3'] = 1000
vehicle.channels.overrides['4'] = 2000
vehicle.channels.overrides['6'] = 2000
```

And the values will be changed by 1000 during release time. **Ensure that when changing a servo position that the closed and open position differ by 1000.**

## Hardware changes
The [PM-07 Power Management Board](http://www.holybro.com/manual/PM07-Quick-Start-Guide.pdf) is now used instead of separate I/O pins, voltage regulators, etc... It is recommended to use the `simple-servo_FPV.py` script as it will provide more information and better targeting, however a simpler version does exist at the end of this document. 

### Recommended: simple-servo_FPV.py
![](https://github.com/MarkSherstan/Aero_Advanced_2019/blob/master/Resources/wiringDiagrams/simple_servo_FPV_Air_1.png)

![](https://github.com/MarkSherstan/Aero_Advanced_2019/blob/master/Resources/wiringDiagrams/simple_servo_FPV_Air_2.png)

### Alternative: simple-servo.py
![](https://github.com/MarkSherstan/Aero_Advanced_2019/blob/master/Resources/wiringDiagrams/simple_servo_Air.png)