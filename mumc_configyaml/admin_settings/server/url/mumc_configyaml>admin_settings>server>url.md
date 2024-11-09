* __Parent__
  * [server](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-server)
-------------
* __Description__
```yaml
admin_settings:
  server:
    url: string
```
* ```url``` of the Emby/Jellyfin media server

-------------
Example:
```yaml
url: http://10.9.8.7:7878/basename
```
Example:
```yaml
url: http://localhost:7878/basename
```
Example:
```yaml
url: http://MyMediaServer.abc:7878/basename
```
Example:
```yaml
url: https://example.com:443/basename
```