## Command Line Options and Docker Environmental Variables
|Command Line Options|Environmental Variables|Argument|Description|Relavent Configuration Variable|
|--------------------|-----------------------|--------|-----------|-------------------------------|
|`-brand`, `-server_brand` | `BRAND`, `SERVER_BRAND` | `string` | Specify server brand| [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-server-brand)|
|`-url `, `-server_url ` | `URL `, `SERVER_URL ` | `string` | Specify server IP address or FQDN | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-server-url)|
|`-port `, `-server_port ` | `PORT `, `SERVER_PORT ` | `integer` | Specify server port | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-server-url)|
|`-base `, `-server_base_url ` | `BASE `, `SERVER_BASE_URL ` | `string` | Specify server base name | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-server-url)|
|`-username `,`-admin_username ` | `USERNAME `, `ADMIN_USERNAME ` | `string` | Specify admin user's username|-|
|`-password `,`-admin_password ` | `PASSWORD `, `ADMIN_PASSWORD ` | `string` | Specify admin user's password|-|
|`-authkey `,`-server_auth_key ` | `AUTHKEY `, `SERVER_AUTH_KEY ` | `string` | Specify a server authentication key (i.e. API key); if specified `-admin_username` and `-admin_password` are ignored|[link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-server-auth_key)|
|`-adminid `, `-server_admin_id ` | `ADMINID `, `SERVER_ADMIN_ID ` | `string` | Specify the admin user's identification number | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-server-admin_id)|
|`-lstbeh `, `-list_behavior ` | `LSTBEH `, `LIST_BEHAVIOR ` | `string` | Specify blacklist or whitelist behavior when choosing libraries | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-behavior-list)|
|`-matbeh `, `-matching_behavior ` | `MATBEH  `, `MATCHING_BEHAVIOR ` | `string` | Specify how media items will be matched to libraries | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-behavior-matching)|
|`-blacktags `, `-global_blacktags ` | `BLACKTAGS `, `GLOBAL_BLACKTAGS ` | `string` (commas separate multiple tags) | Specify global blacktags | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-blacktags-global)|
|`-whitetags `, `-global_whitetags ` | `WHITETAGS `, `GLOBAL_WHITETAGS ` | `string` (commas separate multiple tags) | Specify global whitetags | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-whitetags-global)|
|`-disusrs `, `-monitor_disabled_users ` | `DISUSRS `, `MONITOR_DISABLED_USERS ` | `boolean` | Specify whether disable users are monitored | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-behavior-monitor_disabled)|
|`-libsel ` ,`-user_library_selection ` | `LIBSEL `, `USER_LIBRARY_SELECTION ` | `integer` | Specify which library selection method is used | [link](https://github.com/terrelsa13/MUMC/wiki/User-And-Library-Builder)|
|`-rdurl `, `-radarr_url ` | `RDURL `, `RADARR_URL ` | `string` | Specify IP address or FQDN for Radarr | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-media_managers-radarr-url)|
|`-rdprt `, `-radarr_port ` | `RDPRT `, `RADARR_PORT ` | `integer` | Specify port for Radarr | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-media_managers-radarr-url)|
|`-rdburl `, `-radarr_base_url ` | `RDBURL `, `RADARR_BASE_URL ` | `string` | Specify base name for Radarr | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-media_managers-radarr-url)|
|`-rdapi `, `-radarr_api_key ` | `RDAPI `, `RADARR_API_KEY ` | `string` | Specify API key for Radarr | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-media_managers-radarr-api_key)|
|`-snurl `, `-sonarr_url ` | `SNURL `, `SONARR_URL ` | `string` | Specify IP address or FQDN for Radarr | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-media_managers-sonarr-url)|
|`-snprt `, `-sonarr_port ` | `SNPRT `, `SONARR_PORT ` | `integer` | Specify port for Radarr | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-media_managers-sonarr-url)|
|`-snburl `, `-sonarr_base_url ` | `SNBURL `, `SONARR_BASE_URL ` | `string` | Specify base name for Radarr | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-media_managers-sonarr-url)|
|`-snapi `, `-sonarr_api_key ` | `SNAPI `, `SONARR_API_KEY ` | `string` | Specify API key for Radarr | [link](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-media_managers-sonarr-api_key)|
|`-a`, `-attrs`, `-attributes` | `A`, `ATTRS`, `ATTRIBUTES` | - | Show console attribute test output; will override all other options | -|
|`-c `, `-config ` | `C `, `CONFIG ` | `string` | Specify alternate *.yaml configuration file | -|
|`-d`, `-container` | `D`, `CONTAINER` | - | MUMC is running in a docker container | -|
|`-u`, `-config-updater` | `U`, `CONFIG_UPDATER` | - | Modify configuration by adding/removing users or adding/removing libraries | -|
|- | `TZ` | `string` | Specify a timezone | [link](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)|
|`-h`, `-help` | - | - | Show this help menu; will override all other options | -|

## Command Line Usage
```bash
/path/to/python3.x /path/to/mumc.py -option [arg] -option [arg] -etc [etc]...
```
## Docker Environmental Variable Usage
```bash
docker run -d --name mumc --restart=on-failure:1 -v /opt/MUMC/config:/usr/src/app/config -e ENV=[arg] -e ENV=[arg] -e etc=[etc]..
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
                etc: [etc]...
```

###
[Additional Information](https://github.com/terrelsa13/MUMC/wiki/Additional_Information) - MUMC extras.