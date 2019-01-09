# Intro
The following information provides solutions to issues found during development. Post an issue on GitHub if additional issues are found so this page can be updated (post the solution as well if found). 

## Python Install and Packages 
### Pip not found
Follow the installation guide [here](https://pip.pypa.io/en/stable/installing/).

### Adding Python to Path 
If using the command line to run the program(s) make sure Python is added to the environmental path. A guide can be found [here](https://stackoverflow.com/questions/21372637/installing-python-2-7-on-windows-8).

### ImportError: No module named serial
Enter in command line (also try restarting computer):
```
pip install pySerial
```

##
# servo.py and servo_FPV.py not moving servo
As the Pixhawk is not used as a flight controller there is no need for arming and there should still be full control of the dropping servos. If running into issues consider setting `ARMING_CHECK` to 0 in parameters on QGroundControl. 
