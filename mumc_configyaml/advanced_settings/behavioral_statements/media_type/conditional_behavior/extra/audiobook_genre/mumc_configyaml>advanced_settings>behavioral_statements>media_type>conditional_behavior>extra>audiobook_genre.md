* __Parent__:
  * [extra](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-behavioral_statements-media_type-conditional_behavior-extra)
-------------
* __Description__
```yaml
advanced_settings:
  behavioral_statements:
    media_type:
      conditional_behavior:
        extra:
          audiobook_genre: integer
```
* ```audiobook_genre``` : **Favoriting** this category will keep media_items with the same value
  * **0** - ok to delete media_items when this category is set as a **favorite**
  * **1** - keep media_items when FIRST value in this category is set as a **favorite**
  * **2** - keep media_items if ANY values in this category are set as a **favorite**
* Valid for the following media_types:
  * **movie**
  * **episode**
  * **audio**
  * **audiobook**

-------------
Example:
```yaml
audiobook_genre: 0
```