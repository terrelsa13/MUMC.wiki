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
    brand: null
    url: null
    auth_key: null
    admin_id: null
  users: []
  #- user_id: null
    #user_name: null
    #whitelist:
    #- lib_id: null
      #collection_type: null
      #path: null
      #network_path: null
      #subfolder_id: null
      #lib_enabled: true
    #blacklist:
    #- lib_id: null
      #collection_type: null
      #path: null
      #network_path: null
      #subfolder_id: null
      #lib_enabled: true
DEBUG: 0
...
```

##
[See Full Configuration File Example](https://github.com/terrelsa13/MUMC/wiki/Configuration_File_Examples-Full_Configuration_File_Example)

###
[Configuration File Examples](https://github.com/terrelsa13/MUMC/wiki/Configuration_File_Examples)