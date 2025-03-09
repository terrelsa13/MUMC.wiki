
##
# Linux
- It is assumed your user has ability to execute commands using ```sudo```.
  - If not, your system administrator will need to perform the install.
### Check Python Version:
1. Python3.10 is the minimum required version
   1. A more recently released version will also work until their are breaking changes in the Python package
2. Open a terminal window using the following keyboard shortcut: ```ctrl+alt+t```
3. Find the installed python3 version by typing the following command in the terminal window:
   ```bash
   python3.10 -V
   ```
   * You may need to try the above command with ```python3.10 -V```, ```python3.11 -V```, etc... depending on the version of Python already installed
4. The output should look something like this: ```python3.10.0```
5. If your Python3 version is >= ```Python 3.10.0``` jump to the [Check Python3-pip Version](https://github.com/terrelsa13/MUMC/wiki/Install#check-python3-pip-version) section
### Install Alternate Python Version:
1. There are numerous pages online, [like this one](https://askaholic.io/installing-python-from-source/), showing how to install python3.10 or later as an ```altinstall```
   * Unless you know what you are doing, do **NOT** overwrite the default Python version installed on your OS; install additional Python versions as alternate installs
### Check Python3-pip Version:
1. In a terminal window type the following command:
   ```bash
   pip3 -V
   ```
2. The output should look something like this: ```pip #.#.# etc... (Python3.10)```; make sure the python version at the end is >= ```Python3.10```
3. If pip3 is installed jump to the [Install Git](https://github.com/terrelsa13/MUMC/wiki/Install#install-git) section
### Install Python3-pip
1. There are numerous pages online, [like this one](https://linuxconfig.org/install-pip-on-linux) and [this one](https://pip.pypa.io/en/stable/installation/), showing how to install pip
### Install git
* You can also select your OS and follow ```git```'s installation [instructions](https://git-scm.com/downloads).
* Or perform the step below
   1. In a terminal window type the following command:
      ```bash
      sudo apt update && sudo apt install git -y
      ```
### Clone MUMC Repo
* The example will install **MUMC** to the ```/opt/MUMC``` directory.
   * **MUMC** may be installed to a different directory if desired.
1. In a terminal window type the following command:
   ```bash
   cd /opt && sudo git clone https://github.com/terrelsa13/MUMC.git
   ```
2. The MUMC directory should now exist as ```/opt/MUMC``` and its contents will currently belong to the ```root``` user
3. Change the MUMC directory's ```user:group``` to the current user's by typing the following command in the terminal:
   ```bash
   sudo chown -R $USER:$(id -gn $USER) /opt/MUMC
   ```
### Installing MUMC Dependencies
1. MUMC requires the following Python3 packages:
   * ```emoji``` - Used to remove emojis from text printed to the ```mumc_debug.log``` [issue#86](https://github.com/terrelsa13/MUMC/issues/86)
   * ```PyYAML``` - Needed for parsing the ```mumc_config.yaml``` file
   * ```python_dateutil``` - Needed for played and created date comparisons
   * ```six``` - Used by ```python_dateutil```
2. These can be installed by using the ```requirements.txt``` in the ```/opt/MUMC``` directory
3. In a terminal window type the following command: 
   ```bash
   cd /opt/MUMC && pip3 install -r requirements.txt
   ```
#### Alternate: Installed MUMC Dependencies Globallly
1. In a terminal window type the following commands: 
   ```bash
   cd /opt/MUMC
   apt install python3-dateutil python3-six python3-emoji python3-PyYAML
   ```


[First Run and mumc_config.yaml creation](https://github.com/terrelsa13/mumc/wiki/First-Run#linux)

##
##
# Windows
### Install Latest Python Version:
1. Python3.10 is the minimum version
   1. A more recently released version will also work until their are breaking changes in the Python package
2. Download the lastest version from the [Python website](https://realpython.com/installing-python/).
3. Run the installer.
   * **Unselect** 'Add python.exe to PATH'.
4. Take note of where this version of Python will be installed.
   * On Windows10 the install path is: ```C:\Users\[your_user_name]\AppData\Local\Programs\Python\Python3.x```
5. Select 'Install Now'
6. Step through any remaining steps until the install is complete.
### Install git
1. Select your OS and follow the [instructions](https://git-scm.com/downloads) for installing ```git``` on Windows.
### Clone MUMC Repo
1. Navigate to ```C:\Users```
2. Hold shift and right click the folder with your username.
3. In the menu select 'Open PowerShell window here'
4. In the PowerShell window type the following command:
   ```shell
   git clone https://github.com/terrelsa13/MUMC.git
   ```
5. Once the clone is completed, navigate to ```C:\Users\[your_user_name]\MUMC```
   * ([your_user_name] is the username you are logged in as.)
### Installing MUMC Dependencies
1. MUMC requires the following Python3 packages:
   * ```emoji``` - Used to remove emojis from text printed to the ```mumc_debug.log``` [issue#86](https://github.com/terrelsa13/MUMC/issues/86)
   * ```PyYAML``` - Needed for parsing the ```mumc_config.yaml``` file
   * ```python_dateutil``` - Needed for played and created date comparisons
   * ```six``` - Used by ```python_dateutil```
2. These can be installed by using the ```requirements.txt``` in the ```C:\Users\[your_user_name]\MUMC``` directory
3. In a PowerShell window type the following command: 
   ```shell
   cd C:\Users\[your_user_name]\MUMC; pip3 install -r requirements.txt
   ```

[First Run and mumc_config.yaml creation](https://github.com/terrelsa13/mumc/wiki/First-Run#windows)

##
##
# Docker
#### Docker Engine + Portainer is the recommended way to run MUMC
1. Install either Docker Engine or Docker Desktop on your host machine.
   1. [Install Docker Engine](https://docs.docker.com/engine/install/) on your host machine.
   2. [Docker Desktop](https://docs.docker.com/desktop/) on your host machine.
2. [Install Portainer](https://docs.portainer.io/start/install-ce/server/docker/linux) on your host machine.
3. On the host machine create a blank config directory using the following command:
   ```bash
   sudo mkdir -p /opt/MUMC/config
   ```
   * Make changes where necessary if you are not using the path `/opt/MUMC/config` on the host machine.
4. On the host machine create a blank logs directory using the following command:
   ```bash
   sudo mkdir -p /opt/MUMC/logs
   ```
   * Make changes where necessary if you are not using the path `/opt/MUMC/logs` on the host machine.
5. Give the current user permissions to the config and logs directories using the following command:
   ```bash
   sudo chown -R $(id -un):$(id -gn) /opt/MUMC
   ```
6. Create an empty config file using the following command:
   ```
   touch /opt/MUMC/config/mumc_config.yaml
   ```
7. Create an empty DEBUG file using the following command:
   ```
   touch /opt/MUMC/config/mumc_DEBUG.log
   ```
8. Create an empty CRON OUTPUT file using the following command:
   ```
   touch /opt/MUMC/config/mumc_CRON_OUTPUT.log
   ```

9. Add current user to docker group using the following command:
   ```bash
   sudo usermod -aG docker $USER
   ```
10. Restart Docker to allow the current user to execute Docker commands:
   ```bash
   sudo systemctl restart docker
   ```
   OR... reboot the host machine.

   **Image tags:**
      * `ghcr.io/terrelsa13/mumc:latest` - The latest stable release. 
      * `ghcr.io/terrelsa13/mumc:MUMC-Latest` - The latest stable release. 
      * `ghcr.io/terrelsa13/mumc:v#.#.#` - A specific stable release. 
      * `ghcr.io/terrelsa13/mumc:MUMC_beta` - The latest beta release.
      * `ghcr.io/terrelsa13/mumc:v#.#.#-beta` - A specific beta release.
      
         ##### Docker install instructions do not apply to `v5.7.3` and earlier.
         ##### (INFORMATION ONLY: The earliest stable tagged release version is: `v5.3.3`)
         ##### (INFORMATION ONLY: The earliest beta tagged release version is: `v5.3.16`)

   **Portainer:**
      * Open your portainer instance and navigate to:
      * Home > Dashboard > Stacks
      * Select the "Add stack" button
      * In the "name" textbox enter: ```mumc```
      * In the "Web editor" textbox copy/paste the docker compose commands below.

      ```yaml
      version: "3.9"
      services:
         mumc:
            image: ghcr.io/terrelsa13/mumc:latest
            container_name: mumc
            restart: on-failure:1
            environment:
               TZ: America/New_York # change to your timezone [required]
               CMDLINE_ARGS: "" # command line options [optional]
            volumes:
               - "/opt/MUMC/config:/usr/src/app/config"
               - "/opt/MUMC/logs:/usr/src/app/logs"
      ```
      * [List of timezone identifiers](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones).
      * [Command line arguments](https://github.com/terrelsa13/MUMC/wiki/Command-line-Options).

   **Docker CLI:**
      * Open a terminal window.
      * Copy/Paste the docker command below (single line).

      ```
      docker run -d --name mumc --restart=on-failure:1 -v /opt/MUMC/config:/usr/src/app/config -e TZ=America/New_York -e=CMDLINE_ARGS "" ghcr.io/terrelsa13/mumc:latest
      ```

      * `TZ` - Change to your timezone [required]
         * [List of timezone identifiers](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones).
      * `CMDLINE_ARGS` - command line options [optional]
         * [Command line arguments](https://github.com/terrelsa13/MUMC/wiki/Command-line-Options).

11. Start the container.

      **Portainer:**
      * Select the "Deploy the stack" button.

      **Docker CLI:**
      * Wait for the images to finish downloading.

[First Run and mumc_config.yaml creation](https://github.com/terrelsa13/mumc/wiki/First-Run#docker)
##