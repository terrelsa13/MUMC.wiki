* __Parent__:
  * [advanced_settings](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings)
-------------
* __Description__
```yaml
advanced_settings:
  UPDATE_CONFIG: boolean
```
* Enable/Disable the configuration file updater.
* Add new users or edit existing monitored users
  * **false** - Operate normally
  * **true**  - Enable configuration editor mode (will NOT look for media_items)

* The updater is not able to remove existing monitored users
* Resets REMOVE_FILES to ```REMOVE_FILES: false```

-------------
Example:
```yaml
UPDATE_CONFIG: false
```