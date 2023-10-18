```yaml
count: integer
```
* Count : Find media items with a played count relative to this number.
  * 1-730500 - Number of times a media item has been played

Example:
```yaml
basic_settings:
  filter_statements:
    media_type:
      created:
        count: 1
```