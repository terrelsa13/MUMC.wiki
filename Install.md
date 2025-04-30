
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
1. Change to the `/usr/src/` directory:
   ```bash
   cd /usr/src/
   ```
2. Download Python3.10:
   ```bash
   sudo wget https://www.python.org/ftp/python/3.10.0/Python-3.10.0.tgz
   ```
3. Extract the downloaded package:
   ```bash
   sudo tar xzf Python-3.10.0.tgz
   ```
4. Change to the newly extracted `Python3.10` package directory:
   ```bash
   cd /usr/src/Python3.10
   ```
5. Compile `Python3.10` from the source files:
   ```bash
   sudo ./configure --enable-optimizations --with-lto
   ```
6. Install `Python3.10` as an alternate Python version; without overwritting the default Python version:
   ```bash
   sudo make -j altinstall
   ```
   * Unless you know what you are doing, do **NOT** overwrite the default Python version installed on your OS; install additional Python versions using `altinstall`

### Check Python3-pip Version:
1. In a terminal window type the following command:
   ```bash
   pip3 -V
   ```
2. The output should look something like this: ```pip #.#.# etc... (Python3.10)```; make sure the python version at the end is >= ```Python3.10```
3. If pip3 is installed jump to the [Install Git](https://github.com/terrelsa13/MUMC/wiki/Install#install-git) section

### Install Python3-pip
1. There are numerous pages online, [like this one](https://linuxconfig.org/install-pip-on-linux) and [this one](https://pip.pypa.io/en/stable/installation/), showing how to install pip

### Upgrade pip

```bash
/usr/local/bin/python3.10 -m pip install --upgrade pip
```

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
   cd /opt/MUMC && apt install python3-dateutil python3-six python3-emoji python3-PyYAML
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

1. Install either Docker Engine or Docker Desktop on your host machine.
   1. [Install Docker Engine](https://docs.docker.com/engine/install/) on your host machine. Or...
   2. [Docker Desktop](https://docs.docker.com/desktop/) on your host machine.
   2. **Optional:** [Install Portainer](https://docs.portainer.io/start/install-ce/server/docker/linux) on your host machine.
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
5. Give the current user permissions to the `/opt/MUMC` directory and everything inside of it, using the following command:
      ```bash
      sudo chown -R $(id -un):$(id -gn) /opt/MUMC
      ```
6. Create an empty config file using the following command:
      ```
      touch /opt/MUMC/config/mumc_config.yaml
      ```
7. Create an empty DEBUG file using the following command:
      ```
      touch /opt/MUMC/logs/mumc_DEBUG.log
      ```
9. Add current user to docker group using the following command:
      ```bash
      sudo usermod -aG docker $USER
      ```
10. Restart Docker to allow the current user to execute Docker commands:
      ```bash
      sudo systemctl restart docker
      ```
      OR... reboot the host machine if necessary.

### Image tags:

   * `ghcr.io/terrelsa13/mumc:latest` - The latest stable release. 
   * `ghcr.io/terrelsa13/mumc:MUMC-Latest` - The latest stable release. 
   * `ghcr.io/terrelsa13/mumc:v#.#.#` - A specific stable release. 
   * `ghcr.io/terrelsa13/mumc:MUMC_beta` - The latest beta release.
   * `ghcr.io/terrelsa13/mumc:v#.#.#-beta` - A specific beta release.
      
   ##### Docker install instructions do not apply to `v5.7.3` and earlier.
   ##### (INFORMATION ONLY: The earliest stable tagged release version is: `v5.3.3`)
   ##### (INFORMATION ONLY: The earliest beta tagged release version is: `v5.3.16`)

### Docker CLI: (_Recommended_ - Faster and Eaiser To Setup)

   * Open a terminal window.
   * Copy/Paste the docker command below.
   * Modify the environmental variables as needed
      * TZ is the only required environmental variable

   ```bash
   docker run --rm -it --name mumc \
   -v '/opt/MUMC/config/mumc_config.yaml:/usr/src/app/config/mumc_config.yaml' \
   -v '/opt/MUMC/logs/mumc_DEBUG.log:/usr/src/app/logs/mumc_DEBUG.log' \
   -e TZ='America/New_York' \
   -e BRAND='emby' \
   -e URL='http://localhost.com:8096' \
   -e ADMIN_USERNAME='admin_username' \
   -e ADMIN_PASSWORD='admin_pa$$word123' \
   -e LIST_BEHAVIOR='blacklist' \
   -e MATCHING_BEHAVIOR='byId' \
   -e BLACKTAGS='' \
   -e WHITETAGS='' \
   -e MONITOR_DISABLED_USERS=true \
   -e USER_LIBRARY_SELECTION=3 \
   -e RADARR_URL='http://localhost:7878' \
   -e RADARR_API_KEY='abcdef01234567899876543210fedcba' \
   -e SONARR_URL='http://localhost:8989' \
   -e SONARR_API_KEY='9786543210fedcbaabcdef0123456789' \
   ghcr.io/terrelsa13/mumc:latest
   ```

   * `-e` - [Environmental Variables](https://github.com/terrelsa13/MUMC/wiki/Command-line-Arguments)

### Portainer: (Scheduled Runs Same As Docker CLI)

   * Open your portainer instance and navigate to:
   * Home > Dashboard > Stacks
   * Select the "Add stack" button
   * In the "name" textbox enter: `mumc`
   * In the editor textbox copy/paste the docker compose commands below.
   * Modify the environmental variables as needed
      * TZ is the only required environmental variable

   ```yaml
   version: '3.9'
   services:
      mumc:
         container_name: 'mumc'
         image: ghcr.io/terrelsa13/mumc:latest
         environment:
            TZ: 'America/New_York' # change to your timezone; required
            BRAND: 'emby' #or 'jellyfin'
            URL: 'http://localhost:8096' #or 'https://example.domain.com' or htttp://192.168.1.234:8096/emby
            USERNAME: 'admin_username' #may be set to '' after MUMC creates the configuration file
            PASSWORD: 'admin_pa$$word123' #may be set to '' after MUMC creates the configuration file
            LIST_BEHAVIOR: 'blacklist' #or 'whitelist'
            MATCHING_BEHAVIOR: 'byId' #or 'byPath' or 'byNetworkPath'
            BLACKTAGS: '' #'blacktag1,blacktag 2,blacktag_3,blacktag-4'
            WHITETAGS: '' #'whitetag1,whitetag 2,whitetag_3,whitetag-4'
            MONITOR_DISABLED_USERS: true #or false
            USER_LIBRARY_SELECTION: 3 # or 2 or 1 or 0 (2, 1, and 0 require 'stdin_open: true' and 'tty: true')
            RADARR_URL: 'http://localhost:7878' #or 'https://example.domain.com' or https://192.168.1.234:7878/radarr
            RADARR_API_KEY: 'abcdef01234567899876543210fedcba' #may be set to '' after MUMC creates the configuration file
            SONARR_URL: 'http://localhost:8989' #or 'https://example.domain.com' or https://192.168.1.234:8989/sonarr
            SONARR_API_KEY: '9786543210fedcbaabcdef0123456789' #may be set to '' after MUMC creates the configuration file
         volumes:
            - '/opt/MUMC/config/mumc_config.yaml:/usr/src/app/config/mumc_config.yaml' #specify the config file location on the host
            - '/opt/MUMC/logs/mumc_DEBUG.log:/usr/src/app/logs/mumc_DEBUG.log' #specify the debug log location on the host
         stdin_open: true # docker run -i
         tty: true # docker run -t
   ```

   * `environment:` - [Environmental Variables](https://github.com/terrelsa13/MUMC/wiki/Command-line-Arguments)

11. Start the container.

      ### Docker CLI:
      * Press ENTER.
      * Wait for the images to finish downloading.
      * If `USER_LIBRARY_SELECTION:` was changed to **0**, **1**, or **2**:
         * Follow the instructions shown in the console.

      ### Portainer:
      * Select the "Deploy the stack" button.
      * Wait for MUMC to show `running` in the "Containers" section.
      * If `USER_LIBRARY_SELECTION:` was changed to **0**, **1**, or **2**:
         * In the "Containers" section look for the "Quick Actions" column.
            * Hover over the icons in the "Quick Actions" column.
               * The last icon should be a _paper clip_ called "Attach Console".
            * Select the "Attach Console" _paper clip_ icon.
         * On the "Container Console" page:
            * Select the black console area
            * Press `Enter`
         * Follow the instructions shown in the console.
         * Go to the next step when you see the message below:
         ```
         ----------------------------------------------------------------------------------------
         * Config file is not setup to delete media.
         * Config file is in dry run mode to prevent deleting media.
         ----------------------------------------------------------------------------------------
         To delete media, open /usr/src/app/config/mumc_config.yaml in a text editor:
         ----------------------------------------------------------------------------------------
         * Set advanced_settings > REMOVE_FILES: true
         ----------------------------------------------------------------------------------------
         ```

11. On the host machine; check the `/opt/MUMC/config/mumc_Config.yaml` file has been written to, using the following commands:
      ```bash
      cat /opt/MUMC/config/mumc_config.yaml
      ```

12. Notice all users are blacklisted/whitelisted (depending on the value of `LIST_BEHAVIOR:`) above. In the next section we will run the configuration updater to allow modifying users and which of their libraries are blacklisted/whitelisted in the `mumc_config.yaml`.

[Update mumc_config.yaml and First run](https://github.com/terrelsa13/mumc/wiki/First-Run#docker)
##