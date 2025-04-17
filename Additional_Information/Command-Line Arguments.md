## Command Line Arguments and Docker Environmental Variables

|Command Line Arguments|Environmental Variables|Data Type|Description|Example Values|Configuration Tree|
|-----------------------|-----------------------|-----------------------|-----------------------|-----------------------|-----------------------|
|`-brand`, `-server_brand` | `BRAND`, `SERVER_BRAND` | `string` | Specify server brand | `'emby'`, `'jellyfin'` | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-server-brand)|
|`-url`, `-server_url ` | `URL`, `SERVER_URL ` | `string` | Specify server IP address or FQDN | `'http://192.168.1.234'`, `'https://server0.example.com'` | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-server-url)|
|`-port`, `-server_port ` | `PORT`, `SERVER_PORT ` | `integer` | Specify server port | `8096` | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-server-url)|
|`-base`, `-server_base_url ` | `BASE`, `SERVER_BASE_URL ` | `string` | Specify server base name | `'/jellyfin'` | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-server-url)|
|`-username`,`-admin_username ` | `USERNAME`, `ADMIN_USERNAME ` | `string` | Specify admin user's username | `'username0'` | - |
|`-password`,`-admin_password ` | `PASSWORD`, `ADMIN_PASSWORD ` | `string` | Specify admin user's password | `'p@s5w0Rd!'` | - |
|`-authkey`,`-server_auth_key ` | `AUTHKEY`, `SERVER_AUTH_KEY ` | `string` | Specify a server authentication key (i.e. API key); if specified `-admin_username` and `-admin_password` are ignored | `'abcdef0123456789abcdef0123456789'` | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-server-auth_key)|
|`-adminid`, `-server_admin_id ` | `ADMINID`, `SERVER_ADMIN_ID ` | `string` | Specify the admin user's identification number | `'abcdef01234567899876543210fedcba'` | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-server-admin_id)|
|`-lstbeh`, `-list_behavior ` | `LSTBEH`, `LIST_BEHAVIOR ` | `string` | Specify blacklist or whitelist behavior when choosing libraries | `'blacklist'`, `'whitelist'` | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-behavior-list)|
|`-matbeh`, `-matching_behavior ` | `MATBEH`, `MATCHING_BEHAVIOR ` | `string` | Specify how media items will be matched to libraries | `'byId'`, `'byPath'`, `'byNetworkPath'` | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-behavior-matching)|
|`-blacktags`, `-global_blacktags ` | `BLACKTAGS`, `GLOBAL_BLACKTAGS ` | `string` (commas separate multiple tags) | Specify global blacktags | `'tag0,tag1,tag2,etc...'`,`'tag 0', 'ta g1', 't ag2', 'etc...'` | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-blacktags-global)|
|`-whitetags`, `-global_whitetags ` | `WHITETAGS`, `GLOBAL_WHITETAGS ` | `string` (commas separate multiple tags) | Specify global whitetags | `'tag0,tag1,tag2,etc...'`, `'tag0 ', 'tag 1', ' tag2', 'etc...'` | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-whitetags-global)|
|`-disusrs`, `-monitor_disabled_users ` | `DISUSRS`, `MONITOR_DISABLED_USERS ` | `boolean` | Specify whether disable users are monitored | `True`, `False` | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-behavior-monitor_disabled)|
|`-libsel ` ,`-user_library_selection ` | `LIBSEL`, `USER_LIBRARY_SELECTION ` | `integer` | Specify which library selection method is used | `0`, `1`, `2`, `3` | [link](https://github.com/terrelsa13/MUMC/wiki/User-And-Library-Builder)|
|`-rdurl`, `-radarr_url ` | `RDURL`, `RADARR_URL ` | `string` | Specify IP address or FQDN for Radarr | `'http://192.168.1.234:7878'`, `'https://server1.example.com'` | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-media_managers-radarr-url)|
|`-rdprt`, `-radarr_port ` | `RDPRT`, `RADARR_PORT ` | `integer` | Specify port for Radarr | `7878` | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-media_managers-radarr-url)|
|`-rdburl`, `-radarr_base_url ` | `RDBURL`, `RADARR_BASE_URL ` | `string` | Specify base name for Radarr | `'/radarr'` | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-media_managers-radarr-url)|
|`-rdapi`, `-radarr_api_key ` | `RDAPI`, `RADARR_API_KEY ` | `string` | Specify API key for Radarr | `'0123456789fedcbaabcdef9876543210'` | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-media_managers-radarr-api_key)|
|`-snurl`, `-sonarr_url ` | `SNURL`, `SONARR_URL ` | `string` | Specify IP address or FQDN for Radarr | `'http://192.168.1.234'`, `'https://server2.example.com'` | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-media_managers-sonarr-url)|
|`-snprt`, `-sonarr_port ` | `SNPRT`, `SONARR_PORT ` | `integer` | Specify port for Radarr | `8989` | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-media_managers-sonarr-url)|
|`-snburl`, `-sonarr_base_url ` | `SNBURL`, `SONARR_BASE_URL ` | `string` | Specify base name for Radarr | `'/sonarr'` | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-media_managers-sonarr-url)|
|`-snapi`, `-sonarr_api_key ` | `SNAPI`, `SONARR_API_KEY ` | `string` | Specify API key for Radarr | `'9876543210abcdeffedbca0123456789'` | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-media_managers-sonarr-api_key)|
|`-a`, `-attrs`, `-attributes` | `A`, `ATTRS`, `ATTRIBUTES` | - | Show console attribute test output; will override all other options, except `-h` | - | -|
|`-c`, `-config ` | `C`, `CONFIG ` | `string` | Specify alternate *.yaml configuration file | `'/path/to/your/mumc_config.yaml'`, `'c:\path\to\your\mumc_config.yaml'` | -|
|`-d`, `-container` | `D`, `CONTAINER` | - | MUMC is running in a docker container | - | -|
|`-u`, `-config_updater` | `U`, `CONFIG_UPDATER` | - | Modify configuration by editing users and their libraries; will override all other options, except `-h` and `-a` | - | [link](https://github.com/terrelsa13/MUMC/wiki/User-And-Library-Builder)|
|- | `TZ` | `string` | Specify a timezone | - | [link](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)|
|`-h`, `-help`, `-?` | - | - | Show this help menu; will override all other options | - | -|

## Command Line Argument Priority vs Environmental Variable Priority
* `command line arguments` will overwrite `environmental variables`


## Command Line Usage
```bash
/path/to/python3.x /path/to/mumc.py -option [arg] -option [arg] -etc [etc]...
```
## Docker Environmental Variable Usage
```bash
docker run -d --name mumc --restart=on-failure:1 -v /opt/MUMC/config:/usr/src/app/config -e ENV=[arg] -e ENV=[arg] -e ETC=[etc]..
```
## Docker Compose Environmental Variable Usage
```yaml
      version: "3.9"
      services:
         mumc:
            image: ghcr.io/terrelsa13/mumc:latest
            container_name: mumc
            restart: on-failure:1
            environment:
                ENV: [arg]
                ENV: [arg]
                ETC: [etc]
                ...
```

###
[Additional Information](https://github.com/terrelsa13/MUMC/wiki/Additional_Information) - MUMC extras.
