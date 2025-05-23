## Command Line Arguments and Docker Environmental Variables

|Command Line Arguments|Environmental Variables|Data Type|Description|Example Values|Configuration Tree|
|-----------------------|-----------------------|-----------------------|-----------------------|-----------------------|-----------------------|
|`-brand`, `-server_brand` | `BRAND`, `SERVER_BRAND` | `string` | Specify server brand | `'emby'`, `'jellyfin'` | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-server-brand)|
|`-url`, `-server_url ` | `URL`, `SERVER_URL ` | `string` | Specify server IP address or FQDN | `'http://192.168.1.234:8096'`, `'http://localhost.com:8096/emby'` | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-server-url)|
|`-username`,`-admin_username ` | `USERNAME`, `ADMIN_USERNAME ` | `string` | Specify admin user's username | `'admin_username0'` | - |
|`-password`,`-admin_password ` | `PASSWORD`, `ADMIN_PASSWORD ` | `string` | Specify admin user's password | `'admin_p@s5w0Rd!'` | - |
|`-authkey`,`-server_auth_key ` | `AUTHKEY`, `SERVER_AUTH_KEY ` | `string` | Specify a server authentication key (i.e. API key); if specified `-admin_username` and `-admin_password` are ignored | `'abcdef0123456789abcdef0123456789'` | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-server-auth_key)|
|`-adminid`, `-server_admin_id ` | `ADMINID`, `SERVER_ADMIN_ID ` | `string` | Specify the admin user's identification number | `'abcdef01234567899876543210fedcba'` | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-server-admin_id)|
|`-lstbeh`, `-list_behavior ` | `LSTBEH`, `LIST_BEHAVIOR ` | `string` | Specify blacklist or whitelist behavior when choosing libraries | `'blacklist'`, `'whitelist'` | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-behavior-list)|
|`-matbeh`, `-matching_behavior ` | `MATBEH`, `MATCHING_BEHAVIOR ` | `string` | Specify how media items will be matched to libraries | `'byId'`, `'byPath'`, `'byNetworkPath'` | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-behavior-matching)|
|`-blacktags`, `-global_blacktags ` | `BLACKTAGS`, `GLOBAL_BLACKTAGS ` | `string` (commas separate multiple tags) | Specify global blacktags | `'tag0,tag1,tag2,etc...'` | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-blacktags-global)|
|`-whitetags`, `-global_whitetags ` | `WHITETAGS`, `GLOBAL_WHITETAGS ` | `string` (commas separate multiple tags) | Specify global whitetags | `'tag0,tag1,tag2,etc...'` | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-whitetags-global)|
|`-disusrs`, `-monitor_disabled_users ` | `DISUSRS`, `MONITOR_DISABLED_USERS ` | `boolean` | Specify whether disable users are monitored | `True`, `False` | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-behavior-monitor_disabled)|
|`-libsel ` ,`-user_library_selection ` | `LIBSEL`, `USER_LIBRARY_SELECTION ` | `integer` | Specify which library selection method is used | `0`, `1`, `2`, `3` | [link](https://github.com/terrelsa13/MUMC/wiki/User-And-Library-Builder)|
|`-rdurl`, `-radarr_url ` | `RDURL`, `RADARR_URL ` | `string` (commas separate multiple URLs) | Specify IP address or FQDN for Radarr | `'http://192.168.1.234:7878,http://localhost.com:7878/radarr,etc...'` | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-media_managers-radarr-url)|
|`-rdapi`, `-radarr_api_key ` | `RDAPI`, `RADARR_API_KEY ` | `string` (commas separate multiple API keys) | Specify API key for Radarr | `'0123456789fedcbaabcdef9876543210,1123456789fedcbaabcdef9876543211,etc...'` | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-media_managers-radarr-api_key)|
|`-snurl`, `-sonarr_url ` | `SNURL`, `SONARR_URL ` | `string` (commas separate multiple URLs) | Specify IP address or FQDN for Radarr | `'http://192.168.1.234:8989,http://localhost.com:8989/sonarr,etc...'` | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-media_managers-sonarr-url)|
|`-snapi`, `-sonarr_api_key ` | `SNAPI`, `SONARR_API_KEY ` | `string` (commas separate multiple API keys) | Specify API key for Radarr | `'9876543210abcdeffedbca0123456789,8876543210abcdeffedbca0123456788,etc...'` | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-media_managers-sonarr-api_key)|
|`-a`, `-attrs`, `-attributes` | `A`, `ATTRS`, `ATTRIBUTES` | boolean | Show console attribute test output; will override all other options, except `-h` | `True`, `False` | -|
|`-c`, `-config ` | - | `string` | Specify alternate *.yaml configuration file. Do **NOT** use this in Docker; instead use `-v` to mount a config file from the host into the container. | `'/path/to/your/config.yaml'`, `'c:\path\to\your\config.yaml'` | -|
|`-u`, `-config_updater` | `U`, `CONFIG_UPDATER` | `boolean` | Modify configuration by editing users and their libraries; will override all other options, except `-h` and `-a` | `True`, `False` | [link](https://github.com/terrelsa13/MUMC/wiki/Configuration_File_Examples)|
|- | `TZ` | `string` | Specify a timezone | - | [link](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)|
|`-h`, `-help`, `-?` | - | - | Show the help menu; will override all other options | - | -|

## Command Line Usage
```bash
/path/to/python3.x /path/to/mumc.py -option [arg] -option [arg] -etc [etc]...
```
## Docker Environmental Variable Usage
```bash
docker run --rm -it --name mumc \
-v '/opt/MUMC/config/mumc_config.yaml:/usr/src/app/config/mumc_config.yaml' \
-v '/opt/MUMC/logs/mumc_DEBUG.log:/usr/src/app/logs/mumc_DEBUG.log' \
-e ENV=[arg] \
-e ENV=[arg] \
-e ETC=[etc]... \
ghcr.io/terrelsa13/mumc:latest
```

## Docker Compose Environmental Variable Usage
```yaml
services:
   mumc:
      container_name: 'mumc'
      image: ghcr.io/terrelsa13/mumc:latest
      environment:
         ENV: [arg]
         ENV: [arg]
         ETC: [etc]
         ...
      volumes:
         - '/opt/MUMC/config/mumc_config.yaml:/usr/src/app/config/mumc_config.yaml'
         - '/opt/MUMC/logs/mumc_DEBUG.log:/usr/src/app/logs/mumc_DEBUG.log'
      stdin_open: true
      tty: true
```

## Command Line Argument Priority vs Environmental Variable Priority
* `mumc_config.yaml` will overwrite `command line arguments`
* `command line arguments` will overwrite `environmental variables`

## When To Use Command Line Arguments and Environmental Variables
* Command line arguments and environmental variables are meant to aide the configuration file building process.
* With the exception of `-a`, `-c`, `-u`, and `-h`; command line arguments and environmental variables are not meant to be used during "normal" runtime.

###
[Additional Information](https://github.com/terrelsa13/MUMC/wiki/Additional_Information) - MUMC extras.
