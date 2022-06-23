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

## ROS Workspace 
1. Download ```flycapture.2.11.3.121_arm64.tar.gz``` from [here](https://github.com/gaowenliang/ptgrey_reader/tree/master/install/arm64)
2. Extract it (Source: [https://github.com/gaowenliang/ptgrey_reader](https://github.com/gaowenliang/ptgrey_reader)
```
tar zxvf flycapture.2.11.3.121_arm64.tar.gz
```
3. Replace the files in ```cm3_vn100_ws/src/flea3/flycapture/lib``` and ```cm3_vn100_ws/src/flea3/flycapture/include``` with what we have obtained from ```flycapture.2.11.3.121_arm64```

## PX4 Setup
In QGroundcontrol, change the following  
* ```MAV_2_CONFIG = TELEM 2```
* ```MAV_2_MODE = Onboard```
* ```SER_TEL2_BAUD = 921600```