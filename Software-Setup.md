# How to setup the Hydriot IoT Node Software

## Your Development Environment
Recommend remote setup where you use a stronger developer machine and code remotely using VS Code over SSH.

**Developer Machine**
* Install Python
* Install PIP (Even on windows)
* Install Visual Studio Code
* Install VcXsrv (If windows environment)

**Visual Studio Code**
* Install Extensions: Python, Remote Development, Pylance
* Setup Remote SSH (Certificates) configuration with static IP's
* Configure Run logic (Cntr+D) to specify display targets

## The Raspberry Pi
* Install a new instance of Python 3.9 and PIP
* Install Visual Studio Code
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

If PyQt5 does not install then you might need to build it manually (Take a decent amount of hours but possible)

