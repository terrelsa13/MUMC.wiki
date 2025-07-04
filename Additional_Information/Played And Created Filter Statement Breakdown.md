## Description
- Specify the filter MUMC will use when querying the Emby/Jellyfin server for ```media_item```s played a specified time ago.

```yaml
basic_settings:
  filter_statements:
    media_type:
      played:
        condition_days: integer
        count_equality: string
        count: integer
```

- Specify the filter MUMC will use when querying the Emby/Jellyfin server for ```media_item```s created a specified time ago.

```yaml
basic_settings:
  filter_statements:
    media_type:
      created:
        condition_days: integer
        count_equality: string
        count: integer
        behavioral_control: boolean
```

## Notes
- See [Querying By Date Or Number Of Days Ago](https://github.com/terrelsa13/MUMC/wiki/Known-Limitations#querying-by-date-or-number-of-days-ago)


## Definitions
```condition_days``` can range from:
- -1 - Disabled
- 0 thru 730500 - Number of days

-------------

```count_equality``` can be one of the following:
- '>'
- '<'
- '>='
- '<='
- '=='
- 'not <'
- 'not >'
- 'not <='
- 'not >='
- 'not =='

-------------

```count``` can range from:
- -1 - Disabled
- 0 thru 730500 - Number of times played

-------------

```behavioral_control``` is either:
- true
- false


## Implied negative `filter_statement` ```count```

#### `created` `filter_statements` implying negative ```count:``` will be evaluted as ```count: 0``` (i.e. unplayed ```media_item```s).

* Find episodes with a played count **<** **0**:
  - ...
  - ```count_equality: '<'```
  - ```count: 0```

* Find movies with a played count **<=** **0**:
  - ...
  - ```count_equality: '<='```
  - ```count: 0```

* Find movies with a played count **not >** **0**:
  - ...
  - ```count_equality: 'not >'```
  - ```count: 0```

* Find movies with a played count **not >=** **0**:
  - ...
  - ```count_equality: 'not >='```
  - ```count: 0```

## Evaluation
```
if (played condition_days == -1)

  PlayedPlayCountEvaluation='disabled'

else (played condition_days >= 0)

  if ((played count_equality + played count) <= 0)
    PlayedPlayCountEvaluation = 'Query_Unplayed_Media'

  else if ((played count_equality + played count) > 0)
    PlayedPlayCountEvaluation = 'Query_Played_Media'

  else ((played count_equality + played count) <= 0) and ((played count_equality + played count) > 0)
    PlayedPlayCountEvaluation = 'Query_Both_Played_And_Unplayed_Media'
```
```
if (created condition_days == -1)

  CreatedPlayCountEvaluation='disabled'

else (created condition_days >= 0)

  if ((created count_equality + created count) <= 0)
    CreatedPlayCountEvaluation = 'Query_Unplayed_Media'

  else if ((created count_equality + created count) > 0)
    CreatedPlayCountEvaluation = 'Query_Played_Media'

  else ((created count_equality + created count) <= 0) and ((created count_equality + created count) > 0)
    CreatedPlayCountEvaluation = 'Query_Both_Played_And_Unplayed_Media'
```
```
if (PlayedPlayCountEvaluation == 'disabled') and (CreatedPlayCountEvaluation == 'disabled')
  QueryForPlayedUnplayedBothOrNone = Do_Not_Query_For_This_Media_Type

else if (PlayedPlayCountEvaluation == Query_Unplayed_Media) and (CreatedPlayCountEvaluation == Query_Unplayed_Media)
  QueryForPlayedUnplayedBothOrNone = Query_Unplayed_Media

else if (PlayedPlayCountEvaluation == Query_Played_Media) and (CreatedPlayCountEvaluation == Query_Played_Media)
  QueryForPlayedUnplayedBothOrNone = Query_Played_Media

else if (PlayedPlayCountEvaluation == Query_Unplayed_Media) and (CreatedPlayCountEvaluation == 'disabled')
  QueryForPlayedUnplayedBothOrNone = Query_Unplayed_Media

else if (PlayedPlayCountEvaluation == Query_Played_Media) and (CreatedPlayCountEvaluation == 'disabled')
  QueryForPlayedUnplayedBothOrNone = Query_Played_Media

else if (PlayedPlayCountEvaluation == 'disabled') and (CreatedPlayCountEvaluation == Query_Unplayed_Media)
  QueryForPlayedUnplayedBothOrNone = Query_Unplayed_Media

else if (PlayedPlayCountEvaluation == 'disabled') and (CreatedPlayCountEvaluation == Query_Played_Media)
  QueryForPlayedUnplayedBothOrNone = Query_Played_Media

else
  QueryForPlayedUnplayedBothOrNone = Query_Both_Played_And_Unplayed_Media
```


## Usage

- ```media_item```s returned from the query are evaluated to find the following:
  - ```true``` or ```false```: Was the ```media_item``` played at least played ```condition_days``` ago?
  - ```true``` or ```false```: Does the ```media_item``` meet the played ```count_equality``` and played ```count```?
    - If both are ```true``` the ```media_item``` is added to the _played_items_delete_list_
  - ```true``` or ```false```: Was the ```media_item``` created at least created ```condition_days``` ago?
  - ```true``` or ```false```: Does the ```media_item``` meet the created ```count_equality``` and created ```count```?
    - If both are ```true``` the ```media_item``` is added to the _created_items_delete_list_

- During post-processing:
  - When ```behavioral_control: true```
     - The _created_items_delete_list_ is merged into the _played_items_delete_list_ **before** behavioral_statements are evaluated.
     - This means items found with `created` `filter_statements` may not be deleted
  - When ```behavioral_control: false```
     - The _created_items_delete_list_ is merged into the _played_items_delete_list_ **after** behavioral_statements are evaluated.
     - This means items found with `created` `filter_statements` will be deleted

###
[Additional Information](https://github.com/terrelsa13/MUMC/wiki/Additional_Information) - MUMC extras.