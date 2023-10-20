* __Parent__:
  * [played]()
-------------
* __Description__
```yaml
basic_settings:
  filter_statements:
    media_type:
      played:
        count: integer
```
* Count : Find [media_items]() with a played count relative to this number.
  * 1-730500 - Number of times a [media_item]() has been played

-------------
Example:
```yaml
count: 1
```