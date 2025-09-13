##
# Install MUMC - Docker Compose
* It is assumed your user has `root` or `administrator` permissions.
  * If not, your system administrator will need to perform the install.

### Install Docker:
* Install either Docker Engine or Docker Desktop on your host machine.
   * [Docker Engine](https://docs.docker.com/engine/install/) OR [Docker Desktop](https://docs.docker.com/compose/install/)

### Create Folder Sturcture:
1. On the host machine create a blank config directory using the following command:
   ```bash
   sudo mkdir -p /opt/MUMC/config
   ```
   * Make changes where necessary if you are not using the path `/opt/MUMC/config` on the host machine.

2. On the host machine create a blank logs directory:
   ```bash
   sudo mkdir -p /opt/MUMC/logs
   ```
   * Make changes where necessary if you are not using the path `/opt/MUMC/logs` on the host machine.

3. Give the current user permissions to the `/opt/MUMC` directory and everything inside of it:
   ```bash
   sudo chown -R $(id -un):$(id -gn) /opt/MUMC
   ```

4. Create an empty config file:
   ```
   touch /opt/MUMC/config/mumc_config.yaml
   ```

5. Create an empty DEBUG file:
   ```
   touch /opt/MUMC/logs/mumc_DEBUG.log
   ```

### Give Current User Docker Permissions:
1. Add current user to docker group:
   ```bash
   sudo usermod -aG docker $USER
   ```
2. Restart Docker to allow the current user to execute Docker commands:
   ```bash
   sudo systemctl restart docker
   ```
   OR... reboot the host machine if necessary.

##

### Image tags:

   * `ghcr.io/terrelsa13/mumc:latest` - The latest stable release. 
   * `ghcr.io/terrelsa13/mumc:MUMC-Latest` - The latest stable release. 
   * `ghcr.io/terrelsa13/mumc:v#.#.#` - A specific stable release. 
   * `ghcr.io/terrelsa13/mumc:MUMC_beta` - The latest beta release.
   * `ghcr.io/terrelsa13/mumc:v#.#.#-beta` - A specific beta release.

##

### Setup docker-compose.yaml:
1. Change to the `/opt/MUMC` directory:
   ```bash
   cd /opt/MUMC
   ```

2. Create the docker-compose file using the following command (or your favorite text editor):
    ```bash
    nano docker-compose.yaml
    ```

3. Copy/Paste the following into the `docker-compose.yaml`:
    * Please read the full description of each [environmental variable](https://github.com/terrelsa13/MUMC/wiki/Command-line-Arguments).
        * Each variable in the table is linked to its relavent wiki page.
    * An `.env` file can be use if your Docker version supports it.
    * It is recommended to use all of the optional environmental variables below.
        * Any omitted optional environmental variable will require manual input during the configuration building process.
        * i.e. Must have `stdin_open: true`
        * i.e. Must have `tty: true`
    * If you do NOT want every user automatically selected as a [monitored_user](https://github.com/terrelsa13/MUMC/wiki/Terminology#monitored_user), you will need to change the value of the `USER_LIBRARY_SELECTION` environmental variable.
        * The [Configuration Builder Editor](https://github.com/terrelsa13/MUMC/wiki/Configuration-Builder-Editor) wiki describes how the configuration builder will behave depending on the selected value.
        * Values `0`, `1`, and `2` will require manual input during the configuration building process.
            * i.e. Must have `stdin_open: true`
            * i.e. Must have `tty: true`

    ```yaml
    services:
       mumc:
          container_name: 'mumc'
          image: ghcr.io/terrelsa13/mumc:latest
          environment:
             TZ: 'America/New_York' # change to your timezone; required
             BRAND: 'emby' #or 'jellyfin'; optional
             URL: 'http://localhost:8096' #or 'https://example.domain.com' or 'http://192.168.1.234:8096/emby'; optional
             ADMIN_USERNAME: 'admin_username' #The setting "Allow this user to manage the server" must be selected for this user in Emby/Jellyfin; optional
             ADMIN_PASSWORD: 'admin_pa$$word123' #The setting "Allow this user to manage the server" must be selected for this user in Emby/Jellyfin; optional
             LIST_BEHAVIOR: 'blacklist' #or 'whitelist'; optional
             MATCHING_BEHAVIOR: 'byId' #or 'byPath' or 'byNetworkPath'; optional
             BLACKTAGS: '' #multiple tags, single string, comma separated e.g. 'blacktag1,blacktag 2,blacktag_3,blacktag-4'; optional
             WHITETAGS: '' #multiple tags, single string, comma separated e.g. 'whitetag1,whitetag 2,whitetag_3,whitetag-4'; optional
             MONITOR_DISABLED_USERS: true #or false; optional
             USER_LIBRARY_SELECTION: 3 # or 2 or 1 or 0 (2, 1, and 0 require 'stdin_open: true' and 'tty: true'); optional
             RADARR_URL: 'http://localhost:7878' #multiple urls, single string, comma separated e.g. 'https://example.domain.com,https://192.168.1.234:7878/radarr'; optional
             RADARR_API_KEY: 'abcdef01234567899876543210fedcba' #multiple API keys, single string, comma separated e.g. 'bcadef01234567899876543210fedcba,cabdef01234567899876543210fedcba'; optional
             SONARR_URL: 'http://localhost:8989' #multiple urls, single string, comma separated e.g. 'https://example.domain.com,https://192.168.1.234:8989/sonarr'; optional
             SONARR_API_KEY: '9786543210fedcbaabcdef0123456789' #multiple API keys, single string, comma separated e.g. '7896543210fedcbaabcdef0123456789,8976543210fedcbaabcdef0123456789'; optional
          volumes:
            - '/opt/MUMC/config/mumc_config.yaml:/usr/src/app/config/mumc_config.yaml' #specify the config file location on the host
            - '/opt/MUMC/logs/mumc_DEBUG.log:/usr/src/app/logs/mumc_DEBUG.log' #specify the debug log location on the host
          stdin_open: true # docker run -i
          tty: true # docker run -t
    ```

4. Save and exit `nano` (or your favorite text editor) by selecting the following keys:
    * Save: `ctrl+x`
    * Confirm Save: `y`
    * File Name To Write: `Enter`

### Create The Configuration File
1. Download and start MUMC container:
    ```bash
    docker compose up -d
    ```

2. Drop into the command line of the MUMC container:
    ```bash
    docker exec -it mumc bash
    ```

3. While inside of the MUMC container; manually execute MUMC:
    ```bash
    python mumc.py
    ````
4. Continue setting up the `mumc_config.yaml` by follow the screen prompts and/or questions.

5. Setting up the `mumc_config.yaml` is complete when you see the following:
    ```
    ----------------------------------------------------------------------------------------
    ----------------------------------------------------------------------------------------
    ----------------------------------------------------------------------------------------
    * ATTENTION!!!                                                                         *
    *                                                                                      *
    * No media types are being monitored.                                                  *
    * Open /usr/src/app/config/mumc_config.yaml in a text editor.
    * Enable at least one media type's Filter Statement by setting condition_days >= 0.    *
    *                                                                                      *
    * basic_settings > filter_statements > movie > played > condition_days: -1             *
    * basic_settings > filter_statements > episode > played > condition_days: -1           *
    * basic_settings > filter_statements > audio > played > condition_days: -1             *
    * basic_settings > filter_statements > audiobook > played > condition_days: -1         *
    *                                                                                      *
    * basic_settings > filter_statements > movie > created > condition_days: -1            *
    * basic_settings > filter_statements > episode > created > condition_days: -1          *
    * basic_settings > filter_statements > audio > created > condition_days: -1            *
    * basic_settings > filter_statements > audiobook > created > condition_days: -1        *
    *                                                                                      *
    * OR                                                                                   *
    *                                                                                      *
    * Define a Filter Tag for at least one media type.                                     *
    *                                                                                      *
    * https://github.com/terrelsa13/MUMC/wiki/Filter-Tags-And-Behavioral-Tags              *
    ----------------------------------------------------------------------------------------
    
    ----------------------------------------------------------------------------------------
    * Config file is not setup to delete media.
    * Config file is in dry run mode to prevent deleting media.
    ----------------------------------------------------------------------------------------
    To delete media, open /usr/src/app/config/mumc_config.yaml in a text editor:
    ----------------------------------------------------------------------------------------
    * Set advanced_settings > REMOVE_FILES: true
    ----------------------------------------------------------------------------------------
    ```

6. Exit command line of MUMC container:
    ```
    exit
    ```

7. This time, we need to bring the MUMC container down using the following command (do NOT skip this step):
    ```bash
    docker compose down
    ```

### Edit The Configuration File
1. Use `nano` (or your favorite text editor) to view and modify the contents of the `mumc_config.yaml`:
    ```bash
    nano config/mumc_config.yaml 
    ```
2. Reference the [Wiki](https://github.com/terrelsa13/MUMC/wiki) for information on possible options in the `mumc_config.yaml`:
    * [Configuration File Examples](https://github.com/terrelsa13/MUMC/wiki/Configuration_File_Examples)
    * [Configuration Tree](https://github.com/terrelsa13/MUMC/wiki/Configuration_Tree)
    * [Additional Information](https://github.com/terrelsa13/MUMC/wiki/Additional_Information)

### Run MUMC For The First Time
* Manually run MUMC:
    ```bash
    docker compose up
    ```
    * The `mumc exited with code 0` at the end, means MUMC finished successfully

### Schedule MUMC To Run Automatically
1. Use the host machines crontab to schedule MUMC to run automatically at a set time and/or intervals:
    ```bash
    crontab -e
    ```

2. At the bottom of the crontab file copy/paste the following:
    ```bash
    21 3 * * * docker compose -f /opt/MUMC/docker-compose.yaml up
    ```
    * This crontab example will run MUMC everyday at 03:21hrs (aka 3:21am)

* The following links are a good starting point to learn the crontab syntax:
   * [https://crontab.guru/#23_1_\*_\*_1](https://crontab.guru/#23_1_*_*_1)
   * [https://crontab-generator.com/](https://crontab-generator.com/)

### Update MUMC

* Updating MUMC:
    ```bash
    docker compose pull
    ```

##
[Learn MUMC terminology](https://github.com/terrelsa13/MUMC/wiki/Terminology)