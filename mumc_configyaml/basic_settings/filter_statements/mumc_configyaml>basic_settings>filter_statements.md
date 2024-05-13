* __Parent__:
  * [basic_settings](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-basic_settings)
-------------
* __Description__
```yaml
basic_settings:
  filter_statements: dictionary
```
* ```filter_statements``` are a simple way to tell MUMC how to query the media server for media_items.
* There are two types of basic ```filter_statements```:
  * played
  * created
* Each media_type has **played** ```filter_statements``` and **created** ```filter statements```.

-------------
* __Children__:
  * [media_type](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-basic_settings-filter_statements-media_type)