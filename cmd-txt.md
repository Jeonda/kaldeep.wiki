sudo gedit /opt/ros/melodic/share/mavros/launch/px4.launch

sudo chmod 666 /dev/ttyUSB0   or   sudo chmod 666 /dev/ttyTHS1   or   sudo chmod 666 /dev/ttyTHS2
roslaunch mavros px4.launch

catkin clean
catkin_make  
//catkin_make offboard_drone

rostopic list 
rostopic echo /mavros/imu/data

rosrun offboard_drone offboard_node

roslaunch modudculab_ros ctrl_pos_gazebo.launch


ifconfig
172.20.10.9

available serial port
dmesg |grep tty
cat /dev/ttyTHS2

[speed] < [serial port]
stty 115200 < /dev/ttyS0

mavlink qgroundcontrol setting !!
mavlink0 - TEL1 (GCS )
mavlink1 - TEL2 jetson nano (57600)


$ sudo apt-get install ssh
$ ssh ngle@192.160.0.10