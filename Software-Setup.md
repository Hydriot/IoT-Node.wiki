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
* Update when prompted
* Basic Configuration

![Basic Pi Configuration](https://github.com/Hydriot/IoT-Node/blob/main/resources/PiConfiguration.PNG?raw=true)

### Terminal (Can be done remotely)
Connect remotely using PowerShell [ssh pi@x.x.x.x]

* Update the Raspberry Pi and prepare for Python installation
```Console
sudo apt-get update
sudo apt-get install -y build-essential tk-dev libncurses5-dev libncursesw5-dev libreadline6-dev libdb5.3-dev libgdbm-dev libsqlite3-dev libssl-dev libbz2-dev libexpat1-dev liblzma-dev zlib1g-dev libffi-dev
```
* Get installers
```Console
sudo mkdir /home/installers
cd /home/installers
sudo wget https://www.python.org/ftp/python/3.9.1/Python-3.9.1.tar.xz
```

* Install a new instance of Python 3.9.1

```Console
sudo tar xf Python-3.9.1.tar.xz
cd Python-3.9.1
./configure --prefix=/usr/local/opt/python-3.9.1
make -j 4
sudo make altinstall
```

* Remove temp files
cd /home/installers
sudo rm -R -f Python-3.9.1
sudo rm -R -f Python-3.9.1.tar.xz

* Make Python 3.9.1 the default 
```Console
sudo update-alternatives --install $(which python) python $(readlink -f $(which python3.9)) 3
sudo update-alternatives --install $(which python) python $(readlink -f $(which python2)) 2
sudo update-alternatives --config python
```
<sub>*Select Python 3.9.1 option when prompted</sub>

* Restart the PI
* Verify that default python points to 3.9.1 `python -V` more detail `python -m site`
* Install PIP

```Console
python -m ensurepip
python -m pip install --upgrade pip
python -m pip install --upgrade pip setuptools wheel
```

* Try to install the default sip and PyQT5 although this usually does not work

```Console
sudo chown pi -R /home/installers
sudo chown pi -R /usr/bin/python-3.9.1
sudo apt-get install qt5-default pyqt5-dev pyqt5-dev-tools
## Set the SIP to user specific defaults
python -m pip config set global.target /usr/bin/python-3.9.1/lib/python3.9/site-packages
sudo nano ./.config/pip/pip.conf
```
> [global] <br>
> user = true <br>
> target = /usr/bin/python-3.9.1/lib/python3.9/site-packages <be>
* Restart the Raspberry Pi

### Manually Install PyQt5
<sub>The default PyQt5 does not install from PIP [SIP | PYQT5] for Raspberry Pi, needs to be installed manually (Take a decent amount of hours)</sub>

```Console
sudo wget https://www.riverbankcomputing.com/static/Downloads/sip/4.19.25/sip-4.19.25.tar.gz
sudo tar -xzvf sip-4.19.25.tar.gz
cd sip-4.19.25
sudo /usr/bin/python-3.9.1/bin/python3.9 configure.py
make
make install
cd ..

sudo wget https://files.pythonhosted.org/packages/8e/a4/d5e4bf99dd50134c88b95e926d7b81aad2473b47fde5e3e4eac2c69a8942/PyQt5-5.15.4.tar.gz
sudo tar -xzvf PyQt5-5.15.4.tar.gz
cd PyQt5-5.15.4
sudo /usr/bin/python-3.9.1/bin/python3.9 configure.py
make
make install
cd ..

sudo wget https://riverbankcomputing.com/pypi/packages/PyQt5-sip/PyQt5_sip-12.9.0.tar.gz#md5=f845ecde70bc288b511ac61dbb1f7269
sudo tar -xzvf PyQt5_sip-12.9.0.tar.gz
cd PyQt5_sip-12.9.0
sudo /usr/bin/python-3.9.1/bin/python3.9 setup.py install
cd ..
```
* [SIP 4.19.24](https://www.riverbankcomputing.com/static/Downloads/sip/4.19.24/sip-4.19.24.tar.gz)
* [SIP 4.19.25](https://www.riverbankcomputing.com/static/Downloads/sip/4.19.25/sip-4.19.25.tar.gz)
* [PyQt5 5.15.4](https://files.pythonhosted.org/packages/8e/a4/d5e4bf99dd50134c88b95e926d7b81aad2473b47fde5e3e4eac2c69a8942/PyQt5-5.15.4.tar.gz)
* [PyQt5-5.15.5.dev](https://riverbankcomputing.com/pypi/packages/PyQt5/PyQt5-5.15.5.dev2108100905.tar.gz#md5=b39c03d821123c37715daffb0c1c3bb1)

<sub>I have experienced various issues with the PyQt5 manual installation (a) The aliases do not work need to install using the full path to python and (b) when using the full path it does not get installed to the same site-packages folder that the normal pip installations. </sub>

<sub>When you have strange mismatch issues, ensure you check that installations happen on the right version through `python -m pip list` and check with normal ls in all the site-package folders that the package is in the same folder that the other pip modules using `python -m site` the source for these files can be found on [riverbankcomputing (Official Source)](https://riverbankcomputing.com/pypi/packages)</sub>

* Install the necessary Python libraries
```Console
python -m pip install dependency-injector
python -m pip install asyncio
python -m pip install wiringpi
python -m pip install smbus
python -m pip install requests
python -m pip install RPi.GPIO
```

* Get VS Code `sudo apt install code`
* Install GIT `sudo apt install git-all`

* Clone the remote directory (If you want to make changes first fork to your account)
```Console
sudo mkdir /home/pi/hydriot
cd /home/pi/hydriot
sudo git clone https://github.com/Hydriot/IoT-Node.git
sudo chown pi -R /home/pi/hydriot/IoT-Node/
```
* Setup VS Code
* Install Python Extensions (Python, Code Runner)
* Select Interpretor > Cntr+Shift+P > Python: Select Interpreter
