* __Parent__:
  * [behavioral_tags](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-behavioral_tags)
-------------
* __Description__
```yaml
advanced_settings:
  behavioral_tags:
    media_type: dictionary
```
* There are four different ```media_type```s:
  * **episodes**
  * **movies**
  * **audio**
* Jellyfin has a fourth ```media_type```s:
  * **audiobooks**
* Emby also supports the **audiobooks** ```media_type```s but classifies them as **audio**.

-------------
* __Children__:
  * [filter_tag](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-behavioral_tags-media_type-filter_tag)