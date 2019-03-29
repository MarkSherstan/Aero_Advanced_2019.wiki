# Home 
Welcome to the [University of Alberta](https://www.ualberta.ca/) [Aero Heavy Lift Group](http://aerohlg.com/) Advanced Class Data Acquisition System Wiki! Here you will find in depth resources for the 2019 Data Acquisition System (DAS) for UofA's Aero HLG Advanced Class aircraft for the [SAE Aero Design](https://www.saeaerodesign.com/) competition. The programs are upgraded from the previous program located [here](https://github.com/MarkSherstan/Aero_HLG_2018_DAS).

# Getting Started
* [Getting started](https://github.com/MarkSherstan/Aero_Advanced_2019/wiki/Getting-Started) with required python packages, setting up necessary configurations for the flight controller, pairing the FPV system, installing additional required programs, and much more.

# Code 
There are five similar but different programs, click on one to find out more such as wiring diagrams, usage, and more:
* [servo.py](https://github.com/MarkSherstan/Aero_Advanced_2019/wiki/servo.py) - Pixhawk 4 is only used to activate servos and does not control the plane. Provides useful telemetry data but there is no visual feed. 
* [FPV.py](https://github.com/MarkSherstan/Aero_Advanced_2019/wiki/FPV.py) - FPV video feed is streamed using OpenCV and Python. There is no connection with the aircraft.
* [servo_FPV.py](https://github.com/MarkSherstan/Aero_Advanced_2019/wiki/servo_FPV.py) - Pixhawk 4 is only used to activate servos and does not control the plane. FPV video feed is included with a targeting overlay compensating for a variety of factors. 
* [servo_FC.py](https://github.com/MarkSherstan/Aero_Advanced_2019/wiki/servo_FC.py) - Pixhawk 4 is used to activate servos and also provides additional controls to the plane such as manual mode and autostabilization. There is no visual feed from the FPV. 
* [servo_FC_FPV.py](https://github.com/MarkSherstan/Aero_Advanced_2019/wiki/servo_FC_FPV.py) - Pixhawk 4 is used to activate servos and also provides additional controls to the plane such as manual mode and autostabilization. FPV video feed is included with a targeting overlay compensating for a variety of factors. 
* [Simplified](https://github.com/MarkSherstan/Aero_Advanced_2019/wiki/Simplified) - Check out this link for a reduced version of servo.py and servo_FPV.py.

# Trouble Shooting 
* [Trouble Shooting Guide](https://github.com/MarkSherstan/Aero_Advanced_2019/wiki/Trouble-Shooting) - Guide for fixing a variety of issues that were discovered during development. If anything is missing be sure to post an [issue](https://github.com/MarkSherstan/Aero_Advanced_2019/issues).