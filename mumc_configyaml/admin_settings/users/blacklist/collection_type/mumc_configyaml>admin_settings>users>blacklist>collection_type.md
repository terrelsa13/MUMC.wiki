* __Parent__
  * [blacklist](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-users-blacklist)
-------------
* __Description__
```yaml
admin_settings:
  users:
    blacklist:
      collection_type: string (or null)
```
* Closely related to the media_type
* Determined by the `Content type` choosen in Emby/Jellyfin for a given library

* Supported Collection Types:
   * Emby
      * `movies`
      * `tvshows`
      * `music`
      * `books`
      * `audiobooks`
   * Jellyfin
      * `movies`
      * `tvshows`
      * `music`
      * `books`
* Unsupported Collection Types:
   * `audiobooks` (Jellfyin)
   * `homevideos`
   * `musicvidoes`
   * `games`
   * `playlists`
   * `boxsets`
   * `null` (used for Mixed Movies & Shows `Content type`)

-------------
Example:
```yaml
collection_type: tvshows
```
Example:
```yaml
collection_type: movies
```