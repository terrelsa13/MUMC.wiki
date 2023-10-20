* __Parent__:
  * [conditional_behavior]()
-------------
* __Description__
```yaml
advanced_settings:
  behavioral_statements:
    media_type:
      conditional_behavior:
        extra: dictionary
```
* Extra : Allow additional ways to favorite a [media_item].
* Extras apply as follows:
  * Movie
    * genre
    * library_genre
  * Episode
    * genre
    * season_genre
    * series_genre
    * library_genre
    * studio_network
    * studio_network_genre
  * Audio
    * genre
    * album_genre
    * library_genre
    * track_artist
    * album_artist
  * Audiobook
    * genre
    * audiobook_genre
    * library_genre
    * track_author
    * author
    * library_author

-------------
* __Children__:
  * [album_artist]()
  * [album_genre]()
  * [genre]()
  * [library_genre]()
  * [season_genre]()
  * [series_genre]()
  * [studio_network]()
  * [studio_network_genre]()
  * [track_artist]()