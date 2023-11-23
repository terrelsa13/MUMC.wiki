* __Parent__:
  * [media_type](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-behavioral_statements-media_type)
-------------
* __Description__
```yaml
advanced_settings:
  behavioral_statements:
    media_type:
      conditional_behavior: dictionary
```
* There are five types of conditional_behaviors for each media_type:
  1. ```favorite```
  2. ```whitetag```
  3. ```blacktag```
  4. ```whitelist```
  5. ```blacklist```
* The conditional_behaviors have a priority as shown above; where ```favorite``` is the highest priority and ```blacklist``` is the lowest priority.

-------------
* __Children__:
  * [action](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-behavioral_statements-media_type-conditional_behavior-action)
  * [user_conditional](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-behavioral_statements-media_type-conditional_behavior-user_conditional)
  * [played_conditional](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-behavioral_statements-media_type-conditional_behavior-played_conditional)
  * [action_control](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-behavioral_statements-media_type-conditional_behavior-action_control)
  * [dynamic_behavior](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-behavioral_statements-media_type-conditional_behavior-dynamic_behavior)
  * [tags](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-behavioral_statements-media_type-conditional_behavior-tags)
  * [extra](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-behavioral_statements-media_type-conditional_behavior-extra)