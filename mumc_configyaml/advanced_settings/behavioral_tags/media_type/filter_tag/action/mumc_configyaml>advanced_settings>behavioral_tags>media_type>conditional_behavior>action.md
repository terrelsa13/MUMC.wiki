* __Parent__:
  * [filter_tag](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-behavioral_tags-media_type-filter_tag)
-------------
* __Description__
```yaml
advanced_settings:
  behavioral_tags:
    media_type:
      filter_tag:
        action: string
```
* ```Action``` : Specify which ```action``` should be taken when (**user_conditional** ```and``` **played_conditional**) evaluates to ```true```.
  * **delete** - Delete media_item
  * **keep** - Do NOT delete media_item

-------------
Example:
```yaml
action: delete
```