```yaml
filter_statements: dictionary
```
* ```filter_statements``` are a simple way to tell MUMC how to query the media server for [media_items](https://github.com/terrelsa13/MUMC/wiki/Configuration-Terminology#media_item).
* There are three types of filter statements:
  * [played](https://github.com/terrelsa13/MUMC/wiki/basic_settings---filter_statements)
  * [created](https://github.com/terrelsa13/MUMC/wiki/basic_settings---filter_statements)
  * [query](https://github.com/terrelsa13/MUMC/wiki/advanced_settings---filter_statements)
* Each [media_type](https://github.com/terrelsa13/MUMC/wiki/Configuration-Terminology#media_type) has played and created filter statement.
* Each [conditional_behavior](https://github.com/terrelsa13/MUMC/wiki/Configuration-Terminology#conditional_behavior) has a [query_filter]() statement.
* Children:
  * [media_type](https://github.com/terrelsa13/MUMC/wiki/basic_settings---filter_statements---media_type)