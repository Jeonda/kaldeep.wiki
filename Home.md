Welcome to the kaldeep wiki!

Ubuntu 18.04 설치 시 
멀티모니터에 따라 화면 해상도가 이상할때 
https://askubuntu.com/questions/1043337/ubuntu-18-04-login-screen-display-settings
sudo cp ~/.config/monitors.xml ~gdm/.config/monitors.xml
sudo chown gdm:gdm ~gdm/.config/monitors.xml


QgroundControl linux 버전 설치후 에러
https://support.mosaicmfg.com/hc/en-us/articles/115004996014-Enabling-USB-Serial-Port-Permissions-on-Linux
1.Install the following package by entering:
sudo apt-get install libgconf-2-4
2.Add yourself to the "dialout" group:
sudo usermod -a -G dialout hils

update안될때 source list 업데이트 주소를 변경해야함 


재부팅없이 재실행하기 source ~/.bashrc


컴파일 안될때 // python 패키지 설치 필요
I have the same error, and then trace back, there is an instruction on the console after doing “source ubuntu_sim_nuttx.sh”

Step1: Inside Ubuntu, open a terminal and input
“sudo add-apt-repository ppa:team-gcc-arm-embedded/ppa”

Step2: Continue to input
“sudo apt-get update”

Step3: Continue to input to install toolchain
“sudo apt-get install gcc-arm-embedded”

"sudo apt-get install python-jinja2"
"sudo apt-get install python-pip"
 sudo apt-get install python-empy
 sudo pip install catkin_pkg
 sudo pip install numpy toml
 sudo apt-get install python3-pip
 sudo apt-get install python-pip
 sudo pip install pyyaml

ROS GAZEBO
https://swiftcam.tistory.com/54


make clean


source ~/.bashrc

Pixhawk 2:
make px4_fmu-v3_default
