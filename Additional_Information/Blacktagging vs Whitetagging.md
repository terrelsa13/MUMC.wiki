## Tagging Options During Setup
- During creation of the [mumc_config.yaml](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml), MUMC will give the option to enter a comma separated list of blacktags and/or whitetags.
  - **blacktags** entered during setup are global and apply to all ```media_type```s
  - **whitetags** entered during setup are global and apply to all ```media_type```s
  - The same tag cannot be used for both a **blacktag** and a **whitetag**
  - Backslash '\\' is not an allowed character

```yaml
advanced_settings:
  whitetags: [list,of,string(s)] #yaml lists can be on one line like this
  blacktags: #yaml lists can also be over multiple lines like this
  - list
  - of
  - string(s)
```

```yaml
advanced_settings:
  behavioral_statements:
    media_type:
      whitetagged:
        action: ...
        user_conditional: ...
        played_conditional: ...
        action_control: ...
        dynamic_behavior: 
        tags:
        - list
        - of
        - string(s)
      blacktagged:
        action: ...
        user_conditional: ...
        played_conditional: ...
        action_control: ...
        dynamic_behavior: ...
        tags: [list,of,string(s)]
```

### Use Blacktagging When
- In general, you want MUMC to delete ```media_item```s matching the tag.

### Use Whitetagging When
- In general, you want MUMC to keep ```media_item```s matching the tag.

### Tagging
   * Is optional
   * Multiple tags can be used
   * Tags must be in yaml list format
   * Global tags apply to all ```media_type```s
   * Media specific tags apply only to the ```media_type```s they are specified under
   * Tags apply to all ```monitored_user```s
   * **Whitetags** have a higher priorty than **Blacktags**

## Blacktag Examples
- Examples of how Blacktagging usually works:

```yaml
advanced_settings:
  whitetags: [keeptag,keep tag,keep-tag] #yaml lists can be on one line like this
  blacktags: #yaml lists can also be over multiple lines like this
  - deletetag
  - delete tag
  - delete-tag
.
.
.
admin_settings:
  users:
  - user_id: ...
    user_name: user0
    whitelist:
    - lib_id: ...
      collection_type: library0
      path: ...
      network_path: ...
      lib_enabled: true
    blacklist:
    - lib_id: ...
      collection_type: library1
      path: ...
      network_path: ...
      lib_enabled: ...
```
- Media_itemA from library0 is Blacktagged
- Media item A could be deleted
-------------
- Media_itemB from library1 is Blacktagged
- Media item B could be deleted

## Whitetag Example
- Examples of how Whitetagging usually works:

```yaml
advanced_settings:
  whitetags: #yaml lists can be over multiple lines like this
  - keeptag
  - keep tag
  - keep-tag
  blacktags: [deletetag,delete tag,delete-tag] #yaml lists can also be on one line like this
.
.
.
admin_settings:
  users:
  - user_id: ...
    user_name: user0
    whitelist:
    - lib_id: ...
      collection_type: library0
      path: ...
      network_path: ...
      lib_enabled: true
    blacklist:
    - lib_id: ...
      collection_type: library1
      path: ...
      network_path: ...
      lib_enabled: ...
```
- Media_itemA from library0 is Whitetagged
- Media item A could be kept
-------------
- Media_itemB from library1 is Whitetagged
- Media item B could be kept

###
[Additional Information](https://github.com/terrelsa13/MUMC/wiki/Additional_Information) - MUMC extras.