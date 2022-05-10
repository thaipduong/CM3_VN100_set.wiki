## Hardware Setup 
1. Connect PX4 ```TELEM2``` port with NX Xavier pins ```(6, 8, 10)``` corresponding to ```(GND, TX, RX)```
2. Connect VIO set 3 USBs to NX Xavier 


## NVIDIA Jetson Setup 
1. Disable the serial console by: 
  ```
  systemctl stop nvgetty
  systemctl disable nvgetty
  udevadm trigger
  ```
2. Change ```~/catkin_ws/src/mavros/mavros/launch/px4.lauch``` to:
```
<arg name=”fcu_url” default=”/dev/ttyTHS0:921600” />
```

## PX4 Setup
In QGroundcontrol, change the following  
* ```MAV_2_CONFIG = TELEM 2```
* ```MAV_2_MODE = Onboard```
* ```SER_TEL2_BAUD = 921600```