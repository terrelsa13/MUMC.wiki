# Applies only to >=v5.9.x-beta

## Filter Tags
- **filter_tags** are a combination of [filter_statements](https://github.com/terrelsa13/MUMC/wiki/Played-And-Created-Filter-Statement-Breakdown) and [blacktags/whitetags](https://github.com/terrelsa13/MUMC/wiki/Blacktagging-vs-Whitetagging).
- **filter_tags** use a reserved format to define specific [filter_statements](https://github.com/terrelsa13/MUMC/wiki/Played-And-Created-Filter-Statement-Breakdown).
- **filter_tags** can be used as a substitue to setting the [filter_statement](https://github.com/terrelsa13/MUMC/wiki/Played-And-Created-Filter-Statement-Breakdown) variables.
- **filter_tags** can be added to any combination of the three locations shown below.

#### Location 1 \*RECOMMENDED\*
```yaml
basic_settings:
  filter_tags:
    media_type:
      whitetags: #yaml lists can be over multiple lines like this
      - string
      - string
      - etc...
      - string
      blacktags: [string,string,etc...,string] #yaml lists can also be on one line like this
```

#### Location 2
```yaml
advanced_settings:
  whitetags:
    media_type: [string,string,etc...,string] #yaml lists can also be on one line like this
  blacktags:
    media_type: #yaml lists can be over multiple lines like this
    - string
    - string
    - etc...
    - string
```

#### Location 3
```yaml
advanced_settings:
  whitetags:
    global: #yaml lists can be over multiple lines like this
    - string
    - string
    - etc...
    - string
  blacktags:
    global: [string,string,etc...,string] #yaml lists can also be on one line like this
```

### Played Filter_Tag

- A played **filter_tag** contains the same information as a [played filter_statement](https://github.com/terrelsa13/MUMC/wiki/Played-And-Created-Filter-Statement-Breakdown)

  ```yaml
  basic_settings:
    filter_statements:
      media_type:
        played:
          condition_days: integer
          count_equality: string
          count: integer
  ```

- Formatted horizontally, put into a "string", and seperated by colons `:`, played **filter_tags** look like this:
  
  ```yaml
  played:condition_days:count_equality:count
  ```

- Example played **filter_tags**

  ```yaml
  basic_settings:
    filter_tags:
      media_type:
        whitetags:
        - played:1:<:2
        - played:3:not >=:4
        blacktags: [played:5:==:6,played:7:>=:8]
  ```

### Created Filter_Tag

- A created **filter_tag** contains the same information as a [created filter_statement](https://github.com/terrelsa13/MUMC/wiki/Played-And-Created-Filter-Statement-Breakdown)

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
  
- Formatted horizontally, put into a "string", and seperated by colons `:`, created **filter_tags** look like this:

  ```yaml
  created:condition_days:count_equality:count:behavioral_control
  ```

- Example played **filter_tags**

  ```yaml
  basic_settings:
    filter_tags:
      media_type:
        whitetags:
        - created:9999:<:8:true
        - created:8765:not >=:4:false
        blacktags: [created:55555:==:0:false,created:56789:>=:2:true]
  ```

## Behavioral Tags

- **behavioral_tags** are a combination of [behavioral_statements](https://github.com/terrelsa13/MUMC/wiki/Behavioral-Statement-Breakdown) and [blacktags/whitetags](https://github.com/terrelsa13/MUMC/wiki/Blacktagging-vs-Whitetagging).
- **behavioral_tags** are the optional [behavioral_statements](https://github.com/terrelsa13/MUMC/wiki/Behavioral-Statement-Breakdown) for each **filter_tag**.
- **behavioral_tags** are defined using the the **filter_tag**.
- **behavioral_tags** use the same format as [behavioral_statements](https://github.com/terrelsa13/MUMC/wiki/Behavioral-Statement-Breakdown).
- **behavioral_tags** can be used as a substitute to setting the [behavioral_statement](https://github.com/terrelsa13/MUMC/wiki/Behavioral-Statement-Breakdown) variables.
- **behavioral_tags** with matching whitetags have a higher priority than **behavioral_tags** with matching blacktags
- **behavioral_tags** have a higher priority than their **normal_tag** siblings.
- **behavioral_tags** can be individually configured to have (or not have [default]) a higher priority than favorites, with the `high_priority` variable.
- **behavioral_tag** priority amongst their sibling **behavioral_tags**, is determined by their relative position in the configuration file.
   - Higher relative position means higher priority.
- Setting `high_priority: true` for a lower priority **behavioral_tag** will give it the highest priority.
   - Higher than favorites.
   - Higher than all other tags.
- If a **filter_tag** does not have a matching **behavioral_tag**, the configured (or [default]) blacktag/whitetag [behavioral_statement](https://github.com/terrelsa13/MUMC/wiki/Behavioral-Statement-Breakdown) will be used.

### Played Behavioral Tag

- A **played behavioral_tag** contains the same information as a [behavioral_statement](https://github.com/terrelsa13/MUMC/wiki/Behavioral-Statement-Breakdown); plus a `high_priority` variable to control if it has a higher or lower priority than favorites.

  ```yaml
  advanced_settings:
    behavioral_statements:
      media_type:
        conditional_behavior:
          action: string
          user_conditional: string
          played_conditional: string
          action_control: integer
          dynamic_behavior: boolean
  ```

- Example formatted for a **played behavioral_tag**, looks like this:

  ```yaml
  advanced_settings:
    behavioral_tags:
      media_type:
        played:1:<:2:
          action: delete
          user_conditional: all
          played_conditional: any
          action_control: 3
          dynamic_behavior: true
          high_priority: false
        played:7:>=:8:
          action: keep
          user_conditional: all
          played_conditional: all
          action_control: 5
          dynamic_behavior: false
          high_priority: true
  ```

### Created Behavioral Tag

- A **created behavioral_tag** contains the same information as a [behavioral_statement](https://github.com/terrelsa13/MUMC/wiki/Behavioral-Statement-Breakdown); plus a `high_priority` variable to control if it has a higher or lower priority than favorites.

  ```yaml
    advanced_settings:
      behavioral_statements:
        media_type:
          conditional_behavior:
            action: string
            user_conditional: string
            played_conditional: string
            action_control: integer
            dynamic_behavior: boolean
  ```

- Example formatted for a **created behavioral_tag**, looks like this:

  ```yaml
  advanced_settings:
    behavioral_tags:
      media_type:
        created:9999:<:8:true:
          action: keep
          user_conditional: all
          played_conditional: any
          action_control: 3
          dynamic_behavior: true
          high_priority: false
        created:56789:>=:2:true:
          action: delete
          user_conditional: all
          played_conditional: all
          action_control: 5
          dynamic_behavior: false
          high_priority: true
  ```

###
[Additional Information](https://github.com/terrelsa13/MUMC/wiki/Additional_Information) - MUMC extras.