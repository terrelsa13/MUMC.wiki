* __Parent__
  * [cache](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-cache)
-------------
* __Description__
```yaml
admin_settings:
  cache:
    size: integer
```
* Maximum cache size in megabytes
* To keep MUMC and the Emby/Jellyfin server running efficiently we want to send identical API queries to the sever the least amount possible
* If any single data entry is larger than the cache size, that data entry will not be cached
* 1MB of cache is better than 0MB of cache
* Setting '[DEBUG](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-DEBUG): 1' will print the cache statistics to help determine the best cache settings (i.e. [size](), [fallback_behavior](), and [minimum_age]())

* Byte Sizing Reference
  * 1000000B     = **1MB**     = 0.001GB
  * 10000000B    = **10MB**    = 0.01GB
  * 100000000B   = **100MB**   = 0.1GB
  * 1000000000B  = **1000MB**  = 1GB
  * 10000000000B = **10000MB** = 10GB

  * 0 - Disable cache
  * 1-10000 - Size of cache in megabytes (MB)

-------------
Example:
```yaml
size: 32
```