* __Parent__:
  * [conditional_behavior](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-behavioral_statements-media_type-conditional_behavior)
-------------
* __Description__
```yaml
advanced_settings:
  behavioral_statements:
    media_type:
      conditional_behavior:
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