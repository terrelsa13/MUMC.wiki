## media_type
* There are four different ```media_types```:
  * ```episodes```
  * ```movies```
  * ```audio```
* Jellyfin has a fourth media_type:
  * ```audiobooks```
* Emby also supports the ```audiobooks``` ```media_type``` but classifies them as ```audio```.
## media_item
* A media_item is considered a single [media_type](https://github.com/terrelsa13/MUMC/wiki/Configuration-Terminology#media_type) file.
* A single ```movie``` is considered a ```media_item```.
* A single ```episode``` is considered a ```media_item```.
* A single ```audio``` track is considered a ```media_item```.
* A single ```audiobook``` track is considered a ```media_item```.
## conditional_behavior
* There are five types of ```conditional_behaviors``` for each [media_type](https://github.com/terrelsa13/MUMC/wiki/Configuration-Terminology#media_type):
  1. ```favorite```
  2. ```whitetag```
  3. ```blacktag```
  4. ```whitelist```
  5. ```blacklist```
* The ```conditional_behaviors``` have a priority as shown above; where ```favorite``` is the highest priority and ```blacklist``` is the lowest priority.
## admin user
* The ```admin_user``` is needed to request an authentication key from the media server.
* The ```admin_user``` needs to have the "Allow this user to manage the server" option enabled.
* The recommendation is to create an ```admin_user``` separate from the regular [users](https://github.com/terrelsa13/MUMC/wiki/Configuration-Terminology#user).
  * The ```admin_user``` can also be a regular [user](https://github.com/terrelsa13/MUMC/wiki/Configuration-Terminology#user).
## user
* The ```users``` are the user accounts created on the Emby/Jellyfin media server.
## monitored user
* A ```monitored user``` is a user selected during the initial MUMC setup process. Their accessible libraries will be what MUMC uses to find and delete [media_items](https://github.com/terrelsa13/MUMC/wiki/Configuration-Terminology#media_item).

###
[Configuration Tree](https://github.com/terrelsa13/MUMC/wiki/Configuration_Tree) - See what each configuration option does and how to use them.

###
[Additional Information](https://github.com/terrelsa13/MUMC/wiki/Additional_Information) - MUMC extras.