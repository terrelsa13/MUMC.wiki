## Linux
  * ### Check Python Version:
    1. Open a terminal window using the following keyboard shortcut: ```ctrl+alt+t```
    2. Find the installed python3 version by typing:
    ```
    python3.8 -V
    ```
    3. The output should look something like this: ```Pyton3.8.0```
    4. If your Python3 version is >= ```Python 3.8.0``` jump to the [Check Python3-pip Version](https://github.com/terrelsa13/MUMC/wiki/Install#check-python3-pip-version) section
  * ### Install Alternate Python Version:
    1. There are numerous pages online, [like this one](https://realpython.com/installing-python/), showing how to install python3.8 or later as an alternate
       1. Do **NOT** overwrite the default Python version installed with your OS; install other Python versions as alternate-intalls
  * ### Check Python3-pip Version:
    1. In a terminal window type the following command:
    ```
    pip3 -V
    ```
    2. The output should look something like this: ```pip #.#.# etc... (Python3.8)```; make sure the python version at the end is >= ```Python3.8```
    3. If pip3 is installed jump to the [Install Git](https://github.com/terrelsa13/MUMC/wiki/Install#install-git) section
  * ### Install Python3-pip
    1. There are numerous pages online, [like this one](https://linuxconfig.org/install-pip-on-linux) and [this one](https://pip.pypa.io/en/stable/installation/), showing how to install python3.8 or later
  * ### Install Git
    1. In a terminal window type the following command:
    ```
    sudo apt update && sudo apt install git -y
    ```
  * ### Install MUMC
    1. In a terminal window type the following command:
    ```
    cd /opt && sudo git clone https://github.com/terrelsa13/MUMC.git
    ```
    2. The MUMC directory should now exist as ```/opt/MUMC``` and its contents will currently belong to the root user
    3. Change the MUMC directory's```owner:group``` to the current user's by typing the following command: ```sudo chown -R $USER:$(id -gn $USER) /opt/MUMC```
  * ### Installing MUMC Requirements
    1. In a terminal window type the following commands: 
    ```
    cd /opt/MUMC && pip3 install -r requirements.txt
    ```
## Windows
  * ### Check Python Version:
  * ### Install Alternate Python Version:
  * ### Check Python3-pip Version:
  * ### Install git
  * ### Install MUMC
  * ### Installing MUMC Requirements
## Docker
  * ### tbd