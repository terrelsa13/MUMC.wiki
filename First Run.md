## Linux
1. If MUMC has not been installed; first to to [Linux Install](https://github.com/terrelsa13/MUMC/wiki/Install#linux) and follow the steps for your OS.
2. Open a terminal window using the following keyboard shortcut: ```ctrl+alt+t```
3. To run the script type the following command in the terminal window:
   ```
   python3 /opt/MUMC/mumc.py
   ```
4. First time the script is run, it will walk through creating the [mumc_config.yaml](https://github.com/terrelsa13/MUMC/wiki/Files-&-Directories#mumc_configyaml) file.

###
[Run MUMC automatically](https://github.com/terrelsa13/MUMC/wiki/Scheduled-Run#linux)

## Windows
1. If MUMC has not been installed; first to to [Windows Install](https://github.com/terrelsa13/MUMC/wiki/Install#windows) and follow the steps for your OS.
2. Open a terminal window by selecting the **START** button, typing in ``cmd``, and pressing ```enter```.
3. To run the script type the following command in the terminal window:
   ```
   C:\Users\Zoomies\AppData\Local\Programs\Python\Python3x C:\Users\Zoomies\MUMC\mumc.py
   ```
   * Replace 'Zoomies' with your username
   * Replace 'Python3x' with the Python3 version installed (i.e. Python3.8 - Python3.12)
4. First time the script is run, it will walk through creating the [mumc_config.yaml](https://github.com/terrelsa13/MUMC/wiki/Files-&-Directories#mumc_configyaml) file.

###
[Run MUMC automatically](https://github.com/terrelsa13/MUMC/wiki/Scheduled-Run#windows)

## Docker
1. Open a terminal window on the host machine (aka the machine with Docker and/or Portainer installed on it.)
2. Type the following command into the terminal window:
   ```
   sudo docker ps
   ```
3. You should see at one row with name of ```mumc``` (or whatever name you chose) under the "Names" column.
4. Next we need to enter the container using its name.
5. Type the following command into the terminal window:
   ```
   sudo docker exec -it mumc bash
   ```
6. You should now be inside of the MUMC container. And in the ```/usr/src/app``` directory.
7. Type the following command into the terminal window:
   ```
   ./mumc.py
   ```
8. Follow the steps for creating the [mumc_config.yaml](https://github.com/terrelsa13/MUMC/wiki/Files-&-Directories#mumc_configyaml) file.
9. Once the configuration builder is completed the container will restart and continuously try to run.
   1. The container will now continuously fail/restart/fail/restart/etc... because no media is configured to be deleted in the configuration file.
10. On the host machine; use your favorite text editor to finsih setting up the configuration file.
    1. Remember is it located here: ```/opt/MUMC/mumc_config.yaml``` (unless you chose a different path and/or file name).

#
* **Note:** Because MUMC is continuously running, configuration changes will not immediately take effect.
* You will either need to:
   * Restart the mumc container using: ```sudo docker restart mumc```.
   * Or wait for the current run to finish and the next run to start with the updated configuration changes.

###
[Run MUMC automatically](https://github.com/terrelsa13/MUMC/wiki/Scheduled-Run#docker)