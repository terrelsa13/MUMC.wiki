# Minimum Configuration Example
* These are the minimum configuration variables MUMC recognizes and their default values.
   * Configuration files generated with a version of MUMC `>=` [v5.8.0-beta](https://github.com/terrelsa13/MUMC/releases) will look like this.
* Use the [Configuration Tree](https://github.com/terrelsa13/MUMC/wiki/Configuration_Tree) to get detail about each variable.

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
    brand: emby
    url: http://localhost:8096
    auth_key: 0123456789abcdef0123456789abcdef
    admin_id: 0123456789abcdef0123456789abcdef
  behavior:
    list: blacklist
    matching: byId
    users:
      monitor_disabled: true
  users:
  - user_id: 0123456789abcdef0123456789abcdef
    user_name: username
    whitelist:
    - lib_id: 0123456789abcdef0123456789abcdef
      collection_type: media_type
      path: /path/to/media
      network_path: null
      lib_enabled: true
    blacklist:
    - lib_id: 0123456789abcdef0123456789abcdef
      collection_type: media_type
      path: /path/to/media
      network_path: null
      lib_enabled: true
DEBUG: 0
...
```

###
[Configuration File Examples](https://github.com/terrelsa13/MUMC/wiki/Configuration_File_Examples) - See examples of the configuration file.

###
[Full Configuration File](https://github.com/terrelsa13/MUMC/wiki/Configuration_File_Examples-Full_Configuration_File_Example) - Example of the full configuration file.