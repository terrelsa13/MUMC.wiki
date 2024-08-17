* __Parent__:
  * [filter_tag](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-behavioral_tags-media_type-filter_tag)
-------------
* __Description__
```yaml
advanced_settings:
  behavioral_tags:
    media_type:
      filter_tag:
        high_priority: boolean
```
* ```high_priority``` can be individually set for each **behavioral tag**.
   * When ```false``` the tag follows the normal tag priority.
   * When ```true``` the tag's priority increases to become higher priority than the **favorite** **conditional_behavior**.

* **behavioral_tags** have a [priority as described here](https://github.com/terrelsa13/MUMC/wiki/Conditional-Behavior-Priorities).

-------------
Example:
```yaml
high_priority: false
```