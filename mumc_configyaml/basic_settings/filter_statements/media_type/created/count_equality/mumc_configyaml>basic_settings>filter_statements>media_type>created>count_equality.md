* __Parent__:
  * [created](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-basic_settings-filter_statements-media_type-created)
-------------
* __Description__
```yaml
basic_settings:
  filter_statements:
    media_type:
      created:
        count_equality: string
```
* ```count_inequality``` : Find media_items **played** within this range based off of the chosen **count**.
  * **\>** - Filter media items with a **played** count greater than **count** number of times
  * **<** - Filter media items with a **played** count less than **count** number of times
  * **\>=** - Filter media items with a **played** count greater than or equal to **count** number of times
  * **<=** - Filter media items with a **played** count less than or equal to **count** number of times
  * **==** - Filter media items with a **played** count equal to **count** number of times
  * **not \>** - Filter media items with a **played** count not greater than **count** number of times
  * **not <** - Filter media items with a **played** count not less than **count** number of times
  * **not \>=** - Filter media items with a **played** count not greater than or equal to **count** number of times
  * **not <=** - Filter media items with a **played** count not less than or equal to **count** number of times
  * **not ==** - Filter media items with a **played** count not equal to **count** number of times

-------------
Example:
```yaml
count_equality: '>='
```
```yaml
count_equality: 'not <'
```
```yaml
count_equality: '=='
```