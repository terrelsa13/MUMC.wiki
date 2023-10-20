* __Parent__:
  * [created]()
-------------
* __Description__
```yaml
basic_settings:
  filter_statements:
    media_type:
      created:
        conditional_days: integer
```
* Condition Days : Find [media_items]() created this many days ago
  * 0-730500 - Number of days used to determine when the [media_item]() was last played
  * -1 - To disable deleting specified [media_type]()

-------------
Example:
```yaml
conditional_days: -1
```