### Filter for movies played 30 or more days ago with a played count of 1 or more.

###

```yaml
basic_settings:
  filter_tags:
    movie:
      played:
      - played:30:<=:1
```
##

### Filter for movies created 563 or more days ago with a played count less than 1.

###

```yaml
basic_settings:
  filter_tags:
    movie:
      created:
      - created:653:==:0:true
```
##

### Filter for both; movies played 30 or m0re days ago with a played count of 1 or more and filter for movies created 563 or more days ago with a played count less than 1.

###

```yaml
basic_settings:
  filter_tags:
    movie:
      played:
      - played:30:<=:1
      created:
      - created:653:==:0:true
```
##

[Configuration File Examples](https://github.com/terrelsa13/MUMC/wiki/Configuration_File_Examples)