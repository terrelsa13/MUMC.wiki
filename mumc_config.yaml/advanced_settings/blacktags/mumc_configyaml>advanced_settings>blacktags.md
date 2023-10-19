* Parent:
  * [advanced_settings]()
```yaml
advanced_settings:
  blacktags: list
```
* Find [media_items]() matching the defined tag(s)
  * Backslash '\' not allowed
* Tag(s) defined here apply to all [media_types]()

Example:
```yaml
blacktags: [delete-tag,delete tag,deletetag]
```
Example:
```yaml
blacktags:
- delete-tag
- delete tag
- deletetag
```