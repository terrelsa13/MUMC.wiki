* __Parent__:
  * [created](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-basic_settings-filter_statements-media_type-created)
-------------
* __Description__
```yaml
basic_settings:
  filter_statements:
    media_type:
      created:
        count: integer
```
* ```count``` : Find media_items with a **played** ```count``` relative to this number.
  * **1-730500** - Number of times a media_item has been **played**

-------------
Example:
```yaml
count: 1
```
```yaml
count: 22
```
```yaml
count: 333
```