### Filter for movies played 30 or more days ago with a played count of 1 or more.

###

```yaml
basic_settings:
  filter_tags:
    movie:
      played:
      - played:30:>=:1
```
##

### Filter for movies created 653 or more days ago with a played count equal to zero.

###

```yaml
basic_settings:
  filter_tags:
    movie:
      created:
      - created:653:==:0:true
```
##

### Filter for both; movies played 30 or more days ago with a played count of not less than or equal to 1 and filter for movies created 986 or more days ago with a played count not equal to 0.

###

```yaml
basic_settings:
  filter_tags:
    movie:
      played:
      - played:30:not <=:1
      created:
      - created:986:not ==:0:true
```
##

[Configuration File Examples](https://github.com/terrelsa13/MUMC/wiki/Configuration_File_Examples)