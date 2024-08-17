* __Parent__:
  * [conditional_behavior](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-behavioral_statements-media_type-conditional_behavior)
-------------
* __Description__
```yaml
advanced_settings:
  behavioral_statements:
    media_type:
      conditional_behavior:
        dynamic_behavior: boolean
```
* ```dynamic_dehavior``` : Specify how strictly MUMC will process the **played_conditional** option.
  * ```false``` - **played_conditional** is taken literally; all monitored_users are taken into account during the **played_conditional** comparison
  * ```true``` - **played_conditional** is taken figuratively; only monitored_users with the specified matching ```conditional_behavior``` are taken into account during the **played_conditional** comparison

-------------
Example:
```yaml
dynamic_behavior: false
```