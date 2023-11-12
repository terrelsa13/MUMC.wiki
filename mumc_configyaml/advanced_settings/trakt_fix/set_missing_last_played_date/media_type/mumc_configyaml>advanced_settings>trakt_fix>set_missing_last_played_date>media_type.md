* __Parent__:
  * [set_missing_last_played_date](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-trakt_fix-set_missing_last_played_date)
-------------
* __Description__
```yaml
advanced_settings:
  trakt_fix:
    set_missing_last_played_date:
      media_type: boolean
```
* Choose which trakt imported [media_types]() will have the played date added.
  * The current date-time is used to populate the missing played date.

* There are four different [media_types]():
  * ```episodes```
  * ```movies```
  * ```audio```
* Jellyfin has a fourth [media_types]():
  * ```audiobooks```
* Emby also supports the ```audiobooks``` [media_types]() but classifies them as ```audio```.

-------------
Example:
```yaml
movie: true
episode: true
audio: false
audiobook: false
```