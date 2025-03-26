* __Parent__
  * [radarr](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-media_managers-radarr)
-------------
* __Description__
```yaml
admin_settings:
  media_managers:
    radarr:
      url: string
```
* ```url``` of this media manager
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