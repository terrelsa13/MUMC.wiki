## Tagging Options During Setup
- During creation of the [mumc_config.yaml](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml), MUMC will give the option to enter a comma separated list of blacktags and/or whitetags.
  - **blacktags** entered during setup are global and apply to all [```media_type```](https://github.com/terrelsa13/MUMC/wiki/Terminology#media_type)s
  - **whitetags** entered during setup are global and apply to all [```media_type```](https://github.com/terrelsa13/MUMC/wiki/Terminology#media_type)s
  - The same tag cannot be used for both a **blacktag** and a **whitetag**
  - Backslash '\\' is not an allowed character
- [```media_type```](https://github.com/terrelsa13/MUMC/wiki/Terminology#media_type) specific tags can be used by adding the [```media_type```](https://github.com/terrelsa13/MUMC/wiki/Terminology#media_type) and then adding a list of tags for the specified [```media_type```](https://github.com/terrelsa13/MUMC/wiki/Terminology#media_type)

```yaml
advanced_settings:
  whitetags:
    global: [list,of,string(s)] #yaml lists can be on one line like this
    media_type: #yaml lists can also be over multiple lines like this
    - list
    - of
    - string(s)
  blacktags:
    global: #yaml lists can also be over multiple lines like this
    - list
    - of
    - string(s)
    media_type: [list,of,string(s)] #yaml lists can be on one line like this
```

### Use Blacktagging When
- In general, you want MUMC to delete ```media_item```s matching the tag.
  - This can be changed with [behavioral_statements](https://github.com/terrelsa13/MUMC/wiki/Behavioral-Statement-Breakdown) and/or [behavioral_tags](https://github.com/terrelsa13/MUMC/wiki/Filter-Tags-And-Behavioral-Tags#Behavioral-Tags)

### Use Whitetagging When
- In general, you want MUMC to keep ```media_item```s matching the tag.
  - This can be changed with [behavioral_statements](https://github.com/terrelsa13/MUMC/wiki/Behavioral-Statement-Breakdown) and/or [behavioral_tags](https://github.com/terrelsa13/MUMC/wiki/Filter-Tags-And-Behavioral-Tags#Behavioral-Tags)

### Tagging
   * Is optional
   * Multiple tags can be used
   * Tags must be in yaml list format
   * Global tags apply to all [```media_type```](https://github.com/terrelsa13/MUMC/wiki/Terminology#media_type)s
   * Media specific tags apply only to the [```media_type```](https://github.com/terrelsa13/MUMC/wiki/Terminology#media_type)s they are specified under
   * Tags apply to all ```monitored_user```s
   * **Whitetags** have a higher priorty than **Blacktags**

## Blacktag Examples
- Examples of how Blacktagging usually works:

```yaml
advanced_settings:
  blacktags:
    global:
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
- Blacktagged media_items from library0 could be deleted
-------------
- Blacktagged media_items from library1 could be deleted

## Whitetag Example
- Examples of how Whitetagging usually works:

```yaml
advanced_settings:
  whitetags:
    global:
    - keeptag
    - keep tag
    - keep-tag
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
- Whitetagged media_items from library0 could be kept
-------------
- Whitetagged media_items from library1 could be kept

###
[Additional Information](https://github.com/terrelsa13/MUMC/wiki/Additional_Information) - MUMC extras.