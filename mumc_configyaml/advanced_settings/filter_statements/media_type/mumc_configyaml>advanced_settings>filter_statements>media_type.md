* __Parent__:
  * [filter_statements](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-filter_statements)
-------------
* __Description__
```yaml
advanced_settings:
  filter_statements:
    media_type: dictionary
```
* There are four different ```media_type```s:
  * **episodes**
  * **movies**
  * **audio**
* Jellyfin has a fourth ```media_type```:
  * **audiobooks**
* Emby also supports the **audiobooks** ```media_type``` but classifies them as **audio**.

  -------------
  * __Children__:
  * [query_filter](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-filter_statements-media_type-query_filter)