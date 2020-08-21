Ardupilot Version

sudo git clone https://github.com/ArduPilot/ardupilot.git
sudo chmod 777 -R ardupilot
cd ardupilot
git checkout -b Copter-3.7
git submodule update --init --recursive
Tools/environment_install/install-prereqs-ubuntu.sh -y


sudo git clone -b Copter-3.6.1 https://github.com/ArduPilot/ardupilot.git
sudo chmod 777 -R ardupilot
cd ardupilot
git submodule update --init --recursive
Tools/scripts/install-prereqs-ubuntu.sh -y

. ~/.profile
export PATH=$PATH:$HOME/ardupilot/Tools/autotest
export PATH=/usr/lib/ccache:$PATH
. ~/.bashrc
./waf configure --board sitl 
./waf copter 


#terminal  1
gazebo --verbose worlds/iris_arducopter_runway.world
gazebo --verbose worlds/kus_hd3.world
#terminal  2
cd ~/ardupilot/ArduCopter
../Tools/autotest/sim_vehicle.py -f gazebo-iris --console --out 10.160.17.33:14553
../Tools/autotest/sim_vehicle.py -f coaxcopter -L --console --map

mission planner  : output add 10.160.17.33:14553
qground control :  output add 10.160.17.42:14550

127.0.0.1
mode guided
arm throttle
takeoff 40



gazebo install
sudo sh -c 'echo "deb http://packages.osrfoundation.org/gazebo/ubuntu-stable `lsb_release -cs` main" > /etc/apt/sources.list.d/gazebo-stable.list'
wget http://packages.osrfoundation.org/gazebo.key -O - | sudo apt-key add -
sudo apt update
sudo apt install gazebo9 libgazebo9-dev
git clone https://github.com/khancyr/ardupilot_gazebo
cd ardupilot_gazebo
mkdir build
cd build
cmake ..
make -j4
sudo make install

pip list
#ArduCopter 3.6.1
#mavproxy 1.8.19
#pymavlink 2.4.8
#Bailey Rotor model + Hybrid Drone 30 ICD

mavlink adding message ! import thing is mavproxy and pymavlink version!


ardupilot 3.6.1 install 순서

ardupilot/tools/autotest/default_params
gazebo-iris.param --> FRAME_CALSS 4  (octa quad tyep)

ardupilot/tools/autotest/locations.txt
daejeon location //  Daejeon=36.4013942,127.3886591,80,0

ardupilot 최신 설치후 3.6.1로 다시 설치
GCS_mavlink/gcs_common.cpp 파일 수정
GCS_mavlink/gcs.h 파일 수정
ardupilot/modules/mavlink/message_definitions/v1.0/common.xml 파일 수정
sudo pip install --upgrade mavproxy
sudo pip uninstall pymavlink
cd ardupilot/modules/mavlink/pymavlink
python setup.py install --user
 
sudo pip install --upgrade mavproxy
sudo pip install mavproxy==1.7.7
sudo pip install pymavlink==2.3.2
setup.py ==> pymavlink version modified to 2.2.21
#mavproxy 1.8.19
#pymavlink 2.4.8


gst camera & gimbal model 
need gst pacakage and opencv 
sudo apt-get install gstreamer1.0-*
sudo apt-get install libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev 

https://developer-thislee.tistory.com/15
https://ghostweb.tistory.com/823
sudo /bin/bash -c 'echo "/usr/local/lib" > /etc/ld.so.conf.d/opencv.conf'
sudo ldconfig


qt program
sudo apt-get install libqt5-default




