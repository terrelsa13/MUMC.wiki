* __Parent__:
  * [created]()
-------------
* __Description__
```yaml
basic_settings:
  filter_statements:
    media_type:
      created:
        count_equality: string
```
* Count Equality : Find [media_items]() played within this range based off of the chosen [count]().
  * \> - Filter [media_items]() with a played greater than [count]() number of times
  * < - Filter [media_items]() with a played [count]() less than [count]() number of times
  * \>= - Filter [media_items]() with a played [count]() greater than or equal to [count]() number of times
  * <= - Filter [media_items]() with a played [count]() less than or equal to [count]() number of times
  * == - Filter [media_items]() with a played [count]() equal to [count]() number of times
  * not > - Filter [media_items]() with a played [count]() not greater than [count]() number of times
  * not < - Filter [media_items]() with a played [count]() not less than [count]() number of times
  * not >= - Filter [media_items]() with a played [count]() not greater than or equal to [count]() number of times
  * not <= - Filter [media_items]() with a played [count]() not less than or equal to [count]() number of times
  * not == - Filter [media_items]() with a played [count]() not equal to [count]() number of times

-------------
Example:
```yaml
count_equality: '>='
```