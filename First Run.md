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

2. Open a terminal window on the host machine using the following keyboard shortcut: ```ctrl+alt+t```

5. Next we will manually run the container using the `U`/`CONFIG_UPDATER` [Environmental Variable](https://github.com/terrelsa13/MUMC/wiki/Command-line-Arguments).
   ```bash
   docker run --rm --name mumc -it \
   -v '/opt/MUMC/config/mumc_config.yaml:/usr/src/app/config/mumc_config.yaml' \
   -v '/opt/MUMC/logs/mumc_DEBUG.log':'/usr/src/app/logs/mumc_DEBUG.log' \
   -e CONFIG_UPDATER=True \
   ghcr.io/terrelsa13/mumc:latest
   ```

6. MUMC will then walk thru updating the users and libraries used in `mumc_config.yaml`. You can make changes if necessary. Else click through the configuration updater if changes are not necessary.

7. Once the configuration updater is completed, MUMC will close the current terminal session.

9. On the host machine; use your favorite text editor to finsih setting up the configuration file.
    1. Remember is it located here on the host machine: ```/opt/MUMC/config/mumc_config.yaml``` (unless you chose a different path and/or file name).

###
[Run MUMC automatically](https://github.com/terrelsa13/MUMC/wiki/Scheduled-Run#docker)