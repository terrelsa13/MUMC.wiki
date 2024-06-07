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

3. You should see one row with name of ```mumc``` (or whatever name you chose) under the "Names" column.

4. Next we need to enter the container using its name.

5. Type the following command into the terminal window:
   ```
   sudo docker exec -it mumc bash
   ```

6. You should now be inside of the MUMC container. And in the ```/usr/src/app``` directory.

7. Next we will force MUMC to create a new ```mumc_config.yaml```.

8. Type the following command into the terminal window:
   ```
   ./mumc.py -c /usr/src/app/config/mumc_config.py
   ```
   1. If MUMC is not forced to create the config here ```/usr/src/app/config/mumc_config.py``` it will be created in ```/usr/src/app/mumc_config.py``` where you may not be able to modify it.

9. First time the script is run, it will walk through creating the [mumc_config.yaml](https://github.com/terrelsa13/MUMC/wiki/Files-&-Directories#mumc_configyaml) file.

10. Once the configuration builder is completed MUMC will close the current terminal session.
    1. In the background MUMC will find `mumc_config.yaml`, run twice, and stop.

12. On the host machine; use your favorite text editor to finsih setting up the configuration file.
    1. Remember is it located here on the host machine: ```/opt/MUMC/config/mumc_config.yaml``` (unless you chose a different path and/or file name).

###
[Run MUMC automatically](https://github.com/terrelsa13/MUMC/wiki/Scheduled-Run#docker)