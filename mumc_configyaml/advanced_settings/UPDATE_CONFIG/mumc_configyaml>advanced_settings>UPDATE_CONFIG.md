* __Parent__:
  * [advanced_settings](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings)
-------------
* __Description__
```yaml
advanced_settings:
  UPDATE_CONFIG: boolean
```
* Enable/Disable the configuration file updater.
* Add new users
* Remove old usrs
* Add libraries to users
* Remove libaries from users
  * ```false``` - Operate normally
  * ```true```  - Enable configuration editor mode (will NOT look for media_items)

* Resets ```REMOVE_FILES:``` to ```false```

-------------
Example:
```yaml
UPDATE_CONFIG: false
```