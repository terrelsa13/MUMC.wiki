* __Parent__:
  * [filter_statements](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-basic_settings-filter_statements)
-------------
* __Description__
```yaml
basic_settings:
  filter_statements:
    media_type: dictionary
```
* There are four different [media_types]():
  * ```episodes```
  * ```movies```
  * ```audio```
* Jellyfin has a fourth [media_types]():
  * ```audiobooks```
* Emby also supports the ```audiobooks``` [media_types]() but classifies them as ```audio```.

-------------
* __Children__:
  * [played](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-basic_settings-filter_statements-media_type-played)
  * [created](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-basic_settings-filter_statements-media_type-created)