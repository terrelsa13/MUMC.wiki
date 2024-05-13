* __Parent__:
  * [episode_control](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-episode_control)
-------------
* __Description__
```yaml
advanced_settings:
  episode_control:
    minimum_episodes: integer
```
* Decide the minimum number of episodes to keep in all tv series'
* This ignores the **played** and **unplayed** states of episodes
  * **0** - Disable ```minimum_episodes``` limit
  * **1-730500** - Episodes will be deleted based on **filter_statements** and **behavioral_statements** unless the number of episodes remaining are less than the chosen value

-------------
Example:
```yaml
minimum_episodes: 2
```