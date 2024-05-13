* __Parent__
  * [behavior](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-behavior)
-------------
* __Description__
```yaml
admin_settings:
  behavior:
    list: string
```
* Decide how MUMC will use the libraries chosen for each user
* Only used during creation or updating of the configuration file
  * **blacklist** - Chosen libraries will blacklisted; all unchosen libraries will be whitelisted
  * **whitelist** - Chosen libraries will whitelisted; all unchosen libraries will be blacklisted

-------------
Example:
```yaml
list: blacklist
```