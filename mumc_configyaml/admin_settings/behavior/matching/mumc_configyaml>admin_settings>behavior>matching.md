* __Parent__
  * [behavior](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-behavior)
-------------
* __Description__
```yaml
admin_settings:
  behavior:
    matching: string
```
* Decide how the script will match media items to libraries
  * byId - Media items will be matched to libraries using 'LibraryIds'
  * byPath - Media items will be matched to libraries using 'Paths'
  * byNetwork Path - Media items will be matched to libraries using 'NetworkPaths'
* Filtering byPath requires network folders are **not** configured.
* Filtering byNetworkPath requires network folders are configured.

-------------
Example:
```yaml
matching: byId
```