* __Parent__:
  * [advanced_settings](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings)
-------------
* __Description__
```yaml
advanced_settings:
  REMOVE_FILES: boolean
```
* Enable/Disable dry-run mode.
* Recommend keeping ```REMOVE_FILES: false``` until MUMC is configured as desired.
 * false - Disables the ability to delete media (dry run mode)
 * true - Enable the ability to delete media

-------------
Example:
```yaml
REMOVE_FILES: false
```