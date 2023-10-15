## mumc.py
```/opt/MUMC/mumc.py``` is the ```main()`` file. This is the file used to run the script.
## mumc_config.yaml
```/opt/MUMC/mumc_config.yaml``` is the _configuration file_. This file does not exist until after the first time the script is run. During the first run there will be prompts looking for input that needs to be entered, which allows the script to build the configuration file. Once this file is created you will edit the [basic_settings](https://github.com/terrelsa13/MUMC/wiki/Configuration#basic_settings) and [advanced_settings](https://github.com/terrelsa13/MUMC/wiki/Configuration#basic_settings) sections to tell MUMC how to delete the media items you want it to delete and keep the media items you want to keep.
## ~~mumc_config.py~~ (Legacy)
```/opt/MUMC/mumc_config.py``` When running MUMC v5 for the first time, the script will look for the legacy ```mumc_config.py``` (or the config specified with the -c option) and attempt to convert it to the new [mumc_config.yaml](https://github.com/terrelsa13/MUMC/wiki/Files-&-Directories#mumc_configyaml) format. The automatic conversion will only work for ```mumc_config.py``` configurations made with recent releases of MUMC v4.
## mumc_modules/
```/opt/MUMC/mumc_modules/``` is a directory with all of the Python modules needed for [mumc.py](https://github.com/terrelsa13/MUMC/wiki/Files-&-Directories#mumcpy) to execute.
## mumc_DEBUG.log
```/opt/MUMC/mumc_DEBUG.log``` only exists when [DEBUG](https://github.com/terrelsa13/MUMC/wiki/Configuration#DEBUG) is enabled. Each time the script is run in [DEBUG](https://github.com/terrelsa13/MUMC/wiki/Configuration#DEBUG) the previous version of ```/opt/MUMC/mumc_DEBUG.log``` is deleted and a new one is made in its place.
## requirements.txt
```/opt/MUMC/requirements.txt``` is a file used to make installing Python dependencies easier for the end user.
## docker/
```/opt/MUMC/docker/``` is a directory with the ```Dockerfile``` and Docker ```requirements.txt```.