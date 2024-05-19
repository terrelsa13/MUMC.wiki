* __Parent__:
  * [played](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-basic_settings-filter_statements-media_type-played)
-------------
* __Description__
```yaml
basic_settings:
  filter_statements:
    media_type:
      played:
        condition_days: integer
```
* ```condition_days``` : Find media_items last **played** this many days ago
  * **0-730500** - Number of days used to determine when the media_item was last **played**
  * **-1** - To disable deleting specified media_type

-------------
Example:
```yaml
condition_days: -1
```