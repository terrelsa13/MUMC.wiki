* __Parent__:
  * [conditional_behavior](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-behavioral_statements-media_type-conditional_behavior)
-------------
* __Description__
```yaml
advanced_settings:
  behavioral_statements:
    media_type:
      conditional_behavior:
        tags: string
```
* Only applies to **blacktagged** and **whitetagged**
* Find media_items matching the defined tag(s)
  * Backslash '\' not allowed
  * Filter tags must be formatted correctly
* ```Tag```(s) defined here apply to the specific media_types

-------------
Example:
```yaml
tags: [my-tag,your tag,ourtag]
```
Example:
```yaml
tags:
- your-tag
- our tag
- mytag
```