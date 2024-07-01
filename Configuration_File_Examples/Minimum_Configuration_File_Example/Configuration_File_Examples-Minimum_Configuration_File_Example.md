# Minimum Configuration Example
* These are the minimum configuration variables MUMC recognizes and their default values.
   * Configuration files generated with a version of MUMC `>=` [v5.8.0-beta](https://github.com/terrelsa13/MUMC/releases) will look like this.
* Use the [Configuration Tree](https://github.com/terrelsa13/MUMC/wiki/Configuration_Tree) to get details about each variable.

###

```yaml
---
version: 5.8.0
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
    admin_id: fedcba9876543210fedcba9876543210
  users:
  - user_id: ff99ff99ff99ff99ff99ff99ff99ff99
    user_name: username99
    whitelist:
    - lib_id: 00aa00aa00aa00aa00aa00aa00aa00aa
      collection_type: media_type00
      path: /path/to/media_type00
      network_path: smb://localhost/media_type00
      subfolder_id: 'aa00aa00'
      lib_enabled: true
    blacklist:
    - lib_id: 01ab01ab01ab01ab01ab01ab01ab01ab
      collection_type: media_type01
      path: /path/to/media_type01
      network_path: smb://localhost/media_type01
      subfolder_id: 'ab01ab01'
      lib_enabled: true
DEBUG: 0
...
```

###
[See Full Configuration File Example](https://github.com/terrelsa13/MUMC/wiki/Configuration_File_Examples-Full_Configuration_File_Example)

###
[Configuration File Examples](https://github.com/terrelsa13/MUMC/wiki/Configuration_File_Examples) - Go back