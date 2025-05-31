# Minimum Configuration Example
* These are the minimum configuration variables MUMC recognizes and their default values.
   * Configuration files generated with a version of MUMC `>=` [v5.8.0-beta](https://github.com/terrelsa13/MUMC/releases) will similiar to this.
* Use the [Configuration Tree](https://github.com/terrelsa13/MUMC/wiki/Configuration_Tree) to get details about each variable.

###

```yaml
---
version: 5.0.0
basic_settings:
  filter_statements:
    movie:
      played:
        condition_days: -1
        count_equality: '>='
        count: 1
      created:
        condition_days: -1
        count_equality: '>='
        count: 1
        behavioral_control: true
    episode:
      played:
        condition_days: -1
        count_equality: '>='
        count: 1
      created:
        condition_days: -1
        count_equality: '>='
        count: 1
        behavioral_control: true
advanced_settings:
  REMOVE_FILES: false
admin_settings:
  server:
    brand: ''
    url: ''
    auth_key: ''
    admin_id: ''
users:
  - user_id: ''
    user_name: ''
    whitelist:
    - lib_id: ''
      collection_type: ''
      path: ''
      network_path: ''
      subfolder_id: ''
      lib_enabled: false
    blacklist:
    - lib_id: ''
      collection_type: ''
      path: ''
      network_path: ''
      subfolder_id: ''
      lib_enabled: false
DEBUG: 0
...
```

##
[See Full Configuration File Example](https://github.com/terrelsa13/MUMC/wiki/Configuration_File_Examples-Full_Configuration_File_Example)

###
[Configuration File Examples](https://github.com/terrelsa13/MUMC/wiki/Configuration_File_Examples)