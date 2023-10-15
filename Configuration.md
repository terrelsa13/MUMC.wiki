# version
# basic_settings
* ## filter_statements
  * ### media_item
    * #### played
      * ##### condition_days
      * ##### count_equality
      * ##### count
    * #### created
      * ##### condition_days
      * ##### count_equality
      * ##### count
      * ##### behavioral_control
# advanced_settings
  * ## filter_statements
    * ### media_item
      * #### query_filter
        * ##### favorited
        * ##### whitetagged
        * ##### blacktagged
        * ##### whitelisted
        * ##### blacklisted
  * ## behaviroal_statements
    * ### media_item
      * #### conditional_behavior
        * ##### action
        * ##### user_conditional
        * ##### played_conditional
        * ##### action_control
        * ##### extra
          * ###### genre
          * ###### library_genre
          * ###### season_genre
          * ###### series_genre
          * ###### studio_genre
          * ###### studio_network
          * ###### studio_network_genre
          * ###### album_genre
          * ###### track_artist
          * ###### album_artist
  * ## whitetags
  * ## blacktags
  * ## episode_control
    * ### minimum_episodes
    * ### minimum_played_episodes
    * ### minimum_episodes_behavior
  * ## trakt_fix
    * ## set_missing_last_played_date
      * ## media_item
  * ## console_controls
    * ### headers
      * #### script
        * ##### show
        * ##### formatting
          * ###### font
            * color
            * style
          * ###### background
            * color
      * #### user
        * ##### show
        * ##### formatting
          * ###### font
            * color
            * style
          * ###### background
            * color
      * #### summary
        * ##### show
        * ##### formatting
          * ###### font
            * color
            * style
          * ###### background
            * color
    * ### footers
      * #### script
        * ##### show
        * ##### formatting
          * ###### font
            * color
            * style
          * ###### background
            * color
    * ### warnings
      * #### script
        * ##### show
        * ##### formatting
          * ###### font
            * color
            * style
          * ###### background
            * color
    * ### media_item
      * #### delete
        * ##### show
        * ##### formatting
          * ###### font
            * color
            * style
          * ###### background
            * color
      * #### keep
        * ##### show
        * ##### formatting
          * ###### font
            * color
            * style
          * ###### background
            * color
      * #### post_processing
        * ##### show
        * ##### formatting
          * ###### font
            * color
            * style
          * ###### background
            * color
      * #### summary
        * ##### show
        * ##### formatting
          * ###### font
            * color
            * style
          * ###### background
            * color
  * ## UPDATE_CONFIG
  * ## REMOVE_FILES
# admin_settings
  * ## server
    * ### brand
    * ### url
    * ### auth_key
  * ## behavior
    * ### list
    * ### matching
  * ## users
    * ### user_id
    * ### user_name
    * ### whitelist
      * #### lib_id
      * #### collection_type
      * #### path
      * #### network_path
      * #### lib_enabled
    * ### blacklist
      * #### lib_id
      * #### collection_type
      * #### path
      * #### network_path
      * #### lib_enabled
  * ## api_control
    * ### attempts
    * ### item_limit
  * ## cache
    * ### size
    * ### fallback_behavior
    * ### last_accessed_time
# DEBUG