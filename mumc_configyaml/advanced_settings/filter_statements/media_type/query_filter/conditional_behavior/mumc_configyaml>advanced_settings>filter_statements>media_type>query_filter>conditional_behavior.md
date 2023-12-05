* __Parent__:
  * [query_filter](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-filter_statements-media_type-query_filter)
-------------
* __Description__
```yaml
advanced_settings:
  filter_statements:
    media_type:
      query_filter:
        conditional_behavior: boolean
```
* Enable or disable conditional_behaviors to query the media server for each media_type.
  * false - Disable querying the media server for the specific conditional_behavior
  * true - Enable querying the media server for the specific conditional_behavior
* There are five types of ```conditional_behaviors``` for each media_type:
  1. ```favorite```
  2. ```whitetag```
  3. ```blacktag```
  4. ```whitelist```
  5. ```blacklist```
* Setting ```whitelist``` to ```false``` will not query any ```favorited```, ```whitetagged```, or ```blacktagged``` media_items that are whitelisted.
* Setting ```blacklist``` to ```false``` will not query any ```favorited```, ```whitetagged```, or ```blacktagged``` media_items that are blacklisted.
* The ```conditional_behaviors``` have a priority as shown above; where ```favorite``` is the highest priority and ```blacklist``` is the lowest priority.

-------------
Example:
```yaml
favorited: true
whitetagged: false
blacktagged: false
whitelisted: false
blacklisted: true
```