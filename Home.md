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





ROS/Gazebo 설치 스크립트 실행
• 좌측 하단의 버튼을 클릭하고 terminal 입력하여 클릭
• 터미널에 sudo usermod -a -G dialout $USER 입력
• 로그아웃 후 재 로그인
• 터미널에 source ~/Downloads/ubuntu_sim_ros_melodic.sh 입력
• [설치 완료 시까지 대기 - 장시간 소요]
• 설치 중 터미널에 [sudo] password for [username]: 나오면 [password] 입력
• 설치 항목: ROS Melodic, Gazebo 9, MAVROS (MAVLink on ROS), PX4 Firmware, 관련 패키지



이제 src폴더에 가서  PX4 펌웨어를 다운받고 설치해준다.
 
cd ~/catkin_ws/src
git clone https://github.com/PX4/Firmware.git
cd Firmware
git submodule update --init --recursive

자바 8버전을 설치
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer

이러면 설치과 완료되지만 Jinja2가 설치되지 않아 실행이 되지 않으니 Jinja2를 설치해준다.
sudo apt-get install python-jinja2


sudo add-apt-repository ppa:george-edison55/cmake-3.x -y
sudo apt-get update
sudo apt-get install python-argparse git-core wget zip \
          python-empy qtcreator cmake build-essential genromfs -y

sudo apt-get install ant protobuf-compiler libeigen3-dev libopencv-dev openjdk-8-jdk openjdk-8-jre clang-3.5 lldb-3.5 -y


