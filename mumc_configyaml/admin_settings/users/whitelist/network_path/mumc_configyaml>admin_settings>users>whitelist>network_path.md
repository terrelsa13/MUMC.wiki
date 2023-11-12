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
* Network directory for the specified library as see by Emby/Jellfyin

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