* __Parent__:
  * [filter_tag](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-behavioral_tags-media_type-filter_tag)
-------------
* __Description__
```yaml
advanced_settings:
  behavioral_tags:
    media_type:
      filter_tag:
        user_conditional: string
```
* ```user_conditional``` : Specify how a media_item for monitored user(s) is meeting the **conditional_behavior**.
  * **all** - Every monitored user must meet the **conditional_behavior** for the media_item
  
* The "**any**" value does not apply to **blacktagged** and **whitetagged** media_items.
  * **Blacktags** and **whitetags** apply globally to "**all**" users

-------------
Example:
```yaml
user_conditional: all
```