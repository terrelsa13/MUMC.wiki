* __Parent__:
  * [behavioral_statements](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-behavioral_statements)
-------------
* __Description__
```yaml
advanced_settings:
  behavioral_statements:
    media_type: dictionary
```
* There are four different media_types:
  * ```episodes```
  * ```movies```
  * ```audio```
* Jellyfin has a fourth media_types:
  * ```audiobooks```
* Emby also supports the ```audiobooks``` media_types but classifies them as ```audio```.

-------------
* __Children__:
  * [conditional_behavior](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-behavioral_statements-media_type-conditional_behavior)