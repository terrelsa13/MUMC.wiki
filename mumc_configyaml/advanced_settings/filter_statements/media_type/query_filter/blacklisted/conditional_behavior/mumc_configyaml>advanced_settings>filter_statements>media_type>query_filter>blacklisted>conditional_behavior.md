* __Parent__:
  * [blacklisted](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-filter_statements-media_type-query_filter-blacklisted)
-------------
* __Description__
```yaml
advanced_settings:
  filter_statements:
    media_type:
      query_filter:
        blacklisted:
          conditional_behavior: boolean
```
* Enable or disable ```conditional_behavior```s to query the media server for each media_type.
  * **false** - Disable querying the media server for the specific ```conditional_behavior```
  * **true** - Enable querying the media server for the specific ```conditional_behavior```

* There are five types of ```conditional_behavior```s for each media_type:
  1. **favorite**
  2. **whitetag**
  3. **blacktag**
  4. ~~**whitelist**~~ (not possible to have a blacklisted and whitelisted media_item)
  5. **blacklist** (i.e. played)

* The ```conditional_behaviors``` have a priority as shown above; where **favorite** is the highest priority and **blacklist** is the lowest priority.

-------------
Example:
```yaml
favorited: true
whitetagged: false
blacktagged: true
played: true
```