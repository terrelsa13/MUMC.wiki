* __Parent__:
  * [media_type](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-basic_settings-filter_tags-media_type)
-------------
* __Description__
```yaml
basic_settings:
  filter_statements:
    media_type:
      blacktags: list
```

* Find media_items matching the defined ```tag```(s)
  * Filter tags must be formatted correctly

-------------

Example:
```yaml
blacktags: [played:1:<:2,created:9999:<:8:true]
```
Example:
```yaml
blacktags:
- played:1:<:2
- created:9999:<:8:true
```