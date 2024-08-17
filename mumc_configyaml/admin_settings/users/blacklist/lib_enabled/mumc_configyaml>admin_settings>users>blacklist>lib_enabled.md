* __Parent__
  * [blacklist](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-users-blacklist
-------------
* __Description__
```yaml
admin_settings:
  users:
    blacklist:
      lib_enabled: boolean
```
* A way to enable/disable the specified library for a specific monitored_user
  * ```false``` - The specified library will **not** participate in filter_statements or behavioral_statements with respect to this user
  * ```true``` - The specified library will participate in filter_statements and behavioral_statements with respect to this user

-------------
Example:
```yaml
lib_enabled: true
```