* __Parent__:
  * [series_ended](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-episode_control-series_ended)
-------------
* __Description__
```yaml
advanced_settings:
  episode_control:
    series_ended:
      delete_episodes: boolean
```
* `true` - Delete any remaining and watched episodes after the series as ended.
* `false` - Keep any remaining and watched episodes after the series as ended. (The remaining `episode_controlled` episodes will never be deleted after the series has ended.)

-------------
Example:
```yaml
delete_episodes: false
```