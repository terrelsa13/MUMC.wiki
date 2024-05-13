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
* ```action_control``` : Specify the action MUMC will take when (**user_conditional** ```and``` **played_conditional**) is **true** or **false**
  * **0** - No action taken on **True**; No action taken on **False** **(disabled)**
  * **1** - No action taken on **True**; Action taken on **False**
  * **2** - No action taken on **True**; Opposite action taken on **False**
  * **3** - Action taken on **True**; No action taken on **False** **(recommended)**
  * **4** - Action taken on **True**; Action taken on **False**
  * **5** - Action taken on **True**; Opposite action taken on **False** **(recommended)**
  * **6** - Opposite action taken on **True**; No action taken on **False**
  * **7** - Opposite action taken on **True**; Action taken on **False**
  * **8** - Opposite action taken on **True**; Opposite action taken on **False**

-------------
Example:
```yaml
action_control: 3
```