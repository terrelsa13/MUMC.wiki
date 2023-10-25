## Description
- Specify the filter MUMC will use when querying the Emby/Jellyfin server for media_items played a specified time ago.
- Specify the filter MUMC will use when querying the Emby/Jellyfin server for media_items created a specified time ago.

```yaml
basic_settings:
  filter_statements:
    media_type:
      played:
        condition_days:
        count_equality:
        count:
```

```yaml
basic_settings:
  filter_statements:
    media_type:
      created:
        condition_days:
        count_equality:
        count:
        behavioral_control:
```


## Notes
- I am unable to find a way to query [media_items]() the following way:
  - Query for [media_items]() last played before a certain date
  - Query for [media_items]() last played a certain number of days ago
  - Query for [media_items]() created before a certain date
  - Query for [media_items]() create a certain number of days ago
- If someone does know how to do this, please open an issue with examples of the queries used

- Based on what was said above
  - [media_items]() are queried per-user based on their played/unplayed status
  - Then MUMC evaluates each [media_item]() for last played date, created date, and/or played count


## Definitions
```condition_days``` can range from:
  1. -1 - Disabled
  2. 0 thru 730500 - Number of days

-------------

```count_equality``` can be one of the following:
  1. '>'
  2. '<'
  3. '>='
  4. '<='
  5. '=='
  6. 'not <'
  7. 'not >'
  8. 'not <='
  9. 'not >='
  10. 'not =='

-------------

```count``` can range from:
  1. -1 - Disabled
  2. 0 thru 730500 - Number of times played

-------------

```behavioral_control``` is either:
  1. true
  2. false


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

- [media_items]() returned from the query are evaluated to find the following:
  - **True** or **False**: Was the [media_item]() played at least 'played ```condition_days```' ago?
  - **True** or **False**: Does the [media_item]() meet the 'played ```count_equality```' and 'played ```count```'?
    - If both are **True** the [media_item]() is added to the 'delete_the_played_items_list'
  - **True** or **False**: Was the [media_item]() created at least 'created ```condition_days```' ago?
  - **True** or **False**: Does the [media_item]() meet the 'created ```count_equality```' and 'created ```count```'?
    - If both are **True** the [media_item]() is added to the 'delete_the_created_items_list'

- During post-processing:
  - When ```behavioral_control: true```
     - Merge the 'delete_the_created_items_list' into the 'delete_the_played_items_list' **before** [behavioral_statements]() are evaluated.
  - When ```behavioral_control: false```
     - Merge the 'delete_the_created_items_list' into the 'delete_the_played_items_list' **after** [behavioral_statements]() are evaluated.