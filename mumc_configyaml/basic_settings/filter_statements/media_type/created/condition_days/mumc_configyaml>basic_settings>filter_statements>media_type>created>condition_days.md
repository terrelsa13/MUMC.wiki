* __Parent__:
  * [created](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-basic_settings-filter_statements-media_type-created)
-------------
* __Description__
```yaml
basic_settings:
  filter_statements:
    media_type:
      created:
        condition_days: integer
```
* ```condition_days``` : Find media_items **created** this many days ago
  * **0-730500** - Number of days used to determine when the media_item was **created**
  * **-1** - To disable deleting specified media_type

-------------
Example:
```yaml
condition_days: -1
```
```yaml
condition_days: 8888
```
```yaml
condition_days: 98765
```