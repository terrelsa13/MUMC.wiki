## media_type
* There are four different ```media_types```:
  * ```episodes```
  * ```movies```
  * ```audio```
* Jellyfin has a fourth media_type:
  * ```audiobooks```
* Emby also supports the audiobooks ```media_type``` but classifies them as ```audio```.
## media_item
* A media_item is considered a single [media_type](https://github.com/terrelsa13/MUMC/wiki/Configuration-Terminology#media_type) file.
* A single ```movie``` is considered a ```media_item```.
* A single ```episode``` is considered a ```media_item```.
* A single ```audio``` track is considered a ```media_item```.
* A single ```audiobook``` track is considered a ```media_item```.
## filter_statement
* A ```filter_statement``` is a simple way to tell the script how to query the media server for media_items.
* There are three types of filter statements:
  * [played](https://github.com/terrelsa13/MUMC/wiki/basic_settings---filter_statement)
  * [created](https://github.com/terrelsa13/MUMC/wiki/basic_settings---filter_statement)
  * [query](https://github.com/terrelsa13/MUMC/wiki/basic_settings---filter_statement)
* Each [media_type](https://github.com/terrelsa13/MUMC/wiki/Configuration-Terminology#media_type) has played and created filter statements.
* Each [conditional_behavior](https://github.com/terrelsa13/MUMC/wiki/Configuration-Terminology#conditional_behavior) has a [query_filter]() statement.
## behavioral_statement
* A ```behavioral_statement``` is a way to tell the script how to delete [media_items](https://github.com/terrelsa13/MUMC/wiki/Configuration-Terminology#media_item) found with a [filter_statement](https://github.com/terrelsa13/MUMC/wiki/Configuration-Terminology#filter_statement).
* Each [conditional_behavior](https://github.com/terrelsa13/MUMC/wiki/Configuration-Terminology#conditional_behavior) has a [behavioral_statement](https://github.com/terrelsa13/MUMC/wiki/Configuration-Terminology#behavioral_statement).
## conditional_behavior
* There are five types of ```conditional_behaviors``` for each [media_type](https://github.com/terrelsa13/MUMC/wiki/Configuration-Terminology#media_type):
  1. ```favoriting```
  2. ```whitetagging```
  3. ```blacktagging```
  4. ```whitelisting```
  5. ```blacklisting```
* The ```conditional_behaviors``` have a priority as shown above; where ```favorite``` is the highest priority and ```blacklist``` is the lowest priority.
## admin_user
* The ```admin_user``` is needed to request an authentication key from the media server.
* The ```admin_user``` needs to have the "Allow this user to manage the server" option enabled.
* The recommendation is to create an ```admin_user``` separate from the regular [users](https://github.com/terrelsa13/MUMC/wiki/Configuration-Terminology#user).
  * The ```admin_user``` can also be a regular [user](https://github.com/terrelsa13/MUMC/wiki/Configuration-Terminology#user).
## user
* The ```users``` are the user accounts created on the Emby/Jellyfin media server.
* Each ```user``` and their accessible libraries will be what the script uses to find and delete [media_items](https://github.com/terrelsa13/MUMC/wiki/Configuration-Terminology#media_item).
## DEBUG
* There are five ```DEBUG``` levels, with an increasing level of debug information for each:
  * Level 0 - Disabled
  * Level 1 - Lowest debug level
  * Level 2
  * Level 3
  * Level 4 - Highest debug level
* All ```DEBUG``` levels greater than zero will have the following effects:
  * All [console_controls]() will be forced to ```show: true```.
  * There is a direct correlation between the amount of information printed to the console and the speed at which the script runs.
    * The more information printed to the console the slower the scritp will run.
  * Multiprocessing will be disabled.
* The recommendation is to leave ```DEBUG``` disabled unless it is needed.