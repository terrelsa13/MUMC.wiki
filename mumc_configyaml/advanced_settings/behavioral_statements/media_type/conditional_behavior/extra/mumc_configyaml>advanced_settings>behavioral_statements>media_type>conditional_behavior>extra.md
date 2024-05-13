* __Parent__:
  * [conditional_behavior](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-behavioral_statements-media_type-conditional_behavior)
-------------
* __Description__
```yaml
advanced_settings:
  behavioral_statements:
    media_type:
      conditional_behavior:
        extra: dictionary
```
* Only applies to **favorited**
* **Extra** : Allow additional ways to **favorite** a media_item.
* **Extras** apply as follows:
  * **Movie**
    * genre
    * library_genre
  * **Episode**
    * genre
    * season_genre
    * series_genre
    * library_genre
    * studio_network
    * studio_network_genre
  * **Audio**
    * genre
    * album_genre
    * library_genre
    * track_artist
    * album_artist
  * **Audiobook**
    * genre
    * audiobook_genre
    * library_genre
    * track_author
    * author
    * library_author

-------------
* __Children__:
  * [album_artist](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-behavioral_statements-media_type-conditional_behavior-extra-album_artist)
  * [album_genre](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-behavioral_statements-media_type-conditional_behavior-extra-album_genre)
  * [genre](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-behavioral_statements-media_type-conditional_behavior-extra-genre)
  * [library_genre](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-behavioral_statements-media_type-conditional_behavior-extra-library_genre)
  * [season_genre](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-behavioral_statements-media_type-conditional_behavior-extra-season_genre)
  * [series_genre](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-behavioral_statements-media_type-conditional_behavior-extra-series_genre)
  * [studio_network](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-behavioral_statements-media_type-conditional_behavior-extra-studio_network)
  * [studio_network_genre](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-behavioral_statements-media_type-conditional_behavior-extra-studio_network_genre)
  * [track_artist](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-behavioral_statements-media_type-conditional_behavior-extra-track_artist)
  * [audiobook_genre](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-behavioral_statements-media_type-conditional_behavior-extra-audiobook_genre)
  * [author](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-behavioral_statements-media_type-conditional_behavior-extra-author)
  * [track_author](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-behavioral_statements-media_type-conditional_behavior-extra-track_author)