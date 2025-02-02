# Full Configuration Example
* These are all configuration variables MUMC recognizes and their default values.
   * Configuration files generated with a version of MUMC `<` [v5.8.0-beta](https://github.com/terrelsa13/MUMC/releases) will look like this.
* Use the [Configuration Tree](https://github.com/terrelsa13/MUMC/wiki/Configuration_Tree) to get details about each variable.

###

```yaml
---
version: 5.0.0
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
    audio:
      played:
        condition_days: -1
        count_equality: '>='
        count: 1
      created:
        condition_days: -1
        count_equality: '>='
        count: 1
        behavioral_control: true
    audiobook:
      played:
        condition_days: -1
        count_equality: '>='
        count: 1
      created:
        condition_days: -1
        count_equality: '>='
        count: 1
        behavioral_control: true
  filter_tags:
    movie:
      whitetags:
      - played:21:<=:1
      blacktags: [created:9998:<:8:true]
    episode:
      whitetags: [played:22:<:2]
      blacktags:
      - created:9997:<:7:false
    audio:
      whitetags:
      - played:23:<:3
      blacktags: [created:9996:<:6:false]
    audiobook:
      whitetags: [played:24:<:4]
      blacktags:
      - created:9995:<:5:true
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
          favorited: true
          whitetagged: false
          blacktagged: true
          played: true
    episode:
      query_filter:
        whitelisted:
          favorited: false
          whitetagged: false
          blacktagged: true
          played: false
        blacklisted:
          favorited: true
          whitetagged: false
          blacktagged: true
          played: true
    audio:
      query_filter:
        whitelisted:
          favorited: false
          whitetagged: false
          blacktagged: true
          played: false
        blacklisted:
          favorited: true
          whitetagged: false
          blacktagged: true
          played: true
    audiobook:
      query_filter:
        whitelisted:
          favorited: false
          whitetagged: false
          blacktagged: true
          played: false
        blacklisted:
          favorited: true
          whitetagged: false
          blacktagged: true
          played: true
  behavioral_statements:
    movie:
      favorited:
        action: keep
        user_conditional: any
        played_conditional: ignore
        action_control: 3
        dynamic_behavior: false
        extra:
          genre: 0
          library_genre: 0
      whitetagged:
        action: keep
        user_conditional: all
        played_conditional: ignore
        action_control: 0
        dynamic_behavior: false
      blacktagged:
        action: delete
        user_conditional: all
        played_conditional: any_played
        action_control: 0
        dynamic_behavior: false
      whitelisted:
        action: keep
        user_conditional: any
        played_conditional: ignore
        action_control: 3
        dynamic_behavior: false
      blacklisted:
        action: delete
        user_conditional: any
        played_conditional: any_played
        action_control: 3
        dynamic_behavior: false
    episode:
      favorited:
        action: keep
        user_conditional: any
        played_conditional: ignore
        action_control: 3
        dynamic_behavior: false
        extra:
          genre: 0
          season_genre: 0
          series_genre: 0
          library_genre: 0
          studio_network: 0
          studio_network_genre: 0
      whitetagged:
        action: keep
        user_conditional: all
        played_conditional: ignore
        action_control: 0
        dynamic_behavior: false
      blacktagged:
        action: delete
        user_conditional: all
        played_conditional: any_played
        action_control: 0
        dynamic_behavior: false
      whitelisted:
        action: keep
        user_conditional: any
        played_conditional: ignore
        action_control: 3
        dynamic_behavior: false
      blacklisted:
        action: delete
        user_conditional: any
        played_conditional: any_played
        action_control: 3
        dynamic_behavior: false
    audio:
      favorited:
        action: keep
        user_conditional: any
        played_conditional: ignore
        action_control: 3
        dynamic_behavior: false
        extra:
          genre: 0
          album_genre: 0
          library_genre: 0
          track_artist: 0
          album_artist: 0
      whitetagged:
        action: keep
        user_conditional: all
        played_conditional: ignore
        action_control: 0
        dynamic_behavior: false
      blacktagged:
        action: delete
        user_conditional: all
        played_conditional: any_played
        action_control: 0
        dynamic_behavior: false
      whitelisted:
        action: keep
        user_conditional: any
        played_conditional: ignore
        action_control: 3
        dynamic_behavior: false
      blacklisted:
        action: delete
        user_conditional: any
        played_conditional: any_played
        action_control: 3
        dynamic_behavior: false
    audiobook:
      favorited:
        action: keep
        user_conditional: any
        played_conditional: ignore
        action_control: 3
        dynamic_behavior: false
        extra:
          genre: 0
          audiobook_genre: 0
          library_genre: 0
          track_author: 0
          author: 0
          library_author: 0
      whitetagged:
        action: keep
        user_conditional: all
        played_conditional: ignore
        action_control: 0
        dynamic_behavior: false
      blacktagged:
        action: delete
        user_conditional: all
        played_conditional: any_played
        action_control: 0
        dynamic_behavior: false
      whitelisted:
        action: keep
        user_conditional: any
        played_conditional: ignore
        action_control: 3
        dynamic_behavior: false
      blacklisted:
        action: delete
        user_conditional: any
        played_conditional: any_played
        action_control: 3
        dynamic_behavior: false
  behavioral_tags:
    movie:
      played:21:<=:1:
        action: delete
        user_conditional: all
        played_conditional: ignore
        action_control: 0
        dynamic_behavior: false
      created:9998:<:8:true:
        action: keep
        user_conditional: all
        played_conditional: ignore
        action_control: 0
        dynamic_behavior: false
    episode:
      played:22:<:2:
        action: delete
        user_conditional: all
        played_conditional: ignore
        action_control: 0
        dynamic_behavior: false
      created:9997:<:7:false:
        action: keep
        user_conditional: all
        played_conditional: ignore
        action_control: 0
        dynamic_behavior: false
    audio:
      played:23:<:3:
        action: delete
        user_conditional: all
        played_conditional: ignore
        action_control: 0
        dynamic_behavior: false
      created:9996:<:6:false:
        action: keep
        user_conditional: all
        played_conditional: ignore
        action_control: 0
        dynamic_behavior: false
    audiobook:
      played:24:<:4:
        action: delete
        user_conditional: all
        played_conditional: ignore
        action_control: 0
        dynamic_behavior: false
      created:9995:<:5:true:
        action: keep
        user_conditional: all
        played_conditional: ignore
        action_control: 0
        dynamic_behavior: false
  whitetags:
    global: [global,whitetags,go,here]
    movie:
    - movie
    - specific
    - whitetags
    - go
    - here
    episode: [series,season,episode,specific,whitetags,go,here]
    audio:
    - audio
    - specific
    - whitetags
    - go
    - here
    audiobook: [audiobook,specific,whitetags,go,here]
  blacktags:
    global:
    - global
    - blacktags
    - go
    - here
    movie: [movie,specific,blacktags,go,here]
    episode:
    - series
    - season
    - episode
    - specific
    - blacktags
    - go
    - here
    audio: [audio,specific,blacktags,go,here]
    audiobook:
    - audiobook
    - specific
    - blacktags
    - go
    - here
  delete_empty_folders:
    episode:
      season: false
      series: false
  episode_control:
    minimum_episodes: 0
    minimum_played_episodes: 0
    minimum_episodes_behavior: Max Played Min Unplayed
    series_ended:
      delete_episodes: false
  radarr:
    movie:
      unmonitor: true
      remove: false
  sonarr:
    series:
      unmonitor: true
      remove: false
    episode:
      unmonitor: true
  trakt_fix:
    set_missing_last_played_date:
      movie: true
      episode: true
      audio: true
      audiobook: true
  console_controls:
    headers:
      script:
        show: true
        formatting:
          font:
            color: ''
            style: ''
          background:
            color: ''
      user:
        show: true
        formatting:
          font:
            color: ''
            style: ''
          background:
            color: ''
      summary:
        show: true
        formatting:
          font:
            color: ''
            style: ''
          background:
            color: ''
    footers:
      script:
        show: true
        formatting:
          font:
            color: ''
            style: ''
          background:
            color: ''
    warnings:
      script:
        show: true
        formatting:
          font:
            color: ''
            style: ''
          background:
            color: ''
    movie:
      delete:
        show: true
        formatting:
          font:
            color: ''
            style: ''
          background:
            color: ''
      keep:
        show: true
        formatting:
          font:
            color: ''
            style: ''
          background:
            color: ''
      post_processing:
        show: true
        formatting:
          font:
            color: ''
            style: ''
          background:
            color: ''
      summary:
        show: true
        formatting:
          font:
            color: ''
            style: ''
          background:
            color: ''
    episode:
      delete:
        show: true
        formatting:
          font:
            color: ''
            style: ''
          background:
            color: ''
      keep:
        show: true
        formatting:
          font:
            color: ''
            style: ''
          background:
            color: ''
      post_processing:
        show: true
        formatting:
          font:
            color: ''
            style: ''
          background:
            color: ''
      summary:
        show: true
        formatting:
          font:
            color: ''
            style: ''
          background:
            color: ''
    audio:
      delete:
        show: true
        formatting:
          font:
            color: ''
            style: ''
          background:
            color: ''
      keep:
        show: true
        formatting:
          font:
            color: ''
            style: ''
          background:
            color: ''
      post_processing:
        show: true
        formatting:
          font:
            color: ''
            style: ''
          background:
            color: ''
      summary:
        show: true
        formatting:
          font:
            color: ''
            style: ''
          background:
            color: ''
    audiobook:
      delete:
        show: true
        formatting:
          font:
            color: ''
            style: ''
          background:
            color: ''
      keep:
        show: true
        formatting:
          font:
            color: ''
            style: ''
          background:
            color: ''
      post_processing:
        show: true
        formatting:
          font:
            color: ''
            style: ''
          background:
            color: ''
      summary:
        show: true
        formatting:
          font:
            color: ''
            style: ''
          background:
            color: ''
  UPDATE_CONFIG: false
  REMOVE_FILES: false
admin_settings:
  server:
    brand: emby
    url: http://localhost:8096
    auth_key: 0123456789abcdef0123456789abcdef
    admin_id: fedcba9876543210fedcba9876543210
  behavior:
    list: blacklist
    matching: byId
    users:
      monitor_disabled: true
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
    - lib_id: 01ab01ab01ab01ab01ab01ab01ab01ab
      collection_type: media_type01
      path: /path/to/media_type01
      network_path: smb://localhost/media_type01
      subfolder_id: 'ab01ab01'
      lib_enabled: true
    blacklist:
    - lib_id: 02ab02ab02ab02ab02ab02ab02ab02ab
      collection_type: media_type02
      path: /path/to/media_type02
      network_path: smb://localhost/media_type02
      subfolder_id: 'ab02ab02'
      lib_enabled: true
    - lib_id: 03ac03ac03ac03ac03ac03ac03ac03ac
      collection_type: media_type03
      path: /path/to/media_type03
      network_path: smb://localhost/media_type03
      subfolder_id: 'ac03ac03'
      lib_enabled: true
  - user_id: ee88ee88ee88ee88ee88ee88ee88ee88
    user_name: username88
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
    - lib_id: 02ab02ab02ab02ab02ab02ab02ab02ab
      collection_type: media_type02
      path: /path/to/media_type02
      network_path: smb://localhost/media_type02
      subfolder_id: 'ab02ab02'
      lib_enabled: true
  media_managers:
    radarr:
      enabled: true
      url: http://localhost:7878
      api_key: abc87def78787878abc87def78787878
    sonarr:
      enabled: true
      url: http://localhost:8989
      api_key: abc98def89898989abc98def89898989
  api_controls:
    attempts: 4
    item_limit: 25
  cache:
    size: 32
    fallback_behavior: LRU
    minimum_age: 200
  output_controls:
    character_limit:
      print: 128
DEBUG: 0
...
```

##

[See Minimum Configuration File Example](https://github.com/terrelsa13/MUMC/wiki/Configuration_File_Examples-Minimum_Configuration_File_Example)

###
[Configuration File Examples](https://github.com/terrelsa13/MUMC/wiki/Configuration_File_Examples)