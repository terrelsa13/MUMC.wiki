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
* The number of times to ```attempt``` a single API query can be modified here
  * The delay between original query and the first retry is always 1 second
    * This should be enough to resolve most failed initial query attempts

* #### The delay will double with additional query ```attempts``` after the first:
  * Delay between the orginal query and retry **#1** is (2<sup>0</sup>): 1 second
  * Delay between retry #1 and retry **#2** is (2<sup>1</sup>): 2 seconds
  * Delay between retry #2 and retry **#3** is (2<sup>2</sup>): 4 seconds
  * Delay between retry #3 and retry **#4** is (2<sup>3</sup>): 8 seconds
  * Delay between retry #4 and retry **#5** is (2<sup>4</sup>): 16 seconds
  * Delay between retry #5 and retry **#6** is (2<sup>5</sup>): 32 seconds
  * ...
  * Delay between retry #15 and retry **#16** is (2<sup>15</sup>): 32768 seconds
* **0-16** - # of retries

-------------
Example:
```yaml
attempts: 4
```