* __Parent__:
  * [conditional_behavior](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-behavioral_statements-media_type-conditional_behavior)
-------------
* __Description__
```yaml
advanced_settings:
  behavioral_statements:
    media_type:
      conditional_behavior:
        user_conditional: string
```
* ```user_conditional``` : Specify how a media_item for monitored user(s) is meeting the **conditional_behavior**.
  * **all** - Every monitored user must meet the **conditional_behavior** for the media_item
  * **any** - One or more monitored user must meet the **conditional_behavior** for the media_item
  
* The "**any**" value does not apply to **blacktagged** and **whitetagged** media_items.
  * **Blacktags** and **whitetags** apply globally to "**all**" users

-------------
Example:
```yaml
user_conditional: all
```