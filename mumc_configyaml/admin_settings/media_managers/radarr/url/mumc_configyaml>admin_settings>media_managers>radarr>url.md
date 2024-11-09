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
url: http://10.9.8.7:8096/basename
```
Example:
```yaml
url: http://localhost:8096/basename
```
Example:
```yaml
url: http://MyMediaServer.abc:8096/basename
```
Example:
```yaml
url: https://example.com:443/basename
```