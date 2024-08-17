* __Parent__:
  * [conditional_behavior](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-behavioral_statements-media_type-conditional_behavior)
-------------
* __Description__
```yaml
advanced_settings:
  behavioral_statements:
    media_type:
      conditional_behavior:
        action_control: integer
```
* ```action_control``` : Specify the action MUMC will take when (**user_conditional** ```and``` **played_conditional**) is ```true``` or ```false```
  * **0** - No action taken on ```true```; No action taken on ```false``` **(disabled)**
  * **1** - No action taken on ```true```; Action taken on ```false```
  * **2** - No action taken on ```true```; Opposite action taken on ```false```
  * **3** - Action taken on ```true```; No action taken on ```false``` **(recommended)**
  * **4** - Action taken on ```true```; Action taken on ```false```
  * **5** - Action taken on ```true```; Opposite action taken on ```false``` **(recommended)**
  * **6** - Opposite action taken on ```true```; No action taken on ```false```
  * **7** - Opposite action taken on ```true```; Action taken on ```false```
  * **8** - Opposite action taken on ```true```; Opposite action taken on ```false```

-------------
Example:
```yaml
action_control: 3
```