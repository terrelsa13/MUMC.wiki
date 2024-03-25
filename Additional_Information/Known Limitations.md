## Trakt Imports
* When importing played states from Trakt the ```days since played``` shown in the console output will not show the correct value.
  - This is an issue with the ```last played date``` not being filled in when played states are imported from Trakt to Emby/Jellyfin.
  - The script is able to compensate for this using the [```_set_missing_last_played_date```](https://github.com/terrelsa13/MUMC/#add-lastplayeddate-for-media-items-without-it) options.

## Querying By Date Or Number Of Days Ago
- I am unable to find API methods to query media_items the following way:
  - Query for media_items last played before a certain date
  - Query for media_items last played a certain number of days ago
  - Query for media_items created before a certain date
  - Query for media_items create a certain number of days ago
- If someone does know how to do this, please open an issue with examples of the queries used.

- Based on what was said above; this is how MUMC queries for media_items:
  - media_items are queried per-user based on their played/unplayed status
  - MUMC then evaluates each media_item for last played date, created date, and/or played count

## Query Delete/Keep vs True Delete/Keep
- During the **querying** of media_items for each user; a best guess delete or keep state is shown for the specific user.
- The **true** delete or keep state of a media_item cannot be known during the **querying** of media_items for each user.
- During post-processing is when each media_items goes through [behavioral_controls]() and the **true** delete or keep state is determined using data from all specified users.