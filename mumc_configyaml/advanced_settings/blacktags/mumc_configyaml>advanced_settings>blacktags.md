* __Parent__:
  * [advanced_settings](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings)
-------------
* __Description__
```yaml
advanced_settings:
  blacktags: list
```
* Find media_items matching the defined ```tag```(s)
  * Backslash '\\' not allowed
  * Filter tags must be formatted correctly
* ```Tag```(s) defined here apply to all media_types

-------------
Example:
```yaml
blacktags: [my-tag,your tag,ourtag]
```
Example:
```yaml
blacktags:
- your-tag
- our tag
- mytag
```