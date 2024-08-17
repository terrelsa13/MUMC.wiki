* __Parent__:
  * [created](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-basic_settings-filter_statements-media_type-created)
-------------
* __Description__
```yaml
basic_settings:
  filter_statements:
    media_type:
      created:
        behavioral_control: boolean
```
* ```behavioral_control``` : Determine if **behavioral_statements** apply to media_items meeting the created **filter_statement**.
  * ```false``` - media_items meeting the **filter_statement** will be deleted regardless of the conditional_behaviors
  * ```true``` - media_items meeting the **filter_statement** will also have to meet the conditional_behaviors

-------------
Example:
```yaml
behavioral_control: true
```