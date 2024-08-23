* __Parent__:
  * [blacktags](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-blacktags)
-------------
* __Description__
```yaml
advanced_settings:
  blacktags:
    global: list
```
* Find media_items matching the defined ```tag```(s)
  * Backslash '\\' not allowed
  * Filter tags must be formatted correctly
* ```Tag```(s) defined here apply to all [```media_type```s:](https://github.com/terrelsa13/MUMC/wiki/Terminology#media_type)

-------------
Example:
```yaml
global: [my-tag,your tag,ourtag]
```
Example:
```yaml
global:
- your-tag
- our tag
- mytag
```