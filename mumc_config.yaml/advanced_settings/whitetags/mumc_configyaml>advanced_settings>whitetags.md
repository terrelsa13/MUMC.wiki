* __Parent__:
  * [advanced_settings]()
-------------
* __Description__
```yaml
advanced_settings:
  whitetags: list
```
* Find [media_items]() matching the defined tag(s)
  * Backslash '\' not allowed
* Tag(s) defined here apply to all [media_types]()

-------------
Example:
```yaml
whitetags: [delete-tag,delete tag,deletetag]
```
Example:
```yaml
whitetags:
- delete-tag
- delete tag
- deletetag
```