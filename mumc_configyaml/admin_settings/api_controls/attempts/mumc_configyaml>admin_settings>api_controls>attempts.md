* __Parent__
  * [api_controls](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml-admin_settings-api_controls)
-------------
* __Description__
```yaml
admin_settings:
  api_controls:
    attempts: integer
```
* There are times when a query either fails to reach the server or the server needs additional time to process prevoius queries
* The number of times to retry a single API query can be modified here
  * The delay between original query and the first retry is always 1 second
    * This should be enough to resolve most failed initial query attempts
  * The delay will double with each query attempt after the first retry
  * Delay between the orginal query and retry #1 is (2^0): 1 second
  * Delay between retry #1 and retry #2 is (2^1): 2 seconds
  * Delay between retry #2 and retry #3 is (2^2): 4 seconds
  * Delay between retry #3 and retry #4 is (2^3): 8 seconds
  * Delay between retry #4 and retry #5 is (2^4): 16 seconds
  * Delay between retry #5 and retry #6 is (2^5): 32 seconds
  * ...
  * Delay between retry #15 and retry #16 is (2^15): 32768 seconds
  * 0-16 - number of retry attempts

-------------
Example:
```yaml
attempts: 4
```