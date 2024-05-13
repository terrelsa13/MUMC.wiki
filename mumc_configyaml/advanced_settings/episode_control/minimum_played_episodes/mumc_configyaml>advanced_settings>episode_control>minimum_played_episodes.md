* __Parent__:
  * [episode_control](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-episode_control)
-------------
* __Description__
```yaml
advanced_settings:
  episode_control:
    minimum_played_episodes: integer
```
* Decide the minimum number of played episodes to keep in all tv series'
* Keeping one or more played epsiodes for each tv series allows the "Next Up" functionality to notify user(s) when a new episode for a tv series is available
  * **0** - Disable minimum played episode limit
  * **1-730500** - Episodes will be deleted based on **filter_statements** and **behavioral_statements** unless the number of played episodes remaining are less than the chosen value

-------------
Example:
```yaml
minimum_played_episodes: 1
```