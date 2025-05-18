## Linux
1. If MUMC has not been installed; first go to [Linux Install](https://github.com/terrelsa13/MUMC/wiki/Install#linux) and follow the steps.
2. Open a terminal window using the following keyboard shortcut: ```ctrl+alt+t```
3. To run MUMC type the following command in the terminal window:
   ```
   python3 /opt/MUMC/mumc.py
   ```
4. First time MUMC is run, it will walk through creating the [mumc_config.yaml](https://github.com/terrelsa13/MUMC/wiki/Files-&-Directories#mumc_configyaml) file.

###
[Run MUMC automatically](https://github.com/terrelsa13/MUMC/wiki/Scheduled-Run#linux)

## Windows
1. If MUMC has not been installed; first go to [Windows Install](https://github.com/terrelsa13/MUMC/wiki/Install#windows) and follow the steps.
2. Open a terminal window by selecting the **START** button, typing in ``cmd``, and pressing ```enter```.
3. To run MUMC type the following command in the terminal window:
   ```
   C:\Users\Zoomies\AppData\Local\Programs\Python\Python3x C:\Users\Zoomies\MUMC\mumc.py
   ```
   * Replace 'Zoomies' with your username
   * Replace 'Python3x' with the Python3 version installed (i.e. Python3.10 - Python3.12)
4. First time MUMC is run, it will walk through creating the [mumc_config.yaml](https://github.com/terrelsa13/MUMC/wiki/Files-&-Directories#mumc_configyaml) file.

###
[Run MUMC automatically](https://github.com/terrelsa13/MUMC/wiki/Scheduled-Run#windows)

## Docker

1. If MUMC has not been installed; first go to [Docker Install](https://github.com/terrelsa13/MUMC/wiki/Install#docker) and follow the steps.

2. Next we will learn how to run MUMC using the `U` or `CONFIG_UPDATER` [Environmental Variable](https://github.com/terrelsa13/MUMC/wiki/Command-line-Arguments).

   ### Docker CLI:
   * Copy/Paste the docker command below into the terminal.
     * Change these [environmental variables](https://github.com/terrelsa13/MUMC/wiki/Command-line-Arguments) as needed:
        * `LIST_BEHAVIOR='blacklist'` or `'whitelist'`
        * `MATCHING_BEHAVIOR='byId` or `'byPath'` or `'byNetworkPath'`
        * `MONITOR_DISABLED_USERS=true` or `false`
        * `USER_LIBRARY_SELECTION=0` or `1` or `2` or `3`

      ```bash
      docker run --rm -it --name mumc \
      -v '/opt/MUMC/config/mumc_config.yaml:/usr/src/app/config/mumc_config.yaml' \
      -v '/opt/MUMC/logs/mumc_DEBUG.log:/usr/src/app/logs/mumc_DEBUG.log' \
      -e TZ='America/New_York' \
      -e CONFIG_UPDATER=true \
      -e LIST_BEHAVIOR='blacklist' \
      -e MATCHING_BEHAVIOR='byId' \
      -e MONITOR_DISABLED_USERS=true \
      -e USER_LIBRARY_SELECTION=0 \
      ghcr.io/terrelsa13/mumc:latest
      ```

   * Press ENTER.
   * Follow the instructions shown in the console.
   * When finished:
      * Change to `CONFIG_UPDATER=False`

   ### Portainer:
   * Home > Dashboard > Stacks
   * Select "mumc".
   * Select the "Editor" tab.
   * In the editor textbox copy/paste the docker compose commands below.
      * Change these [environmental variables](https://github.com/terrelsa13/MUMC/wiki/Command-line-Arguments) as needed:
         * `LIST_BEHAVIOR: 'blacklist'` or `'whitelist'`
         * `MATCHING_BEHAVIOR: 'byId` or `'byPath'` or `'byNetworkPath'`
         * `MONITOR_DISABLED_USERS: true` or `false`
         * `USER_LIBRARY_SELECTION: 0` or `1` or `2` or `3`

      ```yaml
      services:
         mumc:
            container_name: 'mumc'
            image: ghcr.io/terrelsa13/mumc:latest
            environment:
               TZ: 'America/New_York' # change to your timezone; required
               CONFIG_UPDATER: true # or false
               LIST_BEHAVIOR: 'blacklist' #or 'whitelist'
               MATCHING_BEHAVIOR: 'byId' #or 'byPath' or 'byNetworkPath'
               MONITOR_DISABLED_USERS: true #or false
               USER_LIBRARY_SELECTION: 0 # or 1 or 2 or 3 (0, 1, and 2 require 'stdin_open: true' and 'tty: true')
            volumes:
               - '/opt/MUMC/config/mumc_config.yaml:/usr/src/app/config/mumc_config.yaml' #specify the config file location on the host
               - '/opt/MUMC/logs/mumc_DEBUG.log:/usr/src/app/logs/mumc_DEBUG.log' #specify the debug log location on the host
            stdin_open: true # docker run -i
            tty: true # docker run -t
      ```

   * Select the "Deploy the stack" button.
   * Wait for MUMC to show `running` in the "Containers" section.
   * If `USER_LIBRARY_SELECTION:` was changed to **0**, **1**, or **2**:
      * In the "Containers" section look for the "Quick Actions" column
         * Hover over the icons in the "Quick Actions" column
            * The last icon should be a _paper clip_ called "Attach Console"
         * Select the "Attach Console" _paper clip_
      * On the "Container Console" page:
         * Select the black console area
         * MUMC is waiting on user input; however the text may not be displayed
            * To prevent ending the configuration updater press `.` then press `Enter`
      * Follow the instructions shown in the console.
      * When finished:
         * Change to `CONFIG_UPDATER=False`

3. On the host machine; use your favorite text editor to finsih setting up the configuration file.
    * Remember the configuration file is located here on the host machine: ```/opt/MUMC/config/mumc_config.yaml``` (unless you chose a different path and/or file name).
    * Check out the wiki for information about all of the possible ways to setup the configuration file:
       * [Full Configuration Example](https://github.com/terrelsa13/MUMC/wiki/Configuration_File_Examples-Full_Configuration_File_Example) - See all configuration variables placed in the yaml.
       * [Configuration Tree](https://github.com/terrelsa13/MUMC/wiki/Configuration_Tree) - Get information about what each configuration variable does.

4. Now we are ready to fully run the script for the first time.

   ### Docker CLI:
   * Copy/Paste the docker command below into the terminal.

      ```bash
      docker run -it --name mumc \
      -v '/opt/MUMC/config/mumc_config.yaml:/usr/src/app/config/mumc_config.yaml' \
      -v '/opt/MUMC/logs/mumc_DEBUG.log:/usr/src/app/logs/mumc_DEBUG.log' \
      -e TZ='America/New_York' \
      ghcr.io/terrelsa13/mumc:latest
      ```

   * The container can now be stopped and started using the commands below:

      ```bash
      docker start mumc && docker logs -f mumc
      ```
      ```bash
      docker stop mumc
      ```

   * Press ENTER.
   * MUMC will run once and stop.

##
   * To re-run the `CONFIG_UPDATER` it is easiest to modify the `mumc_config.yaml` by adding `UPDATE_CONFIG: true` as shown [here](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-UPDATE_CONFIG).

##

   ### Portainer:
   * Home > Dashboard > Stacks
   * Select "mumc".
   * Select the "Editor" tab.
   * In the editor textbox copy/paste the docker compose commands below.
     * Change these [environmental variables](https://github.com/terrelsa13/MUMC/wiki/Command-line-Arguments) as needed:

      ```yaml
      services:
         mumc:
            container_name: 'mumc'
            image: ghcr.io/terrelsa13/mumc:latest
            environment:
               TZ: 'America/New_York' # change to your timezone; required
               CONFIG_UPDATER: false # or false
            volumes:
               - '/opt/MUMC/config/mumc_config.yaml:/usr/src/app/config/mumc_config.yaml' #specify the config file location on the host
               - '/opt/MUMC/logs/mumc_DEBUG.log:/usr/src/app/logs/mumc_DEBUG.log' #specify the debug log location on the host
      ```

   * Select the "Deploy the stack" button.
      * MUMC will run once and stop.
   * In the "Containers" section look for the "Quick Actions" column.
      * Hover over the icons in the "Quick Actions" column.
         * The first icon should be a _page_ called "Logs".
      * Select the "Logs" _page_ icon.
   * In the "Container Logs" page you should see the console output from MUMC
   * Subsequent MUMC starts and stops can use the "Start" and "Stop" buttons in the "Container" section for "mumc"
      * MUMC will run once and stop.


###
[Run MUMC automatically](https://github.com/terrelsa13/MUMC/wiki/Scheduled-Run#docker)