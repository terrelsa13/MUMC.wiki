# Action Control:
Specify the [action]() MUMC will take when ([user_conditional]() ```and``` [played_conditional]()) are True/False

```yaml
advance_settings:
  behavioral_statements:
    media_type:
      conditional_behavior:
       action:
       user_conditional:
       played_conditional:
       action_control:
```

# Reminder:
[conditional_behaviors]() can be any of the following:
  1. favorite
  2. whitetag
  3. blacktag
  4. whitelist
  5. blacklist

## This would evaluate as ```True```:
- [media_item]() meets the [conditional_behaviors]() for all [monitored_users]() and
- The ```count``` and ```count equality``` of the played [filter_statement]() is true for all [monitored_users]() and
- The ```count``` and ```count equality``` of the created [filter_statement]() is true for all [monitored_users]()

```yaml
advance_settings:
  behavioral_statements:
    media_type:
      conditional_behavior:
       action: delete
       user_conditional: all
       played_conditional: all_all
       action_control: 
```
### action_control: 0
- No action taken on True; No action taken on False (disabled)
  - No action taken on media_item
    - If media_item is in the delete list; it will remain in the delete list
    - If media_item is not in the delete list; it will remain not in the delete list
### action_control: 1
- No action taken on True; Action taken on False
  - No action taken on media_item
    - If media_item is in the delete list; it will remain in the delete list
    - If media_item is not in the delete list; it will remain not in the delete list
### action_control: 2
- No action taken on True; Opposite action taken on False
  - No action taken on media_item
    - If media_item is in the delete list; it will remain in the delete list
    - If media_item is not in the delete list; it will remain not in the delete list
### action_control: 3
- Action taken on True; No action taken on False (recommended)
  - media_item is added to the delete list
### action_control: 4
- Action taken on True; Action taken on False
  - media_item is added to the delete list
### action_control: 5
- Action taken on True; Opposite action taken on False (recommended)
  - media_item is added to the delete list
### action_control: 6
- Opposite action taken on True; No action taken on False
  - media_item is removed from the delete list
### action_control: 7
- Opposite action taken on True; Action taken on False
  - media_item is removed from the delete list
### action_control: 8
- Opposite action taken on True; Opposite action taken on False
  - media_item is removed from the delete list

## This would evaluate as ```False```:
- [media_item]() does not meet the [conditional_behaviors]() for all [monitored_users]() and/or
- The ```count``` and ```count equality``` of the played [filter_statement]() is not true for all [monitored_users]() and/or
- The ```count``` and ```count equality``` of the created [filter_statement]() is not true for all [monitored_users]()
```yaml
advance_settings:
  behavioral_statements:
    media_type:
      conditional_behavior:
       action: delete
       user_conditional: all
       played_conditional: all_all
       action_control: 
```
### action_control: 0
- No action taken on True; No action taken on False (disabled)
  - No action taken on media_item
    - If media_item is in the delete list; it will remain in the delete list
    - If media_item is not in the delete list; it will remain not in the delete list
### action_control: 1
- No action taken on True; Action taken on False
  - media_item is added to the delete list
### action_control: 2
- No action taken on True; Opposite action taken on False
  - media_item is removed from the delete list
### action_control: 3
- Action taken on True; No action taken on False (recommended)
  - No action taken on media_item
    - If media_item is in the delete list; it will remain in the delete list
    - If media_item is not in the delete list; it will remain not in the delete list
### action_control: 4
- Action taken on True; Action taken on False
  - media_item is added to the delete list
### action_control: 5
- Action taken on True; Opposite action taken on False (recommended)
  - media_item is removed from the delete list
### action_control: 6
- Opposite action taken on True; No action taken on False
  - No action taken on media_item
    - If media_item is in the delete list; it will remain in the delete list
    - If media_item is not in the delete list; it will remain not in the delete list
### action_control: 7
- Opposite action taken on True; Action taken on False
  - media_item is added to the delete list
### action_control: 8
- Opposite action taken on True; Opposite action taken on False
  - media_item is removed from the delete list

## This would evaluate as ```True```:
- [media_item]() meets the [conditional_behaviors]() for all [monitored_users]() and
- The ```count``` and ```count equality``` of the played [filter_statement]() is true for at least one [monitored_users]() and
- The ```count``` and ```count equality``` of the created [filter_statement]() is true for at least one [monitored_users]()
```yaml
advance_settings:
  behavioral_statements:
    media_type:
      conditional_behavior:
       action: delete
       user_conditional: all
       played_conditional: any_any
       action_control: 
```
### action_control: 0
- No action taken on True; No action taken on False (disabled)
  - No action taken on media_item
    - If media_item is in the delete list; it will remain in the delete list
    - If media_item is not in the delete list; it will remain not in the delete list
### action_control: 1
- No action taken on True; Action taken on False
  - No action taken on media_item
    - If media_item is in the delete list; it will remain in the delete list
    - If media_item is not in the delete list; it will remain not in the delete list
### action_control: 2
- No action taken on True; Opposite action taken on False
  - No action taken on media_item
    - If media_item is in the delete list; it will remain in the delete list
    - If media_item is not in the delete list; it will remain not in the delete list
### action_control: 3
- Action taken on True; No action taken on False (recommended)
  - media_item is added to the delete list
### action_control: 4
- Action taken on True; Action taken on False
  - media_item is added to the delete list
### action_control: 5
- Action taken on True; Opposite action taken on False (recommended)
  - media_item is added to the delete list
### action_control: 6
- Opposite action taken on True; No action taken on False
  - media_item is removed from the delete list
## action_control: 7
- Opposite action taken on True; Action taken on False
  - media_item is removed from the delete list
### action_control: 8
- Opposite action taken on True; Opposite action taken on False
  - media_item is removed from the delete list

## [media_item]() does not meet the [conditional_behaviors]() for all [monitored_users]() and ([user_conditional]() ```and``` [played_conditional]()) is not true for at least one [monitored_user]()
- This would evaluate as ```False```
## This would evaluate as ```False```:
- [media_item]() does not meet the [conditional_behaviors]() for all [monitored_users]() and/or
- The ```count``` and ```count equality``` of the played [filter_statement]() is not true for at least one [monitored_users]() and/or
- The ```count``` and ```count equality``` of the created [filter_statement]() is not true for at least one [monitored_users]()
```yaml
advance_settings:
  behavioral_statements:
    media_type:
      conditional_behavior:
       action: delete
       user_conditional: all
       played_conditional: any_any
       action_control: 
```
### action_control: 0
- No action taken on True; No action taken on False (disabled)
  - No action taken on media_item
    - If media_item is in the delete list; it will remain in the delete list
    - If media_item is not in the delete list; it will remain not in the delete list
 ### action_control: 1
 - No action taken on True; Action taken on False
  - media_item is added to the delete list
### action_control: 2
- No action taken on True; Opposite action taken on False
  - media_item is removed from the delete list
### action_control: 3
- Action taken on True; No action taken on False (recommended)
  - No action taken on media_item
    - If media_item is in the delete list; it will remain in the delete list
    - If media_item is not in the delete list; it will remain not in the delete list
### action_control: 4
- Action taken on True; Action taken on False
  - media_item is added to the delete list
### action_control: 5
- Action taken on True; Opposite action taken on False (recommended)
  - media_item is removed from the delete list
### action_control: 6
- Opposite action taken on True; No action taken on False
  - No action taken on media_item
    - If media_item is in the delete list; it will remain in the delete list
    - If media_item is not in the delete list; it will remain not in the delete list
### action_control: 7
- Opposite action taken on True; Action taken on False
  - media_item is added to the delete list
### action_control: 8
- Opposite action taken on True; Opposite action taken on False
  - media_item is removed from the delete list

- ['delete', 'any', 'any', Z]
- media_item..
  - is favorited by at least one monitored user
  - and
  - meets the played_filter for at least one monitored user.
  - action_control: 0 - No action taken on True; No action taken on False (disabled)
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 1 - No action taken on True; Action taken on False
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 2 - No action taken on True; Opposite action taken on False
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 3 - Action taken on True; No action taken on False (recommended)
    - media_item is added to the delete list
  - action_control: 4 - Action taken on True; Action taken on False
    - media_item is added to the delete list
  - action_control: 5 - Action taken on True; Opposite action taken on False (recommended)
    - media_item is added to the delete list
  - action_control: 6 - Opposite action taken on True; No action taken on False
    - media_item is removed from the delete list
  - action_control: 7 - Opposite action taken on True; Action taken on False
    - media_item is removed from the delete list
  - action_control: 8 - Opposite action taken on True; Opposite action taken on False
    - media_item is removed from the delete list
- media_item..
  - is not favorited by at least one monitored user
  - or
  - does not meet the played_filter for at least one monitored user.
  - action_control: 0 - No action taken on True; No action taken on False (disabled)
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 1 - No action taken on True; Action taken on False
    - media_item is added to the delete list
  - action_control: 2 - No action taken on True; Opposite action taken on False
    - media_item is removed from the delete list
  - action_control: 3 - Action taken on True; No action taken on False (recommended)
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 4 - Action taken on True; Action taken on False
    - media_item is added to the delete list
  - action_control: 5 - Action taken on True; Opposite action taken on False (recommended)
    - media_item is removed from the delete list
  - action_control: 6 - Opposite action taken on True; No action taken on False
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 7 - Opposite action taken on True; Action taken on False
    - media_item is added to the delete list
  - action_control: 8 - Opposite action taken on True; Opposite action taken on False
    - media_item is removed from the delete list

- ['delete', 'any', 'all', Z]
- media_item..
  - is favorited by at least one monitored user
  - and
  - meets the played_filter for all monitored users.
  - action_control: 0 - No action taken on True; No action taken on False (disabled)
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 1 - No action taken on True; Action taken on False
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 2 - No action taken on True; Opposite action taken on False
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 3 - Action taken on True; No action taken on False (recommended)
    - media_item is added to the delete list
  - action_control: 4 - Action taken on True; Action taken on False
    - media_item is added to the delete list
  - action_control: 5 - Action taken on True; Opposite action taken on False (recommended)
    - media_item is added to the delete list
  - action_control: 6 - Opposite action taken on True; No action taken on False
    - media_item is removed from the delete list
  - action_control: 7 - Opposite action taken on True; Action taken on False
    - media_item is removed from the delete list
  - action_control: 8 - Opposite action taken on True; Opposite action taken on False
    - media_item is removed from the delete list
- media_item..
  - is not favorited by at least one monitored user
  - or
  - does not meet the played_filter for all monitored users.
  - action_control: 0 - No action taken on True; No action taken on False (disabled)
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 1 - No action taken on True; Action taken on False
    - media_item is added to the delete list
  - action_control: 2 - No action taken on True; Opposite action taken on False
    - media_item is removed from the delete list
  - action_control: 3 - Action taken on True; No action taken on False (recommended)
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 4 - Action taken on True; Action taken on False
    - media_item is added to the delete list
  - action_control: 5 - Action taken on True; Opposite action taken on False (recommended)
    - media_item is removed from the delete list
  - action_control: 6 - Opposite action taken on True; No action taken on False
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 7 - Opposite action taken on True; Action taken on False
    - media_item is added to the delete list
  - action_control: 8 - Opposite action taken on True; Opposite action taken on False
    - media_item is removed from the delete list

- ['keep', 'all', 'all', Z]
- media_item..
  - is favorited by all monitored users
  - and
  - meets the played_filter for all monitored users.
  - action_control: 0 - No action taken on True; No action taken on False (disabled)
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 1 - No action taken on True; Action taken on False
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 2 - No action taken on True; Opposite action taken on False
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 3 - Action taken on True; No action taken on False (recommended)
    - media_item is removed from the delete list
  - action_control: 4 - Action taken on True; Action taken on False
    - media_item is removed from the delete list
  - action_control: 5 - Action taken on True; Opposite action taken on False (recommended)
    - media_item is removed from the delete list
  - action_control: 6 - Opposite action taken on True; No action taken on False
    - media_item is added to the delete list
  - action_control: 7 - Opposite action taken on True; Action taken on False
    - media_item is added to the delete list
  - action_control: 8 - Opposite action taken on True; Opposite action taken on False
    - media_item is added to the delete list
- media_item..
  - is not favorited by all monitored users
  - or
  - does not meet the played_filter for all monitored users.
  - action_control: 0 - No action taken on True; No action taken on False (disabled)
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 1 - No action taken on True; Action taken on False
    - media_item is added to the delete list
  - action_control: 2 - No action taken on True; Opposite action taken on False
    - media_item is removed from the delete list
  - action_control: 3 - Action taken on True; No action taken on False (recommended)
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 4 - Action taken on True; Action taken on False
    - media_item is added to the delete list
  - action_control: 5 - Action taken on True; Opposite action taken on False (recommended)
    - media_item is removed from the delete list
  - action_control: 6 - Opposite action taken on True; No action taken on False
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 7 - Opposite action taken on True; Action taken on False
    - media_item is removed from the delete list
  - action_control: 8 - Opposite action taken on True; Opposite action taken on False
    - media_item is added to the delete list

- ['keep', 'all', 'any', Z]
- media_item..
  - is favorited by all monitored users
  - and
  - meets the played_filter for at least one monitored user.
  - action_control: 0 - No action taken on True; No action taken on False (disabled)
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 1 - No action taken on True; Action taken on False
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 2 - No action taken on True; Opposite action taken on False
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 3 - Action taken on True; No action taken on False (recommended)
    - media_item is removed from the delete list
  - action_control: 4 - Action taken on True; Action taken on False
    - media_item is removed from the delete list
  - action_control: 5 - Action taken on True; Opposite action taken on False (recommended)
    - media_item is removed from the delete list
  - action_control: 6 - Opposite action taken on True; No action taken on False
    - media_item is added to the delete list
  - action_control: 7 - Opposite action taken on True; Action taken on False
    - media_item is added to the delete list
  - action_control: 8 - Opposite action taken on True; Opposite action taken on False
    - media_item is added to the delete list
- media_item..
  - is not favorited by all monitored users
  - or
  - does not meet the played_filter for at least one monitored user.
  - action_control: 0 - No action taken on True; No action taken on False (disabled)
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 1 - No action taken on True; Action taken on False
    - media_item is added to the delete list
  - action_control: 2 - No action taken on True; Opposite action taken on False
    - media_item is removed from the delete list
  - action_control: 3 - Action taken on True; No action taken on False (recommended)
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 4 - Action taken on True; Action taken on False
    - media_item is added to the delete list
  - action_control: 5 - Action taken on True; Opposite action taken on False (recommended)
    - media_item is removed from the delete list
  - action_control: 6 - Opposite action taken on True; No action taken on False
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 7 - Opposite action taken on True; Action taken on False
    - media_item is removed from the delete list
  - action_control: 8 - Opposite action taken on True; Opposite action taken on False
    - media_item is added to the delete list

- ['keep', 'any', 'any', Z]
- media_item..
  - is favorited by at least one monitored user
  - and
  - meets the played_filter for at least one monitored user.
  - action_control: 0 - No action taken on True; No action taken on False (disabled)
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 1 - No action taken on True; Action taken on False
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 2 - No action taken on True; Opposite action taken on False
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 3 - Action taken on True; No action taken on False (recommended)
    - media_item is removed from the delete list
  - action_control: 4 - Action taken on True; Action taken on False
    - media_item is removed from the delete list
  - action_control: 5 - Action taken on True; Opposite action taken on False (recommended)
    - media_item is removed from the delete list
  - action_control: 6 - Opposite action taken on True; No action taken on False
    - media_item is added to the delete list
  - action_control: 7 - Opposite action taken on True; Action taken on False
    - media_item is added to the delete list
  - action_control: 8 - Opposite action taken on True; Opposite action taken on False
    - media_item is added to the delete list
- media_item..
  - is not favorited by at least one monitored user
  - or
  - does not meet the played_filter for at least one monitored user.
  - action_control: 0 - No action taken on True; No action taken on False (disabled)
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 1 - No action taken on True; Action taken on False
    - media_item is added to the delete list
  - action_control: 2 - No action taken on True; Opposite action taken on False
    - media_item is removed from the delete list
  - action_control: 3 - Action taken on True; No action taken on False (recommended)
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 4 - Action taken on True; Action taken on False
    - media_item is added to the delete list
  - action_control: 5 - Action taken on True; Opposite action taken on False (recommended)
    - media_item is removed from the delete list
  - action_control: 6 - Opposite action taken on True; No action taken on False
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 7 - Opposite action taken on True; Action taken on False
    - media_item is removed from the delete list
  - action_control: 8 - Opposite action taken on True; Opposite action taken on False
    - media_item is added to the delete list

- ['keep', 'any', 'all', Z]
- media_item..
  - is favorited by at least one monitored user
  - and
  - meets the played_filter for all monitored users.
  - action_control: 0 - No action taken on True; No action taken on False (disabled)
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 1 - No action taken on True; Action taken on False
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 2 - No action taken on True; Opposite action taken on False
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 3 - Action taken on True; No action taken on False (recommended)
    - media_item is removed from the delete list
  - action_control: 4 - Action taken on True; Action taken on False
    - media_item is removed from the delete list
  - action_control: 5 - Action taken on True; Opposite action taken on False (recommended)
    - media_item is removed from the delete list
  - action_control: 6 - Opposite action taken on True; No action taken on False
    - media_item is added to the delete list
  - action_control: 7 - Opposite action taken on True; Action taken on False
    - media_item is added to the delete list
  - action_control: 8 - Opposite action taken on True; Opposite action taken on False
    - media_item is added to the delete list
- media_item..
  - is not favorited by at least one monitored user
  - or
  - does not meet the played_filter for all monitored users.
  - action_control: 0 - No action taken on True; No action taken on False (disabled)
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 1 - No action taken on True; Action taken on False
    - media_item is added to the delete list
  - action_control: 2 - No action taken on True; Opposite action taken on False
    - media_item is removed from the delete list
  - action_control: 3 - Action taken on True; No action taken on False (recommended)
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 4 - Action taken on True; Action taken on False
    - media_item is added to the delete list
  - action_control: 5 - Action taken on True; Opposite action taken on False (recommended)
    - media_item is removed from the delete list
  - action_control: 6 - Opposite action taken on True; No action taken on False
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 7 - Opposite action taken on True; Action taken on False
    - media_item is removed from the delete list
  - action_control: 8 - Opposite action taken on True; Opposite action taken on False
    - media_item is added to the delete list

- ['delete', 'all', 'ignore', Z]
- media_item..
  - is favorited by all monitored users.
  - played_filter is ignored.
  - action_control: 0 - No action taken on True; No action taken on False (disabled)
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 1 - No action taken on True; Action taken on False
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 2 - No action taken on True; Opposite action taken on False
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 3 - Action taken on True; No action taken on False (recommended)
    - media_item is added to the delete list
  - action_control: 4 - Action taken on True; Action taken on False
    - media_item is added to the delete list
  - action_control: 5 - Action taken on True; Opposite action taken on False (recommended)
    - media_item is added to the delete list
  - action_control: 6 - Opposite action taken on True; No action taken on False
    - media_item is removed from the delete list
  - action_control: 7 - Opposite action taken on True; Action taken on False
    - media_item is removed from the delete list
  - action_control: 8 - Opposite action taken on True; Opposite action taken on False
    - media_item is removed from the delete list
- media_item..
  - is not favorited by all monitored users.
  - played_filter is ignored.
  - action_control: 0 - No action taken on True; No action taken on False (disabled)
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 1 - No action taken on True; Action taken on False
    - media_item is added to the delete list
  - action_control: 2 - No action taken on True; Opposite action taken on False
    - media_item is removed from the delete list
  - action_control: 3 - Action taken on True; No action taken on False (recommended)
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 4 - Action taken on True; Action taken on False
    - media_item is added to the delete list
  - action_control: 5 - Action taken on True; Opposite action taken on False (recommended)
    - media_item is removed from the delete list
  - action_control: 6 - Opposite action taken on True; No action taken on False
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 7 - Opposite action taken on True; Action taken on False
    - media_item is added to the delete list
  - action_control: 8 - Opposite action taken on True; Opposite action taken on False
    - media_item is removed from the delete list

- ['delete', 'any', 'ignore', Z]
- media_item..
  - is favorited by at least one monitored user.
  - played_filter is ignored.
  - action_control: 0 - No action taken on True; No action taken on False (disabled)
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 1 - No action taken on True; Action taken on False
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 2 - No action taken on True; Opposite action taken on False
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 3 - Action taken on True; No action taken on False (recommended)
    - media_item is added to the delete list
  - action_control: 4 - Action taken on True; Action taken on False
    - media_item is added to the delete list
  - action_control: 5 - Action taken on True; Opposite action taken on False (recommended)
    - media_item is added to the delete list
  - action_control: 6 - Opposite action taken on True; No action taken on False
    - media_item is removed from the delete list
  - action_control: 7 - Opposite action taken on True; Action taken on False
    - media_item is removed from the delete list
  - action_control: 8 - Opposite action taken on True; Opposite action taken on False
    - media_item is removed from the delete list
- media_item..
  - is not favorited by at least one monitored user.
  - played_filter is ignored.
  - action_control: 0 - No action taken on True; No action taken on False (disabled)
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 1 - No action taken on True; Action taken on False
    - media_item is added to the delete list
  - action_control: 2 - No action taken on True; Opposite action taken on False
    - media_item is removed from the delete list
  - action_control: 3 - Action taken on True; No action taken on False (recommended)
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 4 - Action taken on True; Action taken on False
    - media_item is added to the delete list
  - action_control: 5 - Action taken on True; Opposite action taken on False (recommended)
    - media_item is removed from the delete list
  - action_control: 6 - Opposite action taken on True; No action taken on False
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 7 - Opposite action taken on True; Action taken on False
    - media_item is added to the delete list
  - action_control: 8 - Opposite action taken on True; Opposite action taken on False
    - media_item is removed from the delete list

- ['keep', 'all', 'ignore', Z]
- media_item..
  - is favorited by all monitored users.
  - played_filter is ignored.
  - action_control: 0 - No action taken on True; No action taken on False (disabled)
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 1 - No action taken on True; Action taken on False
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 2 - No action taken on True; Opposite action taken on False
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 3 - Action taken on True; No action taken on False (recommended)
    - media_item is removed from the delete list
  - action_control: 4 - Action taken on True; Action taken on False
    - media_item is removed from the delete list
  - action_control: 5 - Action taken on True; Opposite action taken on False (recommended)
    - media_item is removed from the delete list
  - action_control: 6 - Opposite action taken on True; No action taken on False
    - media_item is added to the delete list
  - action_control: 7 - Opposite action taken on True; Action taken on False
    - media_item is added to the delete list
  - action_control: 8 - Opposite action taken on True; Opposite action taken on False
    - media_item is added to the delete list
- media_item..
  - is not favorited by all monitored users.
  - played_filter is ignored.
  - action_control: 0 - No action taken on True; No action taken on False (disabled)
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 1 - No action taken on True; Action taken on False
    - media_item is added to the delete list
  - action_control: 2 - No action taken on True; Opposite action taken on False
    - media_item is removed from the delete list
  - action_control: 3 - Action taken on True; No action taken on False (recommended)
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 4 - Action taken on True; Action taken on False
    - media_item is added to the delete list
  - action_control: 5 - Action taken on True; Opposite action taken on False (recommended)
    - media_item is removed from the delete list
  - action_control: 6 - Opposite action taken on True; No action taken on False
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 7 - Opposite action taken on True; Action taken on False
    - media_item is removed from the delete list
  - action_control: 8 - Opposite action taken on True; Opposite action taken on False
    - media_item is added to the delete list

- ['keep', 'any', 'ignore', Z]
- media_item..
  - is favorited by at least one monitored user.
  - played_filter ignored.
  - action_control: 0 - No action taken on True; No action taken on False (disabled)
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 1 - No action taken on True; Action taken on False
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 2 - No action taken on True; Opposite action taken on False
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 3 - Action taken on True; No action taken on False (recommended)
    - media_item is removed from the delete list
  - action_control: 4 - Action taken on True; Action taken on False
    - media_item is removed from the delete list
  - action_control: 5 - Action taken on True; Opposite action taken on False (recommended)
    - media_item is removed from the delete list
  - action_control: 6 - Opposite action taken on True; No action taken on False
    - media_item is added to the delete list
  - action_control: 7 - Opposite action taken on True; Action taken on False
    - media_item is added to the delete list
  - action_control: 8 - Opposite action taken on True; Opposite action taken on False
    - media_item is added to the delete list
- media_item..
  - is not favorited by at least one monitored user.
  - action_control: 0 - No action taken on True; No action taken on False (disabled)
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 1 - No action taken on True; Action taken on False
    - media_item is added to the delete list
  - action_control: 2 - No action taken on True; Opposite action taken on False
    - media_item is removed from the delete list
  - action_control: 3 - Action taken on True; No action taken on False (recommended)
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 4 - Action taken on True; Action taken on False
    - media_item is added to the delete list
  - action_control: 5 - Action taken on True; Opposite action taken on False (recommended)
    - media_item is removed from the delete list
  - action_control: 6 - Opposite action taken on True; No action taken on False
    - No action taken on media_item
      - If media_item is in the delete list; it will remain in the delete list
      - If media_item is not in the delete list; it will remain not in the delete list
  - action_control: 7 - Opposite action taken on True; Action taken on False
    - media_item is removed from the delete list
  - action_control: 8 - Opposite action taken on True; Opposite action taken on False
    - media_item is added to the delete list