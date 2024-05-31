* __Parent__:
  * [mumc_config.yaml](https://github.com/terrelsa13/MUMC/wiki/mumc_configyaml)
-------------
* __Description__
```yaml
DEBUG: integer
```
MUMC ```DEBUG``` level.
* There are five ```DEBUG``` levels, with an increasing level of verboseness:
  * Level 0 - Disabled
  * Level 1 - Lowest ```DEBUG``` level
  * Level 2
  * Level 3
  * Level 4 - Highest ```DEBUG``` level
* All ```DEBUG``` levels greater than zero will have the following effects:
  * All **console_controls** will be forced to ```show: true```
  * There is a direct correlation between the amount of information printed to the console and the speed at which MUMC runs
    * The more information printed to the console; the slower MUMC will run
  * There is a direct correlation between the amount of information saved to the ```mumc_DEBUG.log``` file and the speed at which MUMC runs
    * The more information saved to the log file; the slower MUMC will run
  * _Multiprocessing_ will be disabled
* The recommendation is to leave at ```DEBUG: 0```, unless it is needed.
#
* If MUMC is run without the ```DEBUG``` variable, MUMC will attempt to create a new ```mumc_config.yaml```
-------------
Example:
```yaml
DEBUG: 0
```