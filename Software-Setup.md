# How to setup the Hydriot IoT Node Software

## Your Development Environment
Recommend remote setup where you use a stronger developer machine and code remotely using VS Code over SSH.

**Developer Machine**
Assume machine is on a Microsoft platform, else adjust for destination platform
* Install [Python](https://www.python.org/downloads/windows/)
* Install PIP (For windows [follow this instructions](https://phoenixnap.com/kb/install-pip-windows))
* Install [Visual Studio Code](https://code.visualstudio.com/)
* Install [VcXsrv](https://sourceforge.net/projects/vcxsrv/) (If windows environment)

**Visual Studio Code**
* Install Extensions: Python, Remote Development, Pylance, Code Runner
* [Setup Remote SSH](https://github.com/Hydriot/IoT-Node/wiki/Remote-SSH-Development-Setup) (Certificates) configuration with static IP's
* Configure Run logic (Cntr+D) to specify display targets

## The Raspberry Pi
This will help you configure your Rasberry Pi.

### On the Pi (Connect with Screen and Keyboard)

* Change root (pi) password
* Connect to Internet (WiFi/LAN)
* Basic Configuration

![Basic Pi Configuration](https://github.com/Hydriot/IoT-Node/blob/main/resources/PiConfiguration.PNG?raw=true)

### Terminal (Can be done remotely)
Connect remotely using PowerShell [ssh pi@x.x.x.x]

* Update environment `sudo apt update`
* Install GIT `sudo apt install git-all`
* Clone the remote directory (If you want to make changes first fork to your account)
```Console
mkdir hydriot
cd hydriot
git clone https://github.com/Hydriot/IoT-Node.git
```
* Install a new instance of Python 3.9 and PIP
```Console
sudo apt install python3.9
sudo apt-get install python3-pip
alias python=python3
sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.9 1
python -m pip install --upgrade pip
```
* Install the necessary Python libraries
```Console
python -m pip install dependency-injector
python -m pip install asyncio
python -m pip install wiringpi
python -m pip install smbus
python -m pip install requests
python -m pip install sip
python -m pip install PyQt5
```
<sub>If PyQt5 does not install then you might need to build it manually (Take a decent amount of hours but possible)</sub>
* Install [Visual Studio Code](https://code.visualstudio.com/#alt-downloads) .deb ARM 64 version (If prompted for password use "raspberry")


