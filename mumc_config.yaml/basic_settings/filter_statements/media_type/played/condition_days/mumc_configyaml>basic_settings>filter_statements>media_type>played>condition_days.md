```yaml
conditional_days: integer
```
* Condition Days : Find media_items last played this many days ago
  * 0-730500 - Number of days used to determine when the media item was last played
  * -1 - To disable deleting specified media type

Example:
```yaml
basic_settings:
  filter_statements:
    media_type:
      played:
        conditional_days: -1
```