# Short-Version
## 1. Install Kalibr 
1. Download ```Kalibr-CDE 64-bit``` from [Link](https://github.com/ethz-asl/kalibr/wiki/downloads)
2. Once ```kalibr-cde``` folder is in the ```Downloads``` folder
3. Edit ```.bashrc``` files 
    ```
    gedit ~/.bashrc
    ```
4. Insert the following at the end 
    ```
    export PATH="~/Downloads/kalibr-cde:$PATH"
    ```
5. Save the file 


## 2. ROS Workspace 
We need four packages in this workspace: ```flea3```, ```imu_vn_100```, ```camera_base```, ```cam_imu_sync```.
1. Prepare the workspace 
   ``` 
   mkdir -p ~/cm3_vn100_ws/src
   cd ~/cm3_vn100_ws/src
   git clone https://github.com/KumarRobotics/camera_base.git
   git clone https://github.com/KumarRobotics/imu_vn_100.git
   git clone https://github.com/KumarRobotics/flea3.git
   ```
   NOTE: Do not include ```cam_imu_sync``` at this stage, you might run into errors with ```rosrun flea3 
    flea3_list_cameras``` later. 
2. Patch ```flea3``` package by adding the following lines to ```~/cm3_vn100_ws/src/flea3/cfg/Flea3Dyn.cfg```
   ```
   gedit ~/cm3_vn100_ws/src/flea3/cfg/Flea3Dyn.cfg
   gen.add("max_free_fps", double_t, 0,"max freerun fps",  200, 200, 200)
   ```
3. Build your workspace 
   ```
   cd ~/cm3_vn100_ws
   catkin_make
   source ./devel/setup.bash
   ```

## 3. Other Settings 
1. Check the connected devices 
   ```
   lsusb
   ```
2. Create an empty file at ```/etc/udev/rules.d/50-usb-scale.rules```
   ```
   cd ~/cm3_vn100_ws/
   cd ../../..
   cd etc/udev/rules.d/
   sudo touch 50-usb-scale.rules
   sudo gedit 50-usb-scale.rules
   ```
3. Add your vendor IDs and product IDs to the .rules file to identify your device: 
   ```
   SUBSYSTEM=="usb", ATTR{idVendor}=="1e10", ATTR{idProduct}=="3300", MODE="0666"
   SUBSYSTEM=="usb", ATTR{idVendor}=="10c4", ATTR{idProduct}=="ea60", MODE="0666"
   ``` 
4. Reload rules
   ```
   sudo udevadm control --reload-rules
   sudo udevadm trigger
   ```
5. Enlarge USBFS Memory 
   ```
   cd ../../..
   cd sys/module/usbcore/parameters/
   sudo gedit usbfs_memory_mb
   ```
   Then add ```1000``` instead of ```16``` and click save
6. Get serial numbers. We need to get an older version of ```flea3``` in order to perform this step. Therefore, we need to do the following
   ```
    cd ~/cm3_vn100_ws/src/flea3
    git checkout ad663e7c8e24785b1c878002d66f601a52fdc018 
    cd ~/cm3_vn100_ws
    catkin build 
    source ./devel/setup.bash
    rosrun flea3 flea3_list_cameras
   ```
   NOTE: Delete ```build``` and ```devel``` files if you run into an error with ```catkin build``` 
7. Update the repository and test your cameras with: 
   ```
   cd src/flea3/
   git checkout master
   cd ../..
   catkin build 
   ```
   ``` 
   roslaunch flea3 single_node.launch device:=17370961
   roslaunch flea3 stereo_node.launch left:=17370961 right:=19462927
   ``` 
   Open a new terminal and type 
   ``` 
   rosrun rviz rviz
   ```
   where you can view the images 

8. USB Permission
To give full permission to your IMU USB port, do as follows
   ```
    dmesg | grep tty*
    sudo chmod 777 /dev/ttyUSB0
   ```
   NOTE: You need to run this every time

9. Need the ```cam_imu_sync package``` for synchronization 

10. Test 
   In terminal 1, run
   ```
   cd ~/cm3_vn100_ws
   source ./devel/setup.bash
   sudo chmod 777 /dev/ttyUSB0
   roslaunch cam_imu_sync cam_imu_sync.launch
   ```
   In terminal 2, run
   ```
   rostopic echo /sync/imu/imu
   ```

   In terminal 3, run
   ```
   rostopic echo /sync/cam0/camera_info
   ```

## 4. Kalibr workspace + Add Config files
1. Create an empty workspace 
    ```
    mkdir -p ~/kalibr_workspace
    cd ~/kalibr_workspace
    ```

2. Make sure that you are using the correct Calibration Target image. Otherwise, you will run into ```Did not converge in maxIterations``` error. The image that we have used is shown below. 
3. Create two files ```aprilgrid_4x6.yaml``` and ```imu_VN100_200hz.yaml``` in ```~/kalibr_workspace```
4. Add the following: 
    aprilgrid_4x6.yaml
    ```
    target_type: 'aprilgrid' #gridtype
    tagCols: 4 #number of apriltags
    tagRows: 6 #number of apriltags
    tagSize: 0.05 #size of apriltag, edge to edge [m]
    tagSpacing: 0.2 #ratio of space between tags to tagSize
    ```
    imu_VN100_200hz.yaml
    ```
    rostopic: /sync/imu/imu
    update_rate: 200.0 #Hz
    # Borrowed from https://github.com/KumarRobotics/msckf_vio/issues/22#issuecomment-445096680
    # an alternative is from github.com/ethz-asl/kalibr/issues/111
    # Accelerometers
    accelerometer_noise_density: 0.02 # Noise density (continuous-time)
    accelerometer_random_walk: 0.0004 # Bias random walk
    # Gyroscopes
    gyroscope_noise_density: 0.010 # Noise density (continuous-time)
    gyroscope_random_walk: 8.0e-06 # Bias random walk
    ```

## 5. Calibration Steps 
1. Run cam_imu_sync
    ```
    cd ~/cm3_vn100_ws
    source ./devel/setup.bash
    sudo chmod 777 /dev/ttyUSB0
    roslaunch cam_imu_sync cam_imu_sync.launch
    ```
2. Open a new Terminal. Record IMU and camera topics with: 
    ```
    rosbag record -O cm3_vn100_kalibr /sync/imu/imu /sync/cam0/camera_info /sync/cam0/image_raw /sync/cam1/camera_info /sync/cam1/image_raw
    ```
3. Move the camera + IMU according the video [here](https://www.youtube.com/watch?app=desktop&v=puNXsnrYWTY) 
4. Once you have recorded the data ```Ctrl-C``` the Terminal 
5. Now, you should have a file called ```cm3_vn100_kalibr.bag```
6. Now, perform Multiple Camera calibration: 
7. 
    ```
    cd ~/kalibr_workspace
    source ./devel/setup.bash
    kalibr_calibrate_cameras --bag cm3_vn100_kalibr.bag --topics /sync/cam0/image_raw /sync/cam1/image_raw --models pinhole-equi pinhole-equi --target aprilgrid_4x6.yaml
    ```
7. Once it is done, rename the output file to ```camchain.yaml```
8. Then, run the following: 
    ```
    kalibr_calibrate_imu_camera --bag cm3_vn100_kalibr.bag --cam camchain.yaml --imu imu_VN100_200hz.yaml --target aprilgrid_4x6.yaml
    ```


## 6. VIO Test using MSCKF as an example 
1. Dependencies 
   ```
   sudo apt install libsuitesparse-dev
   sudo apt install ros-melodic-random-numbers
   ```
2. Clone the repo 
   ```
   cd ~/cm3_vn100_ws/src
   git clone git@github.com:intrepidChw/quadrotor_vio.git
   cd ~/cm3_vn100_ws
   catkin_make
   ```
3. Edit the following line in ```~/cm3_vn100_ws/src/quadrotor_vio/msckf_vio/launch/msckf_vio_kalibr.launch```
   ```
   <arg name="calibration_file" default="$(find msckf_vio)/config/camchain-imucam.yaml"/>
   ```
   with whatever file ```camchain-imucam.yaml``` you get from the calibration step
4. Edit the directory of the rosbag 
   ```
    <arg name="rosbag_path" default="/home/abdullah/data/cm3_vn100_test.bag" />
   ```

5. Run 
   ```
   roslaunch msckf_vio msckf_vio_kalibr.launch
   ```