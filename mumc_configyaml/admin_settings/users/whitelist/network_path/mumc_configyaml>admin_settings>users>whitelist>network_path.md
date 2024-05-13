* __Parent__
  * [whitelist](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-users-whitelist)
-------------
* __Description__
```yaml
admin_settings:
  users:
    whitelist:
      network_path: string (or null)
```
* ```network_path``` to the specified library folder as seen by Emby/Jellfyin

-------------
Example:
```yaml
network_path: smb://10.9.8.7/media_items
```
Example:
```yaml
network_path: \\10.9.8.7\media_items
```
Example:
```yaml
network_path: smb://sharename.abc/media_items
```
Example:
```yaml
network_path: \\sharename.abc\media_items
```