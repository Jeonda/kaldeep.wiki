VS 2017 커뮤니케이션 버전 설치
인스톨러에서 [개별 구성 요소]로 들어가 [데스크톱용 VC++ 2015.3 v140 도구 집합]을 무조건 체크하여 비주얼 스튜디오와 함께 다운받아야 한다. 비주얼 스튜디오가 먼저 다운로드 되어 있다면, 인스톨러에서 [수정]으로 들어가 다시 다운받을 수 있다.
씨뿔뿔, 파이썬, 게임개발, 언리얼엔진 가능하면 체크 

CMake를 다운로드 한다(https://cmake.org/download/). 설치 옵션에서 시스템 경로에 CMake를 추가한다(Default는 추가하지 않는다로 되어있음). CMake 설치가 완료되면, 컴퓨터를 한번 껐다 다시 켜는 것이 좋다. 그렇지 않으면 AirSim을 빌드시켰을 때, CMake를 찾지 못했다는 오류가 뜰 수 있다. 

mavlink_sha256.h, half.h 파일과 관련되어 'object' 파일이 없다는 오류가 발생할 수 있다. 이것은 비주얼 스튜디오를 한글판으로 사용하여 생기는 오류이다. 문제가 생긴 파일을 비주얼 스튜디오로 열어준다. 그리고 [파일] - [다른 이름으로 저장]을 눌러 저장 옵션에서 [인코딩하여 저장]을 누른다. 그리고 [인코딩]을 유니코드 1200으로 하여 저장한다. 

Install Visual Studio 2017.
Make sure to select VC++ and Windows SDK 8.1 while installing VS 2017.
Start x64 Native Tools Command Prompt for VS 2017.
Clone the repo: git clone https://github.com/Microsoft/AirSim.git, and go the AirSim directory by cd AirSim.
Run build.cmd from the command line. This will create ready to use plugin bits in the Unreal\Plugins folder that can be dropped into any Unreal project.


https://github.com/microsoft/airsim/blob/master/docs/unreal_upgrade.md

For Windows Users
Install Visual Studio 2017 with VC++, Python and C#.
Install UE 4.18 through Epic Games Launcher.
Start x64 Native Tools Command Prompt for VS 2017 and navigate to AirSim repo.
Run clean_rebuild.bat to remove all unchecked/extra stuff and rebuild everything.


build --no-full-poly-car



언리얼엔진에서 랜드스케이프 실행이 안될때 : 언리얼엔진 4.18 이나 4.23 두개를 설치해서 
프로젝트 이름 오른쪽 마우스를 눌러서 버전 변경을 통해 실행을 시도해본다 
처음 실행조차 안되는건 언리얼엔진 설치에 문제가 있다

언리얼엔진에서 c++프로젝트 생성 후 컴파일이 안될때 : 2017 비쥬얼스튜디오로 생성이 되는건데 
2017 VS C++ 설치와 SDK 2018 이었나? 설치가 되어 있는지 확인한다 
그리고 언리얼엔진 실행시 프로젝트 코드 생성 세팅이 2015로 되어 있는지도 확인한다.
프로젝트 세팅에서 프로젝트 생성과 에디터개인설정 코드생성 둘다 2017버전으로 맞춰준다.  





https://github.com/PX4/Devguide/blob/master/en/simulation/README.md
https://github.com/PX4/Devguide/blob/master/en/simulation/hitl.md