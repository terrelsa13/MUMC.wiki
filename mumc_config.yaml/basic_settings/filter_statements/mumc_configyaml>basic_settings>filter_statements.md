* Parent:
  * [basic_settings]()
```yaml
basic_settings:
  filter_statements: dictionary
```
* [filter_statements]() are a simple way to tell MUMC how to query the media server for [media_items]().
* There are three types of [filter_statements]():
  * [played]()
  * [created]()
  * [query]()
* Each [media_type]() has [played filter_statement]() and [created filter statement]().
* Each [conditional_behavior]() has a [query_filter]() statement.
* Children:
  * [media_type]()