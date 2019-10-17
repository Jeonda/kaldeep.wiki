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
