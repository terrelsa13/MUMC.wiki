* __Parent__:
  * [basic_settings](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-basic_settings)
-------------
* __Description__
```yaml
basic_settings:
  filter_tags: dictionary
```
* ```filter_tags``` are a simple way to tell MUMC how to query the media server for media_items.
* There are two types of ```filter_tags```:
  * blacktags
  * whitetags
* Each media_type has:
   * **played** `filter` blacktags
   * **created** `filter` blacktags
   * **played** `filter` whitetags
   * **created** `filter` whitetags

-------------
* __Children__:
  * [media_type](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-basic_settings-filter_tags-media_type)