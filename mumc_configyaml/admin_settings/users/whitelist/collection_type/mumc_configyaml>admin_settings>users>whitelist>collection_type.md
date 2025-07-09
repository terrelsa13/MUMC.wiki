* __Parent__
  * [whitelist](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-users-whitelist)
-------------
* __Description__
```yaml
admin_settings:
  users:
    whitelist:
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
      * `mixed` - Custom `collection_type` used for libraries with a "Mixed Movies & Shows" `Content type`; library queries will return no `CollectionType` key
   * Jellyfin
      * `movies`
      * `tvshows`
      * `music`
      * `books`
      * `mixed` - Custom `collection_type` used for libraries with a "Mixed Movies & Shows" `Content type`; library queries will return no `CollectionType` key
* Unsupported Collection Types:
   * `audiobooks` (Jellfyin)
   * `homevideos`
   * `musicvidoes`
   * `games`
   * `playlists`
   * `boxsets`

-------------
Example:
```yaml
collection_type: tvshows
```
Example:
```yaml
collection_type: movies
```