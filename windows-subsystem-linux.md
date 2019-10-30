앱스토어에서 설치후
윈도우 기능 켜기/끄기 에서 
Linux용 Windows 하위 시스템을 체크한다.
윈도우-톱니바퀴-업데이트 및 보안에서 개발자 모드를 활성

sudo apt-get update // sudo apt-get upgrade
sudo apt-get install git
sudo usermod -a -G dialout hils sudo apt-get remove modemmanager

C:\Users\HILS\AppData\Local\Packages\CanonicalGroupLimited.Ubuntu18.04onWindows_79rhkp1fndgsc\LocalState\rootfs\home\deep
이곳에 아래 파일 복사 붙여넣기 


px4-melodic sh install https://raw.githubusercontent.com/PX4/Devguide/v1.9.0/build_scripts/ubuntu_sim_ros_melodic.sh 
sudo chmod a+rwx /path/to/file 파일이름
source ubuntu_sim_ros_melodic.sh 
mkdir src 
cd src 
git clone https://github.com/PX4/Firmware.git

git submodule sync --recursive
git submodule update --init --recursive


sudo apt-get install python-jinja2
git describe --always --tags git checkout v1.9.0 make px4_sitl_default gazebo


sudo add-apt-repository ppa:george-edison55/cmake-3.x -y
sudo apt-get update
sudo apt-get install python-argparse git-core wget zip \
    python-empy qtcreator cmake build-essential genromfs -y
# required python packages
sudo apt-get install python-dev -y
sudo apt-get install python-pip
sudo -H pip install pandas jinja2
pip install pyserial

sudo pip install numpy toml

make clean 
git describe --always --tags git checkout v1.8.2 make px4_sitl_default gazebo



make posix_sitl_default gazebo_iris

make posix_sitl_ekf2 none_iris

wsl 
https://github.com/microsoft/WSL/issues/3368



Common Dependencies
Update the package list and install the following dependencies for all PX4 build targets.

sudo apt-get update -y
sudo apt-get install git zip qtcreator cmake \
    build-essential genromfs ninja-build exiftool -y

# Install xxd (package depends on version)
which xxd || sudo apt install xxd -y || sudo apt-get install vim-common --no-install-recommends -y

# Required python packages
sudo apt-get install python-argparse \
    python-empy python-toml python-numpy python-yaml \
    python-dev python-pip -y
sudo -H pip install --upgrade pip 
sudo -H pip install pandas jinja2 pyserial cerberus
You may also wish to install pyulog. This is is a useful python package that contains scripts to parse ULog files and display them.

# optional python tools
sudo -H pip install pyulog