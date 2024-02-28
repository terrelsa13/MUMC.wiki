* __Parent__:
  * [advanced_settings](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings)
-------------
* __Description__
```yaml
advanced_settings:
  delete_empty_folders: dictionary
```
* Decide which empty media folders to delete
* "Empty" means the ```ChildCont``` attribute for the folder equals ```0```
  * Only video file types (e.g. ```.mkv```, ```.avi```, ```.mov```, etc...) and folders are considered in ```ChildCount```
  * Other file types (e.g. ```.jpg```, ```.nfo```, ```.srt```, etc...) are **NOT** considered in ```ChildCount```
    * These other files types will be deleted when the folder is deleted

-------------
* __Children__:
  * [episode](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-advanced_settings-delete_empty_folders-episode)