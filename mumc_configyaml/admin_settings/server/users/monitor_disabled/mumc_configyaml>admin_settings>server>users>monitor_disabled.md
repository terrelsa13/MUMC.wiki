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
* Control whether MUMC will monitor or ignore users disabled in the GUI.
  * false - Disabled users are NOT monitored and their media items NOT taken into account when MUMC runs
  * true - Disabled users are monitored and their media items taken into account when MUMC runs

-------------
Example:
```yaml
monitor_disabled: false
```