### Only query whitelisted movie libraries for blacktagged media_items.

###

```yaml
advanced_settings:
  filter_statements:
    movie:
      query_filter:
        whitelisted:
          favorited: false
          whitetagged: false
          blacktagged: true
          played: false
        blacklisted:
          favorited: false
          whitetagged: false
          blacktagged: false
          played: false
```
##

### Only query whitelisted movie libraries for played media_items.

###

```yaml
advanced_settings:
  filter_statements:
    movie:
      query_filter:
        whitelisted:
          favorited: false
          whitetagged: false
          blacktagged: false
          played: false
        blacklisted:
          favorited: false
          whitetagged: false
          blacktagged: false
          played: true
```
##

### Only query blacklisted movie libraries for favorited media_items.

###

```yaml
advanced_settings:
  filter_statements:
    movie:
      query_filter:
        whitelisted:
          favorited: false
          whitetagged: false
          blacktagged: false
          played: false
        blacklisted:
          favorited: true
          whitetagged: false
          blacktagged: false
          played: false
```
##

### Only query blacklisted movie libraries for blacktagged media_items.

###

```yaml
advanced_settings:
  filter_statements:
    movie:
      query_filter:
        whitelisted:
          favorited: false
          whitetagged: false
          blacktagged: false
          played: false
        blacklisted:
          favorited: false
          whitetagged: false
          blacktagged: true
          played: false
```
##

### Only query blacklisted movie libraries for played media_items.

###

```yaml
advanced_settings:
  filter_statements:
    movie:
      query_filter:
        whitelisted:
          favorited: false
          whitetagged: false
          blacktagged: false
          played: false
        blacklisted:
          favorited: false
          whitetagged: false
          blacktagged: false
          played: true
```
##

### Query whitelisted movie libraries for blacktagged and played media_items; also query blacklisted movie libraries for favorited, blacktagged, and played media_items.

###

```yaml
advanced_settings:
  filter_statements:
    movie:
      query_filter:
        whitelisted:
          favorited: false
          whitetagged: false
          blacktagged: true
          played: true
        blacklisted:
          favorited: true
          whitetagged: false
          blacktagged: true
          played: true
```
##

[Configuration File Examples](https://github.com/terrelsa13/MUMC/wiki/Configuration_File_Examples)