yolo and jetbot_camera node 

https://github.com/leggedrobotics/darknet_ros
$catkin_ws/src
$git clone --recursive https://github.com/leggedrobotics/darknet_ros.git
$cd ..
$catkin build darknet_ros -DCMAKE_BUILD_TYPE=Release
$cd catkin_workspace/src/darknet_ros/darknet_ros/yolo_network_config/weights/
$wget http://pjreddie.com/media/files/yolov2.weights
$wget http://pjreddie.com/media/files/yolov2-tiny.weights

~/catkin_ws/src/darknet_ros/darknet_ros/src$  
sudo gedit YoloObjectDetector.cpp
Line 144 : imageSubscriber_ = imageTransport_.subscribe("/jetbot_camera/raw", cameraQueueSize, &YoloObjectDetector::cameraCallback, this);
  objectPublisher_ =

$roslaunch darknet_ros darknet_ros.launch

https://github.com/dusty-nv/jetbot_ros
$rosrun jetbot_ros jetbot_camera


