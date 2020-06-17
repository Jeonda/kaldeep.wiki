Ardupilot Version

sudo git clone https://github.com/ArduPilot/ardupilot.git
git checkout -b Copter-3.6

sudo git clone -b Copter-3.6.1 https://github.com/ArduPilot/ardupilot.git
sudo chmod 777 -R ardupilot
cd ardupilot
git submodule update --init --recursive
Tools/environment_install/install-prereqs-ubuntu.sh -y
or
Tools/scripts/install-prereqs-ubuntu.sh -y

. ~/.profile
export PATH=$PATH:$HOME/ardupilot/Tools/autotest
export PATH=/usr/lib/ccache:$PATH
. ~/.bashrc
./waf configure --board sitl 
./waf copter 


#terminal  1
gazebo --verbose worlds/iris_arducopter_runway.world
gazebo --verbose worlds/kus_hd30.world
#terminal  2
cd ~/ardupilot/ArduCopter
../Tools/autotest/sim_vehicle.py -f gazebo-iris --console --map --out 10.160.17.33
../Tools/autotest/sim_vehicle.py -f coaxcopter -L --console --map

mission planner  : output add 10.160.17.33:14553
qground control :  output add 10.160.17.42:14550

127.0.0.1
mode guided
arm throttle
takeoff 40
