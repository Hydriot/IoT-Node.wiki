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

* Update the Raspberry Pi
```Console
sudo apt update
sudo apt full-upgrade
```
* Install a new instance of Python 3.9.1 [Details](https://itheo.tech/install-python-3-9-on-raspberry-pi)
```Console
sudo apt-get update
sudo mkdir /home/installers
cd /home/installers 
sudo apt-get install -y build-essential tk-dev libncurses5-dev libncursesw5-dev libreadline6-dev libdb5.3-dev libgdbm-dev libsqlite3-dev libssl-dev libbz2-dev libexpat1-dev liblzma-dev zlib1g-dev libffi-dev

sudo wget https://www.python.org/ftp/python/3.9.1/Python-3.9.1.tar.xz
sudo tar xf Python-3.9.1.tar.xz
cd Python-3.9.1
./configure --prefix=/usr/bin/python-3.9.1 --enable-optimizations
make -j 4
sudo make altinstall

python3 -V
```
* Make Python 3.9.1 the default (Restart after making change) update alias in `sudo nano ~/.bashrc`
```Console
alias python=/usr/bin/python-3.9.1/bin/python3.9
alias python2=/usr/bin/python2.7
alias python3=/usr/bin/python-3.9.1/bin/python3.9
```
* Verify that default python points to 3.9.1 `python -V` more detail `python -m site`

* Install PIP

```Console
sudo apt-get install python3-pip
python -m pip install --upgrade pip
python -m pip install --upgrade pip setuptools wheel
```
* Install the necessary Python libraries
```Console
python -m pip install dependency-injector
python -m pip install asyncio
python -m pip install wiringpi
python -m pip install smbus
python -m pip install requests
python -m pip install RPi.GPIO
```
* Try to install the default sip and PyQT5 although this usually does not work
python -m pip install sip
python -m pip install PyQt5

* Get VS Code `sudo apt install code`
* Install GIT `sudo apt install git-all`
* Clone the remote directory (If you want to make changes first fork to your account)
```Console
sudo mkdir /home/pi/hydriot
cd /home/pi/hydriot
sudo git clone https://github.com/Hydriot/IoT-Node.git
```

<sub>If PyQt5 does not install then you might need to build it manually (Take a decent amount of hours but possible)</sub>
```Console

CD /home/installers

sudo apt-get install qt5-default pyqt5-dev pyqt5-dev-tools
	
## SIP
sudo wget https://www.riverbankcomputing.com/static/Downloads/sip/4.19.25/sip-4.19.25.tar.gz
sudo tar -xzvf sip-4.19.25.tar.gz
cd sip-4.19.25
sudo /usr/bin/python-3.9.1/bin/python3.9 configure.py
sudo make
sudo make install
cd ..
	
## PyQt-builder
sudo wget https://riverbankcomputing.com/pypi/packages/PyQt/PyQt-builder-1.10.1.tar.gz#md5=464914685b6730a031809eb8384294a8
sudo tar -xzvf PyQt-builder-1.10.1.tar.gz
cd PyQt-builder-1.10.1
sudo /usr/bin/python-3.9.1/bin/python3.9 setup.py install
cd ..
	
## PyQT5
sudo wget https://riverbankcomputing.com/pypi/packages/PyQt5/PyQt5-5.15.5.dev2105211352.tar.gz#md5=0ddb127ce2aa509829edc5082f887654
sudo tar -xzvf PyQt5-5.15.5.dev2105211352.tar.gz
cd PyQt5-5.15.5.dev2105211352
sudo /usr/bin/python-3.9.1/bin/python3.9 configure.py
## Take some time
sudo make
## Can take hours
sudo make install	
Python -m pip install PyQt5.sip
cd ..
```
