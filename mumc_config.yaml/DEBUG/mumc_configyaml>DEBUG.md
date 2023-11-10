* __Parent__:
  * [mumc_config.yaml](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml)
-------------
* __Description__
```yaml
DEBUG: integer
```
Debug level the script will run with.
* There are five ```DEBUG``` levels, with an increasing level of debug information for each:
  * Level 0 - Disabled
  * Level 1 - Lowest debug level
  * Level 2
  * Level 3
  * Level 4 - Highest debug level
* All ```DEBUG``` levels greater than zero will have the following effects:
  * All [console_controls]() will be forced to ```show: true```.
  * There is a direct correlation between the amount of information printed to the console and the speed at which the script runs.
    * The more information printed to the console the slower the scritp will run.
  * Multiprocessing will be disabled.
* The recommendation is to leave at ```DEBUG: 0``, unless it is needed.

-------------
Example:
```yaml
DEBUG: 0
```