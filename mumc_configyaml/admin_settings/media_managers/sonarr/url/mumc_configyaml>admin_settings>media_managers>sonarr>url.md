* __Parent__
  * [sonarr](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-media_managers-sonarr)
-------------
* __Description__
```yaml
admin_settings:
  media_managers:
    sonarr:
      url: string
```
* ```url``` of this media manager
-------------
Example:
```yaml
url: http://10.9.8.7:8989/basename
```
Example:
```yaml
url: http://localhost:8989/basename
```
Example:
```yaml
url: http://MyMediaServer.abc:8989/basename
```
Example:
```yaml
url: https://example.com:443/basename
```