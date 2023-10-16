## Step 7: The basics of building a generic Behavioral Statement.

__Behavioral Statements apply to:__
* Favorites
* Whitetags
* Blacktags
* Whitelists
* Blacklists

#### [X, Y, Z, #]

Generic Behavioral Statement Parts (each media type has their own Behavioral Statement Parts):
* **Part #1** - Action (X : Keep or Delete)
* **Part #2** - User Conditional (Y : All or Any)
* **Part #3** - Played Conditional (Z : All, Any, or Ignore)
* **Part #4** - Action Control (# : 0 thru 8)

* The Behavior Statement is processed as follows:
  *  **Step #1** - Determine (Y) if the media item is Favorited/Whitetagged/Blacktagged/Whitelisted/Blacklisted for ALL monitored users or ANY monitored users; ```True``` or ```False``` is the result
  *  **Step #2** - Determine (Z) if the media item meets played days and played count for ALL monitored users or ANY monitored users; ```True``` or ```False``` is the result
  *  **Step #3** -  ```(Y and Z)``` **Step #1** and **Step #2**; ```True``` or ```False``` is the result
  *  **Step #4** - Look up the desired Action Control (#)
  *  **Step #5** - If the Action Control from **Step #4** allows; Take the result from **Step #3** and perform the Action (X); i.e. keep media item or delete media item

Starting with generic Behavioral Statements:

* **Part #1** favorited media item when **Part #2** monitored user(s) have it favorited and after **Part #3** monitored user(s) meet *_played_days and *_played_count

  - Example A: Filling in the blanks for a generic Favorites Behavioral Statement:
    - Part #1 - **Delete**
    - Part #2 - **Any**
    - Part #3 - **All**
      - **Delete** favorited media item when **Any** monitored user(s) have it favorited and after **All** monitored user(s) meet *_played_days and *_played_count.

* **Part #1** blacktagged media item when **Part #2** monitored user(s) have it blacktagged and after **Part #3** monitored user(s) meet *_played_days and *_played_count

  - Example B: Filling in the blanks for a generic Blacktags Behavioral Statement:
    - Part #1 - **Delete**
    - Part #2 - **All**
    - Part #3 - **Any**
      - **Delete** blacktagged media item when **All** monitored user(s) have it blacktagged and after **Any** monitored user(s) meet *_played_days and *_played_count.

* **Part #1** whitelisted media item when **Part #2** monitored user(s) have it favorited

  - Example C: Filling in the blanks for a generic Whitelistes Behavioral Statement:
    - Part #1 - **Keep**
    - Part #2 - **Any**
    - Part #3 - **Ignore**
      - **Keep** whitelisted media item when **Any** monitored user(s) have it whitelisted.

* **Part #1** favorited media item

  - Example D: Filling in the blanks for a generic Favorites Behavioral Statement:
    - Part #1 - **Keep**
    - Part #2 - **Any**
    - Part #3 - **Ignore**
      - **Keep** favorited media item.

## Step 8: Use (#) to decide when keep/delete Action (X) is performed.

#### **Part #4** Decide when the configured Action (X) from Step 7 is taken:
* No Action (X) taken on ```True``` - Delete or Keep is not performed when ```(Y and Z)``` is ```True```
* No Action (X) taken on ```False``` - Delete or Keep is not performed when ```(Y and Z)``` is ```False```
* Action (X) taken on ```True``` - Delete or Keep is performed when ```(Y and Z)``` is ```True```
* Action (X) taken on ```False``` - Delete or Keep is performed when ```(Y and Z)``` is ```False```
* Opposite Action (X) taken on ```True``` - Inverse of Delete or Keep is performed when ```(Y and Z)``` is ```True```
* Opposite Action (X) taken on ```False``` - Inverse of Delete or Keep is performed when ```(Y and Z)``` is ```False```

#### Possible Action Control **Part #4** combinations:
* 0 - No Action (X) taken on ```True```; No Action (X) taken on ```False``` (disabled)
* 1 - No Action (X) taken on ```True```; Action (X) taken on ```False```
* 2 - No Action (X) taken on ```True```; Opposite Action (X) taken on ```False```
* 3 - Action (X) taken on ```True```; No Action (X) taken on ```False``` (recommended)
* 4 - Action (X) taken on ```True```; Action (X) taken on ```False```
* 5 - Action (X) taken on ```True```; Opposite Action (X) taken on ```False``` (recommended)
* 6 - Opposite Action (X) taken on ```True```; No Action (X) taken on ```False```
* 7 - Opposite Action (X) taken on ```True```; Action (X) taken on ```False```
* 8 - Opposite Action (X) taken on ```True```; Opposite Action (X) taken on ```False```
#### Information
* **0**, **3**, or **5** are the recommended Action Controls (#).
  * 1,2,4,6,7,8 are special use case Action Controls; these are NOT recommended and NOT supported.
    * Use at your own discretion.

## Step 9: Building Behavioral Statements for specific media types.

* **Keep** favorited episode when **any** monitored users have it favorited.
  * favorited_behavior_episode=['keep', 'any', 'ignore', 3]

* **Delete** blacklisted audio when **all** monitored users have it blacklisted.
  * blacklisted_behavior_audio=['delete', 'all', 'ignore', 3]

* **Delete** favorited episode when **any** monitored users have it blacklisted and **all** monitored users meet episode_played_days and episode_played_count.
  * blacklisted_behavior_audio=['delete', 'all', 'ignore', 5]

* **Delete** whitelisted movie when **any** monitored users have it whitelisted and **all** monitored users meet movie_played_days and movie_played_count.
  * whitelisted_behavior_movie=['delete', 'any', 'all', 3]

* **Delete** whitetagged episode when **all** monitored users have it whitetagged and **any** monitored users meet episode_played_days and episode_played_count.
  * whitelisted_behavior_episode=['delete', 'all', 'any', 3]

* **DISABLE** favoited movies. [X (keep or delete), Y (all or any), Z (all or any), Action Control (#) 0]
  * favorited_behavior_episode=['X', 'Y', 'Z', 0]

#### Tip:
* **Keep** - Removes the media item from the delete list
* **Delete** - Adds the media item to the delete list