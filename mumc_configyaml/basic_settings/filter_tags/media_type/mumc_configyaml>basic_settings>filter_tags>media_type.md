* __Parent__:
  * [filter_tags](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-basic_settings-filter_tags)
-------------
* __Description__
```yaml
basic_settings:
  filter_tags:
    media_type: dictionary
```
* There are four different ```media_type```s:
  * **episodes**
  * **movies**
  * **audio**
* Jellyfin has a fourth ```media_type```:
  * **audiobooks**
* Emby also supports the **audiobooks** ```media_type``` but classifies it as **audio**.

-------------
* __Children__:
  * [blacktags](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-basic_settings-filter_tags-media_type-blacktags)
  * [whitetags](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-basic_settings-filter_tags-media_type-whitetags)