* __Parent__
  * [users](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-server-users)
-------------
* __Description__
```yaml
admin_settings:
  server:
    users:
      monitor_disabled: boolean
```
* Control whether MUMC will ```monitor_disabled``` users.
* Users can be disabled in the Emby/Jellyfin server GUI.
  * **false** - Disabled users are **not** monitored and their media items are **not** taken into account when MUMC runs
  * **true** - Disabled users are monitored and their media items are taken into account when MUMC runs

-------------
Example:
```yaml
monitor_disabled: false
```