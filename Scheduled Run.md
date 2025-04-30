## Linux
1. If the configuraiton file has not been created; go to [Linux First Run](https://github.com/terrelsa13/MUMC/wiki/First-Run#Linux) and follow the steps.
2. Open a terminal window using the following keyboard shortcut: ```ctrl+alt+t```
3. In the terminal window type the following command:
   ```
   crontab -e
   ```
4. In the crontab file, type one of the following commands:

   #### Example #1
   To run ```/opt/MUMC/mumc.py``` everyday at 03:21hrs (aka 3:21am)
   ```
   21 3 * * * python3 /opt/MUMC/mumc.py
   ```
   #### Example #2
   To run ```/opt/MUMC/mumc.py``` every Monday at 01:23hrs (aka 1:23am) and save the output to log file ```/var/log/mumc.log```
   ```
   23 1 * * 1 python3 /opt/mumc/mumc.py > /var/log/mumc.log 2>&1
   ```

The following links are a good starting point to learn the crontab syntax:
* [https://crontab.guru/#23_1_\*_\*_1](https://crontab.guru/#23_1_*_*_1)
* https://crontab-generator.com/

###
[Learn MUMC terminology](https://github.com/terrelsa13/MUMC/wiki/Terminology)

## Windows
* If the configuraiton file has not been created; go to [Windows First Run](https://github.com/terrelsa13/MUMC/wiki/First-Run#Windows) and follow the steps.
* There are many pages online, [like this one](https://www.askpython.com/python/examples/execute-python-windows-task-scheduler), showing how to use the Windows Task Scheduler to run a Python script.

###
[Learn MUMC terminology](https://github.com/terrelsa13/MUMC/wiki/Terminology)

## Docker

#### Seperate Container With Crontab

- TBD

##

#### Crontab Inside Of MUMC Container

- TBD

##

#### Crontab On Host Machine

##### Yes I know, hardcore Docker users won't like using the host machine's crontab.

1. If the configuraiton file has not been created; go to [Docker First Run](https://github.com/terrelsa13/MUMC/wiki/First-Run#Docker) and follow the steps.
2. Open a terminal window on the host machine using the following keyboard shortcut: ```ctrl+alt+t```
3. In the terminal window type the following commands:
   ```bash
   crontab -e
   ```
4. In the crontab file, copy/paste the examples; or make your own custom command:

### Docker CLI (Recommended Option For Portainer):

   ##### Example
   To run the mumc container everyday at 03:21hrs (aka 3:21am)
   ```bash
   21 3 * * * docker start mumc
   ```

### Portainer (GUI Option):

- Portainer's **Edge Compute** needs to be enabled:
   - https://docs.portainer.io/admin/settings/edge
- Portainer's **Edge Jobs** needs to be scheduled:
   - https://docs.portainer.io/user/edge/jobs
   - From the edge jobs webpage:
      ```
      Edge jobs run by modifying the crontab on the underlying host, not in a container.
      This means that Edge jobs can make changes to the host directly, which is very 
      powerful but also very dangerous, so use with caution.
      ```
      - This is exactly what is done above in [Docker CLI (Recommended Option For Portainer)](https://github.com/terrelsa13/MUMC/wiki/Scheduled-Run#docker-cli-recommended-option-for-portainer)

##

- ~~Portainer's **Host Management Features** needs to be enabled.~~
- ~~Before that can happen the following steps need to be completed:~~
   - ~~Stop/Remove/Start portainer and add the following volume to the run command: `-v /:/host`~~
      ```
      docker stop portainer
      ```
      ```
      docker rm portainer
      ```
      ```bash
      docker run -d -p 9000:9000 -p 8000:8000 -p 9443:9443 --name portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data -v /:/host portainer/portainer-ce:latest
      ```
   - ~~Install the **Edge Agent Standard** environment to Portainer~~
      - ~~Start here: https://docs.portainer.io/start/agent~~
         - ~~Select your existing Portainer/Docker environment type (most likley "Docker Standalone")~~
         - ~~On the next page select "Edge Agent Standard"~~
         - ~~Follow the instructions~~
         - ~~When finish you should be able to enabled Portainer's **Host Management Features**~~
      - ~~Once Portainer's **Host Management Features** are enabled~~
         - ~~You should be able to schedule tasks~~
   


###
[Learn MUMC terminology](https://github.com/terrelsa13/MUMC/wiki/Terminology)